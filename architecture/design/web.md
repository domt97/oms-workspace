# The web

`oms-web` is one program for the browser with two parts: the **storefront** for customers (`/`) and the **Seller Centre** for merchants (`/seller`). How to read a function: [README.md](README.md). This file shows which page belongs to
which function, and the few mechanisms that all pages share. The details of each page are in oms-web's own `docs/architecture.md` (its chapters are named here as "web §6.4"); what the pages look like is in the
[functional specification](../requirements/README.md).

## The parts

```mermaid
flowchart LR
    pages[features: storefront, seller] --> ports[ports: what the pages need]
    pages --> domain[domain: rules without a browser]
    adapters[adapters: http, catalog, local] -->|implement| ports
    adapters --> domain
    app[app: puts it together] --> adapters
    adapters -->|/v1, /auth| gw[oms-gateway]
    adapters -->|import file only| s3[(S3)]
```

- **A page never calls the server itself.** It asks a port, for example `CartPort`. Which adapter answers is decided in one file, `app/services.ts`. So a temporary adapter, such as the product list put together in the browser, can be replaced without touching a page.
- **The two parts never use each other's pages.** `npm run lint:arch` checks these borders, also as a test.
- **`shared/`** holds what both parts use: the router, the hooks for loading, the buttons and fields, the account forms.
- **The names of the server stay in the adapters.** A mapper there turns an answer into the page's own model.
- **The browser decides nothing.** It hides a button or shows a hint; the services check everything again.

## Rules every page follows

| Rule | How it works | Code |
|---|---|---|
| Everything goes through the gateway | Paths `/v1/…` and `/auth/…` on the page's own address. Only an import file goes straight to S3 | `adapters/http/client.ts` |
| A change carries `X-XSRF-TOKEN` | Read from the cookie just before the call. When the server refuses it, a new one is fetched and the call is sent once more | `adapters/http/client.ts` |
| 401 asks first | `/auth/me` tells who is signed in now. The same person: the call is sent once more. Somebody else: it is not sent, and their own pages open. Nobody: the sign-in form covers a page that needs the sign-in, and what was typed stays | `domain/auth.ts`, `adapters/http/client.ts` |
| 503 is never "signed out" | "Try again"; nothing is closed | `domain/auth.ts` |
| A change without an answer is "not known" | The page never says "failed" when it may have worked. It offers to send it again where that is safe, or says to check first | `AppError.outcomeUnknown` in `domain/errors.ts` |
| Nobody sees another person's data | Answers about the profile, the cart, a checkout and the customer's orders name their customer; the page compares. Changes carry `X-Expected-User` | `adapters/http/ownData.ts` |
| Nothing personal is kept in the browser | No token, password, username, name, phone number, address or invitation code in storage, a web address or the console. Only the user id is kept, with the demo orders | web §7 |
| The server's error texts | A text of a 4xx answer is shown, one of a 5xx never; then a general text with the request id | `adapters/http/client.ts` |
| Every page has four states | Loading, empty, error, and "some of it could not be loaded" | web §6 |

*Example of "not known": Lan presses "Add to cart" and the network breaks. The page does not know whether the item was added. It says so. When she presses again on the same page, for the same option and number, the same key is sent, so the item counts once.*

## The session in the browser

Details: web §6.1 and §6.5. The page knows only the user id and the username, in memory. The cookie is invisible to it.

- **Several tabs** tell each other when somebody signs in, signs out or changes the password (`BroadcastChannel`). No personal data is sent.
- **An ended session** covers a page that needs the sign-in with the sign-in form. When the same person signs in again, they go on where they were. Another person starts with an empty page.
- **Activity:** in the storefront a click, a key or scrolling asks `/auth/me`, at most every 5 minutes. A page nobody uses lets the session end. Pages that ask for news are the exception, because each question keeps
  the session alive: a store's orders page (up to 10 hours), a customer's page with an order that waits for the store (at most 10 minutes each time it is opened or shown again) and the checkout while an order is being placed.

Tests: `adapters/auth.test.ts`, `domain/auth.test.ts`, `shared/lib/activity.test.ts`. The server's side: [sign-in-and-gateway.md](sign-in-and-gateway.md).

## Storefront

| Function | Page in `features/storefront/` | Port → what it calls | How it works |
|---|---|---|---|
| [SHOP-01 to SHOP-03](../requirements/storefront.md): list, search, filter | `products/ProductsPage.tsx` | `CatalogPort` → stores-service, shop by shop | See *The product list* |
| [SHOP-04](../requirements/storefront.md): a shop | `shop/ShopPage.tsx` | `CatalogPort` → stores-service | "Open now" is worked out here from the hours; closures are not known to it |
| [SHOP-05](../requirements/storefront.md): a product | `product/ProductPage.tsx` | `CatalogPort` → stores-service, inventory-service | Stock is read here only. The page shows "In stock", "Only N left" (5 or fewer), "Sold out" or "Not available" |
| [ACC-01 to ACC-06](../requirements/accounts.md): account | `account/SignInPage.tsx`, `account/AccountPage.tsx`; in the Seller Centre `features/seller/SellerApp.tsx` and `features/seller/account/ChangePasswordPage.tsx` | `AuthPort` → gateway | Both parts share the forms (`shared/account/`) |
| [PROF-01, PROF-02](../requirements/customer-profile.md): name and phone number | `account/ProfileCard.tsx`, `account/afterSignIn.ts` | `ProfilePort` → customer-service | After signing in the profile is read, for at most 3 s. When there is none the form opens; when the read fails or is late, the person goes on |
| [CART-01](../requirements/cart.md): add an item | `product/ProductPage.tsx` | `CartPort` → cart-service | One key for each add; after a lost answer the next press sends the same key (see the example above) |
| [CART-02, CART-03, CART-05](../requirements/cart.md): the cart | `cart/CartPage.tsx`, `cart/useCart.ts` | `CartPort` → cart-service | See *The cart page* |
| [CART-06](../requirements/cart.md): the number on the icon | `StorefrontApp.tsx` | `CartPort` → cart-service | See *The cart page* |
| [CART-04](../requirements/cart.md): a note on an item | `cart/CartPage.tsx` | `CartPort` → cart-service | Off. See *The cart page* |
| [CHK-01 to CHK-04](../requirements/checkout.md): checkout | `checkout/RealCheckoutPage.tsx`, `checkout/CheckoutForm.tsx` | `CheckoutPort` → cart-service, order-service (the delivery fee); `CartPort` → cart-service; `ProfilePort` → customer-service (fills in name and phone number) | Off. See *The checkout page* |
| [MYO-01 to MYO-03](../requirements/customer-orders.md): my orders | `orders/CustomerOrdersPage.tsx`, `orders/CustomerOrderPage.tsx` | `CustomerOrderPort` → order-service | Off. See *The customer's orders* |
| The demo instead of the real checkout and orders | `checkout/CheckoutPage.tsx`, `orders/OrdersPage.tsx` | `OrderPort` → **the browser itself** | It empties the real cart and then writes demo orders into the browser. No store gets an order |

One switch, `VITE_REAL_CHECKOUT`, decides between the real pages and the demo when oms-web is built.

### The product list

Details: web §4.1. There is no catalog over all shops yet (open question 34), so the browser puts the list together (`adapters/catalog/aggregatingCatalog.ts`):

1. Read the file with the featured shops (`public/storefront-shops.json`); it is empty today. In demo mode the stores opened in this browser are added.
2. Read up to 12 shops and the newest 20 products of each, at most 4 calls at a time. The products and the list of shops are read side by side, each with its own 4.
3. Leave out shops and products that are not active, then search, filter and sort in the browser.

One shop that fails does not break the page; a notice says that the list may be incomplete. The filters are in the web address, so "Back" and a shared link keep them. Limits: a product that is not among the newest of its shop is never found.

Tests: `adapters/adapters.test.ts`, `domain/productFilter.test.ts`.

### The cart page

Details: web §6.6.

- **Prices, totals and problems come from the server;** the page has only the texts.
- **Changing a number:** it changes at once on the page. The call goes out 0.4 s after the last press, one at a time per item, with the last number (`shared/lib/latest.ts`).
- **The number on the cart icon** comes with every answer of the cart. A version tells which answer is newer, so a late answer never brings back an old number.
- **A change without an answer:** the page says that it is not known and loads the cart again. Leaving the page sends a number that still waits.
- **Another tab or device** changed the cart: the page sees it when the tab is shown again and loads the cart.
- **The note** is sent 1 s after the last key, and when the field is left. One that is too long is not sent, and "Check out" waits until it is shorter. The server always wants the number of pieces with the note, so
  a note can write back a number that another device has just changed and this page has not loaded yet.
- **While an order is being placed** everything in the cart is locked, and the page links to the checkout.

Tests: `domain/cart.test.ts`, `adapters/cart.test.ts`, `shared/lib/latest.test.ts`. The server's side: [cart.md](cart.md).

### The checkout page

Details: web §6.8.

1. **What to show.** The page reads the newest checkout first and then the cart. An order that is being placed is always shown. The result of the last one is shown while it is news: a refusal until the cart is changed (and, while the page stays open, not again once it has said something newer), a placed
   order until there is a new cart. Otherwise the form opens.
2. **The fee** is asked for when a field is left or the province is chosen, one call at a time, and shown only for exactly the address in the form. Nothing is sent without a fee for every store, or when a fee came less than half a second before the press, because nobody has read it then.
3. **Placing** sends the cart's version and the fingerprint of its prices, so an order never has prices the page did not show, except for a change in the last seconds.
4. **Waiting.** The page asks every 2 s, after 10 s every 5 s, after 2 minutes every 15 s, and not in a hidden tab.
5. **No clear answer** to "Place order": the form is closed and the server is asked. An order it finds is shown. "No order" counts only when it was asked 10 s after the failure, because the lost request may still be running. A second try is safe even then: the version of the cart
   is the key, so it counts once.
6. **How old the result is.** "The shop answers within 5 minutes" is shown only when this page saw the order being placed at most a minute before the result, or its own request was answered at once with the placed order, and then only for
   4 minutes. In every other case the order may be old or its age is not known, and the text is "Your last order was placed".

*Example: Lan presses "Place order" and her train enters a tunnel. The page says "We are checking whether your order was placed…". Back in the light it finds the order and shows its number; had there been none, the form would open again with everything she typed.*

Tests: `domain/checkout.test.ts`, `domain/checkoutStage.test.ts`, `features/storefront/checkout/deliveryQuotes.test.ts`, `adapters/checkout.test.ts`. The server's side: [cart.md](cart.md#start-a-checkout), [orders.md](orders.md#show-the-delivery-fee).

### The customer's orders

Details: web §6.7.

- **While an order waits for the store** the list and the order page read again every 15 s, for at most 10 minutes after the page was opened or shown again, and not in a hidden tab. A button reads at any time.
- **Cancel** is sent after one question. After a refusal or a lost answer the page reads the order and says what became of it: cancelled, too late, already rejected, or not known.

Tests: `domain/customerOrder.test.ts`, `adapters/customerOrders.test.ts`, `shared/lib/watcher.test.ts`. The server's side: [orders.md](orders.md#show-the-customers-orders).

## Seller Centre

| Function | Page in `features/seller/` | Port → what it calls | How it works |
|---|---|---|---|
| [MER-01, MER-02](../requirements/merchants-and-members.md): merchants | `merchants/MerchantsPage.tsx`, `merchants/MerchantHomePage.tsx` | `MerchantPort`, `MembershipPort` → stores-service | The roles are read when the Seller Centre opens; a new role shows after a reload |
| [MER-03, MER-04, MER-06 to MER-08](../requirements/merchants-and-members.md): members | `members/MembersPage.tsx` | `MemberPort`, `InvitationPort` → stores-service | An invitation code is shown once and is only in the page's memory |
| [MER-05](../requirements/merchants-and-members.md): accept an invitation | `members/AcceptInvitationPage.tsx` | `InvitationPort` → stores-service | The code is pasted, there is no link with it |
| [STO-01 to STO-04, STO-06](../requirements/stores.md): stores | `stores/StoreCreatePage.tsx`, `stores/StoreOverviewPage.tsx`, `stores/StoreSettingsPage.tsx` | `StorePort` → stores-service | |
| [STO-05](../requirements/stores.md): closures | `stores/StoreClosuresPage.tsx` | `StorePort` → stores-service; `SellerWorkspacePort` → the browser | The server cannot list closures, so the page lists only those made in this browser |
| [PRD-01 to PRD-03](../requirements/products.md): products | `products/ProductsPage.tsx`, `ProductCreatePage.tsx`, `ProductEditPage.tsx` | `ProductPort` → stores-service | After 409 the page reads the product again: another version means "Reload latest", the same version means an option code in use |
| [PRD-04](../requirements/products.md): import | `products/ProductsPage.tsx` | `ProductImportPort` → stores-service, S3 | Three calls: ask for an upload address, upload to S3, import. When the upload fails, nothing is imported |
| [PRD-05](../requirements/products.md): collections | `collections/CollectionsPage.tsx`, `collections/CollectionDetailPage.tsx` | `CollectionPort` → stores-service | |
| [STK-01 to STK-03](../requirements/stock.md): stock | `products/ProductDetailPage.tsx`, `products/AdjustForm.tsx`, `products/StockOverview.tsx` | `InventoryPort` → inventory-service | See *A stock change* |
| [ORD-01, ORD-02](../requirements/store-orders.md): orders of a store | `orders/StoreOrdersPage.tsx` | `StoreOrderPort` → order-service | See *The orders page* |
| [ORD-03](../requirements/store-orders.md): accept automatically | `stores/StoreSettingsPage.tsx`, `stores/StoreCreatePage.tsx` | `StorePort` → stores-service | A setting of the store |

What a role is offered is one table, `domain/membership.ts`, used by `access.tsx`. It only hides buttons. When the roles cannot be loaded, everything is offered, so that an outage does not stop an owner; the services still check.

### A stock change

Details: web §6.4.

A change must count once, also when the answer is lost. The page makes one `Idempotency-Key` for each change (`domain/stockAdjustment.ts`, `products/stockChanges.ts`):

1. The seller presses "Add stock" or "Take out stock". The form is locked while the call runs.
2. **A clear answer:** saved, or refused with the reason. After a refusal the next try uses the same key, also when the number was changed. Only when the server says that the key has
   already made another change, the next try takes a new key.
3. **No clear answer:** the form stays locked and offers only "Send again": the same change with the same key. Another change would need a new key, and then both might count. A repeat that is refused
   before the service looks at the key (401, 403, 404, 429) stays "not known".

The key is only in memory. A reload or closing the page forgets it; the browser asks before that while a change is open, and so do "Sign out" and "Change password" in this tab. Tests: `domain/stockAdjustment.test.ts`, `features/seller/products/stockChanges.test.ts`. The server's side:
[stock.md](stock.md#add-or-take-out-stock).

### The orders page

Details: web §6.2.

- **New orders are asked for every 15 s,** also when the tab is in the background; the number of waiting orders is in the tab's title. A sleeping computer asks nothing, and an order nobody answers is rejected after 5 minutes.
- **The time left** is counted from the server's clock, never the computer's.
- **Accept and reject are never repeated without the person,** except when the server refused the call before running it (CSRF, 401), as in the rules above. After a lost answer or 409 the page reads the order and says what became of it.
- The page does not need stores-service, so orders can be answered while that service is down.

Tests: `domain/storeOrder.test.ts`, `adapters/storeOrders.test.ts`, `shared/lib/poller.test.ts`. The server's side: [orders.md](orders.md).

## When a service is down

| What | What the person sees |
|---|---|
| oms-gateway | No page can load data |
| auth-service or Keycloak | Nobody can sign up, sign in or change a password. Signed-in people go on for at most 5 minutes, then they read "try again"; nobody is shown as signed out. Signing out works, and the storefront can be read |
| Redis | Everything that needs the sign-in says "try again" at once; nobody is shown as signed out. The storefront can be read |
| stores-service | No shops and products, also in the Seller Centre, so no stock page can be opened. A store's orders can still be answered. Nothing can be added to a cart |
| inventory-service | The product page says "Stock unavailable"; buying is not blocked by it. An open stock page keeps the last numbers; a newly opened one says that it could not read the stock |
| cart-service | The cart cannot be loaded or changed. The icon keeps the last number, or shows none after a reload. The checkout page cannot open; while an order is being placed it says "No answer right now" and goes on asking |
| customer-service | Signing in goes on without the profile form. At the checkout name and phone stay empty |
| order-service | The store's orders page and the customer's orders keep what they show and say that it may be old. The checkout shows no delivery fee, so nothing can be ordered; an order that is being placed goes on waiting |

## Settings that matter

| Setting | Default | Meaning |
|---|---|---|
| `VITE_STOREFRONT_SHOPS_URL` | the file in the app | Where the list of featured shops is |
| `VITE_STOREFRONT_DEMO` | on in development, off in a build | The storefront also shows stores opened in this browser. Off everywhere people share |
| `VITE_REAL_CHECKOUT` | off | The real checkout, the customer's real orders and the field for a note, instead of the demo. Turned on last, after the switches of the services ([ADR 0011](../adr/0011-cart-service.md), *Switches*) |
| `VITE_HTTP_TIMEOUT_MS` | 15 s | How long a call waits; the import (60 s), the upload (120 s) and a password change (30 s) have their own |

In a real environment the app and the gateway must have one address: `/v1/` and `/auth/` go to the gateway, the app's own files are served as they are, and any other path is answered with `index.html`.

**In development** the port is always 5173; from another port the gateway refuses every change. `npm run check` runs the types, the borders and the tests.

## Known limits

- While `VITE_REAL_CHECKOUT` is off, the checkout and the customer's orders are a demo ([checkout.md](../requirements/checkout.md)). The note on the demo checkout goes nowhere.
- The storefront uses four reads of the Seller Centre's endpoints without a sign-in. Changing their path, sign-in or page size breaks it ([integration.md](../integration.md#front-end-consumers), web §4.3).
- The storefront reads the exact stock numbers and hides them only on the page (open question 34).
- "Open now" does not know closures.
- What React does with the pages, the real services and several real tabs are tested by hand, with the list in web §8. There is no automatic test in a browser.
