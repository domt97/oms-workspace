# Checkout

The customer turns the cart into orders: one order for each store. Either every store's order is placed, or none is.

| Id | Function | State |
|---|---|---|
| CHK-01 | Enter the delivery data | Demo |
| CHK-02 | See the delivery fee | Built, off; no page |
| CHK-03 | Place the order | Built, off; the page is a demo |
| CHK-04 | See the result | Built, off; no page |

**Today** the page shows "Demo checkout: orders are simulated in this browser…". Its "Place order" orders nothing and tells no store: it empties the cart, keeps the simulated orders in this browser and opens the page of own orders with them.
The descriptions below say how the real checkout works. The texts of its page are not written yet.

**Acceptance criteria in this area** can be checked only once placing orders is on and the real page exists.

**Limits for every checkout**

| What | Limit | Rule |
|---|---|---|
| Stores | 10 | BR-ORD-14 |
| Payment | Cash on delivery only at first; online payment comes later | BR-ORD-06, BR-PAY-01 |
| Delivery fee | 25,000 đồng per order, from a simulated partner | BR-PRC-03 |
| A shown delivery fee counts for | 24 hours | [ADR 0007](../adr/0007-checkout-placement.md) |

---

## CHK-01 Enter the delivery data

**User story:** As a customer, I want to say who receives the goods and where, so that the driver finds the right person.

| | |
|---|---|
| **Who** | The signed-in customer |
| **Where** | Cart → "Check out" |
| **Before** | The cart has at least one item, and no item or store has a problem |
| **After** | The data are ready for the order. They are not saved anywhere else |

**Main flow**
1. The page fills in the name and phone number from the customer's profile, if there is one.
2. The customer changes them if somebody else receives the goods, types the address and picks the province or city from a list.
3. The same data are used for the orders of all stores.

**Other flows**

| Case | What happens |
|---|---|
| No profile yet | Name and phone are empty and must be typed |
| The name or phone is changed here | The profile stays as it is |
| The cart is empty | The cart page opens |
| The cart cannot be read | "Could not load your cart." with "Try again" |
| The phone number is not valid | "Enter a phone number, e.g. 0901 234 567, or with the country code: +84…" Placing the order is off |
| An item or store has a problem | "Some items need attention." with a link to the cart. Placing the order is off |

**Fields**

| Field | Required | Longest |
|---|---|---|
| Recipient name | Yes | 255 characters |
| Phone | Yes | 32 characters |
| House number and street | Yes | 255 |
| More about the address, for example floor or building | No | 255 |
| Ward | No | 100 |
| District | No | 100 |
| City or province, picked from a list (BR-ORD-15) | Yes | 100 |
| Postal code | No | 20 |

The demo page has one address field, one note for all stores, and the choice "Cash on delivery" or "Pay online (demo)". The real page has the fields above, and the note
moves to each item (CART-04).

**Privacy:** these data are personal. Stores do not see them in the Seller Centre, and they must not appear in technical logs.

**Rules:** BR-USR-15, BR-ORD-15, BR-ORD-17

**Acceptance criteria**
1. Given a customer with a profile, when the checkout opens, then name and phone are filled in and can be changed.
2. Given an empty name, phone or street, or no chosen province or city, then the order cannot be placed.
3. Given a changed phone number, when the order is placed, then the order has the new number and the profile the old one.
4. Given an order for two stores, then both orders have the same recipient and address.

**Open points**
- The page does not check the longest lengths yet (open question 68).
- Which official list of provinces is used, and whether the field "District" stays.

---

## CHK-02 See the delivery fee

**User story:** As a customer, I want to know the delivery fee of each store before I order, so that I know the full amount to pay.

| | |
|---|---|
| **Who** | The signed-in customer |
| **Where** | Checkout, after the address is typed |
| **Before** | The delivery address is complete |
| **After** | Each store has a fee, and the page can show the total |

**Main flow**
1. The page asks for the fee of every store in the cart, for this address.
2. Each store's fee is shown, for example ₫25,000.
3. The page shows the total: all items and all delivery fees.

**Example:** coffee for ₫290,000 from one store and a bowl for ₫79,000 from another. Two deliveries at ₫25,000. The total is ₫419,000, paid as ₫315,000 and ₫104,000
to two drivers.

**Other flows**

| Case | What happens |
|---|---|
| No delivery from this store to this address | The customer is told for which store. The order cannot be placed with this store's items |
| The fee cannot be read now | The customer can ask again in a moment |
| The address is changed | The fees are asked for again |

**Rules:** BR-PRC-01, BR-PRC-03, BR-FUL-01

**Acceptance criteria**
1. Given items of two stores, when the fees are shown, then there are two fees, and the total contains both.
2. Given one store without delivery to the address, then the page names this store and the order cannot be placed.
3. Given a fee that was shown more than 24 hours ago, when the order is placed, then nothing is ordered and the current fee is shown.

---

## CHK-03 Place the order

**User story:** As a customer, I want to order everything in my cart with one press, so that I do not have to order at each store.

| | |
|---|---|
| **Who** | The signed-in customer |
| **Where** | Checkout → "Place order" ("Place 2 orders" for two stores) |
| **Before** | Delivery data are complete, every fee is shown, no item or store has a problem |
| **After** | One order per store, with its number, prices, fee and address. The stock is held for these orders. The cart is empty |

**Main flow**
1. The customer presses the button.
2. The system checks the items and stores for problems, and compares the current prices with the ones the page showed.
3. The cart is locked. Nothing in it can be changed until the result is known.
4. The system checks every store again: open, not suspended, daily limit not reached, items on sale, fee unchanged.
5. The stock of all items is held.
6. All orders are placed. Usually this takes a few seconds.
7. The customer sees the result (CHK-04), and each store gets its order (ORD-01).

**Other flows**

| Case | What happens |
|---|---|
| A store closed, or an item sold out, since the page was opened | Nothing is ordered. The cart is shown with the problem |
| A price changed since the page was opened | Nothing is ordered. The new prices are shown and the customer confirms again |
| A price cannot be read now | Nothing is ordered: try again in a moment |
| The cart was changed on another device | Nothing is ordered. The cart is shown again |
| One store or item fails the checks | Nothing is ordered, also not at the other stores. The reasons are shown (CHK-04), and the cart is open again |
| The button is pressed twice, or in two tabs | There is one checkout, not two |
| Another tab already started the order with another address | The first one counts. The page must say that the address of that order is used |
| No clear answer | The page looks up what happened before the customer can send anything again |
| The connection is lost after the press | The order goes on. The customer finds the result later |
| A price changes in the last second, after the check | The order is placed with the new price |
| Placing orders is not open | Nothing is ordered, and the page says so |

**Rules:** BR-ORD-01 to 05, BR-ORD-14, BR-CRT-04, BR-CRT-08, BR-PRC-03, BR-MER-05, BR-STO-04, BR-STO-07, BR-INV-02

**Acceptance criteria**
1. Given items of two stores without problems, when the order is placed, then there are two orders with their own numbers, and the cart is empty.
2. Given two stores, one with too little stock, when the order is placed, then there is no order at all and the stock of both stores is as before.
3. Given an item shown at ₫145,000 that now costs ₫150,000, when the customer presses the button, then nothing is ordered and ₫150,000 is shown.
4. Given the button is pressed twice, then the customer has one order per store.
5. Given a placed order, when the store later changes the price or name of the product, then the order keeps the old ones.
6. Given a store that has reached its daily limit, when the order is placed, then it is refused with this reason.
7. Given an order that is being placed, when an item is added on another device, then this is refused until the result is known.

---

## CHK-04 See the result

**User story:** As a customer, I want to know whether my order was placed, and if not why, so that I can correct it.

| | |
|---|---|
| **Who** | The signed-in customer, only their own checkout |
| **Where** | After "Place order", also after a reload or on another device |
| **Before** | An order was sent |
| **After** | Nothing changes. The result can be read for 30 days |

**Main flow**
1. While the order is being placed, the page waits and asks again by itself.
2. When it is placed, the page shows each store with its order number.
3. Each store gets its order as soon as its stock is finally confirmed. The customer can see the store's decision only when the page for own orders exists (area "Customer orders").

**When it is refused:** the page shows the reasons per store or item, the cart is open again, and new fees are asked for before the next try.

| Reason | What the customer can do |
|---|---|
| The store is closed, takes no orders, or its merchant is suspended | Remove its items, or come back later |
| The store reached its daily limit | Remove its items, or order on another day |
| The item is not on sale any more, or cannot be ordered | Remove it |
| Not enough stock | Lower the quantity or remove the item |
| The item's price is not in the store's currency | Remove it |
| No delivery to this address | Change the address or remove the store's items |
| The delivery fee changed | See the new fee and confirm again |
| The store's data could not be read, or the order took too long | Try again |
| The order's data are not accepted | A general text; should not happen, because the real page must check the same limits |

**Other flows**

| Case | What happens |
|---|---|
| The result takes long | The page keeps asking. If the order never arrived, it is refused after about 11 minutes, or later while the order system cannot be reached, and the cart opens again. It never opens before the result is certain |
| The stock of a placed order cannot be confirmed after all | This one order is cancelled and the customer is told that its items are no longer reserved: the order says so ([MYO-02](customer-orders.md)), but no page shows it yet |
| A reason the page does not know | A general text |

**Rules:** BR-CRT-04, BR-ORD-10, BR-ORD-14, BR-ORD-16

**Acceptance criteria**
1. Given a placed order for two stores, then both order numbers are shown.
2. Given the page is closed while the order is being placed, when the customer comes back, then the result is shown.
3. Given two stores that both closed in the last moment, when the order is refused, then both are named at once. (The daily limit and the stock are checked later, so a
   second try can show another reason.)
4. Given a refused order, when the customer corrects the cart and orders again, then the new order is placed.

**Open points**
- The texts and the design of the real page.
- Does the customer get an email or a message when the order is placed? Nothing is decided (Q50).
- Whether the delivery area of each store ([STO-07](stores.md)) must be ready before real orders (Q56). Until it is built, no address is refused because of its distance.
