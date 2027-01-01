# Flow: Checkout placement (cart → order → stock)

Status: **partly built** (ADR 0007). order-service consumes `PlaceCheckout` (listener off until the go-live gates, D1),
answers every pre-reserve failure with `CheckoutRejected`, places a passing checkout, runs the stock saga to
`CONFIRMED` and then lets the store accept or reject (auto-accept, the 5-minute deadline job). Its `by-key/expire` is built and called by cart-service's job; its delivery quotes (off) are built. cart-service's side is built too, its checkout off (ADR 0011, part B). oms-web calls neither yet. A placement checks the shown fee and keeps it on the order. Not built: the real checkout
in the web, with the note per item (BR-CRT-09; order-service stores it and returns it to the store), the pages for the customer's own orders and their cancel (both built in order-service), and everything after `ACCEPTED`: the store's cancel, "Preparing" and "Ready", the delivery and its cash
reconciliation. All of it comes before real orders open (ADR 0007, D1).
Inventory's side is built (ADR 0006, `order-stock-reservation.md`). Rules: BR-CRT-03/04/08/09, BR-ORD-01..05, 08, 09, 10,
14..17, BR-MER-05, BR-STO-04/05/07/08, BR-PRC-01/03, BR-FUL-03.

## Happy path

```mermaid
sequenceDiagram
    participant W as oms-web
    participant K as cart-service
    participant O as order-service
    participant S as stores-service
    participant I as inventory-service
    W->>O: delivery quotes per store (fee shown, BR-PRC-03)
    W->>K: POST checkout (cart id + version, pricesDigest, quotes; address typed, BR-ORD-15)
    K->>S: cart-items: current prices — outside the tx; changed or unknown → refused (BR-CRT-08)
    K->>I: availability — outside the tx; sold out → refused (BR-CRT-03), unknown → goes on
    K->>K: tx: cart CHECKING_OUT + outbox PlaceCheckout (key cartId)
    K-->>O: PlaceCheckout
    O->>O: look up checkout by (cartId, cartVersion)
    O->>S: order-quote per store (store snapshot and config, merchant status, open + reasons, local date, SKU prices) — outside the tx
    O->>O: delivery partner (mock) per store, with the address: the fee must be the shown one, else rejected with DELIVERY_FEE_CHANGED, or DELIVERY_UNAVAILABLE without a fee (BR-PRC-03)
    O->>O: tx: insert checkout PENDING (unique key), one order per store PENDING, outbox ReserveStock × N, daily-cap slots last
    I-->>O: StockReserved × N (each in its own tx; the checkout row lock orders them)
    O->>O: tx (on the last one): every order PLACED, order numbers; outbox ConfirmStockReservation × N + CheckoutPlaced
    O-->>K: CheckoutPlaced → cart CHECKED_OUT
    I-->>O: StockReservationConfirmed → the store sees the order (BR-ORD-16)
    alt auto-accept (copied at placement)
        O->>O: same tx: order ACCEPTED (actor SYSTEM)
    else staff decide
        O->>O: same tx: accept_due_at = now + 5 min (BR-ORD-08)
        W->>O: Seller Centre: list, then POST accept or reject {reason}
        O->>O: tx: lock the order (merchant, store); ACCEPTED, or REJECTED + slot back + outbox ReleaseStockReservation (restock)
        I-->>O: StockReservationReleased (after a reject)
    end
```

## Store accept and reject

| Case | order-service | To inventory |
|---|---|---|
| Stock confirmed, auto-accept | `ACCEPTED` in the confirm reply's transaction | nothing |
| Stock confirmed, no auto-accept | `PLACED`, deadline = confirmed + 5 min; the store's list shows it | nothing |
| Staff accept before the deadline | `ACCEPTED`, ready time = accepted + preparation time | nothing |
| Staff reject (also after the deadline, until the job ran) | `REJECTED` with the code, slot back | `ReleaseStockReservation{restock: true, reason: STORE_REJECTED}` |
| Deadline passed (job, every 10 s) | `REJECTED` (`ACCEPT_TIMEOUT`, actor `SYSTEM`), slot back | `ReleaseStockReservation{restock: true, reason: ACCEPT_TIMEOUT}` |
| Same decision again | nothing (answered as done) | nothing |
| Accept after the deadline or after a reject; reject after an accept | nothing (409) | nothing |

The store sees an order only after its stock was confirmed: an order still `CONFIRM_SENT`, cancelled for
`STOCK_NOT_CONFIRMED` or rejected with its checkout is in no list and answers 404. Accept and the job never both apply
(opposite deadline conditions, the same row lock). No event tells the customer yet (Q-C).

## The customer's cancel

Until the store accepts, the customer may cancel (BR-ORD-09). Contract: `integration.md` → *REST — order-service, the customer's orders*.

| The order is | order-service | To inventory |
|---|---|---|
| `PLACED`, stock confirmed (also after the deadline, until the job ran) | `CANCELLED`, slot back | `ReleaseStockReservation{restock: true, reason: CUSTOMER_CANCELLED}` |
| `PLACED`, confirm not answered yet | `CANCELLED`, slot back; the stock state stays `CONFIRM_SENT` | nothing now: a release could overtake the confirm. The same release follows when inventory answers, confirmed or failed |
| `CANCELLED` already | nothing (answered as done) | nothing |
| `ACCEPTED` or further, or `REJECTED` | nothing (409) | nothing |
| not placed yet, or another customer's | nothing (404) | nothing |

Cancel, accept, reject, the deadline job and inventory's reply all lock the order row, so the first one wins and the others see its result. The store never sees an
order that was cancelled before its stock was confirmed; one it had in its list leaves the list. The store is not told otherwise (Q-C).

## One outcome per checkout key

The `checkouts` row is unique on `(cart_id, cart_version)`. Whoever inserts it first decides the outcome.

| Case | order-service | Reply |
|---|---|---|
| Key exists as `EXPIRED`, any content | nothing new | `CheckoutRejected{EXPIRED}`: unlocks a cart that missed the answer of `by-key/expire`; any other ignores it |
| Key exists, same content | nothing new | the stored outcome again (nothing while `PENDING`) |
| Key exists, different content | nothing | `CheckoutRejected{CONTENT_MISMATCH}` (not an outcome for the cart) |
| No key, `requestedAt` too old | insert `STALE` | `CheckoutRejected{STALE}` |
| No key | insert `PENDING`, place | `CheckoutPlaced` or `CheckoutRejected` with reasons |
| cart calls `by-key/expire` (11 min after `requestedAt`), no key | insert `EXPIRED` | `EXPIRED` → cart `ACTIVE` (version + 1) |
| cart calls `by-key/expire`, key exists | nothing | the stored outcome: `PLACED` → `CHECKED_OUT`; `REJECTED` / `STALE` / `EXPIRED` → `ACTIVE`; `PENDING` → the cart asks again later |
| cart calls `by-key/expire` while a placement holds the key for over 2 s | nothing | 503 → the cart asks again later |

Placement and expiry insert under the same unique key (`INSERT … ON CONFLICT DO NOTHING`; the loser writes nothing and re-reads the row), so they never both succeed (ADR 0007). The cart ignores `CONTENT_MISMATCH` and alerts.

## Rejections and timeouts

- Any store or line fails a check (merchant suspended, store not `ACTIVE` or closed, daily cap, SKU, currency, fee
  changed, no delivery there, stores-service unavailable) → nothing is reserved; `CheckoutRejected` with a reason per store or line.
- Once every store has answered its reserve (D3), any `StockReservationRejected` → every order of the checkout is
  rejected and every reservation released (all-or-nothing, BR-ORD-14); daily-cap slots are freed; one
  `CheckoutRejected` lists every reason (inventory's line reasons with store and SKU; `STALE_COMMAND` →
  `RESERVE_TIMEOUT`, `ORDER_CLOSED` → `RESERVE_FAILED`).
- No `ConfirmStockReservation` reply → re-sent from 150 s with a doubling interval up to 10 minutes, never cancelled
  for silence (BR-ORD-16); a `ReleaseStockReservation` without a reply is re-sent the same way. ERROR and alert metric
  from attempt 3. `StockReservationConfirmationFailed` → the order is cancelled (`STOCK_NOT_CONFIRMED`, D5), its slot
  given back and its stock released, only while its saga state is `CONFIRM_SENT`; the checkout stays `PLACED`.
- No reserve reply within 150 s → the checkout is rejected; each store without a reply gets `RESERVE_TIMEOUT`, and its
  order is released too (inventory applies a release that arrives before the reserve). The timeout job waits 150 s
  after order-service starts, so replies queued while it was down are read first.
- No reply to the cart → re-send `PlaceCheckout` at 1, 2, 4 minutes (same `requestedAt`), then the synchronous, idempotent `by-key/expire` 11 minutes after `requestedAt`, again every minute and from 15 minutes on every 5. Only an outcome opens the cart, never time alone.

## Order stock state (order-service, `orders.stock_state`)

```mermaid
stateDiagram-v2
    [*] --> RESERVE_SENT: placement (ReserveStock)
    RESERVE_SENT --> RESERVED: StockReserved
    RESERVE_SENT --> RESERVE_REJECTED: StockReservationRejected
    RESERVE_SENT --> RELEASE_SENT: reserve deadline (checkout rejected)
    RESERVED --> CONFIRM_SENT: every order reserved (PLACED, ConfirmStockReservation)
    RESERVED --> RELEASE_SENT: another store refused, or the reserve deadline (checkout rejected)
    CONFIRM_SENT --> CONFIRMED: StockReservationConfirmed
    CONFIRM_SENT --> RELEASE_SENT: StockReservationConfirmationFailed (order CANCELLED), or any answer for an order the customer had cancelled
    CONFIRMED --> RELEASE_SENT: store reject or accept deadline (order REJECTED), customer cancel (order CANCELLED)
    RELEASE_SENT --> RELEASED: StockReservationReleased
```

- Each reply moves an order only **out of** the state its command put it in; a repeated, late or re-published reply
  finds the order elsewhere and changes nothing (ADR 0006 obligation 4, deduplication by state, never by
  `causationId`). A reply for another merchant's or store's order, or with lines that are not the order's, goes to its
  DLT and writes nothing.
- Entering `CONFIRM_SENT` or `RELEASE_SENT` sets the re-send due time (now + 150 s, attempts 0; a CHECK makes it
  required); `CONFIRMED` and `RELEASED` clear it.
- Three jobs, every 10 s after the previous run, `SELECT … FOR UPDATE SKIP LOCKED` so instances split the rows: the
  **reserve timeout** (one PENDING checkout per transaction, ≤ 50 per run), the **re-send** (≤ 50 open Confirm or
  Release per batch) and the **accept deadline** (one overdue order per transaction, ≤ 50 per run, no startup wait). A
  row that fails is skipped for the run and tried again later; such a checkout stays `PENDING` until fixed and shows on
  the oldest-PENDING metric, such an order stays waiting and shows on the oldest-overdue metric.
- Locks, in every transaction: `checkouts` → `orders` (id order) → `store_day_counters` (store id order). A store
  decision and a customer's cancel take one order row and at most one counter, never the checkout.
