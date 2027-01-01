# Flow: Cart (add, view, close)

Status: **built** (ADR 0011, part A). cart-service's side of part B, the checkout, is built too, but switched off. Until it is opened, the checkout page of oms-web is a demo that empties this cart; the real one:
`checkout-placement.md`. Rules: BR-CRT-01..09, BR-USR-02, BR-CAT-04.

## Add an item and open the cart

```mermaid
sequenceDiagram
    actor L as Lan (storefront, signed in)
    participant G as oms-gateway
    participant C as cart-service
    participant S as stores-service
    participant I as inventory-service

    L->>G: POST /v1/cart/me/lines + Idempotency-Key, X-Expected-User
    G->>C: + Bearer token
    C->>C: key already used? then answer the cart as it is now
    C->>S: POST /internal/v1/store/cart-items (one item)
    S-->>C: found, name, photo, price
    C->>C: tx: key, close an overdue cart, live cart (create if none), lock it, limits, line, version + 1
    C-->>L: 200 cart in short form
    L->>G: GET /v1/cart/me
    G->>C: + Bearer token
    C->>C: close an overdue cart, note the activity (at most once an hour), read the lines
    par all stores in one call each
        C->>S: POST /internal/v1/store/cart-items
    and
        C->>I: POST /internal/v1/inventory/availability
    end
    C-->>L: lines by store, current prices, flags, pricesDigest
```

No database connection is held during the calls to other services. The calls run side by side, 1.5 seconds each and 2 seconds
together.

## When something fails

| Failure | What the shopper gets |
|---------|-----------------------|
| stores-service down, slow, no free permit, or no service token | The cart with the saved names, photos and prices, marked unknown. Adding: 503, nothing written |
| inventory-service down, slow, no free permit, or no service token | Stock unknown, never "sold out"; nothing is blocked by it |
| cart database busy or down | 503 `CART_BUSY`; repeating the same call is safe |
| An answer to "add" is lost | The page says that it is not known; pressing again on the same page, for the same item and quantity, sends the same key: added once |

## Races

| Race | Outcome |
|------|---------|
| The same add sent twice with one key | Unique key: the second waits, then answers the current cart |
| Two devices add the same item | The cart row is locked: both count, at most 99 |
| Two devices set a quantity | A value is set, not added: the last one wins |
| Two first adds at once | One open cart per customer (unique index): the loser uses the winner's cart |
| Add against the job that closes carts | The cart row is locked: the add uses the cart, or starts a new one when it was just closed |
| Emptying the cart while another device adds | The version differs: 409 `CART_CHANGED`, nothing removed. The page got version and lines from one statement, so it never empties a line it did not show |
| Setting a quantity or removing a line, against emptying the cart | The cart row is locked. Emptying first: the quantity gets 404 `LINE_NOT_FOUND`, the removal 200. Emptying second: 409 `CART_CHANGED`, nothing removed (200 when the removal left the cart empty) |
| Setting a quantity or removing a line, against the job | The cart row is locked. Job first: 404 or 200 as above. Job second: the cart was just used, so the job checks the time again under the lock and leaves it open |
| Opening the cart against the job | The activity is noted only on a cart that is live and not overdue. When no row changes, the cart is read again and shown as closed |
| Any change against a checkout that starts | The cart row is locked. Checkout first: 409 `CHECKOUT_IN_PROGRESS`, nothing written, and the key of an add stays free. Change first: the version differs, so the checkout is refused |
| The same order sent twice, or from two tabs | One checkout per cart and version, decided under the lock of the cart row: the second gets the state of the first (`repeated`), or 409 `CHECKOUT_CONTENT_CHANGED` while it is open and its delivery data differ. The cart is read before the stored checkout, so a first one that commits in between is found |
| Any change against a checkout that ends | The cart row is locked. Ordered: an add starts a new cart, a quantity gets 404, a removal 200. Refused: the cart is open again with a new version, so the change counts, but emptying the old version gets 409 `CART_CHANGED` |
| Two outcomes for one checkout: a reply and its copy, or a reply and the answer to the job | The cart row is locked and must still be `CHECKING_OUT` with that version: the first one counts, the second changes nothing |
| Opening the cart against a checkout that starts | When its activity cannot be noted any more, the cart is read again and shown with `status` `CHECKING_OUT` |
| Opening the cart while another device changes it | The page shows the cart before or after the change, never a mix |

## The 7 days (BR-CRT-05)
Minh adds 3 items on 1 March and opens the cart page on 5 March: the 7 days start again. If Minh comes back on 13 March, the cart is
empty and the page says that it was closed after 7 days. The badge with the number of items does not count as activity,
because the storefront loads it without the shopper opening the cart. A cart that is overdue counts as closed for every call, also before the job has run.
While an order is being placed from a cart the 7 days do not count.
