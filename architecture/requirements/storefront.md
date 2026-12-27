# Storefront

The pages where customers look around. Everybody can use them, also without signing in.

| Id | Function | State |
|---|---|---|
| SHOP-01 | See products from all shops | Built, for a fixed list of shops |
| SHOP-02 | Search for a product | Built, for a fixed list of shops |
| SHOP-03 | Filter and sort | Built |
| SHOP-04 | See a shop | Built |
| SHOP-05 | See a product | Built |

**The present limit of SHOP-01 to 03:** there is no catalogue of the whole marketplace yet. The pages read a fixed list of featured shops, at most 12, and of
each shop the 20 newest products. **This list is empty today**, so the start page has no products. (Only in a developer's demo setting it also
lists the stores created in the same browser.) Every shop and product can still be opened by its link. A
search over all stores is decided for a later phase (BR-USR-05); how a shop gets into the list until then is open (open question 34).

---

## SHOP-01 See products from all shops

**User story:** As a customer, I want to see what is offered, so that I find something I like without knowing the shops.

| | |
|---|---|
| **Who** | Everybody |
| **Where** | Start page |
| **After** | Nothing changes |

**Main flow**
1. The page shows the products that are on sale, newest first, from the listed shops that take orders.
2. A card shows the thumbnail (open points), name, shop and price; "From ₫35,000" when the options have different prices.
3. Above the cards: "24 products · from the newest products of 3 shops".
4. The customer opens a product, or a shop from the list "Shops".

**Other flows**

| Case | What happens |
|---|---|
| Nothing is on sale | "Nothing on sale yet." |
| No shop is listed | "No shops yet. Sellers can open one in the Seller Centre." |
| One of three shops cannot be loaded | The others are shown: "1 shop of 3 could not be loaded; results may be incomplete." In the list of shops: "Could not load this shop" |
| A shop is closed by its owner, inactive or suspended | The shop and its products are not shown |
| A shop is closed only at this hour | Its products are shown |
| The products cannot be loaded | "Could not load products" |

**Rules:** BR-CAT-01, BR-STO-02

**Acceptance criteria**
1. Given a product "Not on sale", then it is not on the page.
2. Given a listed shop that is closed by its owner, then its products are gone within a minute.
3. Given a sold-out product, then it is still shown; the product page says "Sold out".

**Open points**
- A card does not say when a product is sold out.
- A product created in the Seller Centre has a card without a picture ([PRD-02](products.md)).

---

## SHOP-02 Search for a product

**User story:** As a customer, I want to search by name, so that I find what I need quickly.

| | |
|---|---|
| **Who** | Everybody |
| **Where** | Search box at the top of every page |
| **After** | Nothing changes. The search is part of the page's address, so it can be shared and "Back" works |

**Main flow**
1. The customer types a word and presses the search button or Enter.
2. The page shows "Results for "coffee"" with the matching products.

The search looks at names and descriptions of the products, without regard to capitals and accents: "ca phe" finds "Cà phê". Of several words, every one must
appear.

**Other flows**

| Case | What happens |
|---|---|
| Nothing found | "No products match "coffee"." with "Show everything" |
| Empty search | All products |

**Rules:** BR-CAT-01, BR-USR-05 (later phase)

**Acceptance criteria**
1. Given the product "Cà phê Arabica", when the customer searches "ca phe", then it is found.
2. Given a word that is only in the description, then the product is found.
3. Given "coffee mug", then a product with only one of the two words is not found.

---

## SHOP-03 Filter and sort

**User story:** As a customer, I want to narrow the list, so that I see only what fits my budget and taste.

| | |
|---|---|
| **Who** | Everybody |
| **Where** | Start page and search results |
| **After** | Nothing changes. The choice is part of the page's address |

| Choice | How it works |
|---|---|
| Category | "All", "Coffee", "Clothing", "Home", "Tech". One at a time; only categories with a product are shown |
| Price | Two sliders from 0 to the highest price of the loaded products, with small bars that show how many products cost how much. "Reset" removes the choice |
| Shops | One or more shops. None ticked means all |
| Sort | "Newest", "Price: low to high", "Price: high to low" |

**Other flows**

| Case | What happens |
|---|---|
| Nothing fits | "Nothing matches these filters." with "Show everything" |
| A product has several prices | It fits when any part of its price range is inside the chosen range |
| The products have different currencies | Prices cannot be compared: no price filter, and sorting by price is off |

**Acceptance criteria**
1. Given a range of ₫50,000 to ₫100,000 and a product from ₫90,000 to ₫150,000, then it is shown.
2. Given a filtered page, when its address is opened on another device, then the same filters are set.

**Open points**
- Categories are temporary: a product belongs to one when its name contains certain words ("latte" → Coffee). Sellers cannot choose a category; how real
  categories work is not decided.

---

## SHOP-04 See a shop

**User story:** As a customer, I want to see one shop with its hours and products, so that I know whether I can order there now.

| | |
|---|---|
| **Who** | Everybody |
| **Where** | A shop's name or "View shop" |
| **After** | Nothing changes |

**Fields shown:** name, street, district and city, "Open now" or "Closed now", the hours of today ("Today 08:00 – 22:00" or "Closed today"), "ready in ~15 min", and the
products that are on sale, newest first, up to 20 per page.

**Other flows**

| Case | What happens |
|---|---|
| Closed at this hour | "Closed now" and "you can add items and check out when it opens" |
| Closed by the owner, inactive or suspended | The status instead of "Open now", and "This shop is not taking orders right now." The products are still shown |
| The shop has nothing on sale | "This shop has nothing on sale yet."; on a later page "No more products on this page." |
| The shop cannot be loaded | "Could not open the shop" |
| Only the products cannot be loaded | The shop is shown, with the error in place of the products |
| The link is wrong | "This shop does not exist." |

**Rules:** BR-CAT-01, BR-STO-02, BR-STO-04

**Acceptance criteria**
1. Given hours from 08:00 to 22:00 and it is 23:00 in the shop's time zone, then the page says "Closed now".
2. Given a customer in another country, then the hours of the shop's own time zone decide.

**Open points**
- A closure for a holiday ([STO-05](stores.md)) is not looked at: the page may say "Open now" although the shop takes no orders on that day.
- A page can show fewer than 20 products, or none, because products that are off sale are left out after the page was read.
- "ready in ~15 min" is the preparation time only. Delivery comes on top.

---

## SHOP-05 See a product

**User story:** As a customer, I want to see pictures, price and availability of a product, so that I can decide.

| | |
|---|---|
| **Who** | Everybody. Adding to the cart needs a sign-in |
| **Where** | A product card, or the product's link |
| **After** | Nothing changes |

**Main flow**
1. The page shows pictures, name, price, options, availability, the shop and the description.
2. The customer chooses an option. Price and availability change with it. The first option that is available is chosen at the start.
3. The customer chooses the quantity and adds the item to the cart ([CART-01](cart.md)).

**Other flows**

| Case | What happens |
|---|---|
| The product is not on sale or the link is wrong | "This product is not available." with "Back to shopping" |
| An option is sold out | It cannot be chosen |
| All options are sold out | "Sold out"; both buttons are off |
| Fewer pieces are left than wanted | The quantity stops at what is left, at most 99 |
| The stock cannot be read | "Stock unavailable". Adding stays possible |
| The shop takes no orders | "This shop is not taking orders right now." Both buttons are off |
| The shop is closed at this hour | "The shop is closed right now: you can add items and check out when it opens." Adding works |
| The shop cannot be loaded | "Could not load the shop, so this item cannot be added right now." with "Retry". Both buttons are off |
| The product cannot be loaded | "Could not open this product" |

**Texts for the availability:** "In stock", "Only 3 left" (5 or fewer), "Sold out", "Not available" (BR-CAT-04). The exact number is never shown above 5.

**Rules:** BR-CAT-01, BR-CAT-04, BR-CRT-02

**Acceptance criteria**
1. Given 6 pieces, then the page says "In stock"; given 5, then "Only 5 left".
2. Given an option that is off sale, then it is not offered.
3. Given 3 pieces left, then the quantity cannot go above 3.
