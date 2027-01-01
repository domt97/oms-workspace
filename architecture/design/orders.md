# Orders

`order-service` turns a checkout into one order per store, holds the stock with inventory-service, and lets each store accept or reject. How to
read a function: [README.md](README.md). Decisions: [ADR 0006](../adr/0006-stock-commands-over-kafka.md) (stock commands) and
[ADR 0007](../adr/0007-checkout-placement.md) (placement). The same flow across services, with every reply and timeout:
[checkout-placement.md](../flows/checkout-placement.md).

**State:** built up to "accepted" or "rejected". No order arrives today, because the listener for new checkouts and the delivery fee are switched
off until the launch conditions are met (ADR 0007, gate D1). Cancelling by the store, preparing, delivery and cash are not built.

| Function | Started by | State |
|---|---|---|
| [Show the delivery fee](#show-the-delivery-fee) | A call of a signed-in customer; no page makes it yet | Built, off |
| [Check and place a checkout](#check-and-place-a-checkout) | Message `PlaceCheckout` from cart-service | Built, off |
| [Decide the checkout from the stock replies](#decide-the-checkout-from-the-stock-replies) | Replies of inventory-service | Built |
| [End a checkout whose stock was not answered](#end-a-checkout-whose-stock-was-not-answered) | Job, every 10 s | Built |
| [Open an order for the store](#open-an-order-for-the-store) | Reply `StockReservationConfirmed` | Built |
| [Show the store's orders](#show-the-stores-orders) | The Seller Centre | Built |
| [Accept an order](#accept-an-order) | The Seller Centre | Built |
| [Reject an order](#reject-an-order) | The Seller Centre | Built |
| [Reject an order nobody answered](#reject-an-order-nobody-answered) | Job, every 10 s | Built |
| [Show the customer's orders](#show-the-customers-orders) | A call of a signed-in customer; no page makes it yet | Built, no page |
| [Cancel an order](#cancel-an-order) | A call of a signed-in customer; no page makes it yet | Built, no page |
| [Repeat a stock command](#repeat-a-stock-command) | Job, every 10 s | Built |
| [Answer or end a checkout for the cart](#answer-or-end-a-checkout-for-the-cart) | cart-service | Built |
| [Know who may act for a store](#know-who-may-act-for-a-store) | Message `MerchantMemberChanged` from stores-service | Built |
| [Delete old delivery quotes](#delete-old-delivery-quotes) | Job, every hour | Built |

## The parts

```mermaid
flowchart LR
    web[oms-web] --> gw[oms-gateway]
    gw -->|store orders, customer's orders, delivery fee| order[order-service]
    cart[cart-service] -->|PlaceCheckout| order
    order -->|CheckoutPlaced, CheckoutRejected| cart
    cart -->|by-key/expire| order
    order -->|order-quote| stores[stores-service]
    stores -->|MerchantMemberChanged| order
    order -->|delivery fee| partner[delivery partner, simulated]
    order -->|ReserveStock and the other commands| inventory[inventory-service]
    inventory -->|StockReserved and the other replies| order
    order --- db[(database orders)]
```

Names with a capital letter are Kafka messages; the others are HTTP calls. A message is inserted into the table `outbox_events` and
deleted again in the same transaction as the change it tells about. Debezium reads the insert from the database's log and sends it to Kafka
([ADR 0001](../adr/0001-outbox-with-debezium.md)).

## The data

| Table | One row is | What keeps it correct |
|---|---|---|
| `checkouts` | The outcome of one press on "Place order" | Unique `(cart_id, cart_version)`: one outcome per cart version |
| `orders` | One store's order: both states, amounts, a copy of the address, the times of the decision | Unique `(checkout_id, store_id)` and `(store_id, order_number)`; checks per state, for example: an accepted order has a time of acceptance |
| `order_lines` | One item: name, price and note as they were at placement | Unique SKU per order; quantity 1 to 99 |
| `order_transitions` | One change of an order's status: who, why, when | Only added to; a staff decision names the user |
| `store_day_counters` | One store on one local day: how many orders, last number | Primary key `(store_id, local_date)`; the count never goes below 0 |
| `delivery_quotes` | "This customer was shown this fee for this store". No address | Unique `(customer_id, store_id, fee, currency)` |
| `store_access` | One member of a merchant, copied from stores-service | One row per member with a version; an older copy never wins |
| `outbox_events` | One message to send. Always empty, see above | A row belongs either to a merchant or to a customer, never both |

An order has **two states**: `status` is what people see (`PLACED`, `ACCEPTED`), and `stock_state` is how far the talk with inventory-service has come
(`RESERVE_SENT`, `CONFIRMED`). The diagram of `stock_state` is in [checkout-placement.md](../flows/checkout-placement.md).

## Rules every function follows

- **No remote call inside a transaction.** Prices and fees are asked first; then one short transaction writes.
- **One lock order:** checkout, then its orders by id, then the daily counters by store id. So two transactions never wait for each other in a circle.
- **Everything has an end.** Waiting for a lock: 2 s. One statement: 3 s. A transaction: 5 s or 10 s. A dead network connection: 15 s.
- **A change names the state it starts from.** The `UPDATE` carries the old `status` and `stock_state`; when they no longer match, nothing changes.
- **A copy is recognised by the state, not by its id.** Kafka may deliver twice, and an order that has moved on ignores the second copy.
- **Personal data stays out of logs, error answers and the messages order-service sends** (BR-ORD-15, BR-CRT-09): address, name, phone and the note. The delivery partner
  gets the address, to name a fee. `PlaceCheckout.DLT` keeps the whole message with all of it, so few people may read that topic.

## Show the delivery fee

| | |
|---|---|
| **Business function** | [CHK-02](../requirements/checkout.md); BR-PRC-03 |
| **Started by** | `POST /v1/order/me/delivery-quotes` with the address and 1 to 10 stores; a signed-in customer |
| **Code** | `DeliveryQuoteController` → `QuoteDeliveryService` → `StoresOrderQuoteClient`, `MockDeliveryPartnerClient` → `DeliveryQuoteTransactions` |
| **Steps** | 1. Check the address and the stores.<br>2. Take one of 10 places for requests in progress.<br>3. For each store ask stores-service for its address and currency, then the delivery partner for the fee.<br>4. Save every fee that was found, and answer with its `quoteId`. |
| **Time** | 5 s for all stores together. A store that was not reached in time is answered `STORE_UNAVAILABLE`, the others still get their fee |
| **Transaction** | One for all fees, 5 s, after the last call |
| **At the same moment** | Two requests of one customer save in the same store order, so they cannot block each other in a circle |
| **Repeated** | The same fee keeps its `quoteId` and gets a new time; another fee is a new row |
| **Errors** | 400 `VALIDATION_FAILED`; 401; 503 `CHECKOUT_NOT_OPEN` (switched off), `DELIVERY_QUOTES_BUSY`, `ORDER_BUSY`. Per store: `DELIVERY_UNAVAILABLE` or `STORE_UNAVAILABLE` |
| **Tests** | `QuoteDeliveryServiceTest`, `DeliveryQuoteControllerTest`, `DeliveryQuoteIT` |

The 10 places protect the stores: accept and reject share the same request threads, and an order is lost after 5 minutes without an answer. Only one call at a
time goes to stores-service from here, so that placements find room there.

## Check and place a checkout

| | |
|---|---|
| **Business function** | [CHK-03](../requirements/checkout.md); BR-ORD-01 to BR-ORD-05, BR-ORD-14, BR-STO-07 |
| **Started by** | Kafka message `PlaceCheckout`, key = cart id. The listener is off by default |
| **Code** | `PlaceCheckoutConsumer` → `PlaceCheckoutService` → `PlaceCheckoutValidator`, `QuoteReasonMapper`, `DeliveryFeeCheck`, `PlacementPlanner` → `CheckoutTransactions` |
| **Steps** | 1. Look for a stored outcome of this cart version; if there is one, answer with it.<br>2. Check the content.<br>3. Refuse a request older than 10 minutes (`STALE`).<br>4. Ask stores-service about every store and item, and the partner again for the fee. It must be the fee this customer was shown for this store, at most 24 hours before the press.<br>5. With a problem in step 2, 3 or 4: save `REJECTED` (step 3: `STALE`) with **all** reasons found in that step, and tell the cart. The later steps are left out.<br>6. Without one: save the checkout and its orders as `PENDING`, send one `ReserveStock` per order, and take one place of each store's daily limit. |
| **Time** | 20 s for all calls of step 4. While stores-service is busy, it is asked again every second, because a refusal is final |
| **Transaction** | Step 5: one, 5 s. Step 6: one, 10 s; it writes up to 10 orders with 100 lines each |
| **At the same moment** | Two copies: both try to insert the same key, one wins, the other reads the winner's outcome. Two customers for the last place of a store's day: the counter row is locked, so only one gets it; the other checkout is rolled back and refused with `DAILY_CAP_REACHED` |
| **Repeated** | Same content: the stored outcome is sent again, and nothing while it is still `PENDING`. Other content under the same key, or a key of another customer: `CONTENT_MISMATCH`, nothing is changed. A key that was [ended for the cart](#answer-or-end-a-checkout-for-the-cart) answers `EXPIRED`, whatever the content |
| **Messages sent** | `ReserveStock` per order, or `CheckoutRejected` |
| **When it fails** | A message that nobody could be answered for goes to `PlaceCheckout.DLT`: unreadable, of another type, or without a valid `eventId`, `customerId`, `cartId` or `cartVersion`. Any other broken rule is answered with `INVALID_REQUEST`. A lost database is waited for without limit. Anything else is tried again 6 times, then goes to `PlaceCheckout.DLT` |
| **Tests** | `PlaceCheckoutServiceTest`, `DeliveryFeeCheckTest`, `PlacementPlannerTest`, `CheckoutTransactionIT`, `PlacementTransactionIT`, `StoreDayCounterSqlIT`, `PlaceCheckoutConsumerIT` |

What the message says about a price or a fee is never used as an amount. Prices, names and currency come from stores-service, the fee from the partner. They are
copied onto the order and never read again, so a later change by the seller does not touch it (BR-ORD-03).

*Example: Lan orders from two stores. The coffee store is open, the homeware store closed a minute ago. Step 4 finds `STORE_CLOSED` for the second store, so
step 5 refuses the whole checkout and no stock is held anywhere (BR-ORD-14).*

## Decide the checkout from the stock replies

| | |
|---|---|
| **Business function** | [CHK-03](../requirements/checkout.md), [STK-04](../requirements/stock.md); BR-ORD-10, BR-ORD-14 |
| **Started by** | Kafka messages `StockReserved` and `StockReservationRejected`, one per order |
| **Code** | `StockReplyConsumers` → `StockReplyService` → `StockSagaTransactions.apply` → `CheckoutDecision` |
| **Steps** | 1. Find the order by id, merchant and store.<br>2. Lock the checkout, then all its orders.<br>3. Check that the lines of the reply are those of the order.<br>4. Note the answer on the order.<br>5. If a store has not answered yet: wait.<br>6. If all stock is held: give every order its number, set all to `PLACED`, ask inventory to confirm.<br>7. If one was refused: set all to `REJECTED`, release what is held, give back the daily places. |
| **Transaction** | One per reply, 10 s. The last reply decides the checkout in its own transaction |
| **At the same moment** | Replies of two stores arrive together: the lock on the checkout puts them in a row, so exactly one of them is the last |
| **Repeated** | The order has left `RESERVE_SENT`, so nothing changes |
| **Messages sent** | `ConfirmStockReservation` per order and one `CheckoutPlaced`; or `ReleaseStockReservation` per held order and one `CheckoutRejected` with every reason |
| **When it fails** | A reply for an unknown order or with other lines goes to the reply's `.DLT` topic, and nothing is written |
| **Tests** | `CheckoutDecisionTest`, `StockReplyConsumersIT`, `StockSagaConcurrencyIT` |

The order number is `{store code}-{yyMMdd}-{number of the day}`. The number is taken only here, so refused checkouts leave no gap.

## End a checkout whose stock was not answered

| | |
|---|---|
| **Business function** | [CHK-03](../requirements/checkout.md); BR-ORD-14 |
| **Started by** | `ReserveTimeoutJob`, 10 s after its last run ended |
| **Code** | `ReserveTimeoutService` → `StockSagaTransactions.expireOneDue` |
| **Steps** | 1. Take the oldest checkout that has waited 150 s.<br>2. A store without an answer counts as `RESERVE_TIMEOUT`.<br>3. Refuse the checkout as above. Stores without an answer are released too, in case the stock was held after all. |
| **Transaction** | One per checkout, 10 s; at most 50 per run, and no new one after 5 s |
| **At the same moment** | Two instances: each skips rows the other has locked. A reply at the same moment waits for the lock, then finds the order decided |
| **When it fails** | The checkout is put off by 60 s, and the others go on. It stays `PENDING` until it works, and the gauge for the oldest pending checkout shows it |
| **Messages sent** | `ReleaseStockReservation` per order without a refusal, one `CheckoutRejected` |
| **Tests** | `ReserveTimeoutServiceTest`, `ReserveTimeoutJobIT` |

For 150 s after a start the job does nothing: replies that arrived while the service was down are read first.

## Open an order for the store

| | |
|---|---|
| **Business function** | [ORD-03](../requirements/store-orders.md); BR-ORD-08, BR-ORD-16, BR-STO-05 |
| **Started by** | Kafka messages `StockReservationConfirmed` and `StockReservationConfirmationFailed` |
| **Code** | `StockReplyConsumers` → `StockSagaTransactions` (`confirmed`, `confirmationFailed`) |
| **Steps** | Confirmed, the store accepts by hand: the order becomes visible, and the deadline is now + 5 minutes.<br>Confirmed, the store accepts automatically: `ACCEPTED` at once, with the promised time.<br>Not confirmed: `CANCELLED`, the daily place is given back and the stock released.<br>Cancelled by the customer before this answer came: whatever it says, only the stock is released ([Cancel an order](#cancel-an-order)). |
| **Transaction** | One per reply, 10 s |
| **Repeated** | The order has left `CONFIRM_SENT`, so nothing changes; the deadline does not move |
| **Messages sent** | None when confirmed; `ReleaseStockReservation` when not, and always for an order the customer had cancelled |
| **Tests** | `StockReplyConsumersIT`, `StoreOrderIT`, `CustomerCancelIT` |

Whether a store accepts automatically, and its preparation time, are copied at placement. A change of these settings counts for later checkouts only. The
customer finds the reason `STOCK_NOT_CONFIRMED` on the order; nobody sends a message (Q50).

## Show the store's orders

| | |
|---|---|
| **Business function** | [ORD-01](../requirements/store-orders.md); BR-ORD-17, BR-USR-06 |
| **Started by** | `GET …/orders?status=PLACED`, `ACCEPTED` or `REJECTED`, and `GET …/orders/{orderId}` |
| **Code** | `StoreOrderController` → `StoreOrderQueryService` → `StoreAccessGuard`, `StoreOrderViewPersistenceAdapter` |
| **Steps** | 1. Check that the person may act for this store.<br>2. Read one page: waiting orders by deadline, decided ones with the latest first. |
| **Transaction** | One, read only, 5 s |
| **Paging** | By the last row seen (time and id), not by page number, so new orders do not shift the pages. 1 to 50 per page, 20 by default |
| **Errors** | 400 for a wrong status, page size or cursor; 401; 404 when the person may not act for the store, and for one order also when it does not exist or is not visible yet. An owner who names a store of somebody else gets an empty list |
| **Tests** | `StoreOrderQueryServiceTest`, `StoreOrderControllerTest`, `StoreOrderViewSqlIT`, `StoreOrderTenancyIT` |

The query does not read the columns with name, phone and address at all. Only orders whose stock is confirmed are found.

## Accept an order

| | |
|---|---|
| **Business function** | [ORD-02](../requirements/store-orders.md); BR-ORD-08, BR-ORD-16 |
| **Started by** | `POST …/orders/{orderId}/accept`. Every member who has this store may do it: owner, manager and staff |
| **Code** | `StoreOrderController` → `AcceptOrderService` → `StoreAccessGuard`, `OrderPersistenceAdapter` |
| **Steps** | 1. Check that the person may act for this store.<br>2. Lock the order.<br>3. Check that it still waits and that the deadline has not come.<br>4. Set `ACCEPTED`, the promised time (now + preparation time) and who did it. |
| **Transaction** | One, 5 s |
| **At the same moment** | Accept needs "before the deadline", the automatic rejection "at the deadline or later", and both lock the order. Only one can apply. Of two colleagues, the second waits for the first and then sees its result; after 2 s of waiting the answer is `ORDER_BUSY` |
| **Repeated** | 200 again, nothing changes |
| **Errors** | 404 no such order, not visible yet, or no access: one answer for all three. 409 `ACCEPT_WINDOW_CLOSED`, `ORDER_REJECTED`, `ORDER_NOT_ACCEPTABLE`. 503 `ORDER_BUSY`: nothing was written, try again |
| **Messages sent** | None: the stock was confirmed before, and nobody else is told yet |
| **Tests** | `AcceptOrderServiceTest`, `StoreOrderIT`, `StoreOrderConcurrencyIT`, `StoreOrderTenancyIT` |

## Reject an order

| | |
|---|---|
| **Business function** | [ORD-02](../requirements/store-orders.md); BR-ORD-09, BR-ORD-17 |
| **Started by** | `POST …/orders/{orderId}/reject` with `OUT_OF_STOCK`, `TOO_BUSY`, `STORE_CLOSING` or `OTHER`, by the same people |
| **Code** | `StoreOrderController` → `RejectOrderService` → `OrderDecisionTransactions.reject` |
| **Steps** | 1. Check the reason, then the access.<br>2. Lock the order and check that it still waits.<br>3. Set `REJECTED` with the reason and who did it.<br>4. Give back the place of the day and release the stock. |
| **Transaction** | One, 5 s: the order, the counter and the message together |
| **At the same moment** | After the deadline staff may still reject until the job has done it; the reason of whoever comes first stays |
| **Repeated** | 200 again; the first reason stays |
| **Errors** | 400 unknown reason; 404 as for accept; 409 `ORDER_ACCEPTED`, `ACCEPT_WINDOW_CLOSED` (already rejected automatically), `ORDER_NOT_REJECTABLE`; 503 `ORDER_BUSY` |
| **Messages sent** | `ReleaseStockReservation`; the goods go back on sale, also for `OUT_OF_STOCK` |
| **Tests** | `RejectOrderServiceTest`, `OrderDecisionTransactionsTest`, `StoreOrderIT`, `StoreOrderConcurrencyIT` |

## Reject an order nobody answered

| | |
|---|---|
| **Business function** | [ORD-02](../requirements/store-orders.md); BR-ORD-08 |
| **Started by** | `AcceptDeadlineJob`, 10 s after its last run ended |
| **Code** | `RejectOverdueOrdersService` → `OrderDecisionTransactions.rejectOneOverdue` |
| **Steps** | 1. Take the order that is overdue the longest.<br>2. Reject it like above, with the reason `ACCEPT_TIMEOUT` and the system as the actor. |
| **Transaction** | One per order, 10 s; at most 50 per run, and no new one after 5 s |
| **At the same moment** | Two instances: each skips orders the other has locked |
| **When it fails** | The order is left out for this run and tried again in the next one. Its deadline is not moved, because that would let staff accept again |
| **Messages sent** | `ReleaseStockReservation` |
| **Tests** | `RejectOverdueOrdersServiceTest`, `AcceptDeadlineJobIT` |

So an order is rejected up to about 10 seconds after its deadline, or later when many are due. After an outage there is no extra time: what became overdue is rejected at
once. `ACCEPT_JOB_ENABLED=false` stops the rejections; overdue orders then keep their stock.

## Show the customer's orders

| | |
|---|---|
| **Business function** | [MYO-01, MYO-02](../requirements/customer-orders.md); BR-FUL-02, BR-ORD-16, BR-USR-02 |
| **Started by** | `GET /v1/order/me/orders` and `GET /v1/order/me/orders/{orderId}` |
| **Code** | `CustomerOrderController` → `CustomerOrderQueryService` → `CustomerOrderViewPersistenceAdapter` |
| **Steps** | 1. The customer comes from the token.<br>2. Read one page of this customer's placed orders, the newest first, or one order with its address. |
| **Transaction** | One, read only, 5 s |
| **Paging** | By the last row seen (time of placement and id). 1 to 20 per page, 10 by default |
| **Errors** | 400 for a wrong page size, cursor or id; 401; 403 when the account is not a customer. For one order 404 when it does not exist, is not placed (yet) or belongs to somebody else: one answer for all three |
| **Tests** | `CustomerOrderQueryServiceTest`, `CustomerOrderControllerTest`, `CustomerOrderViewSqlIT` |

The list does not read the columns with name, phone and address. Notes and addresses are never in a log line.

## Cancel an order

| | |
|---|---|
| **Business function** | [MYO-03](../requirements/customer-orders.md); BR-ORD-09 |
| **Started by** | `POST /v1/order/me/orders/{orderId}/cancel` with the customer the page shows in `X-Expected-User` |
| **Code** | `CustomerOrderController` → `CancelOrderService` → `OrderDecisionTransactions.cancel`; after a late stock reply `StockSagaTransactions.releaseCancelled` |
| **Steps** | 1. Check that the page shows the signed-in customer.<br>2. Lock the order, looked up by id and customer.<br>3. Check that the store has not accepted or rejected it.<br>4. Set `CANCELLED` with time and reason, and give back the place of the day.<br>5. Stock confirmed: release it. Confirm not answered yet: send nothing; the answer brings the release. |
| **Transaction** | One, 5 s: the order, the counter and the message together |
| **At the same moment** | The store's accept and reject, the automatic rejection and inventory's reply lock the same order. The first one wins; the customer hears `ORDER_ACCEPTED` or `ORDER_REJECTED`, or the store `ORDER_NOT_ACCEPTABLE` or `ORDER_NOT_REJECTABLE` |
| **Repeated** | 200 again, nothing changes |
| **Errors** | 400 without the header, or when it or the id is not a UUID; 401; 403 when the account is not a customer; 404 as above; 409 `ORDER_ACCEPTED`, `ORDER_REJECTED`, `SIGNED_IN_USER_CHANGED`; 503 `ORDER_BUSY`: nothing was written, try again |
| **Messages sent** | `ReleaseStockReservation`, at once or with the late reply; the goods go back on sale |
| **Tests** | `CancelOrderServiceTest`, `OrderDecisionTransactionsTest`, `CustomerCancelIT` |

Why wait for the reply: a release sent while the confirm is still on its way could be read first, and then the two would contradict each other. The job below repeats the
confirm until it is answered, so the stock always comes back. An order in this state needs the version that knows it: do not go back to an older order-service while one exists.

## Repeat a stock command

| | |
|---|---|
| **Business function** | [STK-04](../requirements/stock.md); BR-ORD-16 |
| **Started by** | `StockCommandResendJob`, 10 s after its last run ended |
| **Code** | `StockCommandResendService` → `StockSagaTransactions.resendDueBatch` |
| **Steps** | 1. Take up to 50 orders whose confirm or release has no reply after 150 s.<br>2. Send the command again.<br>3. Wait twice as long before the next time, at most 10 minutes. |
| **Ends when** | A confirm is answered with `StockReservationConfirmed` or `StockReservationConfirmationFailed` ([Open an order for the store](#open-an-order-for-the-store)). A release is answered with `StockReservationReleased`: `StockReplyConsumers` sets `stock_state` to `RELEASED`, and nothing else changes |
| **Transaction** | One per batch, 10 s. When a batch fails, its orders are tried one by one, so that one bad order does not stop the rest |
| **Repeated** | inventory-service recognises a command it has already done and only answers again |
| **When it fails** | It never gives up and never cancels an order because of silence. From the third attempt on, each one is an error in the log |
| **Messages sent** | `ConfirmStockReservation` or `ReleaseStockReservation` |
| **Tests** | `StockCommandResendServiceTest`, `StockCommandResendJobIT`, `StockReplyConsumersIT` |

## Answer or end a checkout for the cart

| | |
|---|---|
| **Business function** | [CHK-04](../requirements/checkout.md); BR-ORD-05 |
| **Started by** | `POST /internal/v1/order/customers/{customerId}/checkouts/by-key/expire`; only cart-service may call it. It asks 11 minutes after the request when no answer came |
| **Code** | `CheckoutExpiryInternalController` → `ExpireCheckoutService` → `CheckoutTransactions.storeExpired` |
| **Steps** | 1. Look for the outcome of this cart version.<br>2. If there is one: answer with it.<br>3. If there is none: save `EXPIRED`, so that a late `PlaceCheckout` can no longer create orders. |
| **Transaction** | One insert, 5 s |
| **At the same moment** | Placement and expiry insert the same key, so only one wins. Expiry waits up to 2 s for a placement that is being written |
| **Repeated** | The same answer again |
| **Errors** | 400; 401; 403 another service; 404 the cart version belongs to another customer; 503 `ORDER_BUSY` |
| **Messages sent** | None: the answer is the reply |
| **Tests** | `ExpireCheckoutServiceTest`, `CheckoutExpiryInternalControllerTest`, `CheckoutExpiryIT` |

## Know who may act for a store

| | |
|---|---|
| **Business function** | [MER-01, MER-05 and MER-07 to MER-09](../requirements/merchants-and-members.md); BR-USR-03, BR-USR-06 |
| **Started by** | Kafka message `MerchantMemberChanged`, a full copy of one membership |
| **Code** | `MerchantMemberChangedConsumer` → `StoreAccessService` → `store_access`. Read by `StoreAccessGuard` |
| **Steps** | 1. Check the message.<br>2. Save it if its version is newer than the stored one. |
| **Transaction** | One, 5 s |
| **Repeated** | The same or an older version changes nothing. A removed member keeps a row without rights, so that an old message cannot bring the rights back |
| **When it fails** | Lock and time limits are tried again without limit here, because a lost message could be a removal. A message that breaks the contract goes to `MerchantMemberChanged.DLT` |
| **Tests** | `StoreAccessServiceTest`, `MerchantMemberChangedConsumerIT`, `StoreAccessSqlIT`, `StoreAccessGuardConcurrencyIT` |

A change arrives after a short delay. Someone who was just removed can still finish a request that had already passed the check.

## Delete old delivery quotes

| | |
|---|---|
| **Business function** | None of its own; it keeps [CHK-02](../requirements/checkout.md) small |
| **Started by** | `DeliveryQuotePurgeJob`, 1 minute after the start and then every hour |
| **Code** | `PurgeDeliveryQuotesService` → `DeliveryQuoteTransactions.purge` |
| **Steps** | Delete quotes older than 25 hours in batches of 500, for at most 5 s |
| **Transaction** | One per batch, 5 s |
| **When it fails** | The run ends and the next one goes on. Whether a quote still counts never depends on this job |
| **Tests** | `PurgeDeliveryQuotesServiceTest`, `DeliveryQuoteIT` |

## When something else is down

| What | What happens |
|---|---|
| stores-service | New checkouts are refused with `STORE_UNAVAILABLE`, and no delivery fee is shown. Stores can still accept and reject |
| Keycloak | People cannot sign in, and once the signing keys have to be read again, the store's calls answer 503 `AUTH_UNAVAILABLE`. When order-service's own token has run out (after 30 s to 5 min), new checkouts are refused and delivery fees are not shown, as above. The deadline goes on: orders nobody can answer are rejected |
| inventory-service | A new checkout waits 150 s and is then refused. A placed order stays invisible to the store until its stock is confirmed. When that takes longer than the hold (15 minutes), the hold ends and the order can be `CANCELLED` |
| Kafka or Debezium | No message is lost: it waits in the database's log or in Kafka. Checkouts that wait for a stock reply are refused after 150 s, and placed orders can be `CANCELLED` as with inventory-service |
| The database | Calls answer 500; messages wait and are tried again without limit; jobs stop the run and try the next one |
| order-service itself | Messages wait in Kafka. A checkout older than 10 minutes is refused as `STALE` afterwards |

## Settings that matter

All of them with their reasons are in order-service's `application.yaml`.

| Setting | Default | Meaning |
|---|---|---|
| `PLACE_CHECKOUT_ENABLED` | false | Takes new checkouts |
| `DELIVERY_QUOTES_ENABLED` | false | Shows delivery fees. Both need a delivery partner: without the profile `mock-delivery` the service does not start |
| `ACCEPT_WINDOW` | 5 min | Time for the store to answer |
| `STOCK_RESERVE_TIMEOUT` | 150 s | Time for all stock replies of a checkout |
| `CHECKOUT_STALE_AFTER` | 10 min | Oldest request that is still placed |
| `DELIVERY_QUOTES_VALID_FOR` | 24 h | How long a shown fee counts |
| `MERCHANT_MEMBERS_ENABLED` | true | Never turn it off in a running environment: removed members would keep their access |

The order in which the switches are turned on and off, together with the cart's: [ADR 0011](../adr/0011-cart-service.md), *Switches*.

## Known limits

- An accepted order cannot be cancelled by anybody or finished yet, and it keeps its stock as sold. Whether a store must be able to cancel at the launch: open question 94.
- No page shows the customer what the store decided (open question 74).
- Customers' reads share their database connections with the stores' calls (open question 92).
- Members of a suspended merchant can still accept and reject (Q35).
- Nothing raises an alarm: the numbers are there (`/actuator/metrics` on port 9068), but nobody collects them (open question 70).
- Messages in a `.DLT` topic must be looked at and repeated by hand (open question 17).
- How long orders keep name, phone, address and notes is not decided (open question 59), and nothing deletes old checkouts and rejected orders (open question 60).
