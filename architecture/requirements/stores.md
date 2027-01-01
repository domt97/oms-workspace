# Stores

A store is one place that sells: it has its own code, address, opening hours, products, stock and orders. It belongs to one merchant and never moves to another.

| Id | Function | State |
|---|---|---|
| STO-01 | Create a store | Built |
| STO-02 | See a store | Built |
| STO-03 | Change the sales settings | Built |
| STO-04 | Set the opening hours | Built |
| STO-05 | Add a closure | Built |
| STO-06 | Close and reopen a store | Built |
| STO-07 | Choose where the store delivers | Not built |

---

## STO-01 Create a store

**User story:** As an owner, I want to open a store on the marketplace, so that customers can find it and buy.

| | |
|---|---|
| **Who** | The owner |
| **Where** | Seller Centre → merchant → "+ New store" |
| **After** | The store is active at once, without products. Customers can open its page by its link; it is not in lists and search by itself (open points) |

**Main flow**
1. The owner types code and name, and if wanted email, phone and address.
2. The owner sets the sales settings (STO-03) and the opening hours (STO-04). Every day is filled in with 08:00 to 22:00.
3. The owner presses **Create store**. The page of the store opens.

**Other flows**

| Case | What happens |
|---|---|
| The code has other characters | "A store code has only the letters A–Z, digits and "_" (no spaces, no "-", no accents)." |
| The code is too long | "A store code has at most 20 characters." |
| The merchant already has this code | "Another store of this merchant already has this code" |
| No clear answer, and the owner sends the form again | The same text, although the store is the one just created. It is in the list of stores after the page is loaded again |
| The opening hours are wrong | "Fix the business hours:" with a line per day. The button is off |

**Fields**

| Field | Required | Rule |
|---|---|---|
| Store code | Yes | 1 to 20 of A–Z, 0–9 and "_". Small letters become capitals. Unique within the merchant. **Never changes**, because every order number starts with it |
| Store name | Yes | At most 255 characters; customers see it |
| Email | No | A valid address, at most 255 characters |
| Phone | No | At most 50 characters |
| Street address, ward, district, city | No | City is filled in with "Ho Chi Minh City" |
| Preparation time | Yes | Whole minutes, at least 1; filled in with 15 |
| Max orders per day | No | Whole number, at least 1; empty means no limit |
| Accept orders automatically | – | Off |
| Allow pre-orders | – | On; it has no effect yet |

Time zone and currency are fixed in the form: Vietnam and VND. The currency of a store can never be changed.

**Rules:** BR-STO-01, BR-STO-02, BR-STO-03, BR-STO-05, BR-STO-09, BR-ORD-10

**Acceptance criteria**
1. Given the code "q1_nguyenhue", when the store is created, then its code is Q1_NGUYENHUE.
2. Given another store of the same merchant with this code, then it is refused; for a store of another merchant it works.
3. Given a manager, then there is no "+ New store".

**Open points**
- Name, address, email and phone cannot be changed after creating; the function is missing completely, not only its page.
- The storefront's lists and search read only a fixed list of featured shops, which is empty today. How a new store gets into them is not decided (open question 34).

---

## STO-02 See a store

**User story:** As a member, I want to see the state and settings of my store, so that I know whether customers can order.

| | |
|---|---|
| **Who** | Every member of this store |
| **Where** | Seller Centre → merchant → store |
| **After** | Nothing changes |

**Fields shown:** name, code, status, email, phone, address, dates of creation and last change; order acceptance ("Automatic" or "Manual"), pre-orders, preparation
time, orders per day, time zone; opening hours of the 7 days. "View as shopper" opens the public page.

**Status of a store**

| Status | Customers | How it is reached |
|---|---|---|
| Active | Can open its page and order while it is open. In lists and search only when it is a featured shop | A new store; "Reopen store" |
| Closed | Can open its page, but it is in no list or search and takes no orders | "Close store" |
| Inactive, Suspended | The same as closed | No page sets them yet |

**Rules:** BR-STO-02, BR-USR-06

**Note:** the data of a store are public, because customers see them. A signed-in person who has the link can open this page, too; every change is refused by the server.

**Acceptance criteria**
1. Given staff, then they see everything here, but no buttons to change the store.
2. Given a member without this store, then it is not in their list or menu, and every change is refused.

---

## STO-03 Change the sales settings

**User story:** As an owner or manager, I want to set how the store takes orders, so that we get only as many as we can prepare.

| | |
|---|---|
| **Who** | Owner, manager of the store |
| **Where** | Store → "Settings & hours" → "Sales settings" |
| **After** | The settings count for new orders. Orders already placed keep the old ones |

**Main flow**
1. The user changes the settings and presses **Save settings**.
2. The page shows "Settings saved".

**Other flows**

| Case | What happens |
|---|---|
| The time zone is mistyped | It is saved without a warning, and the store then counts as closed (open question 64) |

**Fields**

| Field | Effect |
|---|---|
| Preparation time | An accepted order is promised for the time of acceptance plus this time |
| Max orders per day | When the number is reached, the store takes no more orders until midnight in its time zone. A rejected or cancelled order frees its place |
| Accept orders automatically | See ORD-03 |
| Allow pre-orders | No effect yet. Ordering for a later time is planned |
| Time zone | Free text, for example `Asia/Ho_Chi_Minh`. Decides when a day begins and whether the store is open |
| Currency | Shown, cannot be changed |

**Rules:** BR-STO-03, BR-STO-05 to 08

**Acceptance criteria** (*they need placing orders to be on*)
1. Given a limit of 20 orders and 20 orders today, when another one is placed, then it is refused.
2. Given 20 of 20 orders, when the store rejects one, then one more can be placed.
3. Given a store in Vietnam, then the count starts again at midnight in Vietnam.

---

## STO-04 Set the opening hours

**User story:** As an owner or manager, I want to set when we are open, so that customers do not order when nobody is there.

| | |
|---|---|
| **Who** | Owner, manager of the store |
| **Where** | Store → "Settings & hours" → "Business hours" |
| **After** | Customers can order only within these hours. The storefront shows "Open now" or "Closed now" |

**Main flow**
1. For each day the user sets opening and closing time, or marks the day as closed.
2. The user presses **Save hours**. The page shows "Business hours saved".

**Other flows**

| Case | What happens |
|---|---|
| A time is missing | "MONDAY: set both opening and closing time, or mark the day closed" |
| Opening is not before closing | "MONDAY: opening time must be before closing time (no overnight hours)" |

**Rules:** BR-STO-04

**Acceptance criteria**
1. Given a store open from 08:00 to 22:00, when a customer has its item in the cart at 23:00, then the cart says "This shop is closed right now" and "Check out" is off.
2. Given Sunday is closed, when a cart with items of this store is opened on Sunday, then it says "This shop is closed right now" and "Check out" is off.
3. Given 20:00 to 02:00, then it cannot be saved.

**Open points**
- Stores that are open past midnight cannot be set up (open question 63).
- Only one period per day: a lunch break is not possible.

---

## STO-05 Add a closure

**User story:** As an owner or manager, I want to close the store for some time, for example for a holiday, so that I do not have to change the opening hours.

| | |
|---|---|
| **Who** | Owner, manager of the store |
| **Where** | Store → "Closures" |
| **After** | The store takes no orders during this time and is open again by itself afterwards |

**Main flow**
1. The user chooses a reason, start, end and a note, and presses **Add closure**.
2. The closure is in the list. With **Cancel** it ends or never starts.

**Other flows**

| Case | What happens |
|---|---|
| No end | It lasts until it is cancelled |
| The end is not after the start | It is saved without a warning, but never counts |
| Closures made in another browser | They count, but are not listed: "None yet. The backend has no API to list closures." |

**Fields**

| Field | Required | Rule |
|---|---|---|
| Reason | Yes | "Temporary closure", "Holiday", "Maintenance", "Staff shortage", "Stock take", "Emergency" |
| Starts | Yes | Filled in with now; in the time zone of the browser |
| Ends | No | Filled in with 2 hours later |
| Note | No | At most 255 characters. The page does not check it; a longer one is refused by the server with a general error |

**Rules:** BR-STO-04

**Acceptance criteria**
1. Given a closure from 12:00 to 14:00, when a cart with items of this store is opened at 13:00, then "Check out" is off; at 14:01 it is on.
2. Given a cancelled closure, then the store is open again.

**Open points**
- The storefront's "Open now" does not know closures: customers learn it only in the cart.
- A closure from another browser cannot be seen or cancelled on the page.
- The page says "Shoppers do not see closures yet", which is no longer right: the cart applies them.

---

## STO-06 Close and reopen a store

**User story:** As an owner or manager, I want to take a store off the marketplace and bring it back later, so that customers do not find a store that does not sell.

| | |
|---|---|
| **Who** | Owner, manager of the store |
| **Where** | Store overview → "Close store" or "Reopen store" |
| **After** | Closed: no new orders, not in lists or search. Reopened: active again. Products and stock stay |

**Main flow**
1. The user presses **Close store** and confirms "Close this store? Shoppers will not be able to order."
2. The page shows "Store closed" and the button "Reopen store".
3. **Reopen store** works without a question: "Store reopened".

**Other flows**

| Case | What happens |
|---|---|
| Customers have items of this store in the cart | The cart shows "This shop is not taking orders" and "Check out" is off |
| The store was closed or reopened in another tab | "Store is already closed" or "Store is not closed" |
| The storefront was read a moment before | Its lists can show the old state for up to a minute |

**Rules:** BR-STO-02

**Acceptance criteria**
1. Given a closed store, when a customer opens the page of one of its products, then it says "This shop is not taking orders right now." and both buttons are off.
2. Given a featured shop that was closed more than a minute ago, then its products are not in the storefront's lists and search.
3. *Once placing orders is on:* given orders placed before, when the store is closed, then the staff can still accept them.
4. Given a reopened store, then its products and stock are as before.

---

## STO-07 Choose where the store delivers

**User story:** As an owner or manager, I want to choose where my store delivers, so that I do not get orders from places I cannot serve.

| | |
|---|---|
| **Who** | Owner, manager of the store |
| **Where** | Not designed |
| **After** | The store takes only orders for addresses in its area |
| **State** | Not built, planned for later |

**Decided so far** (BR-STO-10)

| Case | What happens |
|---|---|
| The setting exists | Each store chooses its own area, for example only its own province or city, or everywhere |
| Until the setting is built | Every store delivers everywhere |

**Rules:** BR-ORD-15, BR-STO-10, BR-USR-06

**Open points**
- Whether it must be ready before real customers order (Q56).
- Which choices there are besides "own province" and "everywhere", and what a store has before it chooses.
- Whether the customer learns already in the cart or on the store's page that an address is outside the area. At the checkout the store is named ([CHK-02](checkout.md)).
- The province of the stores that exist already: their city is free text and optional, and the address of a store cannot be changed.
