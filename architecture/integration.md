# Integration Catalog

Every way services talk to each other. Generated contracts (OpenAPI, event schemas) go in
`architecture/contracts/`; this file is the human-readable index.

## Events

Topic naming (ADR 0002): **topic = `event_type`** (e.g. `ProductCreated`), key = `aggregate_id`.
Connector `postgres-cdc` on Kafka Connect `:9084` reads `store.outbox_events` with
`EventRouter` + `route.topic.replacement=${routedByValue}`; config in the `development` repo
(`docker/kafka-connect/connectors/postgres-cdc.json`, applied by `register-connectors.sh`, see its `docs/connectors.md`)
through the insert-only publication of `docker/kafka-connect/sql/store-outbox-cdc.sql`, with a heartbeat
(`store.debezium_heartbeat`, topic `__debezium-heartbeat.store`). stores-service inserts each row with
`id` = payload `eventId` and deletes it in the same transaction: the table is always empty and the
Kafka header `id` of `ProductCreated` / `ProductUpdated` equals the payload `eventId`.
Connector `inventory-outbox-cdc` reads `inventory.outbox_events` (DB `inventory`) through the insert-only publication of
`docker/kafka-connect/sql/inventory-outbox-cdc.sql`; its topics are pre-created by `docker/kafka/create-topics.sh`.
The connectors `order-outbox-cdc` (`orders.outbox_events`) and `cart-outbox-cdc` (`cart.outbox_events`) work
the same way, each with its own insert-only publication, slot and heartbeat table. Each environment registers its connectors before the first row is
written (ADR 0011, *Part B*, step 5 of M1).
Every outbox-routed record carries the optional header **`correlationContext`** (ADR 0004): UTF-8 JSON object of the
producer's propagated MDC keys, e.g. `{"requestId":"abc"}`, from the outbox column `correlation_context`
(`table.fields.additional.placement`, `SimpleHeaderConverter`). Consumers must accept it absent, empty or invalid and
validate it (oms-core `MdcPropagation.restore`). It is not part of the payload schemas.

| Event | Producer | Transport | Consumer | Payload | Status |
|-------|----------|-----------|----------|---------|--------|
| `ProductCreated` | stores-service (`OutboxEventHelper`, on create + import) | Outbox → Debezium `EventRouter` → Kafka | inventory-service `ProductCreatedConsumer` (group `product-consumer`, topic `ProductCreated`) | `eventId, eventType, occurredAt, merchantId, storeId, productId, skus[]`; key = `aggregate_id` (productId) | Live |
| `ProductUpdated` | stores-service (`OutboxEventHelper`, on update-product PUT) | Outbox → Debezium `EventRouter` → Kafka | inventory-service `ProductUpdatedConsumer` (group `inventory-product-updated`, topic `ProductUpdated`) | snapshot of catalog fields: `eventId, eventType, occurredAt, merchantId, storeId, productId, version, status, name, categoryId, skus[{id, sku, name, status, price, currency}]`; key = productId. Schema: `contracts/events/ProductUpdated.schema.json` | **Built** ([flow](flows/product-updated.md)) |
| `MerchantMemberChanged` | stores-service (`OutboxEventHelper`), outbox, aggregate `MerchantMember`, in the transaction of every membership change (registration, admin assign/transfer, republish, invitation accept, member edit and remove) | Outbox → Debezium → Kafka, key `memberId`, compacted topic | order-service (group `order-merchant-member-changed`, built: `store_access`) and inventory-service (group `inventory-merchant-member-changed`, built: `merchant_member_access`): local access projections; both dead-letter to the shared `MerchantMemberChanged.DLT` | membership snapshot: `merchantId, memberId, userId, role, allStores, storeIds, status, version` (`contracts/events/MerchantMemberChanged.schema.json`) | **Built** (ADR 0008) |
| `PlaceCheckout` *(command)* | cart-service, outbox (connector `cart-outbox-cdc`): in the transaction that sets the cart `CHECKING_OUT`, and again with the same content and `requestedAt`, but a new `eventId` and `occurredAt`, 1, 2 and 4 minutes later while there is no outcome | Outbox → Debezium → Kafka, key `cartId` | order-service (group `order-place-checkout`) | `customerId, cartId, cartVersion, requestedAt, delivery, stores[{merchantId, storeId, quoteId, lines}]`, a line with an optional `note` (BR-CRT-09), no prices (ADR 0007) | **Consumed** by order-service (`PlaceCheckoutConsumer`, listener off by default until the go-live gates, D1). **Published** by cart-service only while its checkout is on (`CHECKOUT_ENABLED`, off by default); one that is open when it is switched off is still sent again |
| `CheckoutPlaced` / `CheckoutRejected` | order-service, outbox (connector `order-outbox-cdc`) | same, key `cartId` | cart-service (groups `cart-checkout-placed`, `cart-checkout-rejected`) | `causationId, cartId, cartVersion, checkoutId, orders[]` / `reasons[{storeId?, sku?, code, deliveryFee?}]` (`deliveryFee` with `DELIVERY_FEE_CHANGED`: the current fee) | **Published**: `CheckoutRejected` for pre-reserve rejections, STALE, CONTENT_MISMATCH, a daily cap and a refused or timed-out reserve (all reasons at once, D3); `CheckoutPlaced` when every order is reserved, `causationId` = the stored command's (a copy of the command gets it again with its own). Stored and re-sent the same to every copy. **Consumed** by cart-service (`CheckoutReplyConsumers`): one final outcome ends the lock, a copy changes nothing |
| `ReserveStock` *(command)* | order-service, outbox, in the placement transaction | Outbox → Debezium → Kafka, key `orderId` | inventory-service (group `inventory-reserve-stock`) | `merchantId, storeId, orderId, lines[1..100]{orderItemId, productId, sku, quantity}`. Schema: `contracts/events/ReserveStock.schema.json` | **Built** both sides: producer order-service (one per order, new `orderItemId`s), consumer `ReserveStockConsumer` (ADR 0006) |
| `ConfirmStockReservation` *(command)* | order-service, at `PLACED`; re-sent from 150 s, doubling to 10 min, until a reply | same | inventory-service (group `inventory-confirm-stock-reservation`) | `merchantId, storeId, orderId` | **Built** both sides (`ConfirmStockReservationConsumer`) |
| `ReleaseStockReservation` *(command)* | order-service, on checkout reject / reserve timeout / confirmation failure / store reject / accept deadline / customer cancel; re-sent like the confirm | same | inventory-service (group `inventory-release-stock-reservation`) | `merchantId, storeId, orderId, restock, reason` (`CHECKOUT_REJECTED`, `RESERVE_TIMEOUT`, `STOCK_NOT_CONFIRMED`, `STORE_REJECTED`, `ACCEPT_TIMEOUT`, `CUSTOMER_CANCELLED`; restock true for all of them, BR-ORD-09) | **Built** both sides (`ReleaseStockReservationConsumer`). Planned: the store's cancel (`STORE_CANCELLED`, `restock` as the store says) and a failed delivery (`DELIVERY_FAILED`, `restock` false) |
| `StockReserved` | inventory-service outbox (`StockReplyFactory`; connector `inventory-outbox-cdc`) | Outbox → Debezium → Kafka, key `orderId` | order-service (group `order-stock-reserved`) | `causationId, expiresAt, lines[{orderItemId, sku, quantity, expiresAt}]` | **Built** — published by `inventory-outbox-cdc`; topic pre-created (6 partitions); consumed by order-service `StockReplyConsumers` |
| `StockReservationRejected` | inventory-service | same | order-service (group `order-stock-reservation-rejected`) | `orderReason?` (`ORDER_CLOSED`, `STALE_COMMAND`), `lines[{orderItemId, sku, reason}]`, no stock counts | **Built** — published by `inventory-outbox-cdc`; topic pre-created (6 partitions); consumed by order-service |
| `StockReservationConfirmed` / `StockReservationConfirmationFailed` | inventory-service | same | order-service (groups `order-stock-reservation-confirmed`, `order-stock-reservation-confirmation-failed`) | `lines[{orderItemId, status}]`; failure `reason` (`UNKNOWN_ORDER`, `ORDER_CLOSED`, `NOT_RESERVED`) | **Built** — published by `inventory-outbox-cdc`; topic pre-created (6 partitions); consumed by order-service |
| `StockReservationReleased` | inventory-service | same | order-service (group `order-stock-reservation-released`) | `restock, lines[{orderItemId, status, restocked}]` | **Built** — published by `inventory-outbox-cdc`; topic pre-created (6 partitions); consumed by order-service |
| `StockReservationExpired` | inventory-service expiry job (no command) | same | order-service (not consumed yet, open question 69) | `lines[{orderItemId, sku}]`; an order may get several, each for some lines | **Built** — published by `inventory-outbox-cdc`; topic pre-created (6 partitions) |
| Reservation-expire tick | EventBridge rule `rate(1 minute)` | SQS `<profile>-reservation-expire-queue` | inventory-service `SqsReservationExpireConsumer` (1 in flight, visibility 90 s) | body ignored (trigger only); SQS `SentTimestamp` used to drop stale ticks | Live |

Payload contract for `ProductCreated` is duplicated: `stores-service/.../domain/event/ProductCreatedEvent`
and `inventory-service/.../infrastructure/message/dto/ProductCreatedEvent`. Change both together.
`ProductCreated` carries an optional `version` (always 0; consumers treat a missing value as 0). Schemas: `contracts/events/`. Failed records go to `ProductCreated.DLT` / `ProductUpdated.DLT` (technical topics, not event types).
The consumer double-decodes the value (JSON string inside JSON) because of the Connect JSON converter.

Stock commands and replies (ADR 0006, [flow](flows/order-stock-reservation.md)). For order-service: as with `ProductCreated`, the record value is the payload as a JSON string inside JSON (decode twice, like inventory's `OutboxPayloadDecoder`); the Kafka header `id` equals the payload `eventId`; header `correlationContext` carries the producer's `requestId`. inventory's outbox rows are deleted in the same transaction (ADR 0006). Topics of the commands and replies are pre-created by `development` `docker/kafka/create-topics.sh`; the connector's technical heartbeat topic is `__debezium-heartbeat.inventory`. Commands come from order-service's outbox, replies from inventory's own outbox through its own connector (`inventory-outbox-cdc`, DB `inventory`, `development` repo). Every message carries `eventId, eventType, occurredAt, merchantId, storeId, orderId`; replies add `causationId` (the command's `eventId`); `StockReservationExpired` has no command (`causationId` null) and is deduplicated by `eventId`. order-service deduplicates the replies to commands by the order's state, never by `causationId` (a re-sent command has a new `eventId`; `causationId` is only logged, ADR 0006 obligation 4); a reply for another merchant's or store's order, or with lines that are not the order's, goes to its `<topic>.DLT` (five reply DLTs, created by order-service with 1 partition). Business outcomes are replies; contract errors go to `<topic>.DLT`. Inventory's `OrderCreatedEventConsumer` stub (topic `OrderCreated`) is removed; these commands replace it. The consumers have DLTs `ReserveStock.DLT`, `ConfirmStockReservation.DLT`, `ReleaseStockReservation.DLT` (next to `ProductCreated.DLT` / `ProductUpdated.DLT`; created by inventory-service with 1 partition). Inventory dead-letters a command whose `eventType` is not its topic's message type (the payloads overlap), whose `quantity` is not a whole number or whose `restock` is not a JSON boolean; what a consumer does with each kind of record is in the flow (*Command consumers*). A command in a DLT gets no reply. Still designed, not built (open question 17): an internal replay endpoint `POST /internal/v1/inventory/dead-letters/{topic}/replay` and alerting.

## REST — stores-service (`:8048`)

Access (ADR 0008, oms-core 1.3.0): every `/v1/store` path needs a user token (401 without or with an invalid one, 503 `AUTH_UNAVAILABLE` when no signing key is loaded) except the three storefront reads marked *public*; *admin* needs the `platform-admin` realm role from an `oms-admin` token (403 otherwise). `/internal` needs a service token (audience `oms-internal`) of a client named for that path in `app.security.internal-access`: `order-quote`: `order-service` and `ops`; `cart-items`: `cart-service` (401 without a token, 403 for another client and for a path without an entry). Actuator is on the management port only (9048), never routed.

Who may use the seller endpoints (BR-USR-06; the caller is the token's user, checked against its membership on every call):

| Endpoints | Who | Otherwise |
|---|---|---|
| store, business-hours, config, closure, product, import and collection **writes** | the OWNER, or a MANAGER holding the store | STAFF of the store 403 |
| `POST /stores` | the OWNER | MANAGER, STAFF 403 |
| collection **reads** | any member holding the store | – |
| `GET /v1/store/merchants/{merchantId}` | any member | – |
| `GET /stores/{storeId}`, `/products/search`, `/products/{productId}` | *public* | – |

For all but the public ones: a caller who is not an active member gets 404 "Merchant not found" (as for an unknown merchant), a store the member does not hold 404 "Store not found". A write answers 503 `MEMBER_BUSY` + `Retry-After` when the caller's own membership is being changed at that moment (nothing written, retry); the import too, instead of 200 FAILED.

Members: `GET /v1/store/me/memberships` (*token*; the user's ACTIVE memberships, keyset `pageSize` 1..50 and opaque `after`); `GET /v1/store/merchants/{merchantId}/stores` (*token*; the stores the member holds, all for the OWNER; 404 for a non-member, the same as an unknown merchant); `POST /v1/store/admin/merchants/{merchantId}/owner {userId}` (*admin*; assign or transfer the OWNER; 200 also when already OWNER, 400 invalid user id, 404, 409 `OWNER_CONFLICT`, 503 `MEMBER_BUSY` + `Retry-After`); `POST /v1/store/admin/merchant-members/republish {merchantId?, after?}` (*admin*; `{published, nextCursor, busy}`, finished only when `busy` is false and `nextCursor` null). Invitations (*token*): `POST /v1/store/merchants/{merchantId}/invitations {role, storeIds}` → 201 `{invitationId, code, expiresAt}` (`Cache-Control: no-store`; the code is shown once; OWNER: MANAGER or STAFF for any stores or none; MANAGER: STAFF for ≥ 1 store it holds; 400, 403, 404, 503 `MEMBER_BUSY`); `GET …/invitations` (OWNER all, a MANAGER only those it could create now, STAFF 403; status `PENDING`/`ACCEPTED`/`REVOKED`/`EXPIRED`); `POST …/invitations/{invitationId}/revoke` (`{invitationId, status}`; repeat changes nothing; accepted → 409 `INVITATION_USED`). `POST /v1/store/invitations/accept {code}` (*token*; no merchant in the path: the user is not a member yet and the code names the merchant; 200 `{memberId, merchantId, role, storeIds}`; 400 malformed code; 404 unknown, revoked or expired; 409 `INVITATION_USED`, `INVITATION_INVALID`, `ALREADY_MEMBER`; 503 `MEMBER_BUSY`): creates or brings back a MANAGER or STAFF member and publishes its snapshot. Member management (*token*): `GET /v1/store/merchants/{merchantId}/members` (ACTIVE members, keyset `pageSize` 1..50 and opaque `after`; OWNER all, a MANAGER itself and the STAFF whose stores, at least one, are all its own; items `{memberId, userId, role, storeIds, status, version}`; 400, 403 STAFF, 404 non-member); `PUT …/members/{memberId} {role, storeIds, version}` (200 the member; the same role and stores again → 200, nothing written; 400 shape or role `OWNER`; 403 STAFF, own membership, a MANAGER granting MANAGER or no store; 404 a member the caller may not see (also the OWNER's id for a MANAGER) or a store it may not grant; 409 `MEMBER_CHANGED` stale version, reload; 503 `MEMBER_BUSY`); `POST …/members/{memberId}/remove` (200 `{memberId, status: REMOVED, version}`; no version; the OWNER repeating it → 200, nothing written; a MANAGER → 404; 400, 403, 404, 503). Each edit or remove publishes one snapshot. oms-web calls all of them except the admin paths. The admin paths are never routed by the gateway.

Merchant (no merchant prefix): `POST /v1/store/merchants` (seller self-registration, 201 / 400 / 409 `MERCHANT_CODE_TAKEN` for a taken code / 409 `MERCHANT_LIMIT_REACHED` for an account with 5 registrations (BR-MER-11), checked in this order; the signed-in user becomes the OWNER and `MerchantMemberChanged` is published), `GET /v1/store/merchants/{merchantId}` (200 / 404). Registration is not idempotent: a client that times out and retries gets 409 for its own code, and there is no lookup by code yet (follow-up: `GET /v1/store/merchants?code=`). The code must be 1–50 ASCII letters or digits (400 otherwise) and is stored trimmed and upper-case.

> `CreateStoreRequest` has no `merchantId`: the merchant comes from the path. An `ownerId` in the body is ignored, whatever its value, and every store answer returns `ownerId: null` (ADR 0010; open question 31). A store can only be created for an existing merchant (404 otherwise; FK in the database).

Everything else is under the prefix `/v1/store/merchants/{merchantId}`:

> **Update product:** `PUT /stores/{storeId}/products/{productId}` — full replace with `version` (200 / 400 limits, codes, SKU price rule, a price not in the store's currency / 404 / 409 version conflict or SKU code used by another product of the store (enforced by `UNIQUE (store_id, sku)`) / 422 status transition or ACTIVE without an ACTIVE SKU; unchanged content → 200 with the current version, nothing written, even with a stale version). Product responses (GET, create, PUT) carry `version`. See [flows/product-updated.md](flows/product-updated.md).

> There is no alias for the old `tenant` names (`tenantId` fields, `/v1/store/tenants/…` paths): old `ProductCreated` messages carrying `tenantId` must not be replayed.

| Method | Path |
|--------|------|
| POST | `/stores` (`code`: 1–20 of `A-Z`, `0-9`, `_`, small letters saved as capitals, anything else 400 (BR-STO-01); `config.currency`: an ISO 4217 code with minor units, else 400; 409 `STORE_CODE_TAKEN` when the merchant has the code already) |
| GET | `/stores/{storeId}` |
| PUT | `/stores/{storeId}/close`, `/stores/{storeId}/reopen` |
| POST | `/stores/{storeId}/availability`, `/stores/{storeId}/availability/{storeAvailabilityId}/cancel` |
| PUT | `/stores/{storeId}/business-hours`, `/stores/{storeId}/configs` (`/configs`: 409 `STORE_CURRENCY_FIXED` for another currency than the store's, BR-STO-09; 400 when the store has no usable currency) |
| POST | `/stores/{storeId}/products` (404 if the merchant does not exist or the store is not the merchant's; 400 if a SKU currency is not a 3-letter code or not the store's (the text names the SKUs), the store has no usable currency in its settings (also update and import), the price is negative, has more than 2 decimals or is a fractional VND amount, or price/dimensions exceed the column size or have more than 2 decimals; `images` optional; 409 for a SKU code already used in the store, removed codes included (BR-CAT-09); 400 over the BR-CAT-11 limits or for a null list element — also on Excel import, which reports FAILED), `/stores/{storeId}/products/import` (BR-CAT-13: 200 SUCCESS, or 200 FAILED = the file broke a business rule and nothing was written (generic message for an internal error); 400 = the file can't be read as an import file — over 5 MB / 1,000 product / 10,000 SKU / 20,000 image rows, text or formatting budget, missing sheet, bad header, a cell that is not a valid number or id (sheet + row named), a `fileName` that is not a plain file name (BR-CAT-16); 404 = merchant, or store not the merchant's, or no such file in the store's import folder; 409 = an import for this store is already running; 422 = not an Excel file; 503 + Retry-After = the server stayed busy with other imports for 40 s; 500 = import bucket missing, access denied or a storage error. The body is `{fileName}` only: the server reads `{merchantId}/{storeId}/imports/{fileName}` from its own bucket (BR-CAT-16); a `path` field is ignored. Synchronous: allow ~60 s (oms-web does). A retry after a timeout may say "SKU code in use" for an import that succeeded) |
| POST | `/stores/{storeId}/products/import-uploads` (BR-CAT-17): body `{sizeBytes}`, the exact size of the file, a whole number; 200 `{fileName, uploadUrl, method: "PUT", headers, expiresAt, maxBytes}`, `Cache-Control: no-store`; 400 size missing, not whole, below 1 or above 5 MB; 404 merchant, or store not the merchant's. The client PUTs the file **straight to S3** (`uploadUrl`, exactly `headers`, before `expiresAt`, 15 min) into `{merchantId}/{storeId}/imports/{fileName}`; S3 rejects another size, type, tag or key, or an expired URL (403). Then it calls the import with `fileName`. Uploaded files are deleted after 7 days. The bucket allows browser PUTs from the web origins only (`development` bucket CORS) |
| GET | `/stores/{storeId}/products/{productId}`, `/stores/{storeId}/products/search` (optional `notInCollectionId` leaves out that collection's products, 404 if it is not a collection of the store; order `sortBy` ∈ createdAt (default, DESC) / updatedAt / name / id, always `id` last; other `sortBy` or `direction` → 400; `direction` without `sortBy` applies to `createdAt`; `pageNumber` < 0 or `pageSize` < 1 → 400) |
| POST | `/stores/{storeId}/collections`, `.../{collectionId}/add-products`, `.../{collectionId}/remove-products` (add/remove are idempotent, BR-CAT-15: 200 with the collection as stored — a product already in / not in the collection is skipped (was 422); 400 missing or null id; 404 store, collection, or (add) a product not in the store; 409 changed by another request at the same moment (retry); 422 empty list) |
| GET | `/stores/{storeId}/collections`, `/stores/{storeId}/collections/{collectionId}`, `.../{collectionId}/products` (paged previews A→Z by name, `pageSize` 1–100) |

## REST — inventory-service (`:8058`, prefix `/v1/inventory`)

A seller call needs a user token (401) and a membership of the merchant that covers the store. Not a member, store not held and
unknown inventory are one answer: 404 "Inventory not found". OWNER and MANAGER may adjust, STAFF only read (403, `FORBIDDEN`).
Same shape everywhere below: `/merchants/{merchantId}/stores/{storeId}` is written `…`.

| Method | Path | Visibility |
|--------|------|------------|
| POST | `/internal/v1/inventory/inventories` (create for a product's SKUs) | Service token (audience `oms-internal`) of the client `ops` only: 401 without, 403 for another client (`@Hidden`, blocked at gateway); kept for support. Rows it creates are **INACTIVE** (not orderable, BR-INV-08) until the catalog's next `ProductUpdated` sets their status — only when the request's `productId` is the product that owns the SKU in the catalog (otherwise the row stays INACTIVE); `ProductCreated` never changes an existing row, so to make such a row sellable, change the product in stores-service (decided 2026-11-06). 503 `STOCK_BUSY` + `Retry-After` on a deadlock: repeating it is harmless, existing rows are skipped |
| POST | `/internal/v1/inventory/availability` (whether the items of a cart can be bought now) | Service token of the client `cart-service` only: 401 without, 403 for another client (`@Hidden`, blocked at gateway). Details: *Planned synchronous calls* |
| GET | `…/inventories/{inventoryId}`; `…/products/{productId}/inventories` (by SKU; `[]` when the product has none in the store) | Any member holding the store |
| GET | `…/inventories/{inventoryId}/stock-movements` (`{items, nextCursor}`, newest first by time; `pageSize` 1–50, default 20; opaque `after`) | Any member holding the store |
| POST | `…/inventories/{inventoryId}/stock-adjustments` (`{movementType, quantity, reason?, referenceType?, referenceId?}`; the hold types `RESERVE`, `RESERVE_RELEASE`, `RESERVE_EXPIRE` are refused with 400, BR-INV-05; stores who did it, BR-USR-07). Header `Idempotency-Key` required, a UUID (400 without): counts once per key (BR-INV-12), a repeat answers 200 with the current stock. 409 `IDEMPOTENCY_KEY_REUSED` (the key made another adjustment, which was applied) or `INSUFFICIENT_STOCK`; 503 `STOCK_BUSY` + `Retry-After` (try again with the same key). Unlike `MEMBER_BUSY` and `ORDER_BUSY`, `STOCK_BUSY` does not say that nothing was written. The client takes a new key only after a 200 or a 409 `IDEMPOTENCY_KEY_REUSED`; after no answer or any other one it keeps the key, also when the seller changes the form. | OWNER, or a MANAGER holding the store |
| GET | `/v1/inventory/inventories/products/{productId}` | Anyone, no token: the storefront (open question 34) |

The clients are named per path in `app.security.internal-access`; an `/internal` path without an entry is 403 for everybody.

Actuator (health, metrics) is on the management port only (9058), without authentication, never routed.

## REST — order-service (`:8068`, prefix `/v1/order/merchants/{merchantId}/stores/{storeId}/orders`)

The store's orders (BR-ORD-08, BR-ORD-17). Every call needs a user token (`/v1` ENFORCE, ADR 0008: 401
`UNAUTHENTICATED`, 503 `AUTH_UNAVAILABLE`) and an active membership covering the store, read from order-service's
`store_access` projection of `MerchantMemberChanged`: the OWNER, or a MANAGER or STAFF holding the store (BR-USR-03,
BR-USR-06). A caller who may not act for the store gets the same 404 as a missing order. A staff accept or reject records
the caller (`order_transitions.actor_user_id`). Only orders whose stock was confirmed (BR-ORD-16). Each line of an order
carries `note`, the shopper's note on the item or null (BR-CRT-09); apart from that text, no
customer or delivery data in any response. Every 4xx is an `ErrorResponse`; the codes are API (order-service `CLAUDE.md`). Routed
by oms-gateway; called by oms-web's Seller Centre; actuator is on the management port only (9068), never routed.
Its internal endpoint `by-key/expire` and the customer's `POST /v1/order/me/delivery-quotes` (a user token, no membership; off) are described
under *The checkout*; the customer's own orders are in the next section.

| Method | Path | Answers |
|--------|------|---------|
| GET | `?status=PLACED\|ACCEPTED\|REJECTED&pageSize=1..50&after=` | `{items, nextCursor, serverTime}`; PLACED by deadline, decided latest first; an opaque cursor; 404 when the caller may not act for the store; an OWNER naming a store id its merchant does not have → empty list |
| GET | `/{orderId}` | the order; 404 if not visible or the caller may not act for the store |
| POST | `/{orderId}/accept` | 200 (also when already accepted); 404 (also no access, checked before the order is locked); 409 `ACCEPT_WINDOW_CLOSED`, `ORDER_REJECTED`, `ORDER_NOT_ACCEPTABLE`; 503 `ORDER_BUSY` + `Retry-After` |
| POST | `/{orderId}/reject` `{reason}` | 200 (also when already rejected, the first code kept); 400 unknown code (checked first); 404 (also no access); 409 `ACCEPT_WINDOW_CLOSED`, `ORDER_ACCEPTED`, `ORDER_NOT_REJECTABLE`; 503 |

**Planned: the steps after `ACCEPTED`** (BR-ORD-06, BR-ORD-09, BR-FUL-03; ADR 0007, *After `ACCEPTED`*). Not built; the access rules, the 404 and the 503 are those above.

| Method | Path | Answers |
|--------|------|---------|
| GET | `?status=OPEN\|ENDED` | two more lists: `OPEN` = accepted, preparing, ready or on the way, the earliest accepted first; `ENDED` = delivered, completed, failed, rejected or cancelled after the store could see them, latest first. `ACCEPTED` and `REJECTED` stay until no oms-web in use asks for them |
| POST | `/{orderId}/prepare` | 200, also when the order is further on; 409 `ORDER_NOT_ACCEPTED` (still waiting), `ORDER_REJECTED`, `ORDER_CANCELLED` |
| POST | `/{orderId}/ready` | the same; also from `ACCEPTED` |
| POST | `/{orderId}/cancel` `{reason, restock}` | 200, also when already cancelled (the first reason stays); 400 unknown reason, or `restock` missing or not a boolean (checked first); 409 `ORDER_NOT_ACCEPTED` (reject it instead), `ORDER_REJECTED`, `ORDER_PICKED_UP` (on the way or further on) |
| POST | `/{orderId}/accept`, `/{orderId}/reject` | changed: a repeated accept answers 200 from every later state of an accepted order, a reject 409 `ORDER_ACCEPTED`; a cancelled order stays 409 `ORDER_NOT_ACCEPTABLE` / `ORDER_NOT_REJECTABLE` |

- The store's order also gets `preparingAt`, `readyAt`, `pickedUpAt`, `endedAt`, `cancelReason` (one of the four codes staff can choose, BR-ORD-17, or `CUSTOMER_CANCELLED`) and `driver`: `SEARCHING` (not found yet, tried again), `REFUSED` (nobody tries again) or null.
- The customer's order gets `readyAt`, `pickedUpAt` and `endedAt`; its `reason` can then also be one of the four codes on a `CANCELLED` order.
- Each of these times is null until its step happened, and for good when the step was skipped or never reported. `endedAt` is null too for an order that ended before the store could see it; the customer's page then uses `cancelledAt`.
- The new fields and lists are additive for oms-web, which already knows every status. The changed answers concern only states that no order reaches today.

## REST — order-service, the customer's orders (prefix `/v1/order/me/orders`)

The customer's own orders (BR-FUL-02, BR-ORD-09) with the user's token; the customer is always the token's `sub`. Reached through oms-gateway; oms-web's pages call
them only with its switch `VITE_REAL_CHECKOUT`. They need no switch here: without real checkouts the list is empty. An order is there from the moment its checkout was placed; one that is still being
checked, one refused with its checkout, another customer's and a missing one all answer the same 404 without a code.

| Method | Path | Answers |
|--------|------|---------|
| GET | `?pageSize=1..20&after=` | 200 `{customerId, orders[], nextCursor, serverTime}`, newest first, 10 by default; an opaque cursor, `nextCursor` null on the last page; 400 `VALIDATION_FAILED` |
| GET | `/{orderId}` | 200 the order; 400 when the id is not a UUID; 404 |
| POST | `/{orderId}/cancel`, header `X-Expected-User`, no body | 200 the cancelled order, also when it was cancelled before (the first `reason` stays, so it can be `STOCK_NOT_CONFIRMED`). Checked in this order: 400 without the header, or when it or the id is not a UUID; 409 `SIGNED_IN_USER_CHANGED` (another user than the token's); 404; 409 `ORDER_ACCEPTED` (accepted or further on) or `ORDER_REJECTED`. After a 409 nothing was written |

All three also answer 401 `UNAUTHENTICATED` and 403 (not a customer), both before anything else, and 503 `ORDER_BUSY` or `AUTH_UNAVAILABLE`, both with `Retry-After`.

- **The order:** `{id, customerId, orderNumber, checkoutId, merchantId, storeId, storeName, status, reason, placedAt, acceptDueAt, acceptedAt, promisedReadyAt,
  cancelledAt, canCancel, currency, itemsTotal, deliveryFee, total, lines[{sku, productName, skuName, quantity, unitPrice, lineTotal, note}], delivery}`.
  `delivery` `{recipientName, phone, line1, line2, ward, district, city, postalCode, country}` is only in the answers about one order; the list does not have it.
  Amounts are plain numbers in `currency` (the checkout of cart-service has `{amount, currency}` for the fee).
- **`status`** is `PLACED`, `ACCEPTED`, `REJECTED` or `CANCELLED` today (BR-ORD-06 has more). **`reason`** says why it was rejected or cancelled: the store's codes (BR-ORD-17),
  `ACCEPT_TIMEOUT`, `STOCK_NOT_CONFIRMED` or `CUSTOMER_CANCELLED`, else null. A client that does not know a code shows a general text.
- **Null is possible** for `acceptDueAt` (stock not confirmed yet, also for good when the order was cancelled by then, or accepted automatically), `acceptedAt` (not accepted),
  `promisedReadyAt` (not accepted, or the store has no preparation time), `cancelledAt` (not cancelled, or cancelled by a version that did not keep it), `storeName`, `deliveryFee` and
  `total` of older orders, a line's `skuName` and `note`, and the delivery's `line2`, `ward`, `district` and `postalCode`.
- **`canCancel`** is true while the store has not accepted. It is for the page; the cancel itself decides on the locked order. After a 409 or without a clear answer the client reads the
  order again before it says anything; repeating a cancel is safe.
- A client drops an answer whose `customerId` is not the user it shows.

## REST — auth-service (`:8088`, prefix `/internal/v1/auth`, oms-gateway only)

Sessions of staff and customers in front of Keycloak (ADR 0009, 0010, BR-USR-07..14). Every call needs a client-credentials token of audience
`oms-auth-internal` whose `azp` is `oms-gateway` (401 without one, 403 FORBIDDEN for another client); JSON only, bodies up
to 4 KB, `Cache-Control: no-store`. Not routed by the gateway to the browser: the gateway's own `/auth/**` handlers call
it and keep the tokens. Every 4xx and 503 is an `ErrorResponse`; every 503 carries `Retry-After`. The
caller's timeout must be longer than each budget: sign-in 5 s, refresh 4 s, sign-out 3 s, sign-up 6 s, sign out
everywhere 4 s, change password 12 s. The `userId` in a path is the signed-in user's own, taken from the gateway session, never the browser.

| Method | Path | Request | Answers |
|--------|------|---------|---------|
| POST | `/sign-ins` | `{username, password}` + header `X-Oms-Client-Ip` (set by the gateway from the trusted hops; the client's copy is dropped) | 200 `{userId, displayName, accessToken, accessExpiresIn, refreshToken, refreshExpiresIn}`; 400 VALIDATION (nothing echoed); 401 INVALID_CREDENTIALS — **one body and one timing floor for every refusal** (unknown, wrong password, disabled, locked, setup pending, not staff, platform admin, Keycloak failing after the password was sent); 429 RATE_LIMITED + `Retry-After` (per handle and address); 503 AUTH_UNAVAILABLE (only when the password was not sent; also `Retry-After: 1` at once when 100 sign-ins are already running on the auth-service instance, ADR 0009) |
| POST | `/refreshes` | `{refreshToken}` | 200 `{userId, accessToken, accessExpiresIn, refreshToken, refreshExpiresIn}`; 400; 401 SESSION_ENDED (drop the session); 503 |
| POST | `/sign-outs` | `{refreshToken}` | 204, also when the session is already over; 400; 503 |
| POST | `/users` (sign-up) | `{username, password}` + header `X-Oms-Client-Ip` | 201 `{userId}` (the user is created in `staff`; no session, BR-USR-08); 400 VALIDATION (also a username without a letter; sign-in still takes an older one); 409 HANDLE_TAKEN (sign-up tells by rule that a handle is taken, BR-USR-08); 422 PASSWORD_POLICY (BR-USR-09); 503 AUTH_UNAVAILABLE (the user may then exist: a retry answers 409). No per-address limit here: the gateway owns BR-USR-10's sign-ups per hour |
| POST | `/users/{userId}/sessions/sign-out` (sign out everywhere) | `{}` | 204, every session of the user ended (also for an account outside `staff`: nothing is done); 400 (`userId` not a lower-case UUID); 503 AUTH_UNAVAILABLE |
| POST | `/users/{userId}/password` (change password) | `{currentPassword, newPassword}` + header `X-Oms-Client-Ip` | 200 `{outcome: CHANGED, otherSessionsSignedOut, accessToken, accessExpiresIn, refreshToken, refreshExpiresIn}` (the gateway swaps in the new tokens) or `{outcome: CHANGED_SIGNED_OUT, otherSessionsSignedOut}` (no tokens: the gateway deletes the session). `otherSessionsSignedOut: false`, with either outcome, means other sessions may still be open: the user is told and offered sign out everywhere (BR-USR-11). **Not changed, session kept:** 400 VALIDATION, 422 CURRENT_PASSWORD_INVALID (also an account Keycloak refuses the grant for: locked for a while, disabled), 422 PASSWORD_POLICY (BR-USR-09, also the last 3 passwords), 429 RATE_LIMITED + `Retry-After` (the sign-in counter), 503 AUTH_UNAVAILABLE; **not changed, session deleted:** 401 SESSION_ENDED (not staff or a platform admin). **Anything else** — 503 PASSWORD_CHANGE_UNKNOWN, a 500, no answer — may have changed it: the gateway deletes the session. The four answers given before the controller runs (401 UNAUTHENTICATED and 403 FORBIDDEN on the gateway's own token, 413 PAYLOAD_TOO_LARGE, 415 UNSUPPORTED_MEDIA_TYPE) also mean not changed: the gateway keeps the session and answers 503. auth-service pins all ten "not changed" answers (the six of the use case and the four before the controller) in `AuthControllerSliceTest.changePasswordAllowList`. One change at a time per user is the gateway's lease: auth-service does not serialise changes |

## REST — customer-service (`:8098`, prefix `/v1/customer`)

The customer's own profile (ADR 0010), with the user's token; the customer is always the token's `sub`. Reached through
oms-gateway; used by the storefront of oms-web.

| Method | Path | Request | Answers |
|--------|------|---------|---------|
| GET | `/v1/customer/me` | – | 200 `{customerId, name, phone, revision}`; 404 `CUSTOMER_PROFILE_NOT_FOUND` |
| PUT | `/v1/customer/me` | `{name, phone, revision?}` | 201 created; 200 updated, or nothing to change; 404 `CUSTOMER_PROFILE_NOT_FOUND`; 409 `PROFILE_CHANGED`; 409 `SIGNED_IN_USER_CHANGED` |
| DELETE | `/v1/customer/me` | – | 204, also when there is none; 409 `SIGNED_IN_USER_CHANGED` |

- **Order of the answers:** 415 or 413 (PUT) → 401 → 403 → 400 → the call's own answers (for PUT see below). This is
  customer-service's own order: through oms-gateway its CSRF, session and unavailable answers come first.
- **Every call:** 401 without a valid token; 403 when its `sub` is not a UUID; 503
  `CUSTOMER_BUSY` + `Retry-After: 1` when the database is busy or not reachable (the write may have been saved; repeating
  the same call is safe); 503 `AUTH_UNAVAILABLE` + `Retry-After` when no signing key can be loaded.
- **PUT:** 415 `UNSUPPORTED_MEDIA_TYPE` unless the body is JSON, 413 `PAYLOAD_TOO_LARGE` above 4 KB.
- **400** has the code `VALIDATION_FAILED`. Its `errors[]` is text for display, never to be parsed: the web form checks the
  fields itself. A number or boolean where text belongs is a 400 too.
- **`X-Expected-User`** (PUT and DELETE): the user the page was loaded for, i.e. `customerId` of the GET, or `userId` of
  `/auth/me` when there is no profile yet. Missing or not a UUID → 400. Only compared with the token's user; the write uses
  the token's.
- **Fields** (400, never repeating the value): `name` 1–255 code points, not blank, no NUL or unpaired surrogate, so it
  always passes as `recipientName` (BR-ORD-15). `phone` in E.164 only: `+`, then 8 to 15 digits, the first not 0. The client
  turns a national number (`0901…`) into that form, because it knows the shopper's country and the service does not
  (BR-MER-01).
- **`revision`** is opaque, made by the server, new on every write and never reused. Absent or null = the client saw no profile; a
  malformed text counts as old.
- **PUT, in this order:** 400 → 409 `SIGNED_IN_USER_CHANGED` → no profile: 201 without a `revision`, 404 with one → the
  stored content equals the sent one: 200, nothing written, whatever the `revision` (so a retry after a lost answer is
  harmless) → missing or old `revision`: 409 `PROFILE_CHANGED` → 200 updated.
  When another write gets in between (the update changes no row), the service reads again and applies the same order.
- **201 and 200 answer the profile as GET does**, with the current `revision`, also when nothing was written. `name` is
  stored exactly as sent, never trimmed, so a repeated PUT always matches.

## Planned synchronous calls (Cart + Order MVP, ADR 0007, ADR 0011)

| From | To | Call | Purpose |
|------|----|------|---------|
| order-service | stores-service | `POST /internal/v1/store/merchants/{merchantId}/stores/{storeId}/order-quote` (**built**; called by order-service's checkout intake and delivery quotes) | Store status, merchant status, open now, SKU prices at placement and for a delivery quote; read-only, with `X-Request-Id`. Details below |
| cart-service | stores-service | `POST /internal/v1/store/cart-items` (**built**, ADR 0011) | Current facts of the cart's items and stores in one call; also checks an item before it is added. Details below |
| cart-service | inventory-service | `POST /internal/v1/inventory/availability` (**built**, ADR 0011) | Whether the cart's items can be bought now. Details below |
| cart-service | order-service | `POST /internal/v1/order/customers/{customerId}/checkouts/by-key/expire` (**built**; called by cart-service's job from 11 minutes after `requestedAt`) | Unlock a stuck checkout: idempotent, inserts `EXPIRED` or returns the stored outcome. *The checkout* |
| oms-web | order-service | `GET /v1/order/me/orders`, `GET …/{orderId}`, `POST …/{orderId}/cancel` (**built**; called with `VITE_REAL_CHECKOUT`) | The customer's orders and their cancel. *REST — order-service, the customer's orders* |
| oms-web | order-service | `POST /v1/order/me/delivery-quotes` (**built**, off; called with `VITE_REAL_CHECKOUT`; the customer comes from the token, ADR 0010) | Delivery fee per store before checkout (BR-PRC-03). *The checkout* |

**`order-quote`** (stores-service `OrderQuoteInternalController`, `@Hidden`; order-service sends its own service token, client credentials, audience `oms-internal`):
- **Request** `{ "skus": [...] }`: 0..100 codes (the `PlaceCheckout` line limit); 0 = store data only (delivery quote).
- **Response**: `store` {`id`, `code`, `name`, `status`, `address` (nullable, every field nullable), `timeZone`, `currency`,
  `autoAcceptOrder`, `allowPreOrder`, `maxOrdersPerDay`, `preparationTimeMinutes`}, `merchantStatus`, `now`, `localDate`
  (the store's date at `now`, for the daily cap and the order number; null when the time zone cannot be read), `open`,
  `reasons` (`STORE_NOT_ACTIVE`, `OUTSIDE_HOURS`, `CLOSED_WINDOW`, `INVALID_SCHEDULE`; all that apply), `closedWindowTypes`,
  `skus` [{`sku`, `found`, `productId`, `productName`, `skuName`, `price`, `currency`, `status`, `productStatus`}] — one per
  distinct code in request order, matched exactly; unknown, removed, null, blank, longer than 100 characters or containing NUL (`\u0000`) → `found: false`.
- **Advisory, raw**: statuses and currencies are not filtered; order-service applies BR-ORD-02 and maps them to
  `CheckoutRejected` codes (🟢 2026-11-15, user): `STORE_NOT_ACTIVE` → `STORE_INACTIVE`; `OUTSIDE_HOURS`,
  `CLOSED_WINDOW` and `INVALID_SCHEDULE` → `STORE_CLOSED` (BR-STO-04); `merchantStatus: SUSPENDED` → `MERCHANT_SUSPENDED`.
  Several reasons → **one entry per distinct code** for that store (e.g. a closed store outside its hours gets
  `STORE_INACTIVE` and `STORE_CLOSED`). Not a reservation: a store or price may change right after it.
- **Answers**: 200; 400 for no list, more than 100 codes or a path id that is not a UUID (a caller bug); 404 when the
  merchant does not exist or the store is not the merchant's — **final**: stores are never deleted, so the command carried
  a wrong merchant/store pair; reject that store with `INVALID_REQUEST` (🟢 2026-11-15, user), do not retry, alert (a delivery quote answers `DELIVERY_UNAVAILABLE` without an alert: its ids come from the browser); 5xx or a timeout
  → `STORE_UNAVAILABLE` (retry is the caller's choice). 503 `ORDER_QUOTE_BUSY` + `Retry-After: 1`: one instance runs at
  most 2 quotes at once and the next waits 400 ms; it comes before a 404, and nothing was read. order-service repeats a
  5xx once, at once, and then rejects the checkout; only while the answer is `ORDER_QUOTE_BUSY`, a placement asks again every second within its 20 s for all
  stores, and a delivery quote answers `STORE_UNAVAILABLE` for that store. Once a quote has its connection, its read is cut off after 2 s (500); the
  wait for a connection, up to 20 s, comes on top, and order-service does not repeat a call whose answer timed out. 401 (no valid service token: order-service fetches a new one and
  tries once more), 403 (a client that is not named) and 503 `AUTH_UNAVAILABLE` (no signing key loaded) → `STORE_UNAVAILABLE`
  too, and so is a token that cannot be fetched: checkouts depend on Keycloak once the held token ends (30 s to 5 min).
- **Callers and volume**: order-service once per store per checkout and per delivery quote, delivery quotes one call at a time per instance (estimate: below 10 calls per
  second in the MVP). Each call is 4 queries (merchant, store with its graph, windows, SKUs), all by an index. A
  store with an unreadable schedule logs one WARN per call.

**`cart-items`** (stores-service `CartItemsInternalController`, `@Hidden`) and **`availability`** (inventory-service
`AvailabilityInternalController`, `@Hidden`). cart-service sends its own
service token, audience `oms-internal`, and is the only client named for these two paths; it is not named for any other
internal path:
- **Request**, the same for both: `{ "stores": [{ "merchantId", "storeId", "skus": [...] }] }`, 1..10 stores, each once and
  each with at least one code, and 1..100 codes in all, repeated ones counted (BR-CRT-07). Anything else → 400 (a caller bug). No customer id and no quantity is sent.
- **`cart-items` answers** `now` and, per store in request order, `merchantId`, `storeId`, `found`, `name`, `status`, `merchantStatus`,
  `currency`, `open`, `reasons` (as `order-quote`) and `skus` [{`sku`, `found`, `productId`, `productName`, `skuName`,
  `thumbnailUrl` (the product's, else its first image, else null), `price`, `currency`, `status`, `productStatus`}]. A store that is not the merchant's, or does not exist, is `found: false`
  for that entry only. Codes are matched as in `order-quote`. Raw facts: cart-service makes the flags.
- **`availability` answers** per store in request order `merchantId`, `storeId` and `skus` [{`sku`, `found`, `productId`,
  `orderable` (the row is ACTIVE), `available` (0..99, never the exact number above)}]. Rows are read by merchant, store and
  SKU, so a wrong pair is `found: false`; so is a malformed code. The facts are null when `found` is false. Indicative
  (BR-CRT-03): the last committed numbers, nothing is held. cart-service compares `productId` with the line's:
  another product's row counts as no stock record.
- **Both:** read-only; 4 reads at once per instance, and one more waits at most 200 ms before a 503 with `Retry-After: 1`, code
  `CART_ITEMS_BUSY` or `AVAILABILITY_BUSY`. The permit is taken before a database connection is asked for. Once a read has its
  connection, its queries are cut off within about 2 s (`cart-items` 500, `availability` 503 `STOCK_BUSY`), as long as the network to the database is up. 401, 403, 5xx
  or no answer in 1.5 s → the facts are unknown; cart-service does not retry within a page view.

## REST — cart-service (`:8108`, prefix `/v1/cart`)

The customer's own cart (ADR 0011), with the user's token; the customer is always the token's `sub`.
Reached through oms-gateway; the caller is oms-web (*Front-end consumers*).

| Method | Path | Request | Answers |
|--------|------|---------|---------|
| GET | `/v1/cart/me` | – | 200 the cart (below); no cart: 200 with no lines, nothing created |
| GET | `/v1/cart/me/summary` | – | 200 the short form, from the cart database only; not activity (BR-CRT-05) |
| POST | `/v1/cart/me/lines` | `{merchantId, storeId, productId, sku, quantity}`, header `Idempotency-Key` (a UUID) | 200 the short form + `line`; 404 `ITEM_NOT_FOUND`; 409 `CHECKOUT_IN_PROGRESS`, `CART_FULL`, `CART_STORES_FULL` or `IDEMPOTENCY_KEY_REUSED`; 503 `STORE_UNAVAILABLE` + `Retry-After` (nothing written) |
| PUT | `/v1/cart/me/lines/{lineId}` | `{quantity, note?}`, quantity 1–99 | 200 the short form + `line`; 404 `LINE_NOT_FOUND`; 409 `CHECKOUT_IN_PROGRESS` |
| DELETE | `/v1/cart/me/lines/{lineId}` | – | 200 the short form, also when the line is gone; 409 `CHECKOUT_IN_PROGRESS` |
| POST | `/v1/cart/me/clear` | `{cartId, version}` | 200 the short form, also when the cart is already empty; 409 `CHECKOUT_IN_PROGRESS`, or `CART_CHANGED` (nothing removed) |

- **Order of the answers:** 415 or 413 → 401 → 403 (a `sub` that is not a UUID) → 400 `VALIDATION_FAILED` → 409
  `SIGNED_IN_USER_CHANGED` → the call's own answers; for an add: the key → the item (503, 404) → `CHECKOUT_IN_PROGRESS` → the limits (409).
  This is cart-service's own order: through oms-gateway its CSRF, session and unavailable answers come first.
- **Every call** can answer 503 `CART_BUSY` + `Retry-After: 1` (database busy or not reachable; a write may have been
  saved; repeating the same call is safe, an add with the same key) and 503 `AUTH_UNAVAILABLE` + `Retry-After` (no
  signing key can be loaded).
- **400** has the code `VALIDATION_FAILED`. Its `errors[]` is text for display, never to be parsed: it names every wrong field at once and
  never repeats a value. A body that cannot be read (not a JSON object, a number where text belongs) gets one general text. `quantity` and
  `version` must be whole JSON numbers: `"2"`, `1.5` and `2.0` are refused.
- **Every write** carries `X-Expected-User` (missing or not a UUID → 400; another user than the token's → 409, nothing
  written). A body that is not JSON → 415, above 4 KB (the checkout: 16 KB) → 413; DELETE has no body.
- **Short form:** `{customerId, cartId, version, itemCount, lineCount}`: `itemCount` counts pieces, `lineCount` different
  items; without a cart `cartId` and `version` are null and the counts 0. **`line`:** `{lineId, quantity, atMaximum}`;
  `atMaximum` = the quantity is 99.
- **`version`** rises with every change of the lines, and only that or opening the cart renews the 7 days. A call that changes nothing (a
  repeated DELETE, the same quantity again) leaves both as they are.
- **The note** (PUT, BR-CRT-09): absent keeps it, null or blank removes it, whatever its length; more than 100 code points, a NUL, an unpaired
  surrogate or anything but a text → 400. A changed note raises `version`; quantity and note together raise it once. An add of the same item keeps the note.
- **While an order is being placed** (`status` is `CHECKING_OUT`) every other write answers 409 `CHECKOUT_IN_PROGRESS`, nothing written, also one that
  would change nothing; for an add see *Order of the answers*. Only the repeat of an add that worked is answered as usual. Such a cart is never past its 7 days.
- **A cart past its 7 days** (BR-CRT-05) counts as closed for every call, also before the job has closed it: GET answers no
  cart and `closedCart`, `summary` counts 0 (it writes nothing), an add starts a new cart, PUT answers 404
  `LINE_NOT_FOUND`, DELETE and `clear` answer 200 without a cart.
- **Add:** `quantity` 1–99; `sku` 1–100 code points, not blank, no NUL or unpaired surrogate. Adding an item that is in the
  cart raises its quantity, to 99 at most (never an error), and saves its name, photo and price (`priceWhenAdded`) anew.
  - 404 `ITEM_NOT_FOUND`: the store is not the merchant's, or it has no such SKU, a removed one, one of another product,
    or the product or SKU is not `ACTIVE` (BR-CAT-01).
  - Added and flagged: an item that is only not for sale right now (sold out, store closed or not active, merchant
    suspended).
  - 503 `STORE_UNAVAILABLE`: stores-service did not answer within 1.5 s, or its answer lacks something, the price included.
  - A SKU that is in the cart but now belongs to another product (BR-CAT-09 prevents it): the line takes the new product
    and only the added quantity, and loses its note.
  - 409 `CART_FULL`: item 101. 409 `CART_STORES_FULL`: store 11 (BR-CRT-07).
- **`Idempotency-Key`** counts per customer and is kept 24 hours. The same key with the same content adds nothing and
  answers the cart as it is now, with `line` null when it has gone, also while stores-service is down; with other
  content: 409 `IDEMPOTENCY_KEY_REUSED`. A refused add does not use up its key. The client takes one new key per press of
  "Add", sends no second add while one is running, and keeps the key only to repeat that add while its
  outcome is open (no answer, a 5xx, or a refusal before the add was looked at, such as 401).
- **The cart** (GET) is the short form plus:
  - `status`: `ACTIVE` or `CHECKING_OUT`, null without a cart;
  - `pricesDigest`: one opaque value for the version and the quantity, current price and currency of each line; null when the cart is empty, or a line has no usable
    current price or is no longer `ACTIVE`. The checkout sends it back (BR-CRT-08);
  - `stores[]` {`merchantId`, `storeId`, `storeName`, `flags`, `blocked`, `currency`, `subtotal`, `lines[]`};
  - `lines[]` {`lineId`, `productId`, `sku`, `productName`, `skuName`, `thumbnailUrl`, `quantity`, `note`, `price`, `currency`,
    `lineTotal`, `priceWhenAdded`, `availableQuantity`, `flags`, `blocked`}. `availableQuantity` is sent only from 0 to
    5, else null (BR-CAT-04). `price` is the current one; when there is none (unknown, not usable, or the item has gone) it is
    `priceWhenAdded`. A product or SKU that is no longer `ACTIVE` keeps the name, photo and price saved when it was added;
  - `subtotal`, `total` and `currency` cover every line, blocked ones too, because a checkout sends every line. They are
    null where the lines have more than one currency; `total` and `currency` of a cart without lines are null too, not 0;
  - `checkoutBlocked`: a store or a line is `blocked`;
  - `closedCart` {`cartId`, `closedAt`, `itemCount`} or null: only without a live cart, when the customer's newest cart was
    closed by the 7 days with items in it, until the next add and for 30 days at most.
  Version and lines are read in one statement, so the page never holds a version with the lines of another one.
- **Flags** are codes and API. They use the reason codes of `CheckoutRejected` where one exists, with the same meaning. A
  client that does not know a code goes by `blocked`.

| On | Blocks the checkout | Does not block |
|----|---------------------|----------------|
| a store | `STORE_INACTIVE`, `STORE_CLOSED`, `MERCHANT_SUSPENDED` | `STORE_UNKNOWN` (stores-service did not answer) |
| a line | `UNKNOWN_SKU` (removed, now of another product, no stock record, or its store was not found), `PRODUCT_INACTIVE`, `CURRENCY_MISMATCH`, `NOT_ORDERABLE` (the stock record is inactive), `INSUFFICIENT_STOCK` (sold out when `availableQuantity` is 0), `PRICE_INVALID` (stores-service answered with the item, but its price, currency or a text cannot be used, or it has no price: waiting does not help) | `PRICE_CHANGED` (current price ≠ `priceWhenAdded`, or its currency differs: open question 93), `PRICE_UNKNOWN` (stores-service did not answer, or left out the item or a field it always has), `STOCK_UNKNOWN` |

### The checkout

Built in cart-, order-service and oms-web (ADR 0011, part B, M1 and M2) and **switched off** until the go-live gates (D1): new checkouts by `CHECKOUT_ENABLED` of cart-service, the delivery quotes by `DELIVERY_QUOTES_ENABLED` and the
handling of `PlaceCheckout` by `PLACE_CHECKOUT_ENABLED` of order-service. `by-key/expire` is always on. oms-web calls the public paths below only when built with `VITE_REAL_CHECKOUT=true` (default false: a demo that orders nothing). They are reached through oms-gateway with the user's token; the customer is always the token's `sub`. The general rules above (order of the answers, 400, `X-Expected-User`, `CART_BUSY`) hold for cart-service's two calls too.

| Service | Method | Path | Request | Answers |
|---|--------|------|---------|---------|
| cart | POST | `/v1/cart/me/checkout` | `{cartId, version, pricesDigest, delivery, quotes[{storeId, quoteId}]}`, header `X-Expected-User` | 202 the checkout (below); 409 `CHECKOUT_CONTENT_CHANGED`, `CHECKOUT_IN_PROGRESS`, `CART_CHANGED`, `CHECKOUT_BLOCKED` or `PRICES_CHANGED`; 503 `CHECKOUT_NOT_OPEN` (no `Retry-After`) or `PRICE_UNKNOWN` + `Retry-After: 1` |
| cart | GET | `/v1/cart/me/checkout` | – | 200 the customer's newest checkout: an open one whatever its age, a decided one for 720 hours (30 days) after its decision; without one `cartId`, `version` and `status` are null and the lists empty, `customerId` is there all the same |
| order | POST | `/v1/order/me/delivery-quotes` | `{address, stores[{merchantId, storeId}]}`, 1–10 stores, each once; `address` as in `PlaceCheckout` (BR-ORD-15); a name or phone is ignored | 200 `{quotes[]}` in the order asked: per store `{storeId, quoteId, fee, currency}`, or `{storeId, code}` with `DELIVERY_UNAVAILABLE` (final: not this merchant's store, no fee in its currency, or no delivery there) or `STORE_UNAVAILABLE` (no usable answer from stores-service within the 5 s for all stores: ask again). Otherwise, in this order: 415 `UNSUPPORTED_MEDIA_TYPE` (without any content type: 415 without a code, after the 403); 413 `PAYLOAD_TOO_LARGE` (a body above 16 KB, on every path of order-service); 401, or 503 `AUTH_UNAVAILABLE` + `Retry-After`; 403 not a customer; 400 `VALIDATION_FAILED`; 503 `CHECKOUT_NOT_OPEN`; 503 `DELIVERY_QUOTES_BUSY`, then `ORDER_BUSY`, both with `Retry-After: 1` |
| order | POST | `/internal/v1/order/customers/{customerId}/checkouts/by-key/expire` | `{cartId, cartVersion}`; only client `cart-service` | 200 `{status, checkoutId, orders[], reasons[]}`; 400 `VALIDATION_FAILED`; 401 / 403 (*Access*, below); 404 the key belongs to another customer; 503 `ORDER_BUSY` + `Retry-After` (nothing written) or `AUTH_UNAVAILABLE` |

- **POST checkout, the shape (400, before anything else):** `delivery` has the shape and limits of `PlaceCheckout` (BR-ORD-15); `quotes` has 1–10 entries,
  each store once. A blank optional address field counts as absent, whatever its length. `pricesDigest` may be null or absent, when the page showed none
  (it is then refused in step 8, or in 7 when a price is unknown); anything but a text → 400. This body may have 16 KB.
- **Then in this order,** the first that applies:
  1. This customer already has a checkout of this cart and version. A decided one (`PLACED`, `REJECTED`): 202 with its state, whatever was sent. While it
     is `PLACING`: 202 with its state when the delivery data are the same, else 409 `CHECKOUT_CONTENT_CHANGED`. Quotes and digest are not compared,
     because each page load asks for its own; the first request counts. Another customer's cart is never
     found here: it goes on with 2 like an unknown id, and no answer tells that it exists.
  2. 503 `CHECKOUT_NOT_OPEN`.
  3. 409 `CHECKOUT_IN_PROGRESS`: a cart of this customer is being ordered, and it is not the checkout of 1, whatever cart id and version were sent.
  4. 409 `CART_CHANGED`: not the customer's open cart, another version, or past its 7 days (the only refusal that writes: it closes the cart).
  5. 400: `quotes` does not name exactly the stores of the cart.
  6. 409 `CHECKOUT_BLOCKED`: a store or a line is `blocked` now, sold out included. Unknown stock does not block.
  7. 503 `PRICE_UNKNOWN`.
  8. 409 `PRICES_CHANGED`: another digest than the current one; null always is.

  1, 3 and 4 are checked again under the cart's row lock, so of two presses at the same moment one starts the checkout and the other gets 1.
- **What the client does:**
  - `CART_CHANGED`, `CHECKOUT_BLOCKED`, `PRICES_CHANGED`: it reads the cart again and shows it.
  - 202 with `repeated: true` and `PLACING` or `PLACED`, `CHECKOUT_CONTENT_CHANGED` or `CHECKOUT_IN_PROGRESS`: an earlier request already started
    a checkout of this customer's cart, after `CHECKOUT_IN_PROGRESS` perhaps of another cart id or version than the one sent. The client shows that checkout (for a 409 from `GET /v1/cart/me/checkout`) and says that the delivery data **of that request** count, never that
    the order goes to what the form shows now.
  - `PRICE_UNKNOWN`, `CHECKOUT_NOT_OPEN` or a 400: this request ordered nothing. For `PRICE_UNKNOWN` it says "try again in a moment" (BR-CRT-08); `CHECKOUT_NOT_OPEN` is not
    tried again by itself.
  - `PLACING`: it reads the GET again until the checkout is decided.
  - `REJECTED`, from the POST or the GET: it reads **the cart again** (it has a new version and digest) **and asks for new delivery quotes**, and sends both
    with the next try: the old version only gives the old answer again, and a quote id refused with `DELIVERY_FEE_CHANGED`
    is refused again until new quotes are asked for (with an unchanged fee they can carry the same id, whose 24 hours then start again).
  - No clear answer (timeout, or any 5xx other than `CHECKOUT_NOT_OPEN`, `PRICE_UNKNOWN` and `AUTH_UNAVAILABLE`; also `CART_BUSY`): it reads `GET /v1/cart/me/checkout` before the shopper can change the form. A checkout of the cart and version it sent
    is treated like `repeated: true`, because the GET cannot tell which request started it; without one some seconds later (the lost request may still be running; oms-web waits 10 s) the same request can be sent again: it counts once. If that GET fails too,
    the form stays closed and the GET is repeated.
- **A quote** belongs to one customer, merchant and store and counts for 24 hours. Asking again with an unchanged fee gives the same `quoteId` and starts its 24 hours
  again; another fee gives another id. At placement one that does not match, or is gone, counts as
  "the shown fee is not known": `DELIVERY_FEE_CHANGED` with the current fee (ADR 0007).
- **The checkout:** `{customerId, cartId, version, status, orders[{orderId, merchantId, storeId, orderNumber}], reasons[{storeId?, sku?, code, deliveryFee? {amount, currency}}]}`. `status`
  is `PLACING`, `PLACED` or `REJECTED`; the reasons are those of `CheckoutRejected`. The POST's 202 always has `repeated`: true when an
  earlier request had started this checkout, else false; the GET does not have it. `customerId` says whose answer it is: a client drops it when that is not the user it shows. It never repeats the delivery data. A
  client that does not know a reason shows a general text.
- **`by-key/expire`:** `status` is `PLACED`, `REJECTED`, `STALE`, `EXPIRED` or `PENDING`, with `orders` as in `CheckoutPlaced` and `reasons` as in
  `CheckoutRejected`; both lists are always there, and both are empty for `PENDING`, the only status that is not final. It can be repeated.
  A key without a row is stored as `EXPIRED` with the reason `EXPIRED`, whatever its age. `cartVersion` is a whole number from 0, at most 18 digits.
  *Access:* a service token (audience `oms-internal`) of the client named for the path in `app.security.internal-access` (401 without, 403 for another
  client); an `/internal` path without an entry is 403 for everybody. Called only once every order-service instance has it (ADR 0007).

## REST — oms-gateway (`:8078`, the only edge)

Proxies `/v1/store/**`, `/v1/inventory/**`, `/v1/order/**`, `/v1/customer/**` and `/v1/cart/**` unchanged (paths, query, bodies) to
their services (ADR 0009); routes: `generated/oms-gateway.md`. Its browser client is oms-web.

- **Open without a session:** `GET /v1/store/merchants/*/stores/*`, `GET …/products/search`, `GET …/products/*`,
  `GET /v1/inventory/inventories/products/*`; no token is relayed, also when the browser has a session.
- **Everything else under `/v1` needs the session** (cookie `OMS_SESSION`; one for staff and customers, BR-USR-14); its access token is sent on as
  `Authorization: Bearer`. No session, or one that ended → 401 `UNAUTHENTICATED`; the cookie stays (only a sign-out clears
  it). Redis or auth-service unavailable → 503 `AUTH_UNAVAILABLE` + `Retry-After`: "try again", never "signed out".
- **Every request other than GET, HEAD and OPTIONS** carries the header `X-XSRF-TOKEN` = the cookie `XSRF-TOKEN` and an
  allowed `Origin`, else 403 `CSRF_INVALID`. The cookie is readable by the page's script and changes at sign-in and
  sign-out: read it again before each write.
- **Never routed** (404 `NOT_FOUND`): `/v1/*/admin/**`, `/internal/**`, `/actuator/**`, any other path, a trailing slash.
  Ambiguous paths (`//`, `.`, `..`, `;`, encoded `/ \ % ;` or control characters, invalid UTF-8) → 400 `BAD_REQUEST`; what is no URI
  at all (a raw `\`, a broken `%` escape) → 400 without a body.
- **Headers:** a service never receives the browser's `Cookie`, `Authorization`, `X-XSRF-TOKEN`, `Forwarded`,
  `X-Forwarded-*`, `X-Real-IP` or `X-Oms-*`; the browser never receives a service's `Set-Cookie` or `WWW-Authenticate`.
  `X-Request-Id` as in the services: kept when valid, else a new UUID, sent on and answered once.
- **The gateway's own errors** are `ErrorResponse`s with a `code` and `Cache-Control: no-store`: 413 `PAYLOAD_TOO_LARGE`
  (body above 1 MB), 503 `SERVICE_UNAVAILABLE` + `Retry-After: 5` (service down or no free connection), 504
  `GATEWAY_TIMEOUT` (no answer in 20 s, import 70 s), 500 `INTERNAL_ERROR`. After a 503 or 504 on a write the outcome
  is unknown: the service may have done it. A service's own answers pass through as they are.

The gateway's own endpoints, for the browser (JSON, bodies up to 4 KB, `Cache-Control: no-store`; any other `/auth/**` → 404):

| Method | Path | Request | Answers |
|--------|------|---------|---------|
| GET | `/auth/csrf` | – | 204; sets `XSRF-TOKEN` when the browser has none |
| POST | `/auth/login` | `{username, password}` | 200 `{userId, displayName}` + a new session and CSRF cookie; 400 VALIDATION; **401 INVALID_CREDENTIALS: one body and one time (1.15 s) for every refusal**, also when the outcome was lost or the session could not be stored; 403 CSRF_INVALID; 413; 415; 429 RATE_LIMITED + `Retry-After` (BR-USR-10: per address, or per handle and address); 503 AUTH_UNAVAILABLE + `Retry-After` (the password was not checked) |
| POST | `/auth/sign-up` | `{username, password}` | 201 `{userId}`, no session: oms-web calls `/auth/login` next; 400 VALIDATION (its text says what a username may be, including the letter it needs and the refused prefix `service-account-`; it names both fields when the password was empty or the body malformed; oms-web shows it as it is); 403 CSRF_INVALID; 409 HANDLE_TAKEN; 413; 415; 422 PASSWORD_POLICY (BR-USR-09); 429 RATE_LIMITED + `Retry-After` (BR-USR-10: 30 per clock hour and address; refused ones too); 503 AUTH_UNAVAILABLE + `Retry-After` (the user may exist: a retry then answers 409) |
| GET | `/auth/me` | – | 200 `{userId, displayName}`; 401 UNAUTHENTICATED; 503 AUTH_UNAVAILABLE |
| POST | `/auth/logout` | none needed | 204 always, with or without a session, also while Redis is down (the cookie goes; the session then ends by its idle timeout); 403 CSRF_INVALID |
| POST | `/auth/password` | `{currentPassword, newPassword}`, with a session | 200 `{signedIn, otherSessionsSignedOut}`: `signedIn: true` + a new session cookie, or `false`: changed, and the user signs in again; `otherSessionsSignedOut: false`: tell the user and offer sign out everywhere (BR-USR-11). **Not changed, session kept:** 400 VALIDATION, 403 CSRF_INVALID, 409 PASSWORD_CHANGE_IN_PROGRESS (one change at a time per user), 413, 415, 422 CURRENT_PASSWORD_INVALID, 422 PASSWORD_POLICY, 429 RATE_LIMITED + `Retry-After`, 503 AUTH_UNAVAILABLE + `Retry-After`. 401 UNAUTHENTICATED: not signed in any more (also a form sent twice, after the first one succeeded). **503 PASSWORD_CHANGE_UNKNOWN: maybe changed, signed out:** never retry it; the user signs in with the new or the old password |
| POST | `/auth/sign-out-everywhere` | none needed, with a session | 204: every session of the user is over, this one at once and other browsers within 5 minutes (a password change finishing at that moment in another browser keeps its new one); 401; 403 CSRF_INVALID; 503 AUTH_UNAVAILABLE + `Retry-After` (this session stays) |

While a password change runs, another request of that user can get 503 `AUTH_UNAVAILABLE` + `Retry-After: 2`; one sent
with the cookie from before the change gets 401 after it: repeat it once with the new cookie.

## Front-end consumers

The list of calls oms-web makes, each matched to its endpoint, is generated: `architecture/generated/oms-web.md` (all but
`GET /auth/csrf`, which its HTTP client sends itself).
The table below says what depends on them.

| Consumer | Calls | Notes |
|----------|-------|-------|
| **oms-web** (React, repo [`oms-web`](https://github.com/domt97/oms-web)) — Seller Centre `/seller` | oms-gateway `/auth/**` (the session, for the storefront too: its codes, `Retry-After`, the `XSRF-TOKEN` cookie and the 401 / 503 meaning are what the client is built on); the stores-service endpoints above except admin, three of the store-scoped inventory-service endpoints (a product's inventories, stock movements, stock adjustments); order-service: all four store order endpoints, with the `note` of each line | Through oms-gateway, on one origin (`/v1/`, `/auth/`); a write that got 401 `UNAUTHENTICATED` or 403 `CSRF_INVALID` is repeated once, so both must keep meaning "not executed"; the member's stores and merchants come from `GET /v1/store/me/memberships` and `GET …/merchants/{merchantId}/stores` (keyset, `pageSize` 50); the members and invitations pages read every page (up to 10 of 50) and rely on: the codes `INVITATION_USED`, `INVITATION_INVALID`, `ALREADY_MEMBER`, `MEMBER_CHANGED`, `MEMBER_BUSY` = nothing written, an accepted code answering `INVITATION_USED`, and edit, remove and revoke staying repeatable; every call sends `X-Request-Id`; all three services keep it when it matches `^[A-Za-z0-9._-]{1,64}$` (else a new UUID), echo it in the response and log it as MDC `requestId`. The orders page loads `status=PLACED` every 15 s (a signed-in user with the page open, also in a hidden tab, at most `pageSize` 50), counts down from `serverTime` and `acceptDueAt`, repeats accept and reject by hand after a lost answer (both must stay repeatable), reads the order again after a 409 and shows the reject codes; `ORDER_BUSY` must keep meaning "nothing was written". The product edit form calls the update-product PUT with the `version` from GET and sends back every field it does not edit (full replace); on 409 it re-reads the product to tell a stale version from a SKU code clash. The create form applies the same limits (100 SKUs, 20 images, 5000-character description). The Excel import (every seller) checks the file (.xlsx, at most 5 MB), calls `POST …/products/import-uploads` with the file's exact size, PUTs the file **straight to file storage** with the presigned URL and exactly the returned headers (the only call that leaves the API origin: no proxy, no `X-Request-Id`; allowed by the bucket's CORS rule), and only after that upload succeeded calls `POST …/products/import` with `{fileName}` (BR-CAT-16/17) |
| **oms-web** — storefront `/` | Temporarily the same merchant-scoped reads (store detail, product search/detail) and the inventory read by product: the four the gateway opens without a session | Until the public catalog (BR-USR-05) exists; see open question 34. Changing these paths, adding auth or capping `pageSize` breaks the storefront. |
| **oms-web** — storefront, signed in | oms-gateway `/auth/**` as above; customer-service `/v1/customer/me`: GET, PUT, DELETE | Relies on: 404 `CUSTOMER_PROFILE_NOT_FOUND` = no profile yet (any other 404 is an error); `customerId` in every answer, compared with the user of the page so that nobody sees another user's profile; `X-Expected-User` and 409 `SIGNED_IN_USER_CHANGED`; 409 `PROFILE_CHANGED`; a repeated PUT with the same content answering 200 and a repeated DELETE 204; the phone in E.164; `AUTH_UNAVAILABLE` = nothing was written (the page says so), every other 5xx = not known; 401 `UNAUTHENTICATED` and 403 `CSRF_INVALID` = not executed (repeated once). `GET /auth/me` keeps the session alive while the shopper is active (BR-USR-17): it must keep counting as activity |
| **oms-web** — the cart (signed in) | cart-service `/v1/cart/me`: GET, `/summary`, POST `/lines`, PUT and DELETE `/lines/{lineId}`, POST `/clear` (the demo checkout empties the cart that is shown) | Relies on: `customerId` in every answer, compared with the user of the page; `X-Expected-User` and 409 `SIGNED_IN_USER_CHANGED`; `cartId` + `version` rising with every change, by which the page tells the newer of two answers and loads again; `/summary` not being activity (BR-CRT-05), because it is read without the shopper opening the cart; a repeated `Idempotency-Key` counting once, and the key looked at before the item and the limits, so `ITEM_NOT_FOUND`, `CART_FULL` or `CART_STORES_FULL` on a repeat shows that the first try was not saved; `blocked` and `checkoutBlocked` deciding what stops the checkout (a blocked line or store whose flags the web does not know shows a general text); `CART_CHANGED` = nothing removed, and `/clear` answering 200 on an empty cart whatever the version (after a lost answer the page says that pressing again is safe); `line: null` after a repeated add = added before and removed since; `STORE_UNAVAILABLE` and `AUTH_UNAVAILABLE` = nothing written, `CART_BUSY` and every other 5xx = not known; the `note` of a line, which a PUT without one keeps and an empty one removes; `status` `CHECKING_OUT` and 409 `CHECKOUT_IN_PROGRESS` while an order is being placed (nothing written). A renamed code or flag is breaking |
| **oms-web** — the checkout and the customer's orders (signed in; only with `VITE_REAL_CHECKOUT`) | cart-service `/v1/cart/me/checkout`: POST, GET; order-service `POST /v1/order/me/delivery-quotes` and `/v1/order/me/orders`: GET the list and one, POST `/{orderId}/cancel` | Relies on: everything under *What the client does*; `CHECKOUT_NOT_OPEN`, `PRICE_UNKNOWN`, `DELIVERY_QUOTES_BUSY`, `ORDER_BUSY` and `AUTH_UNAVAILABLE` = nothing was written, every other 5xx = not known; 401 `UNAUTHENTICATED` and 403 `CSRF_INVALID` = not executed (repeated once); `X-Expected-User` and 409 `SIGNED_IN_USER_CHANGED`; `customerId` in every answer except the quotes, compared with the user of the page; `pricesDigest` of the cart passed back unchanged; a refused checkout giving the cart back with its version + 1, by which the page knows that the refusal is still news; `canCancel`; the newest order first, 10 per page (the default), and orders never moving in the list; a repeated cancel answering 200, 409 `ORDER_ACCEPTED` and `ORDER_REJECTED` for one that comes too late; 404 for an order that is missing or another customer's, 400 for an id that is none. An unknown status is shown as it is, an unknown reason as a general text |
| **oms-web** — both | Stock by product: the storefront on the anonymous `GET /v1/inventory/inventories/products/{productId}`, the Seller Centre on the store-scoped `…/products/{productId}/inventories`; and (Seller Centre only) `…/inventories/{inventoryId}/stock-movements` and `…/stock-adjustments` | A SKU without an inventory record is not orderable (BR-CAT-04), nor an INACTIVE one (BR-INV-08). A SKU missing from either response has no record. When the whole product has none, the anonymous path answers 404, which the storefront reads as "no record" (`[]` instead keeps working, any other status breaks it), and the store-scoped one answers `[]`: there a 404 means no access to the store. The Seller Centre sends one `Idempotency-Key` per change (BR-INV-12) and relies on: the key being looked at before the stock, so `INSUFFICIENT_STOCK` on a repeat shows that the first try was not saved; the codes `IDEMPOTENCY_KEY_REUSED`, `INSUFFICIENT_STOCK` and `STOCK_BUSY`; `updatedAt` changing with every stock or hold write. A movement type it does not know is shown as its code |

## Synchronous calls between services

| From | To | Port | Status |
|------|----|------|--------|
| stores-service | inventory-service | `InventoryServiceClient.checkItemDetail(List<ItemDetailCheck>)` | Interface only, no adapter |
| stores-service | promotion-service | `PromotionServiceClient` | Empty interface |
| oms-gateway | stores-, inventory-, order-, customer-, cart-service | proxied `/v1/**` (above) | Built; with the session's token, the anonymous reads without |
| oms-gateway | auth-service | `/internal/v1/auth/**` (above) | Built: every call. Each call is sent at most once, bounded by auth-service's budget + 2 s, behind a circuit breaker (four: sign-in, sign-up, account actions, refresh and sign-out) |
| oms-gateway | Keycloak | the client-credentials token of `oms-gateway` for auth-service | Built; fetched by a scheduler, never by a request |
| auth-service | Keycloak | password grant, refresh, logout (`oms-auth`); admin API (`oms-auth-admin`, the `staff` group only: account read, create, password reset, logout of every session) | Built; four circuit breakers (sign-in reads only its two, `keycloak-token` and `keycloak-admin`; sign-up has its own, sign out everywhere and the password reset share `keycloak-account`), each call bounded by a deadline (auth-service `CLAUDE.md`) |
