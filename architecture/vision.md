# OMS Vision & Context Map

> **Status:** reviewed with the product owner on 2026-10-25. Business decisions are in `business-rules.md`
> (🟢 Decided). Items marked *proposed* (relationships, flows, roadmap phases) are architecture
> recommendations: agents may use them as the default design, but flag them in plans.

The needs behind it, in plain words: `business-requirements.md`.

## 1. Domain vision statement *(Q1, Q2, Q3, Q8, Q20b, Q32 decided 2026-10-25)*

A **multi-merchant marketplace** launching in **Vietnam (VND)** and not limited to one market, operated by us.

```
Platform (launch market: Vietnam, VND)
 ├─ Merchant = seller, often a chain (e.g. a mini-mart chain, a cosmetics brand, a phone-accessories shop)   ← isolated from each other
 │   └─ Store = branch with its own hours, catalog and stock
 └─ Customer = platform user (one account for all merchants)
     └─ Cart → Checkout → one Order per store, one payment
```

- **Merchant** (formerly *tenant* in code). Merchants are isolated from each other: a merchant sees only its own stores, catalog, stock and orders.
- **Merchants** sell **stocked goods**: every SKU has counted stock that is held for orders. Made-to-order items (food & beverage cooked per order) are not part of the product (BR-CAT-05, 2026-11-05). One merchant = one seller company; it has one or more stores.
- **Customers** belong to the platform and use the **customer app** with an account. They fill one cart, possibly with items from stores of **different merchants**. At checkout the cart is split into **one order per store**. Each store accepts and prepares its order, and a **third-party delivery partner** brings it to the customer (pickup later). Customers pay by **COD or online** (one payment per checkout). Pre-orders for a later time slot are supported.
- **Not limited to one market** (decided 2026-10-31). We launch in Vietnam (VND) and build no market level yet, but no design may assume a single market or currency: every amount carries its ISO-4217 currency, and currency-dependent rules (minor unit, rounding) are per currency. Adding a country later means adding markets and enabling them per store (BR-STO-09), without rebuilding.

**Two scopes of data:**
- **merchant-owned**: merchant, stores, catalog, inventory, and each order (an order belongs to one store, hence one merchant);
- **customer-owned** (platform level, no merchant): customer profile, cart, checkout and its payment, later settlement.

The platform covers **order management only**: payment gateways and delivery partners are external and
represented by **mock providers** behind ACLs.

The platform's value is to **take orders only for what the store can actually serve**:
- the store is open, or a pre-order is allowed;
- the product is on sale;
- stock is held for the order;
- the store has capacity.

The order then moves to completion with one reliable status that every party sees.

Original evidence for the "on-demand, store-fulfilled" reading: `StoreConfig` has `autoAcceptOrder`, `allowPreOrder`,
`preparationTimeMinutes`, `maxOrdersPerDay`; business hours and availability windows (`STAFF_SHORTAGE`,
`INVENTORY`, `HOLIDAY`); stock is per store; reservations expired after 30 minutes in the code of that time (decided since: 15 minutes, configurable, BR-INV-02).

## 2. Subdomains

| Subdomain | Type | Why |
|-----------|------|-----|
| **Order management** (capture → accept → fulfil → complete/cancel) | **Core** | The product's differentiator: correct, fast order flow with no oversell. Build in-house, invest most here. |
| **Sellable availability** (stock, reservations, capacity) | **Core** | "Never sell what the store cannot serve" is the main promise. |
| Store & catalog (stores, hours, products, SKUs, collections) | Supporting | Needed, but standard; keep simple. |
| Shopping cart & checkout (build a multi-store basket, preview price, hand over to ordering) | Supporting | Customer-facing and high-traffic, but low risk: nothing is committed until checkout. |
| Pricing & promotion | Supporting | Can start with plain SKU price; promotions later. |
| Fulfillment & delivery (preparation, handover, third-party delivery booking and tracking) | Supporting | Delivery is by third-party partners (Q8): we own the booking state and translate partner callbacks; the partner owns the driver. |
| Customer | Supporting | Profile, addresses, order history. |
| Payment | **Generic** | Use a gateway; we own only the payment *state* and its reconciliation. |
| Merchant management | Supporting | Merchant onboarding, status, commission, users and roles. |
| Notification, Identity & access | Generic | Buy/standard components. |

## 3. Bounded contexts

| Context | Service | Status | Owns (aggregates) | Publishes | Consumes |
|---------|---------|--------|-------------------|-----------|----------|
| Store & Catalog | `stores-service` | built | `Store`, `StoreAvailability`, `StoreProduct`, `StoreCollection` | `ProductCreated`, `ProductUpdated` (catalog snapshot incl. status); *proposed*: `StoreStatusChanged` | — |
| Inventory | `inventory-service` | built (stock commands from order-service consumed over Kafka) | `Inventory`, `StockReservation`, `StockMovement` | built (ADR 0006): replies `StockReserved`, `StockReservationRejected`, `StockReservationConfirmed`, `StockReservationConfirmationFailed`, `StockReservationReleased`, `StockReservationExpired` | `ProductCreated`, `ProductUpdated`; commands `ReserveStock`, `ConfirmStockReservation`, `ReleaseStockReservation` |
| **Cart** | `cart-service` (platform level, owned by the customer) | built: the cart, used by the storefront of oms-web, and its side of the checkout, switched off (ADR 0011); deleting the cart with the profile is not built | `Cart` (+ `CartLine`), one active cart per customer, lines from stores of several merchants | `CartCheckedOut` *(optional, for analytics)* | no catalog events: current facts are read when the cart is opened (ADR 0011); `CheckoutPlaced`, `CheckoutRejected`; *later*: profile deleted |
| **Ordering** | `order-service` | partly built (checkout intake, placement, stock saga, accept/reject, delivery quotes, the customer's orders and cancel; the store's cancel, delivery, COD next) | `Checkout` (owned by the customer, one payment) groups N `Order`s (each owned by one merchant/store, + `OrderLine` snapshots) | `OrderPlaced`, `OrderAccepted`, `OrderRejected`, `OrderCancelled`, `OrderCompleted` | inventory, payment, store events |
| Payment | `payment-service` (mock provider) | planned | `Payment` (intent, attempts, refunds) | `PaymentSucceeded`, `PaymentFailed`, `RefundSucceeded` | order events |
| Promotion | `promotion-service` | planned | `Promotion`, `Voucher`, redemption | `VoucherRedeemed` | order events |
| Fulfillment & delivery | inside `order-service` first (mock partner); own service when a real partner or own fleet arrives | planned (the mock partner's quotes are built) | `DeliveryBooking` per order | — | partner callbacks (via ACL) |
| Customer | `customer-service` (platform level, ADR 0010) | built: the profile; used by the storefront of oms-web | `CustomerProfile` (name, phone; id = the login's subject); addresses later | *later*: profile deleted (for the cart) | — |
| Discovery / search | planned (read model) | later (Q30) | search index of stores and products across merchants | — | catalog and store events |
| Settlement | planned (mock payouts) | later (Q29) | per-merchant balance, commission, payouts | — | order and payment events |
| Notification | planned | planned | templates, delivery log | — | all customer-facing events |
| Merchant | inside `stores-service` (Postgres `merchants`) | built: self-registration API, status, members (OWNER, MANAGER, STAFF), invitations, `MerchantMemberChanged` (ADR 0008) | `Merchant`; `MerchantMember` (user, role OWNER/MANAGER/STAFF, stores), invitations | `MerchantMemberChanged`; *proposed*: `MerchantStatusChanged` | — |
| Identity | Keycloak (ADR 0008); staff and customers sign in on OMS's own form, through `oms-gateway` (session, edge) and `auth-service` (the only caller of Keycloak) (ADR 0009) | auth-service built (sign-in, refresh, sign-out, sign-up, sign out everywhere, change password); oms-gateway built (routes, session, relay, the same account actions); used by both parts of oms-web | user accounts; tokens carry only the user (`sub`), plus the `platform-admin` role; merchant access comes from stores-service's membership, not from token claims; one login for staff and customers (BR-USR-14), customer side built except the confirmed email and forgot password (ADR 0010 part 2) and closing a login (open question 88) | — | — |

**Growth path for market, merchant and people** (each step only adds; nothing is rebuilt):
1. **Now — Merchant**: the seller company (code, name, status) owns stores, catalog, stock and orders; sellers register themselves.
2. **With identity — MerchantMember**: users are linked to merchants with a role (OWNER, MANAGER, STAFF) and stores; the registering user becomes OWNER; members join by invitation (BR-MER-07).
3. **With a second country — Market**: add markets (country, currency, rules) and enable them **per store** (BR-STO-09); a merchant's stores may sell in different markets. Merchants, customers and members stay as they are.

Market = *where* we sell, merchant = *who* sells (the business), member/user = *which person* operates it.

**Rule of thumb for new contexts:**
- a context gets its own service when it has its own lifecycle, its own team concern, or a different scaling/consistency need;
- otherwise it starts as a module inside the closest service. Fulfillment, for example, starts inside order-service.

## 4. Context map *(proposed relationships)*

```mermaid
flowchart LR
    Store[Store & Catalog<br/>upstream, published language]
    Inv[Inventory<br/>core]
    Cart[Cart<br/>pre-order basket]
    Ord[Ordering<br/>core, saga owner]
    Pay[Payment<br/>generic]
    Promo[Promotion]
    Notif[Notification]
    PSP[(Payment provider<br/>mock)]
    DLV[(Delivery partner<br/>mock)]

    Store -- "ProductCreated/Updated, StoreStatusChanged (events, ACL in consumer)" --> Inv
    Store -- "price & availability for cart preview (customer/supplier, sync)" --> Cart
    Inv -- "can it be bought now (customer/supplier, sync)" --> Cart
    Cart -- "PlaceCheckout (command, idempotent per cart) → 1 order per store" --> Ord
    Store -- "authoritative price & availability at placement (customer/supplier, sync)" --> Ord
    Ord -- "reserve / confirm / release (commands)" --> Inv
    Inv -- "StockReserved / Rejected / Confirmed / ConfirmationFailed / Released / Expired (events)" --> Ord
    Ord -- "quote / redeem (customer/supplier)" --> Promo
    Ord -- "create payment (command)" --> Pay
    Pay -- "PaymentSucceeded / Failed (events)" --> Ord
    Pay -- "ACL (conformist to provider API)" --> PSP
    Ord -- "book / cancel delivery, callbacks (ACL)" --> DLV
    Ord -- "order events" --> Notif
```

- **Store & Catalog is upstream** and publishes a stable *published language*: event JSON Schemas in `contracts/events/`. Every downstream context translates those events in its own ACL (`infrastructure/message/dto`).
- **Cart is a pre-step to ordering**:
  - it collects lines and shows an *indicative* price;
  - it commits nothing: no stock hold, no payment;
  - at checkout it sends **one** `PlaceCheckout` to order-service with the cart id + version as the idempotency key; order-service splits it into one order per store.
  - Order-service re-validates and re-prices everything (BR-ORD-02/03), so a stale cart can never produce a wrong order.
- **Ordering owns the order saga** (orchestration, decided Q6). It decides what happens next; inventory and payment execute and report back.
- **Payment hides the gateway** and **delivery hides the partner** behind ACLs, so changing provider changes nothing outside them.
- No context reads another's database (system rule 1). Synchronous calls are for reads that must be fresh at checkout, and for writes that are idempotent, retried and safe to lose (system rule 2, ADR 0007). State changes travel through the outbox: events, and the saga's commands between services (e.g. reserving stock), which the executor answers with events from its own outbox (ADR 0006). The customer-facing request `PlaceCheckout` (cart → order) stays one idempotent call (BR-CRT-04, keyed by cart id + cart version), sent as a command from the cart's outbox; the outcome follows from the saga (ADR 0007).

## 5. Ubiquitous language — terms that change meaning across contexts

| Term | Store & Catalog | Inventory | Ordering |
|------|-----------------|-----------|----------|
| Product / SKU | live catalog item, price can change | stock key (store, SKU) | in Cart: a reference + indicative price, refreshed on view; in Ordering: **snapshot** on an `OrderLine` (name, SKU, unit price at placement) — never re-read later |
| Available | product `ACTIVE` and store open | `quantity − reserved` | can be ordered now = all of these |
| Reservation | — | hold of stock with TTL; confirmed (sold) when the order is `PLACED`, returned to stock on a later cancel with `restock` | the order's claim on stock until the order is `PLACED` |
| Cart vs order vs checkout | — | — | a cart is a wish list that can change freely; a checkout is one customer action that creates one order per store; an order is the commitment of one store |
| Cancel | — | release a hold, and return confirmed goods to stock when `restock` (BR-ORD-09) | order state change with a reason and an actor (customer, store, system) |
| Store open | business hours + availability windows | — | checked at placement (and for pre-order, at the slot) |

## 6. Core flow: place an order *(proposed, see BR-ORD, Q4–Q8)*

```mermaid
sequenceDiagram
    participant C as Customer app
    participant K as cart-service
    participant O as order-service
    participant S as stores-service
    participant I as inventory-service
    participant P as payment-service
    participant D as delivery partner
    C->>K: add / update / remove lines
    K->>S: indicative prices + store status (sync)
    K->>I: stock status (sync)
    C->>K: Checkout(cartId)
    K->>O: PlaceCheckout(lines grouped by store, idempotencyKey = cartId + version)
    O->>S: get store status/hours + SKU prices (sync)
    O->>O: validate rules, price lines (snapshot), one Order per store = PENDING
    O->>I: ReserveStock(orderId, lines) per order (Kafka command, ADR 0006)
    I-->>O: StockReserved (expiresAt) / StockReservationRejected (reason per line) → release all, checkout rejected (all-or-nothing)
    O->>P: CreatePayment(checkoutId, total) (online only, COD skips this)
    P-->>O: PaymentSucceeded (event)
    O-->>K: orderId → Cart=CHECKED_OUT
    O->>O: each Order=PLACED
    O->>I: ConfirmStockReservation (command, at PLACED) → SALE movement → StockReservationConfirmed
    O->>O: store accepts (auto or manual) → ACCEPTED
    O->>D: book delivery (per order, at ACCEPTED, BR-FUL-03)
    O->>O: PREPARING → READY
    D-->>O: driver picked up / delivered (callbacks) → DELIVERING → DELIVERED → COMPLETED
    Note over O,I: Timeouts are compensations: payment not done before reservation TTL → cancel order + ReleaseStockReservation; cancel after PLACED → release with restock (BR-ORD-09)
```

## 7. Roadmap *(proposed)*

| Phase | Goal | Contents |
|-------|------|----------|
| 0. Harden | Safe base for orders | Open questions 24–26 (import outbox, S3 bucket, SKU uniqueness), 13 (idempotent reserve), release + entry points (done, ADR 0006), inventory outbox (done), 17/18 (DLT/DLQ), CI tests |
| 1. Cart + Order MVP | Take an order end to end | `cart-service` (one multi-store cart per customer, indicative prices, checkout → `PlaceCheckout`) and `order-service`: split per store, line snapshots, reserve on placement, store accept/reject, statuses to `COMPLETED`, cancel by the customer before acceptance and by the store until the pick-up; **COD** first (with reconciliation of the partner's settlement, BR-PAY-04), delivery fee from the partner quote. Delivery comes first and pickup later (Q25), so the MVP includes the **mock delivery partner** |
| 2. Payment | Online payment | `payment-service` with a **mock** payment provider (one payment per checkout), reservation TTL aligned with the payment window, refunds on cancel |
| 3. Promotion & settlement | Discounts, merchant payouts | Platform and shop vouchers (Q31), snapshot on the order; settlement: commission, merchant balances, mocked payouts (Q29) |
| 4. Delivery & notifications | More partners, customer updates | Second delivery partner (delivery-service split out), notification service |
| Later | Returns, reporting, pickup, search | Problems reported after the delivery, with the money back or the item again (BR-ORD-18), the delivery area per store (BR-STO-10), analytics read models, pickup (Q25), search across stores (Q30). Pre-order (Q7, up to the next day) comes in phase 2 or later; the Cart + Order MVP has none (BR-ORD-02) |

## 8. Out of scope (until decided otherwise)
Building a second market or multi-currency checkout (not built now; the design must not prevent them, BR-MER-01), cross-border checkout, real payment gateways, real delivery partners, POS orders, guest orders, split shipments, B2B invoicing, loyalty points.
