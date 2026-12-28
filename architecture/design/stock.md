# Stock

`inventory-service` knows how many pieces of each option every store has. It holds pieces for orders, and it writes down every change. It never decides whether an order exists:
order-service sends commands, and this service answers each of them. How to read a function: [README.md](README.md). Decision:
[ADR 0006](../adr/0006-stock-commands-over-kafka.md). The flow with its failures: [order-stock-reservation.md](../flows/order-stock-reservation.md). Fields and error codes:
[integration.md](../integration.md).

| Function | Started by | State |
|---|---|---|
| [Show the stock of a product](#show-the-stock-of-a-product) | Seller Centre; the storefront's product page | Built |
| [Add or take out stock](#add-or-take-out-stock) | Seller Centre | Built |
| [Show the history](#show-the-history) | Seller Centre | Built |
| [Answer what a cart can buy](#answer-what-a-cart-can-buy) | cart-service | Built |
| [Hold stock for an order](#hold-stock-for-an-order) | Message `ReserveStock` | Built, off |
| [Sell the held stock](#sell-the-held-stock) | Message `ConfirmStockReservation` | Built, off |
| [Give stock back](#give-stock-back) | Message `ReleaseStockReservation` | Built, off |
| [End old holds](#end-old-holds) | A timer, every minute | Built, off |
| [Follow the products](#follow-the-products) | Messages `ProductCreated` and `ProductUpdated` | Built |
| [Follow the members](#follow-the-members) | Message `MerchantMemberChanged` | Built |

*Off* means: this service listens and the timer runs, but order-service sends no command until placing orders is switched on, so there are no holds.

## The parts

```mermaid
flowchart LR
    web[oms-web] --> gw[oms-gateway] --> inv[inventory-service]
    cart[cart-service] -->|availability| inv
    stores[stores-service] -->|ProductCreated, ProductUpdated, MerchantMemberChanged| inv
    order[order-service] -->|3 commands| inv
    inv -->|6 replies| order
    timer[EventBridge, SQS] -->|every minute| inv
    inv --- db[(database inventory)]
```

`availability` is an HTTP call; the arrows from stores-service, and to and from order-service, are Kafka messages.

## The data

| Table | One row is | What keeps it correct |
|---|---|---|
| `inventories` | One option (SKU) of one store: `quantity` on hand, `reserved_quantity` held, and whether it can be ordered | Unique `(store_id, sku)`. Rows are never deleted |
| `stock_reservations` | The hold for one line of an order, with its end time | Unique `(order_id, order_item_id)` |
| `stock_reservation_orders` | One order as this service knows it: the "order header". Its lock puts the commands of one order in a queue | One row per order |
| `stock_movements` | One change of the stock or of a hold | One movement of each type per hold; one per `Idempotency-Key` and option. Never changed or deleted |
| `product_catalog_versions` | The newest version seen of a product | Only a higher version is applied |
| `merchant_member_access` | A copy of who works for which merchant and store | Only a higher version is applied |
| `outbox_events` | A message to send. Always empty: the row is inserted and deleted in one transaction, and Debezium reads the insert from the database's log | |

```mermaid
stateDiagram-v2
    [*] --> RESERVED: held for 15 minutes
    RESERVED --> CONFIRMED: the order is placed, sold
    RESERVED --> RELEASED: the order is not placed
    RESERVED --> EXPIRED: 15 minutes are over
    CONFIRMED --> RETURNED: the order is rejected, by the store or by time
```

This is the state of one hold. *Available* is always on hand minus held.

*Example: 10 on hand. An order of 2 comes: on hand 10, held 2, available 8. The order is placed: on hand 8, held 0, available 8. The store rejects it: on hand 10, available 10.*

## Rules every function follows

- **The database decides, not the program.** Each change of a number is one statement with its condition, for example "hold 2, if at least 2 are available". When two orders want the last piece, only one
  statement finds its condition true. The program never reads a number, calculates and writes it back.
- **One order of locks:** first the order header, then the holds, then the stock rows in one fixed order. So two transactions never wait for each other in a circle.
- **Every change of a number has its entry in the history,** in the same transaction.
- **A command is applied once per order.** A second copy changes nothing and is answered again: a copy of `ReserveStock` with the outcome of the reserve, a copy of a confirm or release with the state of now.
- **A seller's call is checked first:** the person must be an active member who has this store. Otherwise the answer is 404 "Inventory not found", the same as for an unknown id. After that, every
  query also asks for the merchant and the store.
- **Replies are in the outbox in the same transaction** as the change.

Any call can answer 503 `STOCK_BUSY` when a lock or the database takes too long. For a change this does not say that nothing was saved: send it again with the same key.

## Show the stock of a product

| | |
|---|---|
| **Business function** | [STK-01](../requirements/stock.md); BR-CAT-04, BR-INV-01, BR-USR-06 |
| **Started by** | Seller Centre: `GET …/products/{productId}/inventories` or `GET …/inventories/{inventoryId}` (no page calls this one today), both under `/v1/inventory/merchants/{merchantId}/stores/{storeId}`. Storefront, without sign-in: `GET /v1/inventory/inventories/products/{productId}` |
| **Code** | `StoreInventoryController` or `InventoryController` → `LoadInventoryService` → `StockAccessGuard` (seller only), `InventoryPersistenceAdapter` |
| **Steps** | 1. Seller only: check the member.<br>2. Read the rows. |
| **Transaction** | One, read only |
| **Errors** | 404. A product without rows is an empty list for a seller, and 404 for the storefront |
| **Tests** | `LoadInventoryServiceTest`, `EndpointAccessMatrixTest`, `StockAccessIT` |

The storefront gets the exact numbers and turns them into "In stock" or "Only 3 left" itself (open question 34).

## Add or take out stock

| | |
|---|---|
| **Business function** | [STK-02](../requirements/stock.md); BR-INV-01, BR-INV-05, BR-INV-10, BR-INV-12, BR-USR-07 |
| **Started by** | `POST …/inventories/{inventoryId}/stock-adjustments` with an `Idempotency-Key` |
| **Code** | `StoreInventoryController` → `AdjustStockService` → `StockAccessGuard`, `StockMovementRepositoryAdapter`, `InventoryPersistenceAdapter` |
| **Steps** | 1. Check the member: owner, or a manager of the store.<br>2. Find the option in this merchant and store.<br>3. Write the history entry with the key and who did it.<br>4. Change the number, if the rule allows it.<br>5. Answer with the new numbers. |
| **Transaction** | One, 10 s; a lock is waited for at most 3 s |
| **At the same moment** | An order takes the last pieces first: the condition is false, 409, and the entry of step 3 is undone too. Two copies of one press: the second waits for the first, then answers as a repeat |
| **Repeated** | Same key and content: 200 with the numbers of now, nothing is counted twice. Same key, other content: 409 `IDEMPOTENCY_KEY_REUSED` |
| **Errors** | 400 (also without a key, or with a type that only orders use); 403 for staff; 404; 409 `INSUFFICIENT_STOCK`; 503 `STOCK_BUSY` |
| **Tests** | `AdjustStockServiceTest`, `InventoryTest`, `StockAdjustIdempotencyIT`, `StockAccessIT` |

**Why the entry is written before the number:** somebody takes out 10 of 10 and the answer gets lost. The page sends it again. If the number were checked first, the repeat would find 0 and
be refused, although the first one worked. Because the entry holds the key, the repeat is recognised before the number is looked at.

## Show the history

| | |
|---|---|
| **Business function** | [STK-03](../requirements/stock.md); BR-INV-05 |
| **Started by** | `GET …/inventories/{inventoryId}/stock-movements` |
| **Code** | `StoreInventoryController` → `GetStockMovementService` → `StockAccessGuard`, `StockMovementRepositoryAdapter` |
| **Steps** | 1. Check the member and the option.<br>2. Read one page, newest first: 20 entries, at most 50. The answer has a marker for the next page when there is more. |
| **Transaction** | One, read only |
| **At the same moment** | New entries do not move the older pages, because the marker is a time and an id, not a page number |
| **Errors** | 400, 404 |
| **Tests** | `GetStockMovementServiceTest`, `StockMovementCursorCodecTest`, `StockAccessIT` |

## Answer what a cart can buy

| | |
|---|---|
| **Business function** | [CART-02](../requirements/cart.md), [CHK-03](../requirements/checkout.md); BR-CRT-03, BR-CAT-04, BR-INV-08 |
| **Started by** | `POST /internal/v1/inventory/availability`, by cart-service only |
| **Code** | `AvailabilityInternalController` → `GetAvailabilityService` → `InventoryPersistenceAdapter` |
| **Steps** | 1. Wait for one of 4 places, at most 0.2 s.<br>2. Read all options of the cart (up to 10 stores and 100 options) in one query.<br>3. Answer for each: found, can be ordered, available. The number is cut to 99 in the query. |
| **Transaction** | One, read only, 2 s. It locks nothing |
| **At the same moment** | The answer may be old a moment later. Nothing is held; the order decides |
| **Errors** | 400; 401 or 403 for another caller; 503 `AVAILABILITY_BUSY` when no place is free, 503 `STOCK_BUSY` |
| **Tests** | `GetAvailabilityServiceTest`, `InternalAccessSliceTest`, `AvailabilityIT` |

The 4 places keep connections free: many open cart pages cannot stop orders from being placed.

## Hold stock for an order

| | |
|---|---|
| **Business function** | [STK-04](../requirements/stock.md); BR-INV-02, BR-INV-07, BR-INV-08, BR-INV-11 |
| **Started by** | Kafka message `ReserveStock`: one per order, so one per store of a checkout |
| **Code** | `ReserveStockConsumer` → `ReserveStockService` → `StockReservationOrderRepositoryAdapter`, `InventoryPersistenceAdapter`, `StockReservationRepositoryAdapter`, `OutboxEventPersistenceAdapter` |
| **Steps** | 1. Create and lock the order header.<br>2. The header was there before: answer as a repeat. Otherwise refuse a command older than 15 minutes and 30 seconds.<br>3. Check every line and collect all reasons.<br>4. Hold every line, each with its condition.<br>5. Write the holds and the history, and send the reply. |
| **Transaction** | One, 10 s; a lock is waited for at most 3 s |
| **At the same moment** | Two orders want the last piece: the second waits for the row and then finds too little. The lines it already holds are given back in the same transaction, and it is refused |
| **Repeated** | A copy gets the same answer and holds nothing more. The same order with other lines is an error of the sender |
| **Messages sent** | `StockReserved` with the end time, or `StockReservationRejected` with one reason per line: `UNKNOWN_SKU`, `NOT_ORDERABLE`, `INSUFFICIENT_STOCK`; or for the whole order: `STALE_COMMAND`, `ORDER_CLOSED` |
| **Tests** | `ReserveStockServiceTest`, `StockCommandsIT`, `StockConcurrencyIT`, `StockRepliesIT` |

All lines of an order are held, or none.

## Sell the held stock

| | |
|---|---|
| **Business function** | [STK-04](../requirements/stock.md); BR-INV-04, BR-INV-07 |
| **Started by** | Kafka message `ConfirmStockReservation`, after the order was placed |
| **Code** | `ConfirmStockReservationConsumer` → `ConfirmStockReservationService` |
| **Steps** | 1. Lock the order header.<br>2. Every hold must still be `RESERVED`; set all to `CONFIRMED`.<br>3. Take the pieces off "on hand" and off "held".<br>4. Write a `SALE` entry for each line and send the reply. |
| **Transaction** | One, 10 s; a lock is waited for at most 3 s |
| **At the same moment** | The timer ends the hold in the same moment: everything is undone, the message is tried again and the answer is `NOT_RESERVED`. If the confirm is first, the timer skips the hold |
| **Repeated** | A copy is answered with "confirmed" and changes nothing; after a release, with `ORDER_CLOSED` |
| **Messages sent** | `StockReservationConfirmed`, or `StockReservationConfirmationFailed` with `NOT_RESERVED`, `ORDER_CLOSED` or `UNKNOWN_ORDER` |
| **Tests** | `ConfirmStockReservationServiceTest`, `StockCommandsIT`, `StockConcurrencyIT` |

What order-service does with a failed confirmation: [orders.md](orders.md).

## Give stock back

| | |
|---|---|
| **Business function** | [STK-04](../requirements/stock.md); BR-INV-03, BR-INV-07, BR-ORD-09 |
| **Started by** | Kafka message `ReleaseStockReservation`, when order-service does not go on with an order: see [orders.md](orders.md) |
| **Code** | `ReleaseStockReservationConsumer` → `ReleaseStockReservationService` |
| **Steps** | 1. Lock the order header.<br>2. Held pieces become free. Sold pieces go back on hand when the command says `restock`; otherwise they stay sold.<br>3. Write the history, close the order and send the reply. |
| **Transaction** | One, 10 s; a lock is waited for at most 3 s |
| **At the same moment** | A hold that ends in the same second is counted once: the one that changes its state gives the pieces back |
| **Repeated** | The first command decides about `restock`. A later one changes nothing, even when it says something else |
| **Out of order** | A release or a confirm that comes before any hold closes the order. A late `ReserveStock` is then refused with `ORDER_CLOSED`, so no pieces are held for an order that is over |
| **Messages sent** | `StockReservationReleased` with the state of each line |
| **Tests** | `ReleaseStockReservationServiceTest`, `StockCommandsIT`, `StockConcurrencyIT` |

## End old holds

| | |
|---|---|
| **Business function** | [STK-04](../requirements/stock.md); BR-INV-02 |
| **Started by** | EventBridge puts a message on the SQS queue every minute. The message is only a signal |
| **Code** | `SqsReservationExpireConsumer` → `ExpireStockReservationService` → `ExpireByInventoryTransaction` |
| **Steps** | 1. Read holds past their end time, 500 at a time, oldest first.<br>2. For each option: set them to `EXPIRED`, give the pieces back, write the history and send the message.<br>3. Start no new batch after 40 s; the next minute goes on. |
| **Transaction** | One per option, so one that fails does not stop the others. It has no time limit of its own |
| **At the same moment** | Two instances, or a confirm: only holds that are still `RESERVED` are changed, so pieces are given back once |
| **Until the timer ran** | The end time alone changes nothing: the pieces stay held, and a confirm still sells them |
| **When it fails** | The hold stays and is tried again a minute later. While the timer is down, pieces stay held longer; nothing is sold twice |
| **Messages sent** | `StockReservationExpired`, one per order and option |
| **Tests** | `ExpireStockReservationServiceTest`, `ExpireByInventoryTransactionTest`, `SqsReservationExpireConsumerTest`, `StockConcurrencyIT` |

## Follow the products

| | |
|---|---|
| **Business function** | [STK-01](../requirements/stock.md), and the product functions in [products.md](../requirements/products.md); BR-INV-08 |
| **Started by** | Kafka messages `ProductCreated` and `ProductUpdated`; each holds the whole product, not only the change |
| **Code** | `ProductCreatedConsumer` or `ProductUpdatedConsumer` → `SyncProductInventoryService` → `ProductCatalogVersionPersistenceAdapter`, `InventoryPersistenceAdapter` |
| **Steps** | 1. Go on only when the version is higher than the stored one.<br>2. Check that the product still belongs to the same merchant and store.<br>3. Create a row with 0 pieces for each new option.<br>4. For `ProductUpdated`: set which options can be ordered. An option that is gone can no longer be ordered; its row and its number stay. |
| **Transaction** | One |
| **At the same moment** | Two messages of one product wait for each other at step 1 |
| **Repeated** | An old or second copy is skipped. The numbers are never written here |
| **When it fails** | A message that breaks the contract goes to its `.DLT` topic. That product's options then stay as they are until its next change (open questions 17 and 40) |
| **Tests** | `SyncProductInventoryServiceTest`, `ProductCreatedConsumerTest`, `ProductUpdatedConsumerTest`. The SQL of this function has no integration test |

## Follow the members

| | |
|---|---|
| **Business function** | BR-USR-03, BR-USR-06; decision in [ADR 0008](../adr/0008-store-staff-identity-and-access.md) |
| **Started by** | Kafka message `MerchantMemberChanged` from stores-service |
| **Code** | `MerchantMemberChangedConsumer` → `ApplyMemberSnapshotService` → `MemberAccessPersistenceAdapter` |
| **Steps** | Save the member's role and stores when the version is higher. A removed member keeps a row without any rights, so that an old message cannot bring the rights back |
| **Transaction** | One, 5 s |
| **Repeated** | An old or second copy is skipped |
| **When it fails** | A busy database is waited for without limit, because a lost removal would leave the access open. Until the message is applied, a removed member still has access. A message that breaks the contract goes to `MerchantMemberChanged.DLT` at once; the copy of that member then stays out of date |
| **Tests** | `ApplyMemberSnapshotServiceTest`, `MerchantMemberChangedConsumerTest`, `MemberProjectionSqlIT`, `MerchantMemberChangedConsumerIT` |

## When something else is down

| What | What happens |
|---|---|
| order-service | Nothing changes here. Holds end after 15 minutes |
| stores-service | Stock is read and changed as before; new products and members come later |
| Kafka or Debezium | Commands and replies wait. A seller can still change stock |
| The timer (EventBridge, SQS) | Old holds stay until it is back |
| Keycloak | People who are signed in get 503 within 5 minutes, when their access token ends. The storefront's read, messages and the timer go on |
| The database | Calls fail; messages are tried again without limit, so none is lost |

A command that breaks the contract (unreadable, a missing field, an order of another store, other lines for the same order) goes to its `.DLT` topic at once. Any other failure, except a lost database, is tried
6 more times and then goes there. In both cases there is no reply. order-service then ends a reserve by its time limit, and keeps sending a confirm or release.

## Settings that matter

All of them with their reasons are in inventory-service's `application.yaml`.

| Setting | Default | Meaning |
|---|---|---|
| `RESERVATION_TTL` | 15 minutes | How long pieces are held (BR-INV-02). order-service's time limits depend on it |
| `RESERVATION_MAX_LINES` | 100 | The most lines of one order. It can only be lowered |
| `STOCK_COMMANDS_CONCURRENCY` | 1 | More needs a larger connection pool; a warning at the start says so |
| `MERCHANT_MEMBERS_ENABLED` | true | Never turn it off in a running environment: removed members would keep their access |

## Known limits

- The storefront's read gives exact numbers to anybody (open question 34).
- A lost product message has no repair tool (open questions 17 and 40). Support can create a stock row with `POST /internal/v1/inventory/inventories` (client `ops`, no other caller); it can be ordered only after a later
  `ProductUpdated` of that product.
- A suspended merchant's members can still change stock (Q35).
- The order headers are never deleted.
- The history stores who made a change and for which order, but no page shows it.
- No test runs order-service and this service together; the commands are tested with messages made for the test.
- Nothing raises an alarm (open question 70).
