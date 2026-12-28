# Products

A product belongs to one store. What a customer buys is one of its **options** (SKUs), for example "250 g" or "Large": each option has its own code, price and
stock. A product without a choice has one option.

| Id | Function | State |
|---|---|---|
| PRD-01 | See the products of a store | Built |
| PRD-02 | Create a product | Built |
| PRD-03 | Change a product | Built |
| PRD-04 | Import products from Excel | Built |
| PRD-05 | Group products in collections | Built for sellers; customers do not see collections |

**Limits for every product** (BR-CAT-11, BR-CAT-14)

| What | Limit |
|---|---|
| Product name | 1 to 255 characters |
| Description | 5,000 characters |
| Options | 1 to 100 |
| Images | 20 |

**Status of a product**

| Status on the page | Customers | How it is reached |
|---|---|---|
| Draft | Do not see it | No function sets it yet |
| On sale | See it | Every new or imported product; or set by the seller |
| Not on sale | Do not see it, also not by its link | Set by the seller |

A product can change between "On sale" and "Not on sale" as often as wanted, but never back to "Draft" (BR-CAT-10). A product cannot be deleted; it is taken off sale.

---

## PRD-01 See the products of a store

**User story:** As a member, I want to see what my store sells, so that I can check prices and find a product to change.

| | |
|---|---|
| **Who** | Every member of this store |
| **Where** | Seller Centre → store → "Products & stock" |
| **After** | Nothing changes |

**Main flow**
1. The page lists the products, newest first, 10 per page.
2. The user opens a product by its name. Its page shows the photo, status, options with price and stock, and the description. "See in shop" opens the
   customer's page.

**Other flows**

| Case | What happens |
|---|---|
| The store has no products | "No products yet." An owner or manager also sees the link "Add your first product" |
| The product does not exist | "Could not open the product" |
| The stock cannot be read | The product is shown; the stock part says "Could not read stock (inventory-service)" (see [STK-01](stock.md)) |

**Fields in the list:** name, number of SKUs, price or price range, status, date of creation.

**Rules:** BR-CAT-10, BR-USR-06

**Acceptance criteria**
1. Given 12 products, then the first page shows the 10 newest and the second page 2.
2. Given options at ₫35,000 and ₫45,000, then the list shows both prices as a range.
3. Given staff, then there is no "+ Product", no "Import from Excel" and no "Edit".

**Open points**
- The list has no search, no filter and no other order. For a store with hundreds of products this is slow to work with.

---

## PRD-02 Create a product

**User story:** As an owner or manager, I want to add a product with its options and prices, so that customers can buy it.

| | |
|---|---|
| **Who** | Owner, manager of the store |
| **Where** | "Products & stock" → "+ Product" |
| **Before** | The store may also be closed |
| **After** | The product is on sale at once. A few seconds later every option has a stock record with 0 pieces, so customers see "Sold out" until stock is added ([STK-02](stock.md)) |

**Main flow**
1. The user types the name and, if wanted, a description.
2. The user fills in the first option and adds more with **+ Option**.
3. The user adds links to images, if wanted. The first one is shown first on the product's page.
4. The user presses **Create product**. The page of the new product opens.

**Other flows**

| Case | What happens |
|---|---|
| A required field is empty, or a number is not allowed | The browser points to the field with its own words. Nothing is sent |
| Something else is wrong | A list of all problems (texts below). Nothing is saved |
| Two options have the same code | The fields are marked and "Create product" is off until one is changed |
| Another product of the store uses the code, or used it before | "Could not create the product" with "SKU code(s) already used by another product of the store: LATTE-L" |
| No clear answer, and the user sends the form again | The same text, although the product is the one just created. It is in the list of products |
| The store's currency cannot be read | "Could not read the store's currency" with "Try again". The form does not open |

**Fields.** The texts are shown when the browser did not stop the user before, for example for a name of only spaces, and on the page for changing a product.

| Field | Required | Rule | Text when wrong |
|---|---|---|---|
| Product name | Yes | 1 to 255 characters | "The product needs a name." |
| Description | No | At most 5,000 characters | "The description has at most 5000 characters." |
| SKU code | Yes | 1 to 100 characters. Unique in the store, codes of removed options included. **Never changes** | "Every option needs a SKU code." / "Duplicate SKU codes: LATTE-L." |
| Option name | No | At most 255 characters. Without it, the code is shown | |
| Price | Yes | 0 or more, in the currency of the store. VND without decimals; other currencies with at most 2 | "LATTE-L: price must be zero or more, with at most 2 decimals." / "LATTE-L: a VND price must be a whole number." |
| Weight (g) | No | 0 or more, at most 2 decimals | "LATTE-L: weight must be zero or more, with at most 2 decimals." |
| Image | No | A link that starts with http:// or https://, at most 2,048 characters | "Image URLs must start with http:// or https://." |

**Rules:** BR-CAT-02, BR-CAT-05, BR-CAT-08, BR-CAT-10 to 12, BR-CAT-14, BR-STO-09

**Acceptance criteria**
1. Given a name and one option with code and price, when the product is created, then it is "On sale" and its stock is 0 a few seconds later.
2. Given a price of 35000.5 in a VND store, then it is refused.
3. Given an option LATTE-L that was removed from another product of this store, then the code LATTE-L is refused.
4. Given the same code in another store, then it is accepted.
5. Given a closed store, then creating works.

**Open points**
- **The product has no picture in the shop's lists.** The page says "The first image is the thumbnail", but the thumbnail is not saved. Only the Excel import can
  set it ("Thumbnail Url"), and changing the images later does not change it. The product's own page shows the first image, and so does the cart when there is no thumbnail.
- Images can only be given as links; uploading a picture is not built.
- A product cannot be prepared as a draft: it is on sale at once.
- A price of 0 is accepted. Whether a free product makes sense is not decided.
- Which goods are forbidden, and who takes such a product off sale (Q51).
- A category cannot be chosen (see [SHOP-03](storefront.md)).

---

## PRD-03 Change a product

**User story:** As an owner or manager, I want to change a product, so that prices, options and texts are right.

| | |
|---|---|
| **Who** | Owner, manager of the store |
| **Where** | Product → "Edit" |
| **After** | Customers see the change at once. The stock follows within seconds: an option that is off sale or removed cannot be ordered |

**Main flow**
1. The page shows the product with all its fields.
2. The user changes texts, status, options and images.
3. The user presses **Save changes**. The product's page opens.

**Other flows**

| Case | What happens |
|---|---|
| Something is wrong | The problems are listed while typing. "Save changes" is off |
| An option is removed (✕) | "Removing LATTE-L on save. A removed code stays reserved in the store; adding the same code later brings back the same option (with the values you enter then)." |
| The product is on sale, but no option is | "An on-sale product needs at least one option on sale." |
| Someone else changed the product meanwhile | "Someone else changed this product. Reload to see the latest version; your unsaved edits will be lost." with "Reload latest". Nothing was saved |
| A new code is used by another product | "Check the new SKU codes: another product of this store already uses one of them (see the message above)." |
| No answer | "The change may have been saved. Saving again is safe." |
| An old price is in another currency than the store | The field is empty and shows the old price as a hint. "LATTE-L: this price was in USD. Enter it in VND, the currency of the store." It has to be typed in |

**Fields:** as in PRD-02, and also:

| Field | Rule |
|---|---|
| Status of the product | "Shoppers see only products on sale. A product cannot go back to draft." |
| Status of an option | "On sale" or "Not on sale" |
| SKU code of an existing option | Shown, cannot be changed |

**What a change means for others**

| Who | Effect |
|---|---|
| Carts | Show the new price with a hint about the change ([CART-02](cart.md)) |
| Orders already placed | Keep their prices, names and pieces (BR-CAT-07) |
| Stock already held for orders | Stays held, also when the option is taken off sale (BR-INV-09) |

**Rules:** BR-CAT-01, BR-CAT-07 to 12, BR-CAT-14, BR-INV-08, BR-INV-09

**Acceptance criteria**
1. Given two people edit the same product, when both save, then the second one is told to reload and the first change stays.
2. Given a product that is on sale, when it is set to "Not on sale", then its page says "This product is not available." to customers.
3. Given an option removed and added again with the same code, then it is the same option with its old stock.
4. Given a product "Not on sale", then "Draft" cannot be chosen.

---

## PRD-04 Import products from Excel

**User story:** As an owner or manager, I want to load many products from one file, so that I do not type them one by one.

| | |
|---|---|
| **Who** | Owner, manager of the store |
| **Where** | "Products & stock" → "Import from Excel" |
| **After** | All products of the file are on sale with stock 0; or nothing was changed |

**Main flow**
1. The user chooses a file. The page says what is expected.
2. The user presses **Upload and import**.
3. The file is uploaded, checked as a whole and imported.
4. The page shows "Imported 50 rows." (the number of products), and the list is loaded again.

**The file:** Excel (.xlsx), at most 5 MB, with three sheets. The first row of each sheet has exactly these column names.

| Sheet | Columns | At most |
|---|---|---|
| Product | Reference, Name, Description, Thumbnail Url, Category, Brand Id | 1,000 rows |
| Product SKU | Product Ref, SKU, Name, Price, Currency, Weight, Length, Width, Height | 10,000 rows |
| Product Image | Product Ref, URL | 20,000 rows |

"Reference" is any text chosen by the seller. It connects the three sheets and is not kept. Every product needs at least one row in "Product SKU" and one in "Product
Image". Every option needs its currency, and it must be the one of the store. "Thumbnail Url" is the picture in the shop's lists. "Category" must be empty or an
internal id; "Brand Id" is ignored. The limits per product and option are those of PRD-02.

**Other flows**

| Case | What happens |
|---|---|
| Another kind of file | "Choose an Excel file (.xlsx)." |
| Empty, or larger than 5 MB | "The file is empty." / "The file is larger than 5 MB." |
| A sheet is missing or a column has another name | "The import file has no Product SKU sheet" / "Invalid header in sheet Product, column 2: expected 'Name' but got 'Title'" |
| Too many rows | "The Product sheet has more than 1000 rows" |
| A product without option or image | "Missing SKU for product reference: P1" / "Missing Image for product reference: P1" |
| The same reference twice | "Product reference P1 appears more than once in the Product sheet" |
| A code twice in the file | "SKU code LATTE-L appears more than once in the file" |
| A code the store already uses | "SKU code(s) already used by another product of the store: LATTE-L" |
| No currency | "Currency must be a 3-letter code (SKU LATTE-L)" |
| Text such as "Coffee" as category | "Invalid id in sheet Product, row 2, column Category" |
| A price in another currency | "Prices must be in VND, the currency of the store (SKU LATTE-L)"; several are named together |
| An option or image whose reference is not in the sheet "Product" | It is left out **without a message to the seller** |
| Another import of this store is running | "An import for this store is already running; wait for it to finish" |
| The service has too many imports | It waits up to 40 seconds, then "The server is busy with other imports. Try again in a minute." |
| No answer, for example a lost connection | It is not known whether the import succeeded. When it did, importing the file again is refused, because the codes are in use; nothing is there twice |
| The file cannot be read | "Unable to read Excel file" |

**Rules:** BR-CAT-13, BR-CAT-16, BR-CAT-17, BR-STO-09

**Acceptance criteria**
1. Given a file with 50 products and one mistake, when it is imported, then none of the 50 is there.
2. Given the file is corrected and imported again, then all 50 are there, on sale and with stock 0.
3. Given the same file is imported a second time, then it is refused, because the codes are in use.
4. Given two people import for the same store at the same time, then the second one is told to wait.

**Open points**
- The import only creates. Changing prices or stock of existing products by file is not possible.
- There is no sample file to download, and no list of all mistakes: apart from wrong currencies and codes in use, only the first mistake is named.
- "Category" and "Brand Id" have no effect on any page, and a seller cannot know an internal id.

---

## PRD-05 Group products in collections

**User story:** As an owner or manager, I want to group products, for example "New arrivals", so that I can present them together.

| | |
|---|---|
| **Who** | Owner and manager of the store change; staff only see |
| **Where** | Seller Centre → store → "Collections" |
| **After** | The collection has the chosen products. **Customers do not see collections yet** |

**Main flow**
1. The user types a name, and a description if wanted, and presses **Create collection**.
2. The user opens it with **Manage products**.
3. Under "Add products" the user ticks products and presses **Add 3 products**. The page shows "Added 3 products".
4. A product is taken out with **Remove**: "Removed Latte".

**Other flows**

| Case | What happens |
|---|---|
| There is no collection | "No collections yet." |
| The collection is empty | "No products in this collection yet. Pick some below." |
| All products are in it | "Every product of this store is already in the collection." |
| Someone else added or removed the same product at the same time | Both succeed; the page shows the result |
| Ticked products, then another page of the list | The ticks are gone |

**Fields**

| Field | Required | Rule |
|---|---|---|
| Name | Yes | At most 255 characters. Two collections may have the same name |
| Description | No | At most 2,000 characters |

Inside a collection the products are sorted by name; the list to pick from shows the newest first. Both have 20 per page.

**Rules:** BR-CAT-06, BR-CAT-15

**Acceptance criteria**
1. Given a product in two collections, when it is removed from one, then it stays in the other and in the store.
2. Given a product of another store, then it is not offered.
3. Given staff, then they see the products, but no "New collection", "Add products" or "Remove".

**Open points**
- Collections have no use for customers until the shop page shows them. When and how is not decided.
- A collection cannot be renamed, hidden or deleted.
