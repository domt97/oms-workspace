# ADR 0011 — The cart lives in cart-service, without the real checkout at first

Status: Accepted (2026-12-25; decisions K1–K5 confirmed by the product owner). Part A is built (steps 1 to 8 of the *Rollout*);
part B is not.
Builds on ADR 0007 (checkout placement) and ADR 0010 (customer accounts), and changes one line of ADR 0010 (K3). Rules:
BR-CRT-01..09, BR-USR-02, 18, BR-CAT-04. Flow: `flows/cart.md`. Contract: `integration.md`, *REST — cart-service*.

## Context
The shopper's cart is kept in one browser: it is gone on another device, and its checks run in the page. BR-CRT-01..06 ask for a
cart on the server. The real checkout behind it still waits for the go-live gate D1 (ADR 0007): the expire call, cancel,
delivery quotes, the customer's order view and the confirmed email are not built. The cart itself needs none of them.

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
that way; only the housekeeping works across customers, and no merchant can read a cart.

**One live cart per customer**, by a partial unique index, not by a check in code. A cart is `ACTIVE`, later
`CHECKING_OUT` and `CHECKED_OUT` (part B), or `ABANDONED`. Its version rises with every change; cart id + version is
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

**Part B** follows with gate D1. Decided for it (2026-12-25): a changed price is confirmed again and an
unknown one stops the order (BR-CRT-08), each item can carry a note (BR-CRT-09), and delivery must work before real
orders open (ADR 0007, D1). The note comes with part B, not earlier: before that no store would read it.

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
