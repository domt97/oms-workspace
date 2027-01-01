# Cart

The customer collects items from any store in one cart. The cart is kept in the account, so it is the same on every device. It holds no stock and
fixes no price: it is a list of wishes until the order is placed.

| Id | Function | State |
|---|---|---|
| CART-01 | Add an item | Built |
| CART-02 | View the cart | Built |
| CART-03 | Change the quantity | Built |
| CART-04 | Write a note for the store | Built, off |
| CART-05 | Remove an item | Built |
| CART-06 | See the number of items | Built |
| CART-07 | Close a cart after 7 days | Built |

**Limits for every cart**

| What | Limit | Rule |
|---|---|---|
| Open carts per customer | 1 | BR-CRT-01 |
| Pieces of one item | 1 to 99 | BR-CRT-02 |
| Different items | 100 | BR-CRT-07 |
| Stores | 10 | BR-CRT-07 |
| Note per item | 100 characters | BR-CRT-09 |
| Time without activity | 7 days | BR-CRT-05 |

**While an order is being placed from the cart**, nothing in it can be changed: adding, changing, writing a note and removing are refused until the order is placed or
refused (BR-CRT-04). This applies once placing orders is on.

---

## CART-01 Add an item

**User story:** As a customer, I want to put an item into my cart, so that I can order it later together with items from other stores.

| | |
|---|---|
| **Who** | Any signed-in person. No profile is needed |
| **Where** | Storefront → product page → "Add to cart" or "Buy now" |
| **Before** | The product is on sale, the chosen option is not sold out, and the store takes orders |
| **After** | The item is in the cart. No stock is held |

**Main flow**
1. The customer chooses an option, if the product has more than one, and a quantity.
2. The customer presses **Add to cart**.
3. The system checks with the store that the item exists and is on sale.
4. The item is added. The page shows "Added to your cart" and the number on the cart icon goes up.

**Other flows**

| Case | What happens |
|---|---|
| "Buy now" | The item is added in the same way, then the cart opens |
| Not signed in | The sign-in page opens with "Sign in to add items to your cart." Nothing was added; afterwards the customer adds the item again |
| The item is already in the cart | The quantities are added together. The note stays |
| More than 99 pieces together | The quantity becomes 99: "Your cart has 99 of this item, the most you can order" |
| The store is closed at this moment | Adding works. The page says "The shop is closed right now: you can add items and check out when it opens." |
| The store takes no orders | Both buttons are off: "This shop is not taking orders right now." |
| The merchant is suspended | Adding works; the cart then shows "This shop is not taking orders" and "Check out" is off |
| The option is sold out or has no stock record | It cannot be chosen |
| The store's page data cannot be loaded | Both buttons are off: "Could not load the shop, so this item cannot be added right now." with "Retry" |
| The stock cannot be read | The page says "Stock unavailable". Adding stays possible; the stock is checked again later |
| The sign-in cannot be checked | "Cannot check whether you are signed in. Nothing was added. Try again." |
| The item is not sold any more | "The shop does not sell this item any more. Nothing was added." |
| 100 different items are in the cart, and a new one is added | "Your cart has 100 different items, the most it can hold. Remove one first." |
| Items of 10 stores are in the cart, and one of another store is added | "Your cart has items from 10 shops, the most it can hold. Remove a shop's items first." |
| An order is being placed from the cart | "Your last order is still being placed. Nothing was added. Try again in a moment." |
| The store's data cannot be read | "The shop's data cannot be read right now. Nothing was added. Try again in a moment." |
| No answer, for example a lost connection | "It is not known whether it was added. Press again: it counts once." |
| Pressed again after a lost answer, but the item was added and removed meanwhile | "It was added before and has been removed since" |
| Another person signed in in the same browser | "Someone else has signed in in this browser. Nothing was added." |

**Fields**

| Field | Type | Rules |
|---|---|---|
| Option | Choice, one | Shown only when the product has more than one; an option that cannot be ordered is off |
| Quantity | Number, with − and + | Starts at 1, at most 99. When 5 or fewer are left, at most that number |
| Stock | Text | "In stock", "Only 3 left", "Sold out" or "Stock unavailable"; never a larger number |

**Rules:** BR-USR-02, BR-CRT-01, BR-CRT-02, BR-CRT-03, BR-CRT-07, BR-CAT-01, BR-CAT-04, BR-STO-02, BR-MER-05

**Acceptance criteria**
1. Given a signed-in customer without a cart, when they add 2 pieces of an item, then a cart with this item and quantity 2 exists, and the store's stock is
   unchanged.
2. Given 2 pieces in the cart, when the customer adds 3 more of the same item, then the cart shows one row with 5 pieces.
3. Given 98 pieces in the cart, when the customer adds 5 more, then the row shows 99 and the page says that this is the most.
4. Given a cart with items of 10 stores, when an item of an eleventh store is added, then it is refused and the cart is unchanged.
5. Given an answer that got lost, when the customer presses again on the same page for the same item and quantity, then the item is counted once.
6. Given a visitor who is not signed in, when they press "Add to cart", then the sign-in page opens and nothing is added.
7. Given a store that takes no orders, then both buttons are off.
8. Given a store that is closed at this moment, when an item is added, then it is in the cart and "Check out" is off until the store opens.
9. Given 100 different items in the cart, when a new item is added, then it is refused; when one more piece of an item in the cart is added, then it works.
10. Given a product with one sold-out option, then this option cannot be chosen and the others can.

---

## CART-02 View the cart

**User story:** As a customer, I want to see my items with today's prices and problems, so that I know what I can order and what it costs.

| | |
|---|---|
| **Who** | The signed-in customer, only their own cart |
| **Where** | Storefront → cart icon |
| **Before** | The customer is signed in |
| **After** | Prices, stock and stores are checked again. Opening the page starts the 7 days again |

**Main flow**
1. The customer opens the cart.
2. The system reads the current names, prices, stock and opening state of every store in the cart.
3. The page shows the items by store, each store with its subtotal, and the total of all items.
4. The customer goes on with **Check out**. The button says how many orders it will be, for example "Check out (2 orders)". It leads to the checkout (CHK-01). Until the real one is opened it is a demo page whose "Place order" (or "Place 2 orders") orders nothing, but empties the cart.

**Other flows**

| Case | What happens |
|---|---|
| Not signed in | "Sign in to see your cart." with a button |
| The cart is empty | "Your cart is empty." with "Start shopping" |
| The cart was closed after 7 days | "Your cart was closed after 7 days without activity. It had 3 items." See CART-07 |
| The cart cannot be read | "Could not load your cart." with "Try again" |
| Some facts cannot be read | The known data are shown with "Some prices or stock could not be checked right now. They are checked again before you order." Nothing is blocked by it |
| An item or store has a problem | It stays in the cart with a text (below). "Check out" is off: "Fix or remove the flagged items to continue." |
| The cart was changed on another device or tab | The page loads again when the customer comes back to it |
| An order is being placed from this cart | "Your order is being placed. Your cart cannot change until that is done." with "See your order", which opens the checkout (CHK-04), and "Check again" |

**Problems shown**

| Where | Text | Stops the checkout |
|---|---|---|
| Store | "This shop is not taking orders" (also when the merchant is suspended) | Yes |
| Store | "This shop is closed right now" | Yes |
| Item | "No longer available" (taken off sale) | Yes |
| Item | "Not available" (removed, or no stock record) | Yes |
| Item | "Sold out", "Only 2 left", or "Not enough stock for this quantity" when more than 5 are left | Yes |
| Item | "Its price is not in the shop's currency" | Yes |
| Item | "Cannot be ordered, please remove it" (its price is broken; waiting does not help) | Yes |
| Item | "Price changed: it was ₫145,000" | No |

**Fields shown**

| Field | Note |
|---|---|
| Store name | Leads to the store's page |
| Picture, product, option | The product's name leads to the product page |
| Price | The current one. When it cannot be read: the one from the time of adding |
| Quantity, row total | |
| Shop subtotal, subtotal of the cart | All items count, also those with a problem. "—" when the items have more than one currency |
| Delivery | "Calculated at checkout" |

**Rules:** BR-CRT-01, BR-CRT-03, BR-CRT-05, BR-CRT-08, BR-CAT-04, BR-STO-02, BR-STO-04, BR-MER-05

**Acceptance criteria**
1. Given items of two stores, when the cart is opened, then they are shown by store, with two subtotals and one total.
2. Given an item added at 145,000 đồng that now costs 150,000, when the cart is opened, then the total uses 150,000 and the page names the old price. The checkout stays
   possible.
3. Given 4 pieces of an item in the cart and 2 left in the store, when the cart is opened, then the row says "Only 2 left" and "Check out" is off.
4. Given 31 pieces in the cart and 30 in the store, when the cart is opened, then the page says that the stock is not enough, without telling the number.
5. Given that the stock cannot be read, when the cart is opened, then no item is shown as sold out and "Check out" stays on.
6. Given the same account on a phone and a computer, when an item is added on one, then the cart on the other shows it after it is opened again.
7. Given two customers with items in their carts, when the second one signs in, then they see only their own items.

---

## CART-03 Change the quantity

**User story:** As a customer, I want to change how many pieces I order, so that I do not have to remove the item and add it again.

| | |
|---|---|
| **Who** | The signed-in customer |
| **Where** | Cart → − and + in the item's row |
| **Before** | The item is in the cart |
| **After** | The new quantity is saved, and prices and stock are checked again |

**Main flow**
1. The customer presses − or +, also several times quickly. The number changes at once.
2. After a short pause the last number is saved.
3. Until the new total is known, the page shows "…" and the button says "Updating…".

**Other flows**

| Case | What happens |
|---|---|
| The quantity is 1 | − is off. To take the item out, use "Remove" (CART-05) |
| The quantity is 99 | + is off |
| More than the stock | It is saved; the row shows the stock problem and "Check out" is off |
| The item was removed on another device | "This item is no longer in your cart." |
| No answer | "It is not known whether your change was saved. Check the item below." The cart is loaded again |
| Another person signed in in the same browser | "Someone else has signed in in this browser. Nothing was changed." |
| Two devices set the quantity | The last one counts |
| The customer goes to another page of the site at once | The last number is still saved |
| The customer closes the tab or reloads within half a second, or the session ends | The last number can be lost; the cart then shows the one saved before |

**Fields:** quantity, whole number, 1 to 99.

**Rules:** BR-CRT-02, BR-CRT-03

**Acceptance criteria**
1. Given a quantity of 2, when the customer presses + three times quickly, then 5 is saved.
2. Given a quantity of 1, then − is off; given 99, then + is off.
3. Given a changed quantity, then "Check out" is off until the new total is shown.
4. Given an item that was removed on another device, when its quantity is changed, then the customer is told and the item does not come back.

---

## CART-04 Write a note for the store

**User story:** As a customer, I want to write a short note on an item, so that the store prepares it the way I need it.

| | |
|---|---|
| **Who** | The signed-in customer |
| **Where** | Cart → "Note for the shop" in the item's row. Off: the field comes with the real checkout |
| **Before** | The item is in the cart |
| **After** | The note is saved with the item, and goes with the order to this item's store |

**Main flow**
1. The customer writes a note, for example: please check the expiry date.
2. The note is saved by itself a moment after the last key, and when the customer leaves the field.
3. After the order is placed, the staff of this store read it with the order.

**Other flows**

| Case | What happens |
|---|---|
| The note is empty, or only spaces | The note is removed |
| More than 100 characters | The text stays in the field with "104 of 100 characters. Too long: this note is not saved yet." The old note stays saved, and "Check out" is off: "Shorten the note to continue." |
| The note could not be saved | The page says so and shows the saved note again. What was typed is gone |
| The number of pieces was changed on another device a moment before | It can be set back to the number this page shows |
| More pieces of the item are added | The note stays |
| The item's code belongs to another product (should not happen, BR-CAT-09) | A safety net: the note is removed, because it was written for the other product |

**Fields:** note, text, optional, at most 100 characters. One note per row, whatever the quantity.

**Privacy:** a customer can type a phone number or an address into the note, and the store then reads it. The note must not appear in technical logs.

**Rules:** BR-CRT-09

**Acceptance criteria**
1. Given an item with 3 pieces, when a note is written, then there is one note for all 3.
2. Given a note of 100 characters, then it is saved; given 101, then it is not saved and the customer cannot check out.
3. Given notes on two items, then each item keeps its own note.
4. *Once placing orders is on:* given notes on items of two stores, when the order is placed, then each store sees only the notes of
   its own items.
5. Given an item with a note, when one more piece is added, then the note is still there.

---

## CART-05 Remove an item

**User story:** As a customer, I want to remove an item, so that I order only what I want and a problem item no longer stops my order.

| | |
|---|---|
| **Who** | The signed-in customer |
| **Where** | Cart → "Remove" in the item's row |
| **Before** | The item is in the cart |
| **After** | The item and its note are gone. The rest of the cart is unchanged |

**Main flow**
1. The customer presses **Remove**. There is no question before it.
2. The row disappears and the totals are calculated again.
3. When it was the last item, the page shows "Your cart is empty."

**Other flows**

| Case | What happens |
|---|---|
| Already removed on another device | It counts as removed; no error |
| No answer | "It is not known whether your change was saved. Check the item below." The cart is loaded again |
| A quantity change is still being saved | The removal waits for it, then the item is removed |
| Another person signed in in the same browser | "Someone else has signed in in this browser. Nothing was changed." |

**Rules:** BR-CRT-03

**Acceptance criteria**
1. Given one sold-out item and one item without a problem, when the sold-out one is removed, then "Check out" is on.
2. Given an item already removed on another device, when it is removed here, then there is no error and it is gone.
3. Given the last item, when it is removed, then the empty cart is shown.

---

## CART-06 See the number of items

**User story:** As a customer, I want to see on every page how much is in my cart, so that I do not forget it.

| | |
|---|---|
| **Who** | The signed-in customer |
| **Where** | Storefront, on the cart icon |
| **Before** | The customer is signed in |
| **After** | Nothing changes. It does not count as activity |

**Main flow**
1. The icon shows the number of pieces, not of different items: 2 bags of coffee and 1 bowl are 3. Above 99 it shows "99+". Without items, or without signing in, there is
   no number.
2. It changes at once after every change in this browser.
3. When the customer comes back to the tab, it is read again, at most every 30 seconds; on the cart page every time.

**Rules:** BR-CRT-05

**Acceptance criteria**
1. Given 2 pieces of one item and 1 of another, then the icon shows 3.
2. Given a cart that was last opened 7 days ago, when the customer saw the number on the icon every day since, then the cart is closed all the same.
3. Given 120 pieces in the cart, then the icon shows "99+".

---

## CART-07 Close a cart after 7 days

**User story:** As the marketplace, we want to close carts nobody uses, so that customers do not find old items and we do not keep data without need.

| | |
|---|---|
| **Who** | The system |
| **When** | 7 days after the last activity |
| **After** | The cart is closed and cannot be opened again |

**What counts as activity:** adding or removing an item, changing a quantity or note, and opening the cart page. The number on the cart icon and browsing do
not count.

**Main flow**
1. Minh adds 3 items on 1 March and opens the cart on 5 March. The 7 days start again.
2. He comes back on 13 March. The cart is closed.
3. The page shows "Your cart was closed after 7 days without activity. It had 3 items." The number counts pieces.

**Other flows**

| Case | What happens |
|---|---|
| Minh adds something new | A new cart starts, and the message is gone |
| An order is being placed from the cart | The 7 days do not count during that time |
| The closed cart was empty | No message |

**Kept data:** a closed cart is deleted after 30 days. The message is shown for at most that long.

**Rules:** BR-CRT-05

**Acceptance criteria**
1. Given a cart without activity for 7 days, when the customer opens it, then it is empty and the message names the number of pieces.
2. Given a cart opened on day 6, then it is still there on day 8.
3. Given a closed cart, when an item is added, then the new cart holds only this item.
4. Given a cart past its 7 days, when an item is added before the customer has seen the message, then a new cart starts and the old items do not come back.
