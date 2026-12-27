# Functional specification

How each function of the marketplace works, for business, design and test. The needs behind it: [business-requirements.md](../business-requirements.md).

**How to read a function**

| Part | Meaning |
|---|---|
| User story | Who wants what, and why |
| Table | Who may use it, where it is, what must be true before, what is true after, and its state |
| Main flow | The steps when everything goes well |
| Other flows | Every other case, with the text the user sees |
| Fields | What is shown or typed, with the limits |
| Rules | Ids in [business-rules.md](../business-rules.md). That file decides; when a text here disagrees, it is wrong here |
| Acceptance criteria | What a tester checks |

**States:** *Built*; *Built, off* (works, but closed until the launch conditions are met); *Built, no page* (works, but no page offers it yet); *Demo* (the page exists but
does nothing real); *Not built*. Of a function that is not built only what is decided is described; what is missing is listed under *Open points*.

Texts in quotation marks are the exact words on the page; numbers, names and prices in them are examples. The pages are in English today.

| Area | Ids | File |
|---|---|---|
| Accounts | ACC | [accounts.md](accounts.md) |
| Merchants and members | MER | [merchants-and-members.md](merchants-and-members.md) |
| Stores | STO | [stores.md](stores.md) |
| Products | PRD | [products.md](products.md) |
| Stock | STK | [stock.md](stock.md) |
| Storefront | SHOP | [storefront.md](storefront.md) |
| Customer profile | PROF | [customer-profile.md](customer-profile.md) |
| Cart | CART | [cart.md](cart.md) |
| Checkout | CHK | [checkout.md](checkout.md) |
| Store orders | ORD | [store-orders.md](store-orders.md) |
| Customer orders | MYO | [customer-orders.md](customer-orders.md) |
| Delivery and cash | DLV | [delivery-and-cash.md](delivery-and-cash.md) |
