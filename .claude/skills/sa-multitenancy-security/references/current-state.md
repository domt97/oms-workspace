# Multi-tenancy & security — how the OMS does it today (snapshot)

Moved out of `SKILL.md` so the rules load without it. This is a hand-written snapshot, not a rule: before relying on
a line, check it against `architecture/generated/<service>.md` and the code — code wins. A gap listed here without an
open-question number is not yet in `architecture/open-questions.md`.

## OMS today (verified in code)
**Merchant model** (`vision.md`): the isolation unit is the **merchant** (seller company, often a chain, owning stores; formerly called *tenant* in code); launching in Vietnam (VND), not limited to one market or currency (BR-MER-01). Customers, carts and checkouts are platform level.
- `MerchantId` (oms-core typed ID). Merchants (`code`, `name`, `status`) live in stores-service's Postgres table `merchants` (`Merchant` aggregate, `MerchantRepository` port); `stores.merchant_id` has a foreign key to it. Other services only carry `merchant_id` (inventory gets it from `ProductCreated`).
- **Merchant `status` is never checked** (Q35): stores-service only tests that the merchant exists (e.g. `CreateStoreService`, `GetStoreProductDetailService`, `ImportProductService`, `CreateStoreProductUseCaseService`, `AddStoreAvailabilityService`, `CancelStoreAvailabilityService`); inventory no longer looks merchants up at all. A suspended merchant keeps working.

**Isolation in data — stores-service**
- **`stores` and the member and invitation tables (V12, V13) have `merchant_id`**; the other tables are scoped by `store_id`, and `merchant_registration_counters` counts per account (`user_id`). `stores` (column in `V1__init_store_tables.sql`; `UNIQUE (merchant_id, code)` added in `V4__add_unique_constraints.sql`).
- Every child table (products, SKUs, images, collections, availability, configs, business hours, addresses, `outbox_events`) is isolated **by `store_id` only**; `debezium_heartbeat` (connector heartbeat rows, no merchant data) is outside the domain.
- Isolation therefore depends on every use case first checking the store against the merchant — loading it with `findByMerchantIdAndStoreId` (e.g. `GetStoreProductDetailService`) or `existsByMerchantIdAndStoreId` when the store itself is not needed (e.g. the availability use cases) — and then querying children by that store id.
- This is the intended hierarchical model (rule 1). The risk is a use case that skips the parent check (the collection use cases did until open question 27 was fixed, and the availability add/cancel use cases did until the availability scoping fix).

**Isolation in data — inventory-service**
- Every table (`inventories`, `stock_reservations`, `stock_movements`, `stock_reservation_orders`, `outbox_events`, `merchant_member_access`) has `merchant_id`; `debezium_heartbeat` (connector heartbeat rows, no merchant data) is the exception.
- Seller queries filter by id or product **and** merchant **and** store (`SpringDataInventoryRepository.findByIdAndMerchantIdAndStoreId`): the guard lets an OWNER pass for any store id, so the query is what keeps another merchant's rows out (`StockAccessIT`).
- The storefront read `GET /v1/inventory/inventories/products/{productId}` is by product id only (open questions 6 and 34).

**Events**
- `ProductCreated` carries `merchantId`; the consumer copies it onto the new inventories.

**Authentication / authorization**
- **stores-service:** Spring Security (oms-core `OmsSecurity`), `/v1` ENFORCE except three anonymous storefront reads (store detail, product search, product detail), which check no membership; `/v1/store/admin/**` needs the `platform-admin` role from an `oms-admin` token. Every seller use case calls `SellerAccessGuard` first (not a member or store not held → 404, role → 403); writes decide on the caller's member row locked `FOR SHARE`. `/internal` ENFORCE, clients named per path (`app.security.internal-access`; `order-quote`: `order-service` and `ops`; `cart-items`: `cart-service`); a path without an entry → 403. Actuator only on the management port.
- **order-service:** `/v1` and `/internal` ENFORCE; every store-order call checks the caller's `store_access` row (the OWNER, or a MANAGER/STAFF holding the store; else 404); actuator only on the management port.
- **inventory-service:** `/v1` ENFORCE except one anonymous storefront read (by product). Every seller use case calls `StockAccessGuard` first, on its own copy of the memberships (`merchant_member_access`), without a lock (not a member or store not held → 404, STAFF adjusting → 403). `/internal` ENFORCE, only the client `ops` (`app.security.internal-clients`, one list for all its internal paths). Actuator only on the management port (9058).
- **auth-service:** `/internal` ENFORCE with audience `oms-auth-internal`, plus `GatewayClientRule` (`azp` must be `oms-gateway`, else 403); `/v1/**` and every path outside `/internal/**` denied; actuator only on the management port. It trusts `X-Oms-Client-Ip` only because nothing but the gateway's token passes; `server.forward-headers-strategy: none`.
- **customer-service** (ADR 0010): `/v1` and `/internal` ENFORCE (no internal endpoint yet), no anonymous path; the customer is always the token's `sub` (`@CurrentCustomer`; not a UUID → 403), and no path carries a customer id. `X-Expected-User` is only compared. Actuator only on the management port (9098). Reached through oms-gateway, with the session.
- **oms-gateway** (ADR 0009): every `/v1` path needs the session (staff and customers), whose token it relays, except the four anonymous storefront reads; `/v1/*/admin/**`, `/internal/**` and `/actuator/**` never routed; CSRF header and `Origin` allow-list on every write. The account actions act on the session's own user only, never on an id from the browser. It checks who is signed in, not what they may touch: merchant access stays with the services. oms-web calls the services only through it, but the services' own ports are still reachable without it.
- Internal endpoints (`/internal/v1/...`) are hidden from OpenAPI; all need a service token, and each service names the clients it accepts (`azp`, a rule per service: `InternalClientRule`, in stores-service one per path, `GatewayClientRule`; order-service has no internal endpoint).

**Secrets and logs**
- **auth-service** handles passwords and tokens (ADR 0009): oms-core's request logging off, every type holding a secret redacts `toString` (`RedactionTest`), no Bean Validation, framework loggers pinned at INFO (`ApplicationConfigTest`), and log-capture tests at DEBUG and TRACE that fail on any secret (release blockers). The client address appears only in the audit logger `oms.auth.audit`; the handle never. Its secrets (`OMS_AUTH_*`) have no default outside `localdev`.
- **customer-service** holds names and phones: the same log rules as auth-service (`RedactionTest`, `ApplicationConfigTest`, `PersonalDataLogIT` with everything at TRACE), plus JSON answers whatever `Accept` asks for, its own error handler that logs no message, and `logServerErrorDetail=false` on every connection. stores-service, inventory-service and order-service still honour `Accept` (open question 89).
- **oms-gateway** keeps the tokens in Redis encrypted (AES-GCM, `OMS_GATEWAY_TOKEN_KEY`); the browser holds only the session id. Log rules as auth-service (`LoggingConfigTest`, `SecretLoggingIT`, `SessionLoggingIT`); the address only in `oms.gateway.audit`, hashed in Redis keys.
- **Member user ids** (IdP subjects) in inventory-service: never logged by the membership consumer (a REST request's log lines carry the caller's own id, BR-USR-07). The pool runs with `logServerErrorDetail=false`, so a constraint error names the constraint, not the row; `MemberSnapshotLogLeakTest` captures the root logger for parse, shape and mismatch failures and a failed dead-letter publish; `MemberProjectionSqlIT` checks the constraint error.
- Defaults in `application.yaml` contain LocalStack credentials (`AWS_ACCESS_KEY:test`), and inventory-service hard-codes the DB user and password `postgres`.
- `oms-core` `RequestResponseLoggingFilter` logs method, URI and **all headers** at INFO. It redacts `authorization`, `cookie`, `x-api-key` and similar headers, and token-like query params. It does not log bodies.
- Log values that come from the caller are escaped (`LogSanitizer.escape`: control characters and U+2028/2029) so they cannot forge log lines. An inbound `X-Request-Id` is kept only if it matches `^[A-Za-z0-9._-]{1,64}$`, but it is still trusted as given: a caller can reuse another request's id. Acceptable until authentication exists. Only the keys configured in `app.logging.mdc.fields` reach the MDC from a request, each checked against its format and for control characters; never configure personal data (phone, email, names). Query values are caller-chosen on any route: never log a tenant id (`merchantId`) from the query. Reserved keys (`requestId`, `eventId`, `kafka*`, `sqsMessageId`) can never come from a request, so a caller cannot forge the cross-service join key.

## Known gaps
- inventory's storefront read is not merchant-scoped (open question 6).
- Merchant `status` ignored everywhere.
- S3 import is scoped by the server (`{merchantId}/{storeId}/imports/{fileName}` in the configured bucket, BR-CAT-16), and only the OWNER or a MANAGER holding the store may import or ask for an upload URL.
