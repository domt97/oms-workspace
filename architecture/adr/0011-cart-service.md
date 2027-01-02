# ADR 0011 — The cart lives in cart-service, without the real checkout at first

Status: Accepted (2026-12-25; decisions K1–K5 confirmed by the product owner). Part A is built (steps 1 to 8 of the *Rollout*);
of part B (*Part B*) M1 and M2 are built, switched off; M3 to M7 are not. Amended 2027-01-02: M3 includes the store's cancel.
Builds on ADR 0007 (checkout placement) and ADR 0010 (customer accounts), and changes one line of ADR 0010 (K3). Rules:
BR-CRT-01..09, BR-USR-02, 18, BR-CAT-04. Flow: `flows/cart.md`. Contract: `integration.md`, *REST — cart-service*.

## Context
The shopper's cart is kept in one browser: it is gone on another device, and its checks run in the page. BR-CRT-01..06 ask for a
cart on the server. The real checkout behind it still waits for the go-live gate D1 (ADR 0007): when this was decided, cancel,
the booking of the delivery, the customer's order view and the confirmed email were not built. The cart itself needs none of them.

## Decision
**Decisions of the product owner.**

| | Decision | Not chosen |
|---|---|---|
| K1 | A cart holds at most 100 different items (BR-CRT-07) | 1,000, what 10 stores × 100 lines allow; 50 |
| K2 | Changing the cart or opening the cart page counts as activity. After 7 days without it the cart is closed; the shopper finds an empty cart and is told why (BR-CRT-05) | only changes count; offering the old items back (possible later) |
| K3 | Signing in is enough to use the cart; no profile is needed (BR-USR-02) | a profile to add an item, or at checkout |
| K4 | Deleting the profile also deletes the cart, through an event, built with the real checkout. Until then the delete dialog says that the cart stays (BR-USR-18) | the cart stays until its 7 days end; a direct call |
| K5 | A cart still in a browser is dropped when oms-web moves to the server cart | copying it at the next sign-in |

**Two parts.** *Part A* is the server cart: lines, current prices, stock and store status. The checkout page stays a
labelled demo. Part A sends and reads no Kafka message and stores no name, phone or address, so `PlaceCheckout` stays
off. *Part B* is the real checkout of ADR 0007 behind gate D1. The checkout endpoint is never opened before D1:
commands sent while order-service's listener is off would wait in the topic and be answered `STALE` later.

**A new service, cart-service** (port 8108, management port 9108, database `cart`). Customer data belongs to the platform
(system rule 4): every statement of a request filters by the `customer_id` taken from the token, or by the id of a cart read
that way; only the jobs work across customers, order-service's replies name customer, cart and version, and no merchant can read a cart.

**One live cart per customer**, by a partial unique index, not by a check in code. A cart is `ACTIVE`,
`CHECKING_OUT` or `CHECKED_OUT` (part B; only a checkout sets `CHECKING_OUT`), or `ABANDONED`. Its version rises with every change; cart id + version is
the checkout key (BR-ORD-05). Reading never creates a cart.

**Facts are read, not copied.** A cart line keeps merchant, store, product, SKU and quantity. The store's name and the item's names, photo and price from
the time of adding are kept too, only to show the line when stores-service does not answer or the item is no longer on
sale, and to flag a changed price. Everything else is read when the cart is opened, with one call to stores-service and
one to inventory-service whatever the size of the cart. A copy kept up to date by events was not chosen:
`ProductUpdated` carries no store status or opening hours, and stock changes too often.

**Unknown is not "sold out".** A service that does not answer in time makes the fact unknown: shown as such, never as sold out, and
not blocking; only an unknown price stops an order in part B (BR-CRT-08). order-service makes the final check at placement
(BR-ORD-02). Only adding an item needs stores-service, because
an item it does not know must not enter a cart.

**The two reads are new internal batch endpoints.** `order-quote` answers one store per call and has no photo; the
storefront's reads are anonymous and end with the public catalog (open question 34).

**Each internal endpoint names its own callers.** One list per service for all of `/internal` is too wide: adding
cart-service to it would also open `order-quote` and inventory's create endpoint. stores-service and
inventory-service have one list per path, and a path without a list is refused.

**Cart reads must never hold up stock commands.** inventory-service's listeners share one connection pool with its REST
calls. The new read takes one of a few permits per instance before it asks for a connection, and answers 503 when
none is free; the cart then shows the stock as unknown. stores-service limits its read in the same way, for its
sellers and the order quote. Both run 4 reads at once per instance, and one more waits at most 200 ms. inventory-service's pool
grew from 10 to 14 connections for it, so that its listeners, the sellers and the health check keep what they had. A separate pool for cart reads
was not chosen: a second data source for the same bound.

**Adding is safe to repeat** (`Idempotency-Key`, kept 24 hours), because "add" is not idempotent by itself. Every other
write sets a value or removes, so a repeat changes nothing.

**The 7 days are checked on every call**, not only by a job. Each cart call, a checkout included, treats an
overdue cart as closed, and all but the summary also close it. The job only closes the carts nobody opens: batches of 500, `FOR UPDATE SKIP LOCKED`, so several
instances share the work and no lock is needed around the job. It never touches `CHECKING_OUT`. Closed carts are deleted after
30 days.

**The service-token client moves to oms-core** (1.4.0) because a second service needs it, as a plain class that a
service creates itself: every service that uses oms-core scans `com.dotran.oms`, so a component with required settings would stop the others
from starting. order-service keeps its own copy until its next change there.
New in it is `retry-pause`: how long nobody asks Keycloak again after a failed fetch while no token is held (default 0, as
in order-service). cart-service fetches on page views, so it uses 5 s, and `call-timeout` 1 s: its calls have 1.5 s, which
leaves 0.5 s for the call itself.

## Rollout
Each step can be deployed alone. Steps 2 to 5 do not depend on each other.
1. oms-workspace: this ADR, the rules, the contracts.
2. oms-core 1.4.0: `CartId`, the service-token client.
3. development: the Keycloak client `cart-service` (audience `oms-internal`); auth-service: the byte-equal copy of the
   realm file its tests use.
4. stores-service: `cart-items` with its permits, a client list per internal path, an index on
   `store_business_hours.store_id`.
5. inventory-service: `availability` with its permits, a client list per internal path.
6. cart-service, not reachable from outside until step 7; then its row, facts and expert agent in oms-workspace.
7. oms-gateway: the route `/v1/cart/**`.
8. oms-web: the server cart replaces the browser's; the demo checkout empties it.

## Part B — the real checkout

The product owner confirmed the milestones and the start with M1 (2026-12-25); each later milestone is confirmed before it starts. The mechanics below are the
technical design. The placement itself is ADR 0007. Contracts:
`integration.md`, *The checkout*. The note (BR-CRT-09) comes with part B, not earlier: before that no store would read it.

**The cart decides what the shopper agreed to.** The page gets a `pricesDigest`, a hash over the cart's version and each line's quantity, price
and currency. The checkout sends it back with cart id and version; cart-service reads the current prices, builds the digest again and
refuses when they differ (BR-CRT-08). One value covers what one page showed, so a version and prices of two different page loads never pass
together. Prices, store status and stock are read before the transaction, never while a database connection is held; a flagged line that blocks refuses
the checkout (BR-CRT-03), unknown stock does not.

**One checkout per cart version.** One transaction locks the cart row, checks status and version, sets `CHECKING_OUT`, stores the checkout
under (cart, version) and writes `PlaceCheckout` to the outbox. Pressing twice, or in two tabs, gives the state of the first request, and
the answer says that it is an earlier one. Other delivery data never replace what was sent: they are refused while the checkout runs, and ignored once it is
decided, so the page must tell the shopper that the first request counts.

**A cart being ordered cannot change.** Every other write is refused with 409 `CHECKOUT_IN_PROGRESS` (only the repeat of an add that worked is answered as usual), reading still works, and the 7 days do not
apply. A unique index (`uk_carts_open`) allows one cart per customer that is `ACTIVE` or `CHECKING_OUT`, so no second cart can start meanwhile. Only a final outcome
ends the lock (ADR 0007): `CheckoutPlaced`, a `CheckoutRejected` **with a `checkoutId`** (`CONTENT_MISMATCH` has none), or the answer of
`by-key/expire`. A rejected cart opens again with version + 1 and a new activity time.

**The address stays in cart-service only while it is needed.** The command must be sent again unchanged, so its content is stored with the
checkout, and removed in the transaction that applies the final outcome; a CHECK enforces that. While it is there, a repeated
request is compared with it; a decided checkout answers with its state whatever is sent, so nothing derived from the address is kept. The outcome
(orders, reasons) stays 30 days, like closed carts.

**Switches.** One flag opens cart-service's checkout, another one order-service's delivery quotes: oms-gateway already routes both paths. The reply
consumers and the re-send job always run, so closing the checkout never leaves a cart locked; cart-service does not start with its checkout on and one of them off. On: connectors, order-service's listener,
quotes, cart, web (`VITE_REAL_CHECKOUT`, set when oms-web is built). Off: cart first, then the quotes, then the listener once no cart is `CHECKING_OUT`. The web stays on:
its checkout then says that ordering is not open, and customers can still see and cancel their orders; without the switch they would get the demo page instead.

| Milestone | Content | It shows |
|---|---|---|
| M1 | The checkout between cart-, order- and stores-service (steps below) | a cart becomes one order per store, and the stores can accept them |
| M2 | order-service: the customer's orders, cancel before `ACCEPTED`. oms-web: real form, notes, outcome, orders | the shopper does it in the browser |
| M3 | "Preparing" and "Ready", the store lists that show these and cancelled orders, the booking with the mock partner and its events, the store's cancel until the pick-up, the Seller Centre's actions | an order reaches `DELIVERED` |
| M4 | The settlement report (BR-PAY-04) | an order reaches `COMPLETED` |
| M5 | The confirmed email and "forgot password" (ADR 0010, part 2) | a checkout without a confirmed email is refused |
| M6 | customer-service's first event, `CustomerProfileDeleted`; cart-service deletes the cart (K4) | deleting the profile empties the cart |
| M7 | The checks of gate D1, then the switches | real orders are open |

Steps of M1; each can be deployed alone (all are built):
1. oms-core 1.5.0: the client list per internal path (`InternalAccess`), which stores-service and inventory-service still have as copies; order-service is the third that needs it. Also `@CurrentCustomer`.
2. stores-service, with oms-web's form: the store code (BR-STO-01), an item's currency equal to its store's (BR-STO-09,
   a store's currency fixed after creation), a limit on parallel `order-quote` calls.
3. order-service, one PR each: the note, read before cart-service sends it, and `_` in the order number's store code (BR-ORD-10), built; `by-key/expire`, open to
   cart-service only, built; the delivery quotes, off, with their own limit
   on `order-quote` calls (open question 92), built; the fee check at placement, built.
4. cart-service: one migration (`V2`: statuses, note, checkout table, outbox table), the note, the digest and the locked cart; this step writes nothing to the outbox.
   oms-web: the text "Cannot be ordered, please remove it" for `PRICE_INVALID`, deployed before cart-service sends it. Notes are sent only when every
   cart-service instance is on this step: an older one ignores a note without an error.
5. development: the connector `cart-outbox-cdc` for cart-service's outbox, and `max_connections` 200 (open question 92). An environment
   registers the connector after step 4 and before anything is written to the outbox: a row written before the connector's
   slot exists never reaches Kafka.
6. cart-service: the replies, the re-send and expire job (every order-service instance must have `by-key/expire` by then, ADR 0007), and the checkout endpoint, off. It is
   switched on only when every cart-service instance has the replies and the job, and only where the connector of step 5 is registered and its Verify (`development` `docs/connectors.md`) has passed.

## Consequences
- One closed store or one sold-out item blocks the checkout of the whole cart until the shopper removes it, because a
  checkout sends every line (BR-CRT-04). "Save for later" could solve that (open question 92).
- A signed-out visitor has no cart (BR-USR-02).
- No stock number above 5 is sent (BR-CAT-04), but a shopper who changes the quantity until the flag appears can work it out,
  up to 99. The anonymous stock read tells exact numbers anyway until the public catalog exists (open question 34).
- Every cart page adds one request to stores-service and one to inventory-service. inventory's permits limit the harm; the
  load must still be measured (open question 92).
- One more service depends on Keycloak: without a service token the cart shows its lines with unknown prices and stock.
- Until part B a deleted profile leaves the cart in place, at most until its 7 days end.
