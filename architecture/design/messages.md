# Messages between the services

A service that changed something tells the others with a **message**: an event ("this happened") or a command ("please do this"). This file describes how a message travels, what can go wrong on the way, and who
sends and reads what. What a reader then does is in the file of that service. How to read this folder: [README.md](README.md).

The fields of each message are in [integration.md](../integration.md#events) and in the [schemas](../contracts/README.md). The reasons: [ADR 0001](../adr/0001-outbox-with-debezium.md) (outbox), [ADR 0002](../adr/0002-kafka-topic-per-event-type.md)
(topics), [ADR 0006](../adr/0006-stock-commands-over-kafka.md) (commands).

## The way of a message

```mermaid
sequenceDiagram
    participant S as Sender
    participant DB as Sender's database
    participant D as Debezium (Kafka Connect)
    participant K as Kafka
    participant R as Reader
    S->>DB: one transaction: the change + the message in outbox_events, and delete it there
    DB-->>D: the transaction log
    D->>K: topic = type, key = aggregate id
    K->>R: the message, at least once
    R->>R: one transaction: do it, unless it is a copy
    R-->>K: done
```

*Example: Mai adds the product "Áo thun". stores-service saves the product and the message `ProductCreated` in one transaction. When the save fails, there is no message either. A moment later inventory-service reads the message and creates a stock row
with 0 pieces for each option.*

| Step | How | What it guarantees |
|---|---|---|
| **1. Write** | The message is inserted into `outbox_events` in the transaction of the change, and deleted in the same transaction | Both are saved, or none. stores-, inventory- and order-service also refuse a write without a transaction |
| **2. Pick up** | Debezium reads the inserts from the log of the database, not from the table. So the table is always empty, and that is correct | Nothing is lost while Debezium or Kafka is down: the database keeps its log until it was read |
| **3. Send** | The type becomes the topic, the aggregate id becomes the key | Messages of the same type with the same key (one order, cart, product or member) stay in their order. Different types, or different keys, may overtake each other, so a reader must accept any order |
| **4. Read** | The reader confirms a message only after its own transaction | Nothing is skipped. After a crash the same message comes again |

**The code:** `OutboxEventPersistenceAdapter` (stores-, inventory- and order-service), `CheckoutPersistenceAdapter` (cart-service); reading with `OutboxPayloadDecoder`. The connectors are files in `development`,
`docker/kafka-connect/connectors/`.

**No service sends to a topic itself,** with one exception: the dead letters below.

## What a message carries

| Part | Meaning |
|---|---|
| Key | The aggregate id: product, member, order or cart |
| Header `id` | The same as `eventId` in the message. A command sent again gets a new one |
| Header `correlationContext` | The request id, for example `{"requestId":"…"}`. So one search in the logs finds the request in every service ([ADR 0004](../adr/0004-correlation-context-in-outbox-header.md)). A message that a job sends has the id of that run. A reader accepts a message without it |
| Value | The message as JSON text **inside** a JSON string, because of the connector's converter. `OutboxPayloadDecoder` opens both |
| `causationId` (replies) | The `eventId` of the command this answers |

## Who sends what

| Message | Sender → reader | Key | Sent when | How a copy is recognised |
|---|---|---|---|---|
| `ProductCreated`, `ProductUpdated` | stores- → inventory-service | product | A product is created, imported or changed | The product's version is not higher than the stored one ([stock.md](stock.md#follow-the-products)) |
| `MerchantMemberChanged` | stores- → inventory- and order-service | member | A member joins, changes or leaves | The member's version ([stock.md](stock.md#follow-the-members), [orders.md](orders.md#know-who-may-act-for-a-store)) |
| `PlaceCheckout` *(command, off)* | cart- → order-service | cart | A checkout starts; again after 1, 2 and 4 minutes without an outcome | Cart id and cart version: the stored checkout answers ([orders.md](orders.md#check-and-place-a-checkout)) |
| `CheckoutPlaced`, `CheckoutRejected` | order- → cart-service | cart | The checkout is decided; again for each later copy of the command (a copy that comes while it is still being decided gets nothing) | The cart is no longer `CHECKING_OUT` in this version ([cart.md](cart.md#end-a-checkout)) |
| `ReserveStock` *(command)* | order- → inventory-service | order | A checkout is placed, one per store | The order header exists ([stock.md](stock.md#hold-stock-for-an-order)) |
| `ConfirmStockReservation`, `ReleaseStockReservation` *(commands)* | order- → inventory-service | order | All stock of the checkout is held; or it is not needed any more. Again from 150 s on without a reply | The state of the holds ([sell](stock.md#sell-the-held-stock), [give back](stock.md#give-stock-back)) |
| `StockReserved`, `StockReservationRejected`, `StockReservationConfirmed`, `StockReservationConfirmationFailed`, `StockReservationReleased` | inventory- → order-service | order | Each command is answered, a copy too | The state of the order (replies to [reserve](orders.md#decide-the-checkout-from-the-stock-replies), [confirm](orders.md#open-an-order-for-the-store), [release](orders.md#repeat-a-stock-command)) |
| `StockReservationExpired` | inventory-service → nobody yet | order | A hold reached its end time | – (open question 69) |

A reader never uses a list of message ids it has seen. It looks at the state or the version, so a copy does no harm however late it comes.

**A snapshot, not a difference:** `ProductUpdated` and `MerchantMemberChanged` carry the whole current state. When one is missed, the next one repairs it.

## When a message does not work

The same three answers in inventory-, order- and cart-service (`KafkaErrorHandlingConfig`):

| Problem | What happens | Why |
|---|---|---|
| **The message can never work:** not readable, a field is missing, it names data of another merchant, it breaks a rule of the database | It goes to `<topic>.DLT` at once, and the next message is read | Trying again changes nothing |
| **The database is not reachable** | It is tried again without limit: after 1, 2, 4 … seconds, later once a minute | Nothing is wrong with the message |
| **Anything else,** for example a lock that took too long | Six more tries in 35 s, then `<topic>.DLT` | It is probably over soon |

Two things to know:

- **`MerchantMemberChanged` is stricter:** a lock or a timeout is also tried again without limit. A lost message could mean that a removed member keeps the access.
- **While one message is tried again, the messages behind it on the same thread wait.** That keeps the order of one key, but it can delay others too.

A `.DLT` topic is a place for a person to look. **Nothing reads it, no alarm tells about it, and there is no tool to send a message again** (open question 17). An error in the log names the topic, the key and the position.
`PlaceCheckout.DLT` holds a customer's address, name and phone number, so only few people should be allowed to read it.

A message is lost when it ends in a `.DLT` topic, or when the replication slot of a connector is lost or made again (the outbox is empty, so these cannot be read a second time). What repairs it:

| Message | Repair |
|---|---|
| `ConfirmStockReservation`, `ReleaseStockReservation` and their replies | order-service sends the command again until it has a reply |
| `ReserveStock` and its replies | The checkout is refused after 150 s, and the holds are released |
| `PlaceCheckout`, `CheckoutPlaced`, `CheckoutRejected` | cart-service sends again, and asks order-service directly after 11 minutes |
| `ProductCreated`, `ProductUpdated` | Only the next change of that product (open question 40) |
| `MerchantMemberChanged` | The next change of that member, or a platform admin sends the members again, of one merchant or of all |

## When something else is down

| What | What happens |
|---|---|
| Debezium or Kafka | The services go on saving. Messages wait in the log of the database and arrive later. Until then a new checkout does not reach order-service ([cart.md](cart.md#when-something-else-is-down): the cart asks from 11 minutes on), a checkout that waits for a stock reply is refused after 150 s, a placed order can be `CANCELLED`, and a removed member keeps the access. The log grows until it is read and can fill the disk (open question 55) |
| A reader | Its messages wait in Kafka, 14 days on the local stack |
| A sender | Nothing new is sent. What it saved before is sent without it |

## Add or change a message

1. Describe it in [integration.md](../integration.md#events) and as a schema in `architecture/contracts/events/`.
2. Create the topic in `development`, `docker/kafka/create-topics.sh`, **before** anything uses it: otherwise it may be created with one partition, and more partitions later would break the order. A service that sends for the first time also needs its own connector.
3. Release the reader first, then the sender. A change only adds optional fields; to remove, rename or retype a field, make a new message. A reader ignores what it does not know.

The full steps are in the workspace skill `change-event`.

## Settings that matter

| Setting | Value | Meaning |
|---|---|---|
| Partitions | 6 (local) | Never more later: keys would move |
| Kept in Kafka | 14 days (local); `MerchantMemberChanged` keeps the newest message of each member without an end | Values for production are open (question 30) |
| Messages per poll | 5; for `PlaceCheckout` 1; `ProductCreated` and `ProductUpdated` keep Kafka's default (500) | With 5 or 1, a slow database does not take longer than Kafka waits for the reader (5 minutes) |
| `STOCK_COMMANDS_CONCURRENCY` | 1 | Threads per stock command in one inventory-service |
| `PLACE_CHECKOUT_ENABLED` | off | order-service reads `PlaceCheckout` |
| `CHECKOUT_ENABLED` | off | cart-service sends new `PlaceCheckout`. Its two other switches, for the replies and for sending again, are on ([cart.md](cart.md#settings-that-matter)) |
| `STOCK_REPLIES_ENABLED`, `MERCHANT_MEMBERS_ENABLED` | on | Off only for a local run without them |
| `KAFKA_DLT_REPLICAS` | 1 | 3 in production |

## Tests

| What | Tests |
|---|---|
| The message is saved with the change or not at all | `OutboxSqlIT` (order-, inventory-service), `OutboxFailureIT` (inventory-service), `OutboxEventPersistenceAdapterTest` (stores-, inventory-service), `StartCheckoutIT` |
| A message has the shape of its schema | `PlacementContractTest`, `CheckoutRejectedContractTest`, `StockReplyContractTest`, `MerchantMemberChangedContractTest`, `StartCheckoutIT`, `CheckoutFollowUpIT`. They use copies of the schemas in the service. `ProductCreated` and `ProductUpdated` have no such copy, so no test checks them against the schema file |
| Which problem is tried again and which is not | `KafkaErrorHandlingConfigTest` (all three), `MemberSnapshotErrorHandlingTest` (inventory-, order-service) |
| Through a real Kafka (cart-service only) | `CheckoutRepliesIT`, `ReplyLogSecrecyIT`. No test sends a message from one service to another |

Debezium and the connectors have no automatic test. They are checked by hand with the *Verify* steps in `development`, `docs/connectors.md`.

## Known limits

- Dead letters: no alarm, no replay (open question 17).
- A product whose message was lost stays wrong in the stock until its next change (open question 40).
- `StockReservationExpired` is sent, but nobody reads it (open question 69).
- The copies of the schemas in the services are made by hand. There is none for `ProductCreated` and `ProductUpdated`: their tests check some fields by hand, so a change that breaks the schema file may be found by no test.
