# Store orders

The staff of a store see its new orders, decide on them within 5 minutes, and later prepare and hand over the goods. Every store decides on its own
orders only; the other orders of the same checkout are not touched (BR-ORD-13).

| Id | Function | State |
|---|---|---|
| ORD-01 | See the store's orders | Built |
| ORD-02 | Accept or reject an order | Built |
| ORD-03 | Accept orders automatically | Built |
| ORD-04 | Mark an order as being prepared and ready | Not built |
| ORD-05 | Cancel an accepted order | Not built |

No real order arrives until placing orders is on. Until then ORD-01 to ORD-03 can be tested only in a test setup where it is switched on.

**Who may do it**

| | Owner | Manager | Staff |
|---|---|---|---|
| Orders of which stores | All stores of the merchant | The assigned stores | The assigned stores |
| See, accept, reject | Yes | Yes | Yes |
| Prepare, mark ready, cancel (not built) | Yes | Yes | Yes |
| Correct the stock afterwards | Yes | Yes | No, only look |

---

## ORD-01 See the store's orders

**User story:** As store staff, I want to see new orders at once and find decided ones, so that no order is missed.

| | |
|---|---|
| **Who** | Owner, manager, staff of this store |
| **Where** | Seller Centre → store → Orders |
| **Before** | The user is signed in |
| **After** | Nothing changes |

**Main flow**
1. The page opens on the tab "Waiting" with the orders that need a decision, the most urgent first.
2. It is refreshed by itself every 15 seconds, also while another tab of the page is open. The browser tab shows how many wait: "(2) Orders waiting".
3. "Accepted" and "Rejected" show decided orders, the latest first, 50 at a time, with "Show more" and "Refresh".

**Other flows**

| Case | What happens |
|---|---|
| No order waits | "No orders are waiting. New ones appear here by themselves." |
| No decided order | "No accepted orders yet." or "No rejected orders." |
| More orders wait than the page shows | "More orders are waiting. These are the most urgent; the others appear as you answer them." |
| The first reading fails | "Could not load the orders. It is tried again by itself." On "Accepted" and "Rejected": "Could not load the orders" |
| New orders cannot be read | The old list stays: "Could not check for new orders. This list may be old; it is tried again by itself." |
| The user has no access to the store | "You have no access to the orders of this store. If you got access just now, or the merchant is new, it can take a minute." |
| The stock of an order is not confirmed yet | The order is not shown. It appears when the stock is confirmed, usually within seconds |
| The customer cancels a waiting order | It leaves "Waiting" with the next refresh. The store gets no message |

**Fields shown**

| Field | Note |
|---|---|
| Order number | For example `SAIGONBREW_NH_Q1-261227-001`: store code, day, number of the day |
| Time left to accept | Only in "Waiting" |
| Placed, accepted, ready by | Only the times already known |
| Quantity, product, option, code, row total | One row per item |
| Note | What the customer wrote on the item, below its row (CART-04) |
| Items total | Without the delivery fee |
| Reason | Only for a rejected order |

**Never shown:** the customer's name, phone number and address (BR-ORD-17), unless the customer writes them into a note.

**Rules:** BR-USR-03, BR-USR-06, BR-ORD-10, BR-ORD-16, BR-ORD-17, BR-CRT-09

**Acceptance criteria**
1. Given two waiting orders, then the one with less time left is first.
2. Given an open page, when a new order is placed and its stock is confirmed, then it appears within 15 seconds without a reload.
3. Given an order without notes, then no customer name, phone number or address is on the page.
4. Given staff of store A, when they open the orders of store B, then they see no order, only that they have no access.
5. Given an order whose stock is not confirmed, then the store does not see it.
6. Given an item with a note, then the note is shown below this item, exactly as written.

---

## ORD-02 Accept or reject an order

**User story:** As store staff, I want to accept or reject a new order, so that the customer quickly knows whether the store will prepare it.

| | |
|---|---|
| **Who** | Owner, manager, staff of this store |
| **Where** | Seller Centre → store → Orders → "Waiting" |
| **Before** | The order is placed, its stock is confirmed, and nobody has decided yet. The 5 minutes start when the stock is confirmed |
| **After** | The order is accepted, or it is rejected with a reason and its stock is given back. Who decided, and when, is recorded |

**Main flow: accept**
1. Each waiting order shows the time left, for example "4:32 left to accept". In the last minute it turns red, and at the end it says "Time is up".
2. The user presses **Accept**.
3. The system checks the access to the store, the state of the order and the time.
4. The order is accepted. When the store has a preparation time, the order is promised for now plus this time.
5. The page shows "Order SAIGONBREW_NH_Q1-261227-001 is accepted."

**Main flow: reject**
1. The user presses **Reject…** and chooses a reason.
2. The user presses **Reject the order**, or **Back** to change their mind.
3. The order is rejected and its stock is given back.
4. The page shows, for example, "Order … is rejected: too busy."
5. After "Out of stock" the page adds "Correct the stock, or shoppers can order it again." Staff, who may only look at the stock, read "Ask a manager to correct the
   stock, or shoppers can order it again."

**Other flows**

| Case | What happens |
|---|---|
| Nobody decides within 5 minutes | The system rejects the order a few seconds later and gives the stock back. Reason: "Not answered in time" |
| Accept after the time is over | "Too late: the time to accept is over. The order is rejected automatically." When the system has already done it: "Order … was rejected automatically: nobody answered in time." |
| Reject after the time is over, before the system did it | It works, with the reason the user chose |
| A colleague decided otherwise first | The page shows how the order ended, for example "Order … is already accepted." |
| A colleague decided the same first | It counts as done: "Order … is accepted." |
| The customer cancelled first | "Order … was cancelled." Nothing else changes |
| The same button twice | The order is decided once; the first reason stays |
| No clear answer | "No clear answer from the server. You can safely try again." |
| The page or the internet was down for more than 5 minutes | The order is rejected all the same. There is no extra time |

**Fields**

| Field | Type | Rules |
|---|---|---|
| Reason | Choice, required to reject | "Out of stock", "Too busy", "Store is closing", "Other reason". No free text |

"Not answered in time" is set by the system only.

**Rules:** BR-ORD-08, BR-ORD-13, BR-ORD-16, BR-ORD-17, BR-STO-08, BR-USR-07

**Acceptance criteria**
1. Given an order with time left, when staff accept it, then it moves to "Accepted" and its stock stays sold.
2. Given a store with a preparation time of 20 minutes, when an order is accepted at 10:00, then it is promised for 10:20. The pages require a preparation time; a store without one promises nothing.
3. Given an order for 1 bowl, when it is rejected, then 1 bowl is back in stock and the reason is saved.
4. Given no decision for 5 minutes, then the order is rejected by the system and its stock is back.
5. Given two people who accept and reject at the same moment, then only the first decision counts and both see how it ended.
6. Given a reject without a reason, then it cannot be sent.
7. Given a checkout with orders for two stores, when one store rejects, then the order of the other store is unchanged.

---

## ORD-03 Accept orders automatically

**User story:** As an owner or manager, I want my store to accept orders by itself, so that nobody has to press a button for each order.

| | |
|---|---|
| **Who** | Owner, manager of the store (setting); the system (accepting) |
| **Where** | Store settings, or when the store is created → "Accept orders automatically" |
| **Before** | The setting is on. For a new store it is off |
| **After** | Every new order is accepted as soon as its stock is confirmed |

**Main flow**
1. A customer places an order.
2. The stock is confirmed.
3. The system accepts the order. The store sees it under "Accepted", never under "Waiting".

**Other flows**

| Case | What happens |
|---|---|
| The setting is changed while an order is open | The order keeps the setting from the moment it was placed. The same holds for the preparation time |

**Rules:** BR-STO-05, BR-STO-08, BR-ORD-16

**Acceptance criteria**
1. Given the setting is on, when an order is placed and its stock is confirmed, then it is accepted without a person.
2. Given a new store, then the setting is off.
3. Given an order placed while the setting was off, when it is switched on, then this order still waits for the staff.

**Open points**
- With this setting on, the store hears of an order only by opening "Accepted" and pressing "Refresh": only "Waiting" is refreshed by itself. Whether it needs a signal is
  not decided.

---

## ORD-04 Mark an order as being prepared and ready

**User story:** As store staff, I want to mark when I start preparing and when the goods are ready, so that the driver and the customer know where the order stands.

| | |
|---|---|
| **Who** | Owner, manager, staff of this store |
| **Where** | Seller Centre → store → Orders. **Not built** |
| **Before** | The order is accepted |
| **After** | The order is "being prepared", then "ready" for the driver |

**Decided so far**
- The order of the steps: accepted → being prepared → ready → handed to the driver.
- "Being prepared" may be skipped: accepted → ready.
- When the driver takes the goods and nobody pressed "ready", the order is on its way all the same.
- Every step records who did it and when.
- "Being prepared" and "ready" must be built before real orders open.
- The driver is booked already when the order is accepted, not when it is ready.
- The customer sees the promised time. Telling a later one is not part of the go-live (open question 74).

**Rules:** BR-ORD-06, BR-FUL-01, BR-FUL-02, BR-FUL-03

**Acceptance criteria**
1. Given an accepted order, when staff mark it as being prepared and then as ready, then both times are recorded.
2. Given an order that is not accepted, then it cannot be marked.

**Open points**
- How does the store enter a later time when it is late? (open question 74)
- Pages, tabs and texts are not designed.

---

## ORD-05 Cancel an accepted order

**User story:** As store staff, I want to cancel an order I cannot finish, so that the customer does not wait for goods that never come.

| | |
|---|---|
| **Who** | Owner, manager, staff of this store |
| **Where** | **Not built** |
| **Before** | The order is accepted, and the driver does not have the goods yet |
| **After** | The order is cancelled with a reason, and the driver too. The goods are back in stock only if the store says that they can be sold again |

**Decided so far**
- After acceptance only the store can cancel, never the customer.
- It is needed before real orders open.
- A reason is required, one of those of a rejection (ORD-02).
- The store must say yes or no: can the goods be sold again? Staff may answer it too, although they cannot correct stock by hand.
- Once the driver has the goods, nobody can cancel any more.
- When a later version takes online payment, the customer gets the full amount back.

**Rules:** BR-ORD-09, BR-PAY-03

**Acceptance criteria**
1. Given an accepted order for 2 bags, when the store cancels it and marks the goods as good to sell, then 2 bags are back in stock.
2. Given the same order, when the goods are marked as not good to sell, then the stock is unchanged.
3. Given an order the driver has picked up, then it cannot be cancelled.

**Open points**
- The page and its texts are not designed.
