# Stock

Stock is counted for each option of a product in each store. Three numbers belong together:

| On the page | Meaning |
|---|---|
| on hand | Pieces that belong to the store and are not sold |
| held for orders | Pieces kept for orders that are being placed |
| available to sell | On hand minus held. This is what a customer can buy. Never below 0 |

| Id | Function | State |
|---|---|---|
| STK-01 | See the stock of a product | Built |
| STK-02 | Add or take out stock | Built |
| STK-03 | See the history of the stock | Built |
| STK-04 | Hold, sell and give back stock for an order | Built, off |

---

## STK-01 See the stock of a product

**User story:** As a member, I want to see how much is left of each option, so that I know when to fill up.

| | |
|---|---|
| **Who** | Every member of this store |
| **Where** | Seller Centre → store → "Products & stock" → product |
| **After** | Nothing changes |

**Main flow**
1. The page shows every option with its price and the number available.
2. The user chooses an option. The page shows its three numbers, what customers see, a small chart "On hand after each of the last changes" and the history (STK-03).
3. **Refresh** reads the numbers again. They do not change by themselves.

**What customers see** (BR-CAT-04)

| Available | Text for customers |
|---|---|
| More than 5 | "In stock" |
| 1 to 5 | "Only 3 left" |
| 0 | "Sold out" |
| No stock record, or the option cannot be ordered | "Not available" |

**Other flows**

| Case | What happens |
|---|---|
| Product or option is not on sale | "Shoppers do not see this option" and the mark "Not orderable". An option off sale also has the mark "Not on sale" |
| A product was put on sale a moment ago | The mark "Not orderable" stays for a few seconds |
| The option has no stock record yet | "This option has no stock record yet, so shoppers see it as Not available and cannot order it (BR-CAT-04)." and what to do |
| The stock cannot be read | "Could not read stock (inventory-service)" with "Refresh" |
| The user has just joined or got another role | Also: "Just registered, joined or got another role? It can take a few seconds until you may see the stock: press Refresh." |

**Rules:** BR-CAT-04, BR-INV-01, BR-INV-08, BR-USR-06

**Acceptance criteria**
1. Given 10 on hand and 2 held, then 8 are available and customers see "In stock".
2. Given 5 available, then customers see "Only 5 left".
3. Given staff, then they see the numbers and the history, but not the form to change them.

**Open points**
- There is no list of all products with little stock; the user has to open each product.
- The exact numbers are not shown to customers, but still travel to their browser (open question 34).

---

## STK-02 Add or take out stock

**User story:** As an owner or manager, I want to enter what came in or went out, so that the marketplace sells only what is there.

| | |
|---|---|
| **Who** | Owner, manager of the store |
| **Where** | Product → option → "Change stock of …" |
| **Before** | The option has a stock record. It may be off sale, and the store may be closed |
| **After** | The numbers are changed, and the change is in the history with who made it |

**Main flow**
1. The user chooses **Add** or **Take out** and the reason.
2. The user types the quantity, and a note if wanted.
3. The page shows the result before sending: "25 available after this. Shoppers will see "In stock"."
4. The user presses **Add stock** or **Take out stock**.
5. The page shows "Saved: Receive 10 · LATTE-L" and the new numbers.

**Reasons**

| Add | Take out |
|---|---|
| Receive (filled in) | Damage (filled in) |
| Return | Sale (for example over the counter) |
| Adjustment (+) | Adjustment (−) |
| Transfer in | Transfer out |

**Fields**

| Field | Required | Rule |
|---|---|---|
| Quantity | Yes | Whole number, at least 1. When taking out, the page shows the most that is possible |
| Note | No | At most 255 characters |

**Other flows**

| Case | What happens |
|---|---|
| More than available is taken out | While typing: "More than the 3 available to take out." When sent: "Not enough available stock. Nothing was changed." |
| An order took the last pieces at the same moment | The same text, and the new numbers are read |
| Many changes at the same moment | "The stock is busy. Send it again: the same change counts once." |
| No answer, for example a lost connection | The form is replaced by "No answer yet for: Receive 10" with **Send again**: "The same change counts only once." No other change is possible for this option until then |
| The user leaves the page before the answer | The change stays open; the option has the mark "Change not confirmed" or "Change not saved" |
| The user wants to sign out, or close or reload the page, while a change has no answer | The page or the browser asks first. After that the change cannot be sent again safely: check the history before entering it again |
| The change was already saved with other content | "An earlier change was saved; this one was not. Check the history, then submit it again if you still need it." |

**Rules:** BR-INV-01, BR-INV-05, BR-INV-10, BR-INV-12

**Acceptance criteria**
1. Given 15 available, when 10 are received, then 25 are available and the history has "Receive +10".
2. Given 10 on hand and 2 held for orders, then at most 8 can be taken out.
3. Given the answer to a change is lost, when it is sent again, then it counts once.
4. Given an option that is off sale, then its stock can still be changed.
5. Given two people take out the last piece at the same time, then one succeeds and the other is told that there is not enough.

**Open points**
- The stock cannot be counted ("set it to 40"); the user enters the difference.
- Stock can be changed only one option at a time, and not by file.
- "Transfer" does not connect two stores: the other store has to enter its side itself.

---

## STK-03 See the history of the stock

**User story:** As a member, I want to see every change of the stock, so that I can explain a difference.

| | |
|---|---|
| **Who** | Every member of this store |
| **Where** | Product → option → "History" |
| **After** | Nothing changes. An entry can never be changed or deleted |

**Fields shown:** when, what, change (+, − or without a sign), note. Newest first, 20 at a time; "Show more" loads older ones.

| What | Meaning | On hand |
|---|---|---|
| Receive, Return, Adjustment (+), Transfer in | Came in. "Return" is also written when goods of a rejected order go back | + |
| Sale, Damage, Adjustment (−), Transfer out | Went out. "Sale" is also written when an order is placed | − |
| Reserved for order | Held while an order is being placed | Unchanged |
| Hold released, Hold expired | The held pieces are free again | Unchanged |

**Other flows**

| Case | What happens |
|---|---|
| Nothing has changed yet | "No stock changes yet." |
| The history cannot be read | "Could not read the history" with "Try again" |

**Rules:** BR-INV-05

**Acceptance criteria**
1. Given an order of 2 pieces that the store rejects, then the history has "Reserved for order 2", "Sale −2" and "Return +2". (*Needs placing orders to be on.*)
2. Given 25 changes, then 20 are shown and "Show more" loads the other 5.

**Open points**
- The history does not show who made a change or which order it belongs to. Both are stored.

---

## STK-04 Hold, sell and give back stock for an order

**User story:** As a store, I want ordered pieces to be kept for the order at once, so that nothing is sold twice.

| | |
|---|---|
| **Who** | The system, by itself |
| **Where** | No page. The effect is seen in the numbers and the history |
| **State** | Built, off: it runs when an order is placed |

**Main flow**
1. The customer presses "Place order". For every store in the order, all pieces are held at once or none.
2. All stores have enough: the pieces are sold and leave the stock. The order is with the store.
3. The store accepts. The stock does not change any more.

**Other flows**

| Case | What happens |
|---|---|
| One item is not available, in any of the stores | Nothing is ordered and every hold is given back ([CHK-03](checkout.md)) |
| The store rejects, or does not answer in time | The pieces go back into the stock |
| The order is not finished within 15 minutes | The hold ends by itself and the pieces are free again |
| The option is taken off sale while pieces are held | The hold stays until the order is finished |
| The store cancels after accepting | Not built. Decided: the pieces go back only if the store says that they can be sold again ([ORD-05](store-orders.md)) |
| The delivery fails | Not built. Decided: the pieces do not go back by themselves; an owner or manager enters what comes back ([DLV-03](delivery-and-cash.md)) |

**Rules:** BR-INV-02 to 05, BR-INV-07 to 09, BR-INV-11, BR-ORD-09, BR-ORD-14

**Acceptance criteria** (*they need placing orders to be on*)
1. Given 1 piece left and two customers who order it at the same time, then one order is placed and the other is refused.
2. Given an order from two stores and one item sold out, then the stock of both stores is unchanged.
3. Given a rejected order of 2 pieces, then 2 more are available than right before the rejection.
