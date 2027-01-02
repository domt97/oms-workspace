# Customer orders

After ordering, the customer follows each order until it arrives. An order belongs to one store; a cart with items from three stores becomes three orders.

| Id | Function | State |
|---|---|---|
| MYO-01 | See my orders | Built, off |
| MYO-02 | See one order | Built, off |
| MYO-03 | Cancel an order | Built, off |
| MYO-04 | Report a problem after the delivery | Not built |

**Until the real checkout is opened,** "Orders" in the storefront shows only demonstration orders kept in this browser, with the text "Demo orders, stored in this
browser. No shop has received them." The pages below are opened together with the checkout; MYO-04 is planned for later.

**The steps of an order** (BR-ORD-06)

| Step, in the words of the page | Meaning for the customer | Can the customer cancel? |
|---|---|---|
| (not shown) | The marketplace checks price, stock and store. Takes seconds; the order is not in the customer's list yet | No |
| "Waiting for the shop" | The store has 5 minutes to answer | Yes |
| "Accepted" | The store prepares the order; the time when it is ready is known | No, only the store |
| "Being prepared" | | No, only the store |
| "Ready" | Waits for the driver | No, only the store |
| "On its way" | The driver has it | No |
| "Delivered" | The customer has it and has paid | No |
| "Delivered" too | Completed: the cash was compared with the partner's report. Nothing changes for the customer | No |
| "Rejected" | The store said no, or did not answer in 5 minutes | – |
| "Cancelled" | By the customer, by the store, or by the marketplace when the stock could not be confirmed | – |
| "Not delivered" | The delivery failed, before or after the driver had the goods | – |

---

## MYO-01 See my orders

**User story:** As a customer, I want a list of my orders, so that I see at a glance what is coming and what I ordered before.

| | |
|---|---|
| **Who** | The signed-in customer; only their own orders |
| **Where** | Storefront → "Orders" |
| **After** | Nothing changes |
| **State** | Built, off |

**How it works**
- The list shows one entry for each store's order, the newest first, a few at a time with "Show more". There is no search and no filter.
- An entry shows the store, the step, the first three items, the total, the time and the order number; "Ready by …" when the store has accepted, or the reason when the order was rejected or cancelled.
- While one of them waits for the store, the list is refreshed by itself every 15 seconds, for at most 10 minutes after the page was opened or shown again. Only the newest 10 orders are read again.
- An order is in the list from the moment it is placed, also when it was rejected or cancelled later.
- A checkout with items from several stores becomes one order per store (BR-ORD-01), and each lives on its own (BR-ORD-13).
- An order has a number people can read, for example `SAIGONBREW_NH_Q1-261227-001` (BR-ORD-10).
- A customer sees only their own orders. For an order of somebody else the answer is the same as for one that does not exist; this holds for all customer data.

| Case | What happens |
|---|---|
| No orders | "No orders yet." with "Start shopping" |
| The list cannot be read | "Could not load your orders." with "Try again". A list that is shown already stays: "Could not check for news. This list may be old." |

**Rules:** BR-ORD-01, BR-ORD-06, BR-ORD-10, BR-ORD-13, BR-USR-02

**Acceptance criteria**
1. Given a checkout with two stores, then both orders are in the list.
2. Given the same customer on another device, then the list is the same.
3. Given another customer, then none of these orders is visible to them.

**Open points**
- How far back the list goes depends on how long orders are kept (open question 59).

---

## MYO-02 See one order

**User story:** As a customer, I want to see where my order is, so that I know when it arrives or why it does not.

| | |
|---|---|
| **Who** | The customer who placed it |
| **Where** | "See the order" in the list of MYO-01, or the order number after the checkout |
| **After** | Nothing changes |
| **State** | Built, off |

**How it works**
- While the order waits, the page says "The shop has not answered yet. It has 5 minutes; an order without an answer is rejected." and is refreshed like the list; "Check again" refreshes it at once.
- When the store has accepted, the customer sees when the order will be ready: time of acceptance plus the preparation time of the store. When the store is late, this time is
  to be updated; no store can tell that yet (BR-FUL-02, BR-STO-08).
- When the stock could not be confirmed, the order is cancelled and the customer is told that the items are no longer reserved (BR-ORD-16).
- Items, prices, delivery fee and total are those of the moment of ordering, whatever the seller changes later (BR-ORD-03, BR-CAT-07).
- The customer sees the address and the phone number they gave, and their note on each item.
- A rejected or cancelled order tells why:

| Reason | Text |
|---|---|
| Out of stock | "The shop ran out of an item." |
| Too busy | "The shop is too busy right now." |
| Closing soon | "The shop is closing." |
| Another reason | "The shop could not take this order." |
| No answer in time | "The shop did not answer in time." |
| Stock not confirmed | "The items are no longer reserved, so this order was cancelled." |
| Cancelled by the customer | "You cancelled this order." |

- A placed order is never changed. To change it, the customer cancels and orders again (BR-ORD-11).

**Rules:** BR-CAT-07, BR-FUL-02, BR-ORD-03, BR-ORD-06, BR-ORD-11, BR-ORD-16, BR-STO-08

**Acceptance criteria**
1. Given an order accepted at 10:00 by a store with 15 minutes of preparation, then the customer sees 10:15.
2. Given a price changed after the order, then the order still shows the old price.
3. Given a store that did not answer in 5 minutes, then the customer sees that the order was rejected.
4. Given an open page with a waiting order, when the store accepts, then the page shows it within 15 seconds without a reload.
5. Given the address of an order of somebody else, then "This order was not found." is shown.

**Open points**
- Whether the customer is also told by email or message at the launch (Q50). Messages to customers are planned for a later phase ([vision.md](../vision.md)).
- How a store tells that it is late.
- Whether the driver's name or phone is shown.

---

## MYO-03 Cancel an order

**User story:** As a customer, I want to cancel an order I no longer want, so that I do not have to pay for it.

| | |
|---|---|
| **Who** | The customer who placed it |
| **Where** | On the order of MYO-02 → "Cancel order…" |
| **Before** | The store has not accepted yet |
| **After** | The order is cancelled and its pieces are back in the store's stock. The other orders of the same checkout stay |
| **State** | Built, off |

**Main flow**
1. The customer presses "Cancel order…".
2. The page asks "Are you sure? The order cannot be brought back." with "Cancel the order" and "Keep it". No reason is asked for.
3. The order shows "Cancelled" and "You cancelled this order."

| Case | What happens |
|---|---|
| The store has not answered yet | The customer can cancel. The pieces go back into the stock by themselves, and the order no longer counts for the store's orders of the day (BR-ORD-09) |
| The 5 minutes of the store are over, but the order is not rejected yet | The customer can still cancel |
| The order is still being checked | It cannot be cancelled, and the customer does not see it yet |
| The order is cancelled already | Nothing changes; the customer sees it as cancelled |
| The store accepted a moment before | "Too late to cancel: the shop has accepted your order." Only the store can cancel now, with a reason ([ORD-05](store-orders.md)) |
| The store rejected a moment before | "This order had already been rejected." |
| No clear answer | The page looks at the order. When that does not tell, "It is not known whether your order was cancelled. Press again: that is safe." |
| The store accepts automatically | There is no time to cancel, because the order is accepted at once (BR-ORD-08) |
| Money | Nothing to give back, because the customer pays on delivery |

**Rules:** BR-ORD-08, BR-ORD-09, BR-ORD-13

**Acceptance criteria**
1. Given a placed order of 2 pieces, when the customer cancels, then the store has these 2 pieces again and the order has left the store's list "Waiting".
2. Given the customer cancels and the store accepts at the same time, then exactly one of them succeeds and the other is told.
3. Given a checkout with two stores, when one order is cancelled, then the other goes on.
4. Given an order of somebody else, then it cannot be cancelled, and the answer does not tell that it exists.

**Open points**
- What a customer can do when the store accepted, but they no longer want the order: there is no way to ask the store.

---

## MYO-04 Report a problem after the delivery

**User story:** As a customer, I want to report an item that is wrong, broken, missing or not as described, so that I get my money back or the right item.

| | |
|---|---|
| **Who** | The customer who placed the order |
| **Where** | Not designed; on the order of MYO-02 |
| **Before** | The order was delivered at most 3 days ago |
| **After** | The store has the report and can decide |
| **State** | Not built, planned for later |

**Decided so far** (BR-ORD-18)

| The customer chooses | Options |
|---|---|
| Which items | One or more items of the order, and how many of each |
| What is wrong | Wrong item, broken, missing, not as described |
| What they want | The money back, or the item sent again |
| Extra, not required | A short note, photos |

| Case | What happens |
|---|---|
| The store agrees | The customer gets the money back or the item again, as chosen |
| The customer wants the item again, but the store has none left | The customer gets the money back |
| The store and the customer do not agree | The marketplace's support decides |
| More than 3 days after the delivery | No report is possible |
| The customer has only changed their mind | This is not a reason; there is no such choice |

**Example:** one of two cups arrives broken. The customer chooses the cup, 1 piece, "broken" and "send again". The store agrees and sends one cup.

**Rules:** BR-ORD-18, BR-PAY-03

**Acceptance criteria**
1. Given an order of 2 cups delivered yesterday, when the customer reports 1 broken cup, then the store sees the item, the number 1, the reason and the wish.
2. Given an order delivered 4 days ago, then no problem can be reported.
3. Given the wish "send again" and no piece left in the store, then the customer gets the money back.
4. Given an order of somebody else, then no problem can be reported, and the answer does not tell that the order exists.

**Open points**
- How long the store has to answer, how money paid in cash is given back, whether the delivery fee is given back, whether the goods go back to the store, and who pays
  for sending an item again (Q55).
- Whether an item sent again is a new order without payment or a second delivery of the same order (Q55).
- Who works for the marketplace's support (Q49).
- The limits for the note and the photos, how long they are kept, and who may see them: both can hold personal data.
- Whether the law asks for more, for example longer than 3 days (Q54).
