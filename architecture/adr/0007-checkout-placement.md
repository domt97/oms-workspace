# ADR 0007 — Checkout placement: PlaceCheckout over Kafka, unlock by tombstone, confirm re-send

Status: Accepted (2026-11-15), amended 2026-11-22 (*Amendments* below), 2026-11-29 (D1 gate, ADR 0008), 2026-12-24 (D1 gate, ADR 0010), 2026-12-25 (D1 gate: delivery; a price check and item notes), 2026-12-26 (one quote per fee shown), 2027-01-01 (the customer's cancel), and 2027-01-02 (D1 gate: the store's cancel; the steps after `ACCEPTED`). Built in order-service: intake (pre-reserve
checks, stored rejections) and placement with the stock saga, the reserve timeout and the confirm/release re-send, and
the store's accept/reject with its deadline job, `by-key/expire`, the delivery quotes (off) and the fee check at placement, the customer's orders and their cancel. Built in cart-service (ADR 0011, part B): the endpoint that starts a checkout (off), the replies and the job that re-sends and expires. Not built: the steps after `ACCEPTED`, the store's cancel,
delivery (Cart + Order MVP, roadmap phase 1). Rules: BR-CRT-01..09, BR-ORD-01..17, BR-STO-04/05/07/08, BR-FUL-01..03, BR-PRC-01/03, BR-PAY-01/03/04,
BR-MER-05. Flow: `flows/checkout-placement.md`; stock side: ADR 0006 and `flows/order-stock-reservation.md`.

## Context
A checkout spans two new services and inventory. cart-service locks the cart and asks order-service to place it;
order-service re-validates and re-prices everything, creates one order per store and runs the stock saga of ADR 0006.
The outcome is asynchronous in any case: inventory answers the reserve and confirm commands with events.

Two failure modes drive this design:
- a placement whose reply is lost or late must never leave the cart locked for ever, **and** unlocking must never let a
  late placement create orders for a cart the customer can edit again (that would duplicate orders on the next checkout);
- a confirm without a reply must not leave an order stuck, and must not cancel an order whose
  stock inventory did confirm.

Alternatives considered: a synchronous `POST` from cart to order for the placement (simpler to follow, but locking the
cart and sending are then not one transaction, and the outcome must still be polled); unlocking a stuck cart after a
fixed wait (relies on clocks and transaction durations, which nothing bounds — rejected in review); an `ExpireCheckout`
command instead of the synchronous expire call (a second asynchronous loop for a call that needs an answer).

System rule 2 said "cross-service writes go through events". The product owner clarified (2026-11-15) that sync or
async is chosen per case; the rule now reads: state changes that must happen together with a local commit go through
the outbox, and a synchronous call is allowed when it is idempotent, retried and safe to lose.

## Decision
**Transport (system rules 2, 8).**
- `PlaceCheckout` is a **command** written by cart-service through its outbox in the same transaction that sets the cart
  `CHECKING_OUT` (topic `PlaceCheckout`, key `cartId`). order-service consumes it (group `order-place-checkout`).
- The replies `CheckoutPlaced` and `CheckoutRejected` are events from order-service's outbox (key `cartId`, with
  `causationId` = the command's `eventId`). cart-service applies a reply only with
  `WHERE id = :cartId AND version = :cartVersion AND status = 'CHECKING_OUT'`, so a late reply after an unlock is a no-op.
- Schemas: `contracts/events/PlaceCheckout`, `CheckoutPlaced`, `CheckoutRejected`. The command carries no prices;
  order-service reads store state and SKU prices from stores-service (internal `order-quote`, synchronous, before its
  transaction, with `X-Request-Id` from oms-core 1.2.0's `RequestIdClientConfig`).

**One outcome per checkout key (BR-ORD-05).** order-service keeps one `checkouts` row per key, `UNIQUE (cart_id,
cart_version)`, with a content hash and a status. The hash covers `customerId`, `delivery` and `stores` (normalised:
stores and lines sorted by id), never `eventId`, `occurredAt` or `requestedAt`, so a re-send of the same command matches.
Every path that decides the outcome **inserts or finds that row**:
- *placement:* the handler first reads the key. Same hash → re-publish the stored outcome (nothing while `PENDING`).
  Different hash → `CheckoutRejected{CONTENT_MISMATCH}`; the stored checkout is untouched (an `EXPIRED` row is answered before the hash
  is compared, see *Amendments*). No row → if `requestedAt`
  is older than **10 minutes** (shorter than the 15-minute hold, BR-INV-02), insert the row as `STALE`
  (`ON CONFLICT DO NOTHING`; on 0 rows re-read it) and reply with the stored outcome; otherwise run the stores-service calls (outside any transaction).
  **A pre-reserve rejection is stored too** (decided 2026-11-16): any failed check inserts the row as `REJECTED` with its
  reasons, in the same transaction as its `CheckoutRejected` (`ON CONFLICT DO NOTHING`; on 0 rows re-read it), so a
  later copy never re-runs the checks and places what the customer already saw rejected. If every check passes, open the placement
  transaction, whose **first statement** is `INSERT … ON CONFLICT DO NOTHING` of the `PENDING` row. If that insert
  affects 0 rows (another copy or an expiry won), the transaction writes nothing else and rolls back; the handler
  re-reads the row and answers as for an existing key. Only the winner writes the orders and the `ReserveStock` commands,
  in that same transaction.
- *unlock:* cart-service never unlocks on a timer alone. It re-sends the command at 1, 2 and 4 minutes (same
  `requestedAt`); **11 minutes** after `requestedAt` (past the 10-minute STALE window) its job calls order-service's
  internal, idempotent `POST /internal/v1/order/customers/{customerId}/checkouts/by-key/expire` with `cartId` and
  `cartVersion`. order-service runs the same `INSERT … ON CONFLICT DO NOTHING`, this time as `EXPIRED` with the path's
  `customerId`; on 0 rows it re-reads the row, and a row of another customer answers 404. It answers the stored outcome, and cart-service applies **any final outcome**: `PLACED` →
  `CHECKED_OUT`; `REJECTED`, `STALE` or `EXPIRED` → `ACTIVE` (version + 1). `PENDING`, an error or a timeout never
  unlock: the job asks again (every minute, then every 5 minutes) and alerts after 15 minutes.
- Because placement and expiry both insert under the same unique key, **exactly one of them wins**, whatever the clocks
  or transaction durations. A copy of the command that arrives later finds the `EXPIRED` or `STALE` row and only
  re-publishes it; the cart ignores it (its version has moved on), unless it missed the expire answer: then this reply unlocks it.
- cart-service **ignores `CONTENT_MISMATCH`** (it is not an outcome of its checkout) and alerts; the real outcome
  arrives by its own reply or through `by-key/expire`.
- The insert runs with `SET LOCAL lock_timeout` and `statement_timeout`.
- The synchronous `by-key/expire` call is allowed by system rule 2: it is idempotent, the caller retries it, and losing
  it leaves both sides consistent (the cart stays locked and asks again). Delivering `PlaceCheckout` must go together with
  the cart's commit, so that one goes through the outbox.

**Counters.** One row per `(store_id, local_date)`, taken in `store_id` order. `local_date` is the store's local day
(BR-STO-03 time zone) **at placement**; it is stored on the order and every later step uses that stored date, never the
clock:
- *daily-cap slot* (BR-STO-07), in the placement transaction: `INSERT … (placed_count) VALUES (1) ON CONFLICT (store_id,
  local_date) DO UPDATE SET placed_count = placed_count + 1 WHERE :max IS NULL OR placed_count < :max RETURNING …`;
  no row returned → `DAILY_CAP_REACHED`. The first order of a day creates the row.
- *order number* (BR-ORD-10), in the transaction that sets the order `PLACED`: `UPDATE … SET last_seq = last_seq + 1
  WHERE store_id = :storeId AND local_date = :orderLocalDate RETURNING last_seq` (the row exists: the cap upsert of the
  same order created it). 0 rows is an error, never skipped. Rejected checkouts use no numbers, and `{yyMMdd}` is the
  stored `local_date`, so an order placed at 23:59 and `PLACED` after midnight keeps its placement day.
- a rejected or cancelled order gives its slot back on its stored `local_date`, with a guarded decrement **in the same
  transaction as its guarded status change**, so a redelivery cannot give a slot back twice.

**Stock confirm (Q42, BR-ORD-16).** After every order of a checkout is reserved, order-service sets
them `PLACED` and sends `ConfirmStockReservation` (saga state `CONFIRM_SENT`). The reserve itself times out after
**150 s** without a reply (above inventory's ≈ 105 s retry window for one command) → the checkout is rejected
(`RESERVE_TIMEOUT`). With no confirm reply after 150 s, order-service **re-sends** the confirm (new `eventId`; inventory
decides from its order header, ADR 0006), doubling the interval up to 10 minutes with no limit and alerting from the
third re-send (see *Amendments*). It never cancels because a reply is missing. Obligation 3 of ADR 0006 is met by the **first** reply to
any copy: inventory's header makes later copies change no stock. A `StockReservationConfirmationFailed` cancels and
releases the order **only while its saga state is `CONFIRM_SENT`**; a failure for a copy of a saga already confirmed or
released changes nothing. A customer's cancel that arrives while a confirm is in flight sends nothing: the order becomes
`CANCELLED` and stays `CONFIRM_SENT`. The first reply to the confirm, whichever it is, then moves it to `RELEASE_SENT` and
sends the release. A cancel after the reply sends the release itself. Both lock the order row, so exactly one of
them sends it, and a repeated cancel or reply sends nothing more. A duplicate release would still be harmless: inventory answers it from
its order header (ADR 0006). The store sees the order only after `StockReservationConfirmed`.

**Amendments (2026-11-22, placement built; decisions D1–D8 confirmed by the product owner 2026-11-21).**
- *Complete reasons (D3):* a checkout is decided only when every order has a reserve reply or its 150 s deadline has
  passed; then all RESERVED → placed, anything else → rejected with every reason. At the deadline every order still
  waiting for its reserve is released too (inventory applies a release before the reserve, ADR 0006).
- *Re-send:* the release is re-sent like the confirm (150 s doubling to 10 min, never given up); ERROR and the alert
  metric from the **third** attempt. A reply counts by the order's state, not by which copy it answers (ADR 0006
  obligation 4 as amended). A `StockReservationConfirmationFailed` cancels the order with reason `STOCK_NOT_CONFIRMED`
  (D5); the checkout stays `PLACED`.
- *Counters:* "`store_id` order" is Postgres's uuid order, which is the order of the uuid's text form (not Java's
  `UUID.compareTo`). A cap ≤ 0 means no slot (D6); the day is the order quote's `localDate` (D8).
- *Customer cancel (2027-01-01):* the pair `CANCELLED` + `CONFIRM_SENT` says that a release is owed, so no extra column is
  needed. `decided_at` stays null: it is the store's decision; `cancelled_at` and `cancel_reason` are the order's own. The
  daily slot goes back with the cancel, not with the later reply. No Release is ever sent while an order is `CONFIRM_SENT`.
- *Not yet:* `PlaceCheckout` stays off until
  the customer's cancel (built), delivery quotes with the check at placement (built), `by-key/expire` (built), cart-service (built, its checkout off) and ADR 0008's rollout up to its step 10 (store staff
  sign-in, scoped inventory paths) are built (D1). Since 2026-12-24 the gate also needs customer accounts and the
  confirmed email (ADR 0010, parts 1 and 2). Since 2026-12-25 an order must also be able to reach
  `DELIVERED` first (Q44): the store's actions for `PREPARING` and `READY`, the booking with the mock partner and its
  status callbacks (BR-FUL-03), and the reconciliation of the collected cash (BR-PAY-04). Since 2027-01-02
  the gate also needs the store's cancel of an accepted order until the pick-up (BR-ORD-09). The customer's view of their
  orders, with the store's decision, is part of the gate too (built, its pages in oms-web too, switched off: ADR 0011). cart-service is built in two
  parts: the cart first, its checkout behind this gate (ADR 0011).
- *Price check (decided 2026-12-25):* cart-service refuses a checkout while a price differs from the one shown or cannot be read
  (BR-CRT-08).
- *Item note (decided 2026-12-25):* each line of `PlaceCheckout` may carry the shopper's note, kept on the order line (BR-CRT-09).
  order-service reads and stores it and returns it to the store's staff; cart-service sends it (its checkout is off). The note is part of the content hash, only when
  there is one, so a command without notes keeps the hash it had before; changing a note must raise the cart version, otherwise
  the same key with another note is answered `CONTENT_MISMATCH` (BR-ORD-05). An order-service instance older than this ignores the note
  without an error and cannot number an order of a store whose code has `_` (BR-STO-01). So `PlaceCheckout` is switched on, and notes are
  sent, only when **every** instance is on it (migration `V8`); a rollback below that needs the listener off and no `PENDING` checkout left.
- *Expired checkouts (decided 2026-12-25, built; called by cart-service's job):* a `PlaceCheckout` whose key is `EXPIRED` is answered with that outcome **before** the
  content hash is compared. `by-key/expire` knows only the key, so such a row has no content hash and no `causation_id`; compared first,
  every late copy would be answered `CONTENT_MISMATCH` and raise a false alert. All other rows keep both (a CHECK, migration `V9`).
  Expiry does not check how old the checkout is: called too early, it only ends that checkout. It waits at most 2 s for a placement that holds the
  key, then answers 503 and has written nothing. An order-service instance older than this cannot read an `EXPIRED` row: the command for that key ends in
  `PlaceCheckout.DLT`. So cart-service with its job is deployed only when **every** instance is on it; a rollback below that needs the job off first (`CHECKOUT_JOB_ENABLED=false`), and no
  `PlaceCheckout` still to come for an expired key.
- *Delivery quotes (decided 2026-12-25, refined 2026-12-26; built, off):* a quote belongs to one customer, merchant and store and counts for 24 hours. It is stored without the address it was asked for:
  one row means "this customer was shown this fee". Asking again with an unchanged fee keeps the row and its id and starts the 24 hours again, so a second tab or a reload
  neither invalidates a shown fee nor adds a row; another fee is another row. The mock partner charges a flat 25,000 VND per order (decided 2026-12-26), a setting.
  Without the profile `mock-delivery` there is no partner, and order-service does not start with the quotes or the `PlaceCheckout` listener switched on.
- *The fee check (built):* at placement order-service asks
  the partner again for the real address, within the 20 s it has for all stores, and compares. The order is placed only with exactly the shown fee, so a lower one is refused too; it keeps
  the fee and the store's name of that moment (migration `V11`; both null on older orders). A partner that does not deliver there, or names a fee in another currency than the store's → `DELIVERY_UNAVAILABLE`; a store for which no time is left of the 20 s → `STORE_UNAVAILABLE`. A quote that is unknown, gone, or of another customer or store is never trusted: the shown fee
  is then not known, so the checkout is rejected with `DELIVERY_FEE_CHANGED` and the current fee, and the client reads the cart again and asks for new quotes. After more than
  24 hours on one page the shopper therefore confirms once more, also when the fee is the same. An order-service instance older than this places orders without looking at the fee:
  `PlaceCheckout` and the quotes are switched on only when **every** instance is on it (migration `V11`), and off before a rollback below it. The partner interface has no answer for "try again later" yet: a real
  partner needs one, because a refusal is stored for good.
- *Startup:* the reserve-timeout job does nothing for 150 s after the service starts, so replies queued while it was
  down are read first.

**Store accept and reject (built; decisions Q-A..Q-H in `business-rules.md`).**
- *Start:* the confirm reply starts the store's part (BR-ORD-16): with auto-accept (copied onto the order at placement,
  Q-D) the order goes `ACCEPTED` in the same step; otherwise it waits with `accept_due_at` = confirmed + 5 minutes.
  Accept sends nothing to inventory: the stock was confirmed at placement.
- *Decisions:* staff accept (only while `accept_due_at > now`) or reject with a fixed code (BR-ORD-17). A reject, by
  staff or by the deadline job (`ACCEPT_TIMEOUT`), is one guarded change to `REJECTED`, its slot given back and a
  Release with `restock = true` (BR-ORD-09, Q-H) in one transaction; the confirm/release re-send repeats the Release.
  Accept and the job never both apply: they need opposite deadline conditions and both hold the order's row lock.
- *Lock order:* a store decision locks one order row, then at most one counter, and never the checkout; the reply
  handlers lock checkout → orders → counters, so no cycle forms. A checkout has at most one order per store, so a
  transaction touches at most one (store, local day) per store and `store_id` order alone orders its counters.
- *Deadline job:* one order per transaction, SKIP LOCKED, **no startup grace** (Q-G): an order whose confirm reply is
  still queued is `CONFIRM_SENT`, which the job does not read. A failing order is retried on the next run and not
  deferred, since moving its deadline would reopen the window.
- *Not yet:* no `OrderAccepted` / `OrderRejected` event until a consumer needs one (Q-C).

**After `ACCEPTED` (decided 2027-01-02; not built).** Rules: BR-ORD-06, BR-ORD-09, BR-FUL-03.
- *Booking:* the transaction that accepts an order, by staff or automatically, also writes its row in `deliveries` (one per order, with the cash to collect). A job calls the partner outside any
  transaction; the order id is the partner's idempotency key, and a lease keeps two instances from calling at once. An unreachable partner is tried again without an end, a refusal is final. The job also adds the row of an
  order that an older instance accepted without one.
- *The partner's contract:* a booking sent twice is one booking; a cancel of an unknown order is done; a booking that arrives after a cancel of the same order is refused.
- *Reports* (picked up, delivered, failed) are each decided at once under the order's row lock; none is parked. The store's cancel takes the same lock, so either the cancel is first and a later report raises an alert, or the
  pick-up is first and the cancel is refused. The first final report counts, a contradicting one raises an alert. The history names the partner as the actor (`PARTNER`), without a user. The cash reported with "delivered" is always kept, because a driver holds it.
- *The store's cancel:* `CANCELLED`, a Release with the store's `restock`, the daily slot back and the booking cancelled, in one transaction. `decided_at` and `accepted_at` keep their values: the store did accept.
- *A failed delivery:* `DELIVERY_FAILED` and a Release with `restock = false`. Its daily slot stays used (BR-STO-07).
- *Lock order:* checkout → orders → deliveries → counters. The job locks only the delivery row, except when it adds a missing one (the order first, skipping locked ones).

**Timeouts are database rows.** Reserve, confirm, accept (5 minutes, BR-ORD-08), booking retries and checkout expiry
are due-time columns read by `@Scheduled` jobs with `SELECT … FOR UPDATE SKIP LOCKED LIMIT n` and a guarded `UPDATE …
WHERE status = :expected`. These are row locks; N instances split the work. No scheduler service or AWS resource.

**Delivery partner.** A port in order-service; the MVP adapter is a mock partner inside order-service (profile
`mock-delivery`): quotes, booking at `ACCEPTED` (BR-FUL-03), simulated callbacks and a settlement report for the COD
reconciliation (BR-PAY-04).

**Infrastructure.** New databases `cart` and `orders` (created by `development` `docker/postgres/init/01-databases.sh`),
each with `outbox_events` and its own Debezium connector, slot and publication (ADR 0001); each connector is added with
its service, once the service's outbox table exists. The message topics (the three above and, with their contracts, the
order events) are created with partitions by `development` `docker/kafka/create-topics.sh` before the connectors are
registered; dead-letter topics are created by the consuming service (open question 30).

## Consequences
- Correctness of "one outcome per checkout" rests on a unique constraint, not on time: a stuck cart can always be
  unlocked, and a late placement can never produce orders for an unlocked cart.
- order-service has an internal endpoint (`by-key/expire`) that only cart-service may call; internal routes are not
  exposed publicly (`sa-multitenancy-security`).
- A confirm or a release can be re-sent many times; inventory is idempotent for both (ADR 0006). Because no
  release is sent while a confirm has no reply (obligation 3), a release never overtakes a confirm.
- Stuck states are visible only through alerts (carts `CHECKING_OUT`; the saga state `CONFIRM_SENT` and a booking
  without a driver, which are not order statuses of BR-ORD-06); the services need metrics before production.
- cart-service computes the BR-CRT-03 flags when the cart is read (from stores-service and stock status) and refuses
  checkout while a line is flagged; oms-web only displays them. order-service's per-line reasons stay the final check.
