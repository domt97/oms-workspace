# Business requirements

What the marketplace must do, for whom and why, in plain words. Rule ids such as BR-ORD-08 lead to the exact rule.

## 1. Purpose and readers

This document is for people who decide, plan, test or join the project, and who do not read code. It explains the needs behind
the system and says what is built and what is missing.

How each function works, step by step, is in the [functional specification](requirements/README.md).

It decides nothing. The rules are decided in [business-rules.md](business-rules.md); when the two disagree, that file is right.
Decisions with their reasons are in the [ADRs](adr/), and technical gaps in [open-questions.md](open-questions.md).

States used here:

| State | Meaning |
|---|---|
| Built | It works in the software. Nothing is open to the public yet, and what concerns orders waits until placing orders is on. |
| Built, off | It works, and a switch keeps it closed until the launch conditions are met (section 8). |
| Partly built | Some of it works; the text says what is missing. |
| Not built | Decided, no software yet. |
| Later | Wanted, but not for the first launch. |

## 2. The business in one page

We run an online marketplace. Many independent sellers offer goods in one place, and a customer buys from several of them in one go.
It launches in **Vietnam**, in Vietnamese đồng, and must be able to grow to other countries and currencies without being rebuilt
(BR-MER-01).

- **A merchant is a seller's business**, often a chain. It has one or more **stores**; each store has its own opening hours,
  products, prices and stock (BR-MER-02).
- **Merchants are kept apart.** A merchant never sees another merchant's stores, stock or orders.
- **Customers belong to the marketplace**, not to a merchant. One account buys from every store (BR-USR-02).
- **Goods come from stock.** Every item is counted. Food cooked to order is not part of the product (BR-CAT-05).
- **A delivery partner brings the goods.** The customer pays the delivery fee and, at first, pays the driver in cash (BR-FUL-01,
  BR-PAY-04).

**The main promise: the marketplace takes an order only when the store can really serve it.** The store is open, the item is on
sale, and the stock is held for this order. The customer should never pay for something that turns out to be sold out, and the store
should never see an order it cannot fill.

How the platform earns money: a commission on completed orders is planned for a later phase; its rate is not decided (BR-PAY-06).

No business targets are written down yet, such as the number of merchants, orders per day or a launch date. Section 9 lists this as open.

## 3. People and roles

| Who | What they do | Rules |
|---|---|---|
| **Customer** | Browses, fills a cart, orders, follows and cancels orders | BR-USR-01, BR-USR-02 |
| **Owner** of a merchant | Everything for the merchant: opens stores, invites people, manages products, stock and orders. Exactly one per merchant | BR-USR-06, BR-MER-08 |
| **Manager** | Runs the assigned stores: settings, hours, products, stock, orders; invites staff for these stores | BR-USR-06, BR-MER-07 |
| **Staff** | Handles the orders of the assigned stores; can look at products and stock, not change them | BR-USR-06 |
| **Platform admin** | Transfers ownership and helps in special cases; will also suspend and reactivate a merchant (not built). Signs in separately, inside our network | BR-MER-06, BR-USR-13 |
| **Delivery partner** | Collects the goods, delivers them, takes the cash and settles it with us. Simulated for now | BR-FUL-01, BR-PAY-04 |

**One person, one account.** The same account can buy as a customer and work for one or several merchants (BR-USR-14, BR-MER-09). The
account alone gives no access to a merchant: that comes from registering one or accepting an invitation.

## 4. Scope

| First launch | Later | Not planned |
|---|---|---|
| Sellers register and run their stores, products and stock | Online payment and refunds | Real payment companies (online payment is simulated) |
| Customers have an account and one cart for all stores | Ordering for a later time, at most until the next day | Real delivery companies (delivery is simulated) |
| One checkout, one order per store | Pickup at the store | Orders taken at a till or entered by staff |
| Stores accept, prepare and hand over orders | Vouchers of the platform and of shops | Orders without an account |
| Delivery with a fee, paid in cash | Commission and payouts to merchants | One order sent in several parcels |
| Customers see and cancel their orders | Search across all stores | Company invoices, loyalty points |
| Confirmed email, forgotten password | Messages to customers, returns, a delivery area per store, reports, a second country | Ordering across borders |

"Not planned" means until we decide otherwise. The phases are a proposal in [vision.md](vision.md), section 7.

**What "simulated" means:** no real delivery company is connected, and connecting one is not planned yet. As long as that is so, nobody actually picks
up and delivers a parcel, also after the last step of section 8. Whether real customers may order before that is open (section 9).

## 5. Main journeys

The names, prices and times are examples.

### 5.1 A seller opens a store

*Hoa runs a small coffee chain. She creates an account, registers her business and becomes its owner at once. She opens a store, sets
its hours to 07:00–22:00, uploads 40 products from an Excel file and enters the stock. Then she invites Minh as staff of this store. Minh
creates his own account and accepts the invitation.*

- Sellers register themselves, without our approval (BR-MER-06). One account registers at most 5 merchants (BR-MER-11).
- An invitation works once and for 7 days (BR-MER-10).
- A new product starts with no stock, so it cannot be sold by mistake (BR-CAT-03).

State: built.

### 5.2 A customer orders from two stores

*Lan puts 2 bags of coffee at 145,000 đồng from one store and a bowl at 79,000 đồng from another into her cart. For the coffee she adds the
note "please grind it medium". She types her address and sees a delivery fee of 25,000 đồng per store. The total is 419,000 đồng. She
presses "Place order" once and gets two orders, one from each store. Because this is her first order, she has confirmed her email address before.*

| | Goods | Delivery | Order |
|---|---|---|---|
| Coffee store | 290,000 | 25,000 | 315,000 |
| Homeware store | 79,000 | 25,000 | 104,000 |
| **Together** | 369,000 | 50,000 | **419,000** |

- **The cart holds nothing.** Prices and stock in it are only current information; stock is held when the order is placed (BR-CRT-03,
  BR-INV-02).
- **No surprises.** If a price or the delivery fee has changed since Lan saw it, nothing is ordered. She sees the new amount and confirms
  again (BR-CRT-08, BR-PRC-03). One gap is accepted: a price that changes in the last seconds, after this check, still counts for the order.
- **All or nothing.** If the bowl is sold out at that moment, the coffee is not ordered either. Lan sees why and decides (BR-ORD-14). The price of this rule:
  one closed store or one sold-out item stops the whole cart until she removes it. Setting items aside for later is not decided (open question 92).
- **Pressing twice orders once** (BR-ORD-05).

State: the cart is built. Placing the order is built, off. The checkout page is still a demonstration that orders nothing, and the confirmed email
is not built.

### 5.3 The store accepts or rejects

*The coffee store has 5 minutes. Minh sees the order with Lan's note and accepts it. The homeware store does not react, so its order
is rejected by itself and the bowl goes back into stock. The coffee order goes on.*

- A store can also accept every order automatically (BR-STO-05).
- A rejection needs one of four fixed reasons: out of stock, too busy, closing soon, other (BR-ORD-17).
- The store sees the items and the notes, but not the customer's name, phone or address (BR-ORD-17).
- After placement each order lives on its own (BR-ORD-13).

State: accepting and rejecting are built, but no order arrives while placing orders is off. The store's page does not show the note yet, and no
page shows the customer the store's decision.

### 5.4 Delivery and cash

*When Minh accepts, a driver is booked and Lan sees when the order will be ready. Minh marks it as being prepared, then as ready. The driver
picks it up, delivers it and takes 315,000 đồng in cash. Later the partner sends us its report. The amount matches, so the order is completed.
Had the report said 300,000 đồng, the order would stay "delivered" and be marked for someone to check.*

- The driver is booked at acceptance, so that driving and preparing happen at the same time (BR-FUL-03).
- Every difference between our orders and the partner's report is marked: missing, extra or another amount (BR-PAY-04).

State: the delivery fee is built, off; no page shows it yet. The rest is not built.

### 5.5 Cancelling

*Lan changes her mind two minutes after ordering. The store has not accepted yet, so she cancels the order herself and the goods go back
into stock. After the store has accepted, only the store can cancel, and it must give a reason.*

- When a store cancels after accepting, the goods go back into stock only if it says they can be sold again (BR-ORD-09).
- A placed order is never changed. To change it, cancel and order again (BR-ORD-11).

State: cancelling by the customer is built, but no page offers it yet; cancelling by the store is not built. Whether a store must be able to cancel already at launch is open (section 9).

### 5.6 Deleting the shopping profile

*Lan deletes her profile. Her saved name, phone number and cart are to be gone. Her login still works, and orders already placed keep the
name, phone number and address they need for delivery.*

State: deleting the profile is built; the cart still stays for now, and the page says so. Closing the whole account is needed before the public
launch and is not designed (BR-USR-18).

### The life of an order

```mermaid
flowchart LR
    checked[Being checked] --> placed[Placed]
    checked --> refused[Refused: nothing ordered]
    placed --> accepted[Accepted]
    placed --> rejected[Rejected by the store or after 5 minutes]
    placed --> cancelled[Cancelled by the customer]
    accepted --> preparing[Being prepared]
    preparing --> ready[Ready]
    ready --> delivering[On its way]
    delivering --> delivered[Delivered]
    delivering --> failed[Delivery failed]
    delivered --> completed[Completed: cash matched]
```

A store may also cancel after accepting. The exact statuses are in BR-ORD-06. Built, off: up to "Accepted", "Rejected" and "Cancelled by the customer".

## 6. Requirements by area

### Sellers and stores

| Need | Rules | State |
|---|---|---|
| Sellers start without waiting for us | BR-MER-04, BR-MER-06, BR-MER-11 | Built |
| We can stop a merchant from taking new orders; orders already placed run to their end | BR-MER-05 | Partly built: an order for a suspended merchant would be refused, but there is no way yet to suspend one. What else it may do is open (Q35) |
| Owners give people exactly the access they need, per store | BR-MER-07, BR-MER-10, BR-USR-03, BR-USR-06 | Built |
| A store takes orders only while it is active and open; it can close for a holiday or when staff are missing | BR-STO-02, BR-STO-04 | Built; hours past midnight are not possible |
| A store can limit its orders per day | BR-STO-07 | Built, off |
| A store sells in one currency, fixed when it is created | BR-STO-09 | Built; several countries come later |

### Products and stock

| Need | Rules | State |
|---|---|---|
| Sellers manage products with variants, prices and pictures, one by one or by Excel file | BR-CAT-10, BR-CAT-11, BR-CAT-13, BR-CAT-17 | Built |
| Customers see only products on sale | BR-CAT-01 | Built |
| Customers see "in stock", "only 3 left" or "sold out", never the exact number | BR-CAT-04 | Partly built: the pages show only this, but the exact number still travels to the browser |
| An item is never sold twice: stock is held for an order, and given back if the order fails | BR-INV-01, BR-INV-02, BR-INV-04 | Built |
| Every stock change can be traced to its cause | BR-INV-05 | Built |

### Customers and accounts

| Need | Rules | State |
|---|---|---|
| One account for shopping and working | BR-USR-14 | Built |
| Accounts are hard to break into: strong passwords, limited attempts, automatic sign-out | BR-USR-09, BR-USR-10, BR-USR-17 | Built |
| A forgotten password can be reset by its owner | BR-USR-11 | Not built; a platform admin does it by hand |
| We can reach a customer: a confirmed email address before the first real order | BR-USR-16 | Not built |
| Name and phone are typed once and fill in the checkout; addresses are not saved | BR-USR-15 | Built |
| Customers can delete their data | BR-USR-18 | Partly built: the profile only |

### Cart and checkout

| Need | Rules | State |
|---|---|---|
| One cart for all stores, the same on every device | BR-CRT-01, BR-CRT-05 | Built; closed after 7 days without activity |
| A cart has sensible limits: 99 pieces per item, 100 different items, 10 stores | BR-CRT-02, BR-CRT-07 | Built |
| Problems are shown, never silently removed | BR-CRT-03 | Built |
| A note per item, up to 100 characters, for the store | BR-CRT-09 | Built, off; the customer's page has no field for it and the store's page does not show it yet |
| No order at a price the customer has not seen | BR-CRT-08 | Built, off; the web page is missing. A change in the last seconds can still pass |

### Orders

| Need | Rules | State |
|---|---|---|
| Each store gets its own order, with a number people can read | BR-ORD-01, BR-ORD-10 | Built, off |
| Everything is checked again when the order is placed | BR-ORD-02, BR-ORD-14 | Built, off |
| A placed order keeps its prices, whatever the seller changes later | BR-ORD-03, BR-CAT-07 | Built, off |
| Stores answer quickly: 5 minutes, or the order is rejected | BR-ORD-08, BR-ORD-17 | Built; no order arrives while placing orders is off |
| Customers follow their orders, with the store's decision and the promised time | BR-FUL-02 | Built, no page |
| Customers cancel before acceptance, stores after it | BR-ORD-09 | For customers built, no page; for stores not built |
| A customer reports an item that is wrong, broken, missing or not as described within 3 days and gets the money back or the item again | BR-ORD-18 | Later |

### Payment and delivery

| Need | Rules | State |
|---|---|---|
| Each store chooses where it delivers | BR-STO-10 | Later; until then every store delivers everywhere |
| The delivery fee is known before ordering | BR-PRC-03 | Built, off; a flat 25,000 đồng per order from the simulated partner. The web page is missing |
| Prices include tax; there is no service fee and no tip | BR-PRC-01 | Built |
| The store prepares and hands over, and the delivery is followed to the door | BR-FUL-03 | Not built |
| Every đồng a driver collects is accounted for | BR-PAY-04 | Not built |
| Online payment: one payment for the whole checkout, refunds per order | BR-PAY-01, BR-PAY-05 | Later |
| Vouchers | BR-PRC-04 | Later |
| Commission and payouts | BR-PAY-06 | Later |

## 7. Quality needs

| Need | What it means | State |
|---|---|---|
| **Correct** | No double order, no lost order, no oversold item, also when a part of the system stops in the middle | Built, off, for everything up to the store's decision |
| **Honest** | When something cannot be checked, the page says so. It does not guess, and an unknown stock is not shown as "sold out" (BR-CRT-08, BR-CAT-04) | Built in the cart |
| **Private** | Name, phone and address are seen only by those who need them. The store does not get them, unless the customer writes them into a note. They must not appear in technical logs (BR-ORD-15, BR-USR-07, BR-CRT-09) | Partly built: the database's own logs can still hold them (open question 71). How long orders keep them is open |
| **Separate** | A merchant can never reach another merchant's data | Built; stock numbers of a product can still be read without signing in |
| **Traceable** | Every stock change, and every step of an order, records who or what caused it and when (BR-INV-05, BR-ORD-06) | Built |
| **Fast enough** | No targets are set, and the system has not been measured under realistic load | Open |
| **Always reachable** | No targets are set. The system runs only on developers' machines so far; there is no shared or public environment, and no alarms (open questions 70, 75) | Open |

## 8. Launch conditions

Real orders stay closed until the whole process works, not just its first half. The product owner set these conditions; the technical list is gate D1 in
[ADR 0007](adr/0007-checkout-placement.md).

| Step | What it brings | How we see that it works | State |
|---|---|---|---|
| M1 | A cart becomes real orders | One order per store, and the stores can accept them | Built, off |
| M2 | Real checkout page, the customer's orders, cancelling before acceptance | A customer does all of it in the browser | The services are built, the pages are not |
| M3 | Preparing, ready, booking the driver, following the delivery | An order reaches "delivered" | Not built |
| M4 | Comparing the collected cash with the partner's report | An order reaches "completed" | Not built |
| M5 | Confirmed email and forgotten password | An order without a confirmed email is refused | Not built |
| M6 | Deleting the profile also deletes the cart | The cart is empty afterwards | Not built |
| M7 | Final checks, then opening | Real orders are open | Not built |

The steps come from [ADR 0011](adr/0011-cart-service.md), part B; the product owner confirms each one before it starts.

**Also needed before the public can use it**, and in none of the steps above:
- a lawyer's check of the personal-data rules (open question 87);
- a way to close a whole account (open question 88);
- a decision on checking new sellers (Q37); until then registration stays inside our network (open question 33);
- a check of the limit on new accounts (30 per hour from one network address) against real numbers (BR-USR-10).

Open, and not yet decided whether they must be settled before the opening: Q47, Q49 to Q52 and Q54 to Q56 (section 9).

**To decide with the first shared environment:** alarms, how the sign-in keeps running when a machine fails, and where logs are kept (open questions
70, 75, 78). Backups are not written down anywhere yet; they belong in the same decision.

## 9. Open business questions

The product owner decides these. The proposals are not decisions.

| Question | Why it matters | Proposal |
|---|---|---|
| May real customers order while delivery is only simulated? | Nobody would bring the goods | No: connect a real delivery partner first |
| What are the targets: merchants, orders per day, launch date? | Without them nobody can say whether the system is fast or large enough | Set them before M7 |
| May a store cancel an accepted order already at launch? (open question 94) | Without it we correct such an order by hand | Decide before M3 |
| May two accounts use the same email address? (open question 77) | It decides how a forgotten password works | Decide before M5 |
| How long do orders keep name, phone, address and notes? (open question 59) | Privacy, and the law | Decide before M7, with the lawyer |
| What may a suspended merchant still do? (Q35) | Sign in, see data, get paid | Look but not change; open orders finish; payouts wait |
| Do we check new sellers before they sell? (Q37) | Fraud, against an easy start | Not at first; add an approval step if needed |
| May a collection be filled while its store is closed? (Q41) | Small; today it is possible | Allow it |
| When does a merchant get its money for cash orders, and with which commission? (Q47, BR-PAY-06) | With a real delivery partner we hold the merchants' money from the first delivery on | Every week, for completed orders, with one rate per merchant |
| How exactly is a reported problem settled? (Q55, BR-ORD-18) | Nothing says how money paid in cash is given back, or how long the store may take to answer | The store has 2 days, then our support decides; the money goes back by bank transfer and is taken from the merchant's next payout, the delivery fee only when the whole order was wrong; the customer keeps the goods unless the store pays to get them back; the store pays for sending an item again, as a new order without payment |
| Who works for the marketplace, and what may they see? (Q49) | Support, cash and returns need people; today there is only a platform admin without a page | A support role and a finance role; every access is recorded |
| How does a customer hear about a rejected or failed order? (Q50) | Otherwise they find out only by opening the page | An email at launch for bad news, the page for the rest |
| Which goods are forbidden, and who takes them down? (Q51) | Nobody but the seller can take a fake product off sale today | A public list, a way to report, and an action for us |
| Who pays for a failed delivery, and may someone who often refuses still order with cash? (Q52) | A failed delivery can cost money, and refusing is free | We pay at first; no cash orders after 3 failures in 90 days that the customer caused |
| Must each store's delivery area be ready before real customers order? (Q56, BR-STO-10) | Without it a customer in Hà Nội can order from a store in Hồ Chí Minh City for the same fee | Yes, or at first limit both the stores and the delivery addresses to one province |
| Which other laws apply: registering a marketplace, tax, invoices, consumer rights? (Q54) | It can force data that we do not ask for today | Ask the lawyer, together with personal data |

## 10. Terms

| Term | Meaning |
|---|---|
| Merchant | A seller's business with one or more stores |
| Store | One branch, with its own hours, products and stock |
| Item (SKU) | One sellable variant, for example "Arabica, 250 g" |
| Cart | What a customer has picked; it holds no stock and fixes no price |
| Checkout | Pressing "Place order" once; it creates one order per store |
| Order | What one store has to deliver to one customer |
| Hold | Stock set aside for an order until it is placed |
| Cash on delivery | The customer pays the driver |
| Delivery partner | The company that brings the goods; simulated for now |

More terms, with their technical meaning: [glossary.md](glossary.md).
