# Delivery and cash

An outside delivery partner brings every order to the customer and collects the money. For now this partner is **simulated**: nobody actually picks up or brings
anything, and connecting a real one is not planned yet (BR-FUL-01). Pickup by the customer at the store is planned for later.

**Open for the whole area:** may real customers order while delivery is only simulated? Proposal: no ([business-requirements.md](../business-requirements.md), section 9).

| Id | Function | State |
|---|---|---|
| DLV-01 | Book a driver | Not built |
| DLV-02 | Follow the delivery | Not built |
| DLV-03 | Handle a failed delivery | Not built |
| DLV-04 | Compare the collected cash | Not built |

The delivery fee before ordering is [CHK-02](checkout.md) (built, off; the simulated partner asks ₫25,000 for every order).

**Example for all four:** Lan orders coffee for ₫290,000 with a delivery fee of ₫25,000. The driver has to collect ₫315,000.

---

## DLV-01 Book a driver

**User story:** As a store, I want a driver to be ordered when I accept, so that the goods are picked up when they are ready.

| | |
|---|---|
| **Who** | The system, by itself |
| **Where** | No page |
| **Before** | The store has accepted the order (BR-FUL-03) |
| **After** | The partner has one booking for this order |
| **State** | Not built |

**Decided so far**
- One booking per order. A checkout with three stores has three bookings and three drivers may come (BR-FUL-01).
- The driver is booked at acceptance, not when the goods are ready: driving and preparing happen at the same time (BR-FUL-03).
- The partner gets the amount to collect, which is the total of the order (BR-PAY-04).
- While the partner cannot be reached, the system tries again without an end. From the third try the store sees "No driver yet" and may cancel (ORD-05).
- When the partner refuses for good, nobody tries again and the store is told to cancel. The platform gets an alert in both cases.
- When the store cancels, the booking is cancelled too (BR-ORD-09).

**Rules:** BR-FUL-01, BR-FUL-03, BR-PAY-04

**Acceptance criteria**
1. Given an accepted order of ₫315,000, then there is exactly one booking, with ₫315,000 to collect.
2. Given the booking is sent again after a lost answer, then there is still only one.
3. Given a rejected order, then there is no booking.

**Open points**
- Who pays when the partner charges another fee than the one on the order. The customer pays only the fee they saw (BR-PRC-03).

---

## DLV-02 Follow the delivery

**User story:** As a customer and as a store, I want to know where the order is, so that nobody has to call.

| | |
|---|---|
| **Who** | The partner reports; customer and store see it |
| **Where** | Not designed; customer: [MYO-02](customer-orders.md), store: the order in the Seller Centre |
| **After** | The order has the new step |
| **State** | Not built |

**Decided so far** (BR-FUL-03, BR-ORD-06)

| Message of the partner | Step of the order |
|---|---|
| Driver found | Unchanged |
| Picked up | On its way |
| Delivered | Delivered; the amount counts as collected (BR-PAY-04) |
| Failed | Delivery failed ([DLV-03](#dlv-03-handle-a-failed-delivery)) |

**Acceptance criteria**
1. Given an order that is ready, when the partner reports "picked up", then it is on its way.
2. Given the same message arrives twice, then nothing changes the second time.
3. Given the messages "delivered" and "picked up" arrive in the wrong order, then the order stays delivered.
4. Given an accepted order that nobody marked as ready, when the partner reports "picked up", then it is on its way.

**Open points**
- What else the store sees about the driver.
- How long we wait for a message before somebody looks into it, and who ends such an order (open question 98).

---

## DLV-03 Handle a failed delivery

**User story:** As a store, I want to know that an order did not arrive, so that I can take the goods back and correct my stock.

| | |
|---|---|
| **Who** | The partner reports; the store acts |
| **Where** | Not designed |
| **After** | The order has ended as "Delivery failed". No money was collected |
| **State** | Not built |

**Decided so far**
- The pieces do **not** go back into the stock by themselves, because nobody knows in which state they come back. The store looks at them, and an owner or
  manager enters what can be sold again ([STK-02](stock.md)) (BR-ORD-09, BR-USR-06).
- This holds too when it failed before the driver had the goods. The store is then told that they are still there.
- The order cannot be delivered a second time: it has ended (BR-ORD-06). The customer orders again.

**Rules:** BR-FUL-03, BR-ORD-06, BR-ORD-09

**Acceptance criteria**
1. Given a failed delivery of 2 pieces, then the stock is unchanged until somebody enters the return.
2. Given a failed delivery, then the order is not expected in the partner's report of collected cash.

**Open points**
- Who pays the delivery fee and the way back, and whether a customer who often is not there may still order with cash (Q52).

---

## DLV-04 Compare the collected cash

**User story:** As the marketplace, I want to compare every đồng the drivers collected with our orders, so that no money is lost unnoticed.

| | |
|---|---|
| **Who** | The marketplace's own staff. Which role is not decided |
| **Where** | Not designed |
| **Before** | The partner has sent its report of collected cash |
| **After** | Matching orders are completed; every difference is marked |
| **State** | Not built |

**Decided so far** (BR-PAY-04)

| The report says | What happens |
|---|---|
| ₫315,000 for Lan's order | It matches: the order is completed |
| ₫300,000 | Another amount: the order stays "Delivered" and is marked |
| Nothing about Lan's order | Missing: the order stays "Delivered" and is marked |
| An order we do not know, or that was not delivered | Extra: the line is marked |

**Rules:** BR-ORD-06, BR-PAY-04

**Acceptance criteria**
1. Given 10 delivered orders and a report with the same 10 amounts, then all 10 are completed and nothing is marked.
2. Given one amount is ₫15,000 too low, then 9 are completed and 1 is marked with both amounts.
3. Given the same report is read twice, then the result is the same as after the first time.

**Open points**
- How the report arrives (file, message, page), how often, and after how many days an order without a line counts as missing.
- Who works on a marked difference (Q49), and how it is closed.
- When the merchants get their part of the collected cash: payouts are a later phase (BR-PAY-06), but with a real partner we would hold the money from the first delivery on (Q47).
- What a problem reported after the delivery ([MYO-04](customer-orders.md)) changes in the money of an order (Q55).
- Online payment is a later phase, too (BR-PAY-01).
