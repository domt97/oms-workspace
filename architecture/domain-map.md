# Domain Map

Ownership of every concept in the OMS. If a feature touches a concept, the owning service is
where the change starts. Source of truth is the code in `repos/`; update this file when it changes.

## Store context — `stores-service`

**Owns:** merchants (seller self-registration), their members (who may act for which stores, ADR 0008), their stores and own product catalog.

| Aggregate | Holds | Tables |
|-----------|-------|--------|
| `Merchant` | seller company: `code` (letters and digits, unique, case-insensitive), `name`, status (`ACTIVE`, `SUSPENDED`). How many each account has registered (at most 5, BR-MER-11) is a counter per `user_id`, not part of the aggregate | `merchants`, `merchant_registration_counters` |
| `MerchantInvitation` | a member's bearer invitation to join as MANAGER or STAFF (never OWNER): stores (≤ 100, possibly none), status (`PENDING`, `ACCEPTED`, `REVOKED`; EXPIRED is derived), 7-day expiry, creator, `revoked_by_member_id`, `accepted_by_user_id`; only the SHA-256 of the code is stored; rows kept | `merchant_invitations`, `merchant_invitation_stores` |
| `MerchantMember` | a user's membership of a merchant: `user_id` (IdP subject), role (`OWNER`, `MANAGER`, `STAFF`), status (`ACTIVE`, `REMOVED`; rows never deleted, a rejoin keeps the id), `version`, the stores a MANAGER/STAFF holds (the current set only); at most one ACTIVE OWNER per merchant | `merchant_members` (index `idx_merchant_members_merchant` for the member list, V14), `merchant_member_stores` |
| `Store` | belongs to a merchant (`merchant_id` FK); status (`ACTIVE`, `INACTIVE`, `SUSPENDED`, `CLOSED`), `StoreConfig`, `Address`, `BusinessHour[]` | `stores`, `store_addresses`, `store_configs`, `store_business_hours` |
| `StoreAvailability` | forced open/close windows | `store_availability` |
| `StoreProduct` | product (`DRAFT`, `ACTIVE`, `INACTIVE`), `ProductSku[]` (price, dimensions), `ProductImage[]` | `store_products`, `product_skus`, `product_images` |
| `StoreCollection` | merchandising group, list of `ProductId` | `store_collections`, `product_collections` |
| Outbox | `ProductCreated` / `ProductUpdated` / `MerchantMemberChanged`; `id` = payload `eventId`, JSONB `payload` and `correlation_context`; rows inserted and deleted in the same transaction, so the table is always empty and Debezium publishes from the WAL; `store.debezium_heartbeat` is a table of the connector setup (no merchant data, not Flyway) | `outbox_events` |

**Publishes:** `ProductCreated` (on create and on Excel import, `version` 0), `ProductUpdated` (update-product PUT) and `MerchantMemberChanged` (every member write: registration, admin assign/transfer, republish, invitation accept, member edit and remove). Tables: `store_products.version`, `product_skus.store_id` / `removed_at`, `UNIQUE (store_id, sku)`.
**Consumes:** nothing yet.
**Internal API:** `POST /internal/v1/store/merchants/{merchantId}/stores/{storeId}/order-quote` for order-service (read-only: store, merchant status, open now from `Store.openAt`, SKU prices) and `POST /internal/v1/store/cart-items` for cart-service (read-only: the same facts and a picture for the items of up to 10 stores). Details: `integration.md` → *Planned synchronous calls*.
**Outbound ports (not implemented yet):** `InventoryServiceClient.checkItemDetail`, `PromotionServiceClient`.
**Other storage:** S3: product import files in the configured bucket at `{merchantId}/{storeId}/imports/` (BR-CAT-16); the service signs presigned PUTs and the oms-web Seller Centre uploads the files straight to S3 (BR-CAT-17; real-environment setup: open question 57). Product images are URLs, not stored by the service.

## Inventory context — `inventory-service`

**Owns:** stock truth per (store, SKU).

| Aggregate | Holds | Tables |
|-----------|-------|--------|
| `Inventory` | `quantity`, `reservedQuantity`, `available = quantity − reserved`, status (`ACTIVE`, `INACTIVE`); unique (store_id, sku) | `inventories` |
| `StockReservation` | hold for one order item, `expires_at`, status (`RESERVED`, `CONFIRMED`, `RELEASED`, `EXPIRED`, `RETURNED`; `CANCELLED` unused, BR-INV-03); `UNIQUE (order_id, order_item_id)` (V4) | `stock_reservations` |
| `StockReservationOrder` — order header *(ADR 0006, V4)* | one row per order: `merchant_id`, `store_id`, status (`RESERVED`, `REJECTED` with the stored reasons in JSONB `rejection`, `CONFIRMED`, `CANCELLED` = closed), `restock` (set by the first release); idempotency and out-of-order commands | `stock_reservation_orders` |
| Outbox *(ADR 0006, V5)* | the stock replies; `id` = payload `eventId`, `merchant_id`, `aggregate_id` = orderId, JSONB `payload` and `correlation_context`; rows inserted and deleted in the same transaction, so the table is always empty (Debezium reads the WAL) | `outbox_events` |
| `ProductCatalogVersion` | last applied catalog event version per product (`product_id`, `merchant_id`, `store_id`, `version`); ordering gate for `ProductCreated`/`ProductUpdated` | `product_catalog_versions` |
| `StockMovement` | append-only audit; type `RECEIVE`, `SALE`, `RETURN`, `ADJUSTMENT_IN/OUT`, `DAMAGE`, `TRANSFER_IN/OUT`, and the hold types `RESERVE`, `RESERVE_RELEASE`, `RESERVE_EXPIRE` (BR-INV-05); polymorphic `reference_type` + `reference_id`: movements of an order reference the order line (`ORDER_ITEM` + order item id) and carry `reservation_id` (unique per reservation and type, V4); `actor_user_id` (V7): the member who adjusted by hand, NULL for order movements and older rows (BR-USR-07); `idempotency_key` (V9): the client's key of a manual adjustment, unique per inventory (BR-INV-12) | `stock_movements` |
| Membership copy *(ADR 0008, V6)* | a read model of stores-service's memberships, not the source of truth: one row per member (user, merchant, role, stores, active, `version`), never deleted; every seller call on stock is checked against it | `merchant_member_access` |

**Consumes:** `ProductCreated` and `ProductUpdated` (Kafka) → create missing SKUs and set inventory status, through a per-product version gate (`product_catalog_versions`); failures to `<topic>.DLT`; reservation-expire tick (EventBridge → SQS) → expires overdue reservations; the stock commands `ReserveStock`, `ConfirmStockReservation`, `ReleaseStockReservation` (Kafka, ADR 0006; `ReserveStockConsumer`, `ConfirmStockReservationConsumer`, `ReleaseStockReservationConsumer`; failures to `<topic>.DLT`; sent by order-service); `MerchantMemberChanged` (Kafka, ADR 0008) → the membership copy.
**Publishes:** the stock replies through `outbox_events` (V5; rows inserted and deleted in the same transaction, published by Debezium from the WAL; connector `inventory-outbox-cdc`): `StockReserved`, `StockReservationRejected`, `StockReservationConfirmed`, `StockReservationConfirmationFailed`, `StockReservationReleased`, `StockReservationExpired`. Also in DB `inventory`, owned by the connector setup and not by Flyway: table `debezium_heartbeat` (heartbeat rows only, no merchant data).
**Internal API:** `POST /internal/v1/inventory/availability` for cart-service (read-only: can the items of up to 10 stores be bought now, 0..99) and `POST /internal/v1/inventory/inventories` for support. Details: `integration.md`.

## Identity — `auth-service` (ADR 0009)

**Owns:** no business data and no database. Keycloak (realm `oms`) owns the staff accounts and their credentials;
auth-service is the only component that talks to it for them (the password grant, refresh and logout on client
`oms-auth`; the admin API on `oms-auth-admin`, limited to the `staff` group: the account read after a sign-in, creating
a user into `staff` at sign-up, resetting a password after the current one was verified, and signing a user out
everywhere). Membership of a merchant stays in
stores-service (ADR 0008). Redis holds only short-lived sign-in attempt counters, keyed by an HMAC of (handle, client
address), never the handle itself. Endpoints: `integration.md` → *REST — auth-service*; the sign-in order and its
invariants: auth-service `CLAUDE.md`.
**Consumes / publishes:** nothing (no events, no outbox).

## Customer context — `customer-service`

**Owns:** the customer's own profile (ADR 0010, BR-USR-15). Customer-owned data: no `merchant_id`. The login itself belongs to
the identity provider.

| Aggregate | Holds | Tables |
|-----------|-------|--------|
| `CustomerProfile` | name and phone (E.164), keyed by `CustomerId` = the login's subject; `revision` changes on every write. The row exists only while the customer has a profile; deleting it is final (BR-USR-18) | `customers` |

**Publishes / consumes:** nothing; the first event, a deleted profile, comes before real orders open (ADR 0011, M6).

## Cart context — `cart-service`

**Owns:** the customer's cart (ADR 0011, BR-CRT-01..09). Customer-owned data: a line names the merchant of its store, but no merchant
owns or reads a cart. Port 8108, DB `cart`. Used by the storefront of oms-web, through oms-gateway.

| Aggregate | Holds | Tables |
|-----------|-------|--------|
| `Cart` (+ `CartLine`) | At most one live cart per `CustomerId`, with items of up to 10 stores and a note per line; `version` rises with every change of the lines; no change while an order is being placed (`CHECKING_OUT`); closed after 168 hours without activity, deleted 30 days later | `carts`, `cart_lines` |
| – (keys of adds) | The `Idempotency-Key` of each successful add with its content, for 24 hours | `cart_add_keys` |
| – (checkouts) | One per cart and version: what was sent, only while it is open, then the outcome (ADR 0011, part B) | `cart_checkouts`; `outbox_events` for `PlaceCheckout` (connector `cart-outbox-cdc`; `cart.debezium_heartbeat` belongs to the connector setup, not to Flyway) |

**Reads, never copies:** prices, status and opening hours from stores-service, stock from inventory-service, each time the cart is opened. A
line keeps only the store name, product and SKU names, photo and price of the time it was added.
**Publishes:** the command `PlaceCheckout`, when a checkout starts (switched off, `CHECKOUT_ENABLED`) and again while it has no outcome (ADR 0011, part B).
**Consumes:** `CheckoutPlaced`, `CheckoutRejected`. A job asks order-service (`by-key/expire`) when no outcome came.

## Shared kernel — `oms-core`

Typed IDs: `MerchantId`, `StoreId`, `ProductId`, `SKU`, `InventoryId`, `OrderId`, `OrderItemId`,
`CustomerId`, `CartId`, `CategoryId`, `ReferenceId`, `EventId`. Value objects: `Money`, `Address`, `PriceRange`.
Base: `AggregateRoot`, `BaseDomain`, `PagedResult`. Exceptions: `BusinessException`,
`NotFoundException`, `ValidationException`. Infra: S3, Excel import template,
request logging, Swagger config.

## Planned contexts

Full target picture (subdomains, context map, roadmap): `vision.md`.

| Context | Expected responsibility | Evidence in code |
|---------|------------------------|------------------|
| Cart's checkout (in `cart-service`; ADR 0011, part B) | Locks the cart and sends `PlaceCheckout` (ADR 0007) | everything of cart-service's part, **switched off** (`CHECKOUT_ENABLED`): start and state, the locked cart, the outbox and its connector, the replies and the job that re-sends and expires. oms-web's page for it is built and switched off too |
| Order (`order-service`, `repos/order-service`, port 8068, DB `orders`: `outbox_events`, `checkouts`, `orders`, `order_lines`, `store_day_counters`, `order_transitions`, `delivery_quotes` (the fees shown to a customer), `store_access` (a read model of stores-service's memberships from `MerchantMemberChanged`, ADR 0008; not the source of truth); **checkout intake, placement and store accept/reject built** — PlaceCheckout consumed (listener off until the go-live gates, D1), orders placed, the stock saga to CONFIRMED with reserve timeout and confirm/release re-send; then auto-accept or the store's accept/reject over REST (`/v1/order/merchants/{merchantId}/stores/{storeId}/orders`, `integration.md`; a user token and a `store_access` check on every call, the caller recorded on staff decisions) with the 5-minute deadline job; the `orders` row carries the acceptance snapshot and decision (V4; their CHECKs V5); the internal `by-key/expire`, which ends the wait for an unanswered checkout (called by cart-service's job), and the delivery quotes for a customer (off); a placement checks the shown fee and keeps it on the order; the customer's own orders and their cancel until the store accepts (`/v1/order/me/orders`; its pages in oms-web are switched off); the store's cancel and the delivery itself not built) | Checkout placement and the order saga: one order per store, line snapshots, stock commands (ADR 0006), accept/reject, mock delivery partner, COD reconciliation (ADR 0007) | inventory's stock command consumers (ADR 0006), `OrderId` in oms-core |
| Edge (`oms-gateway`, port 8078; ADR 0009) | The only edge: routes, sign-in and the account actions, the session of staff and customers in Redis (cookie, CSRF), the tokens kept server-side and relayed, the per-address limits (BR-USR-10), the audit (BR-USR-12); no domain model, no business data | none yet |
| Promotion (`promotion-service`) | Pricing rules / discounts | Empty `PromotionServiceClient` |
