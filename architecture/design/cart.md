# Cart and checkout

`cart-service` keeps one cart per customer and turns it into a checkout. It never decides whether an order exists: order-service does, and tells the cart. How to
read a function: [README.md](README.md). Decision: [ADR 0011](../adr/0011-cart-service.md). The races one by one: [flow: cart](../flows/cart.md). Fields, flags and
error codes: [integration.md](../integration.md), *REST — cart-service*.

**State:** the cart is built and used by the storefront. The checkout is built and switched off (`CHECKOUT_ENABLED`) until the launch conditions are met; the
checkout page that calls it is switched off too (`VITE_REAL_CHECKOUT`).

| Function | Started by | State |
|---|---|---|
| [Show the cart](#show-the-cart) | The cart page | Built |
| [Show the number of items](#show-the-number-of-items) | Every page of the storefront | Built |
| [Add an item](#add-an-item) | A product page | Built |
| [Change the quantity or the note](#change-the-quantity-or-the-note) | The cart page | Built; the field for the note is off with the real checkout |
| [Remove an item or empty the cart](#remove-an-item-or-empty-the-cart) | The cart page removes; only the storefront's demo checkout empties | Built |
| [Start a checkout](#start-a-checkout) | The checkout page | Built, off |
| [Show the checkout](#show-the-checkout) | The checkout page | Built, off |
| [End a checkout](#end-a-checkout) | Messages `CheckoutPlaced` and `CheckoutRejected` | Built, off |
| [Follow up a checkout without an answer](#follow-up-a-checkout-without-an-answer) | Job, every 10 s | Built, off |
| [Close and delete old carts](#close-and-delete-old-carts) | Job, every 5 minutes | Built |

The switch stops new checkouts only. Showing, ending and following up also work while it is off, so a checkout that was started always ends.

## The parts

```mermaid
flowchart LR
    web[oms-web] --> gw[oms-gateway] --> cart[cart-service]
    cart -->|cart-items: prices, open, on sale| stores[stores-service]
    cart -->|availability: stock| inventory[inventory-service]
    cart -->|PlaceCheckout| order[order-service]
    order -->|CheckoutPlaced, CheckoutRejected| cart
    cart -->|by-key/expire| order
    cart --- db[(database cart)]
```

`PlaceCheckout`, `CheckoutPlaced` and `CheckoutRejected` are Kafka messages; the others are HTTP calls.

## The data

| Table | One row is | What keeps it correct |
|---|---|---|
| `carts` | One cart of one customer, with its status and `version` | A unique index: at most one cart per customer that is `ACTIVE` or `CHECKING_OUT` |
| `cart_lines` | One item of a store, with quantity, note, and name and price as they were when it was last added | Unique `(cart_id, store_id, sku)`; quantity 1 to 99 |
| `cart_add_keys` | One successful add, by the key the page sent | Unique `(customer_id, idempotency_key)`; kept 24 hours |
| `cart_checkouts` | One checkout: what was sent, then its outcome | Unique `(cart_id, cart_version)`, and one open checkout per cart. The address is deleted together with the decision |
| `outbox_events` | A message to send. Always empty: the row is inserted and deleted in one transaction, and Debezium reads the insert from the database's log | |

```mermaid
stateDiagram-v2
    [*] --> ACTIVE: first item
    ACTIVE --> CHECKING_OUT: checkout started
    CHECKING_OUT --> CHECKED_OUT: orders were placed
    CHECKING_OUT --> ACTIVE: refused, version + 1
    ACTIVE --> ABANDONED: 7 days without activity
```

**The `version`** goes up by one with every real change of the items, and when a refused checkout opens the cart again. The page sends back the version it shows. So nobody
orders or empties something they did not see, and one version can be ordered only once.

## Rules every function follows

- **Lock the cart, then decide.** Every change locks the cart's row first (an add takes its key before that), so two devices of one customer work one after the other.
- **The customer comes from the token.** A request finds the cart by this customer, never by an id from the caller alone. Only the jobs and order-service's answers work without a user's token.
- **No remote call inside a transaction.** An add, the page and a checkout ask the other services with no database connection in hand.
- **The page's user must be the signed-in user.** Every change carries `X-Expected-User`; a different one is refused with `SIGNED_IN_USER_CHANGED`. So an old tab never changes the
  cart of the person who signed in after it.
- **While an order is being placed, nothing changes the cart** (`CHECKOUT_IN_PROGRESS`), and no job closes it.
- **The database's clock decides** what is too old, so several instances agree.
- **Unknown is not "no".** When another service does not answer, the page says that it does not know. It never says "sold out" or "not found" for that reason.
- **What a customer buys, notes and addresses are in no log line.**

Any call can answer 503 `CART_BUSY` when a lock or the database takes too long; repeating it is safe. It can also answer 503 `AUTH_UNAVAILABLE` when no signing key can be loaded to check the token.

## Show the cart

| | |
|---|---|
| **Business function** | [CART-02](../requirements/cart.md); BR-CRT-03, BR-CRT-05, BR-CRT-08, BR-CAT-04 |
| **Started by** | `GET /v1/cart/me` |
| **Code** | `CartController` → `GetCartService` → `ServicesFacts` → `CartPage`, `PricesDigest` |
| **Steps** | 1. Read the cart and its items in one statement; close it if the 7 days are over.<br>2. Note the visit, at most once an hour. This starts the 7 days again.<br>3. Ask stores-service and inventory-service at the same time.<br>4. Compare the answers with the cart: current prices, a flag for each problem, the sums. |
| **Time** | 2 s for both services together, at most 1.5 s for each. After that the page is answered without what is missing |
| **Transaction** | One, 5 s, before the calls |
| **At the same moment** | When a job or another device was faster, the cart is read once more; after a second miss `CART_BUSY` |
| **Answers** | Always the cart, also with both services down. `checkoutBlocked` tells whether something must be fixed first. `pricesDigest` is a fingerprint of the shown prices; it is missing for an empty cart, and when an item has no usable current price. Without a cart, `closedCart` can tell that the last one was closed after 7 days |
| **Tests** | `CartPageTest`, `GetCartServiceTest`, `CartPageIT`, `ConnectionUseIT` |

*Example: a bowl cost 79,000 đồng when Lan added it and costs 85,000 today. The page shows 85,000 with the flag `PRICE_CHANGED`. This does not block: the fingerprint holds the new price, so
Lan orders at the price she sees.*

## Show the number of items

| | |
|---|---|
| **Business function** | [CART-06](../requirements/cart.md) |
| **Started by** | `GET /v1/cart/me/summary` |
| **Code** | `CartController` → `GetCartSummaryService` |
| **Steps** | Read the number. Nothing is written and nobody is asked, because every page calls it. It does not count as a visit |
| **Transaction** | One, read only, 5 s |
| **Tests** | `CartControllerSliceTest`, `CartLinesIT` |

## Add an item

| | |
|---|---|
| **Business function** | [CART-01](../requirements/cart.md); BR-CRT-01, BR-CRT-02, BR-CRT-07 |
| **Started by** | `POST /v1/cart/me/lines` with an `Idempotency-Key` that the page makes for each press |
| **Code** | `CartController` → `AddLineService` → `StoreFactsClient`, `Cart.add` → `CartPersistenceAdapter`, `AddKeyPersistenceAdapter` |
| **Steps** | 1. If this key was used: answer with the cart as it is now.<br>2. Ask stores-service for the item. It must be on sale; closed or sold out is no reason to refuse.<br>3. Save the key, lock the cart or create it, check the limits, save the item. |
| **Time** | 1.5 s for stores-service |
| **Transaction** | Step 1: one, read only. Step 3: one, 5 s; a refused add leaves the key free |
| **At the same moment** | Two devices add the very first item: the unique index lets one cart exist, and the other add goes into it. Two copies of one press: the key exists once, so the item is added once |
| **Repeated** | The same key and content adds nothing. The same key with other content: 409 `IDEMPOTENCY_KEY_REUSED`. A key counts for 24 hours. A repeat is answered also while stores-service is down or an order is being placed |
| **Errors** | 400; 404 `ITEM_NOT_FOUND`: unknown or not on sale; 409 `CART_FULL` (100 different items), `CART_STORES_FULL` (10 stores), `CHECKOUT_IN_PROGRESS`; 503 `STORE_UNAVAILABLE`: stores-service did not answer, or something such as the price is missing in its answer. Nothing was written |
| **Tests** | `AddLineServiceTest`, `CartTest`, `CartLinesIT`, `CartRaceIT` |

An item that is in the cart already gets the higher quantity, at most 99, and keeps its note. Its saved name and price become those of now, so the flag `PRICE_CHANGED` goes away.

## Change the quantity or the note

| | |
|---|---|
| **Business function** | [CART-03 and CART-04](../requirements/cart.md); BR-CRT-02, BR-CRT-09 |
| **Started by** | `PUT /v1/cart/me/lines/{lineId}` |
| **Code** | `CartController` → `SetQuantityService` → `Cart.setQuantity` |
| **Steps** | 1. Lock the cart.<br>2. Set the quantity. Without a `note` in the call the note stays; an empty one removes it.<br>3. Save both as one new version. |
| **Transaction** | One, 5 s |
| **At the same moment** | Two devices: the call sets a value and does not add, so the last one counts |
| **Repeated** | Nothing changes and the version stays |
| **Errors** | 400; 404 `LINE_NOT_FOUND`; 409 `CHECKOUT_IN_PROGRESS` |
| **Tests** | `CartTest`, `CartLinesIT`, `CartRaceIT` |

## Remove an item or empty the cart

| | |
|---|---|
| **Business function** | [CART-05](../requirements/cart.md) |
| **Started by** | Remove: the cart page, `DELETE /v1/cart/me/lines/{lineId}`. Empty: `POST /v1/cart/me/clear` with the cart and version the page shows; today only the demo checkout of the storefront calls it, after "Place order" |
| **Code** | `CartController` → `RemoveLineService` or `ClearCartService` → `Cart` |
| **Steps** | Lock the cart and remove the item, or all items |
| **Transaction** | One, 5 s |
| **At the same moment** | Emptying needs the shown version: when another device has just added something, the answer is `CART_CHANGED` and nothing is removed |
| **Repeated** | An item that is gone, or an empty cart, is a success |
| **Errors** | 409 `CART_CHANGED` (emptying), `CHECKOUT_IN_PROGRESS` |
| **Tests** | `CartTest`, `CartLinesIT`, `CartRaceIT` |

## Start a checkout

| | |
|---|---|
| **Business function** | [CHK-03](../requirements/checkout.md); BR-CRT-03, BR-CRT-04, BR-CRT-08, BR-ORD-05, BR-ORD-15 |
| **Started by** | `POST /v1/cart/me/checkout` with the cart and version, the fingerprint of the prices, the delivery data, and one `quoteId` per store |
| **Code** | `CheckoutController` → `StartCheckoutService` → `ServicesFacts`, `CartPage`, `PricesDigest` → `CheckoutPersistenceAdapter.start` |
| **Steps** | 1. If this cart version has a checkout already, open, placed or refused: answer with it.<br>2. Refuse, in this order: checkouts are switched off; the 7 days of the cart are over (it is closed then); a checkout of this cart is running; the cart is not the one shown; `quotes` does not name exactly the stores of the cart (400).<br>3. Ask both services as the page does. Refuse when something blocks, a price is not known, or the fingerprint is another one.<br>4. Lock the cart, check again, set it to `CHECKING_OUT`, save the checkout and send `PlaceCheckout`. |
| **Time** | 2 s for the other services |
| **Transaction** | Step 1 and 2: one. Step 4: one; the cart, the checkout and the message together. 5 s each |
| **At the same moment** | Two presses: the second waits for the lock and then finds the first one's checkout. Another device changes the cart during step 3: step 4 sees another version and refuses with `CART_CHANGED` |
| **Repeated** | The same cart version never starts a second checkout. With other delivery data, while it is open: 409 `CHECKOUT_CONTENT_CHANGED` |
| **Errors** | 400; 409 `CART_CHANGED`, `CHECKOUT_IN_PROGRESS`, `CHECKOUT_BLOCKED`, `PRICES_CHANGED`; 503 `CHECKOUT_NOT_OPEN`, `PRICE_UNKNOWN` |
| **Messages sent** | `PlaceCheckout`, key = cart id. It holds the items, notes, delivery data and one `quoteId` per store, but no price: order-service asks for its own |
| **Tests** | `StartCheckoutServiceTest`, `CheckoutControllerSliceTest`, `StartCheckoutIT`, `StartCheckoutRaceIT`, `CheckoutOffIT` |

The answer means "we are placing your order", not "ordered". The limits of the delivery data are the same as in order-service, because a refusal there is final.

## Show the checkout

| | |
|---|---|
| **Business function** | [CHK-04](../requirements/checkout.md) |
| **Started by** | `GET /v1/cart/me/checkout` |
| **Code** | `CheckoutController` → `GetCheckoutService` |
| **Steps** | Read the customer's newest checkout: still being placed, placed with the order numbers, or refused with the reasons. Shown for 30 days after its end |
| **Transaction** | One, read only, 5 s |
| **Tests** | `CheckoutControllerSliceTest`, `StartCheckoutIT` |

## End a checkout

| | |
|---|---|
| **Business function** | [CHK-04](../requirements/checkout.md); BR-CRT-04 |
| **Started by** | Kafka messages `CheckoutPlaced` and `CheckoutRejected`, or the answer to the job's question below |
| **Code** | `CheckoutReplyConsumers` → `CheckoutOutcomeReader` → `CheckoutOutcomes` → `ApplyCheckoutOutcomeService` |
| **Steps** | Placed: the cart becomes `CHECKED_OUT`, and the next item starts a new cart.<br>Refused: the cart opens again with all items, a new version and 7 new days.<br>In both cases the checkout gets its outcome, and the address is deleted from it. |
| **Transaction** | One, 5 s |
| **At the same moment** | The message and the job's answer arrive together: the update asks for `CHECKING_OUT` in this version, so only the first one finds the cart |
| **Repeated** | A copy finds the cart already changed and does nothing. An outcome that contradicts the stored one changes nothing and is logged as an error for a person |
| **When it fails** | A message that breaks the contract goes to its `.DLT` topic. A reason that cannot be read is left out instead, because the cart would stay locked otherwise. A lost database is waited for without limit. Anything else, such as a lock timeout, is tried 6 more times in 35 s and then goes to `.DLT`; the job below ends such a checkout later |
| **No outcome** | A refusal with `CONTENT_MISMATCH` or without a `checkoutId` only says that order-service has other content under this key. It is logged, and the cart stays as it is |
| **Tests** | `ApplyCheckoutOutcomeServiceTest`, `CheckoutOutcomeIT`, `CheckoutRepliesIT`, `CheckoutReplyConsumersTest` |

**Time alone never opens a cart.** If it did, the customer could order the same things twice while the first order is only late.

## Follow up a checkout without an answer

| | |
|---|---|
| **Business function** | [CHK-04](../requirements/checkout.md); BR-ORD-05 |
| **Started by** | `CheckoutJob`, 10 s after its last run ended |
| **Code** | `FollowUpCheckoutsService` → `CheckoutPersistenceAdapter.sendDue`, `OrderCheckouts` → `ApplyCheckoutOutcomeService` |
| **Steps** | 1. Send the same command again 1, 2 and 4 minutes after the first time.<br>2. From 11 minutes on, ask order-service instead: it tells the outcome, ends the checkout for good, or answers `PENDING` because it still works on it. After `PENDING`, ask again every minute, and every 5 minutes once the checkout is 15 minutes old. |
| **Transaction** | Sending: one per batch of 50, 10 s. Asking: one to choose the checkout, then the call without a connection (5 s), then one to apply the answer |
| **At the same moment** | Two instances: each skips rows the other has locked |
| **Repeated** | order-service answers the same command with the same outcome, so sending twice is safe |
| **When it fails** | Without an answer nothing changes and the run ends; the next one tries again. While order-service is down the cart stays locked |
| **Messages sent** | `PlaceCheckout`, built in the database from what was saved. Every copy has the same content and `requestedAt`; only `eventId` and `occurredAt` are new |
| **Tests** | `FollowUpCheckoutsServiceTest`, `CheckoutJobTest`, `CheckoutFollowUpIT` |

Why 11 minutes: order-service refuses a command older than 10 minutes. After that no new order can come of it: order-service either still works on it (`PENDING`) or gives a final answer.

## Close and delete old carts

| | |
|---|---|
| **Business function** | [CART-07](../requirements/cart.md); BR-CRT-05 |
| **Started by** | `HousekeepingJob`, 5 minutes after its last run ended |
| **Code** | `HousekeepingService` → `HousekeepingPersistenceAdapter` |
| **Steps** | 1. Close carts without activity for 168 hours.<br>2. Delete carts closed 30 days ago, with their items and checkouts.<br>3. Delete the keys of adds after 24 hours.<br>4. Delete checkouts decided 30 days ago whose cart still lives. |
| **Transaction** | One per batch, 10 s; at most 20 batches per step and run |
| **At the same moment** | A cart in use is skipped and looked at again in the next run |
| **When it fails** | The other steps go on. Nothing depends on this job being on time: every call treats an overdue cart as closed |
| **Tests** | `HousekeepingServiceTest`, `HousekeepingJobTest`, `HousekeepingIT` |

## When something else is down

| What | What happens |
|---|---|
| stores-service | The page shows the saved names and prices and says that they are not current. Adding and ordering are refused with 503; changing and removing work |
| inventory-service | The page says that the stock is not known. Adding and starting a checkout work: the stock is held, and so checked, when the order is placed. If inventory-service does not answer that within 150 s, the checkout is refused |
| order-service, Kafka or Debezium | A started checkout stays "being placed" and the cart stays locked until the answer comes. Other carts work. When only Kafka or Debezium is down, the job still ends the checkout by asking order-service from 11 minutes on |
| Keycloak | Once cart-service gets no service token, the three other services count as not answering: adding and ordering are refused, the page shows no current facts, and an open checkout cannot be asked about. People who are signed in get 503 within 5 minutes, when their access token ends |
| The database | Every call answers 503 after about 3 s |

## Settings that matter

All of them with their reasons are in cart-service's `application.yaml`.

| Setting | Default | Meaning |
|---|---|---|
| `CHECKOUT_ENABLED` | false | New checkouts. The service does not start when this is on and one of the next two is off |
| `CHECKOUT_REPLIES_ENABLED` | true | Reads the outcomes. Off only for a local run without Kafka |
| `CHECKOUT_JOB_ENABLED` | true | Follows up. Off only in an emergency: carts can then stay locked |
| `HOUSEKEEPING_ENABLED` | true | Closes and deletes old carts |
| `KAFKA_BOOTSTRAP_SERVERS` | `localhost:9092` | Must be set outside a local run. Without it the service seems healthy and hears no outcome |

The order in which the switches of cart-service and order-service are turned on and off: [ADR 0011](../adr/0011-cart-service.md), *Switches*.

## Known limits

- Deleting the customer profile does not delete the cart yet (BR-USR-18).
- An item cannot be put aside for later, so one closed store stops the whole checkout until its items are removed (open question 92).
- A price that changes in the seconds between step 3 of the checkout and the placement is not shown again; the order gets the new price (BR-CRT-08).
- The load of the cart page is estimated, not measured (open question 92).
- The old price of an item comes without its currency (open question 93).
- Nothing raises an alarm (open question 70).
