# Customer orders

After ordering, the customer follows each order until it arrives. An order belongs to one store; a cart with items from three stores becomes three orders.

| Id | Function | State |
|---|---|---|
| MYO-01 | See my orders | Demo |
| MYO-02 | See one order | Not built |
| MYO-03 | Cancel an order | Not built |

**What the page does today:** "Orders" in the storefront shows only demonstration orders kept in this browser, with the text "Demo orders, stored in this
browser. No shop has received them." Real orders are stored by the marketplace, but no customer can see them yet. These three functions must exist before real customers may order (open question 74).

**The steps of an order** (BR-ORD-06). The words that customers will read are not decided; these are ours.

| Step | Meaning for the customer | Can the customer cancel? |
|---|---|---|
| Being checked | The marketplace checks price, stock and store. Takes seconds | Not decided |
| Placed | The store has 5 minutes to answer | Yes |
| Accepted | The store prepares the order; the time when it is ready is known | No, only the store |
| Being prepared | | No, only the store |
| Ready | Waits for the driver | No, only the store |
| On its way | The driver has it | No |
| Delivered | The customer has it and has paid | No |
| Completed | The cash was compared with the partner's report. Nothing changes for the customer | No |
| Rejected | The store said no, or did not answer in 5 minutes | – |
| Cancelled | By the customer, by the store, or by the marketplace when the stock could not be confirmed | – |
| Delivery failed | The driver could not hand it over | – |

---

## MYO-01 See my orders

**User story:** As a customer, I want a list of my orders, so that I see at a glance what is coming and what I ordered before.

| | |
|---|---|
| **Who** | The signed-in customer; only their own orders |
| **Where** | Storefront → "Orders" |
| **After** | Nothing changes |
| **State** | Demo |

**Decided so far**
- A checkout with items from several stores becomes one order per store (BR-ORD-01), and each lives on its own (BR-ORD-13).
- An order has a number people can read, for example `SAIGONBREW_NH_Q1-261227-001` (BR-ORD-10).
- A customer sees only their own orders. For an order of somebody else the answer is the same as for one that does not exist; this holds for all customer data.

**Rules:** BR-ORD-01, BR-ORD-06, BR-ORD-10, BR-ORD-13, BR-USR-02

**Acceptance criteria**
1. Given a checkout with two stores, then both orders are in the list.
2. Given the same customer on another device, then the list is the same.
3. Given another customer, then none of these orders is visible to them.

**Open points**
- How far back the list goes depends on how long orders are kept (open question 59).
- Whether orders of one checkout are shown together.
- Whether the list can be filtered or searched.

---

## MYO-02 See one order

**User story:** As a customer, I want to see where my order is, so that I know when it arrives or why it does not.

| | |
|---|---|
| **Who** | The customer who placed it |
| **Where** | Not designed; from the list of MYO-01 |
| **After** | Nothing changes |
| **State** | Not built |

**Decided so far**
- When the store has accepted, the customer sees when the order will be ready: time of acceptance plus the preparation time of the store. When the store is late, this time is
  updated (BR-FUL-02, BR-STO-08).
- When the stock could not be confirmed, the order is cancelled and the customer is told that the items are no longer reserved (BR-ORD-16).
- Items, prices, delivery fee and total are those of the moment of ordering, whatever the seller changes later (BR-ORD-03, BR-CAT-07).
- A placed order is never changed. To change it, the customer cancels and orders again (BR-ORD-11).

**Rules:** BR-CAT-07, BR-FUL-02, BR-ORD-03, BR-ORD-06, BR-ORD-11, BR-ORD-16, BR-STO-08

**Acceptance criteria**
1. Given an order accepted at 10:00 by a store with 15 minutes of preparation, then the customer sees 10:15.
2. Given a price changed after the order, then the order still shows the old price.
3. Given a store that did not answer in 5 minutes, then the customer sees that the order was rejected.

**Open points**
- Which text the customer reads for each reason of a rejection (out of stock, too busy, closing soon, other, no answer).
- Whether the customer is also told by email or message at the launch (Q50). Messages to customers are planned for a later phase ([vision.md](../vision.md)).
- How a store tells that it is late.
- Whether the driver's name or phone is shown.

---

## MYO-03 Cancel an order

**User story:** As a customer, I want to cancel an order I no longer want, so that I do not have to pay for it.

| | |
|---|---|
| **Who** | The customer who placed it |
| **Where** | Not designed; on the order of MYO-02 |
| **Before** | The store has not accepted yet |
| **After** | The order is cancelled and its pieces are back in the store's stock. The other orders of the same checkout stay |
| **State** | Not built |

**Decided so far**

| Case | What happens |
|---|---|
| The store has not answered yet | The customer can cancel. The pieces go back into the stock by themselves (BR-ORD-09) |
| The store accepted a moment before | Too late: only the store can cancel now, with a reason ([ORD-05](store-orders.md)) |
| The store accepts automatically | There is no time to cancel, because the order is accepted at once (BR-ORD-08) |
| Money | Nothing to give back, because the customer pays on delivery |

**Rules:** BR-ORD-08, BR-ORD-09, BR-ORD-13

**Acceptance criteria**
1. Given a placed order of 2 pieces, when the customer cancels, then the store has these 2 pieces again and the order has left the store's list "Waiting".
2. Given the customer cancels and the store accepts at the same time, then exactly one of them succeeds and the other is told.
3. Given a checkout with two stores, when one order is cancelled, then the other goes on.
4. Given an order of somebody else, then it cannot be cancelled, and the answer does not tell that it exists.

**Open points**
- Whether an order that is still being checked can be cancelled.
- Whether the customer must give a reason.
- What a customer can do when the store accepted, but they no longer want the order: there is no way to ask the store.
