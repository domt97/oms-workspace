# Overview

The whole system on a few pages: which programs there are, who owns which data, how they talk, and what happens when a customer buys something. Start here; every section says where the details are. How to read the other files: [README.md](README.md).

## The parts

```mermaid
flowchart TB
    browser[Browser: oms-web] -->|/v1, /auth| gw[oms-gateway]
    gw --> auth[auth-service] --> kc[(Keycloak)]
    gw --> stores[stores-service]
    gw --> inv[inventory-service]
    gw --> cart[cart-service]
    gw --> order[order-service]
    gw --> cust[customer-service]
    cart --> stores
    cart --> inv
    cart --> order
    order --> stores
    stores -.->|products, members| kafka{{Kafka}}
    kafka -.-> inv
    kafka -.->|members| order
    cart <-.->|checkout| kafka
    order <-.->|checkout, stock| kafka
    inv <-.->|stock| kafka
```

Solid lines are calls that wait for an answer; dotted lines are messages. The databases are left out of the picture: each service has its own.

| Program | Does | Owns the data | Details |
|---|---|---|---|
| oms-web | The pages for customers and merchants | Nothing. Demo orders stay in the browser | [web.md](web.md) |
| oms-gateway | The only door from outside, except that an import file goes from the browser straight to S3; keeps the session and passes requests on | Sessions, in Redis | [sign-in-and-gateway.md](sign-in-and-gateway.md) |
| auth-service | Sign-up, sign-in, password | Only short-lived counters of sign-in attempts, in Redis. The accounts are in Keycloak | [sign-in-and-gateway.md](sign-in-and-gateway.md) |
| customer-service | The customer's name and phone number | Customer profiles | [customer-profile.md](customer-profile.md) |
| stores-service | Merchants, members, stores, products | All of these | [stores-and-products.md](stores-and-products.md) |
| inventory-service | How many pieces a store has, and which are held for an order | Stock, holds, history. Which options exist, and a copy of the members | [stock.md](stock.md) |
| cart-service | The cart, and the checkout from the cart's side | Carts, and its own side of each checkout | [cart.md](cart.md) |
| order-service | Checks and places the order; the store's decision | Checkouts and their outcome, orders, the delivery fees shown. A copy of the members | [orders.md](orders.md) |

`oms-core` is no program: it holds the few types and helpers that the services share (not oms-gateway), for example `Money` and the check of a token.

## The ideas behind it

| Idea | Why | More |
|---|---|---|
| **One owner for each piece of data.** No service reads another one's database; it asks, or keeps its own copy | A service can be changed without breaking the others | [domain-map.md](../domain-map.md) |
| **A call when the answer is needed now, a message when something must surely happen** | The price is needed at once. The stock must be told about a new product even when inventory-service is down at that moment | [messages.md](messages.md), [integration.md](../integration.md) |
| **A message is saved together with the change** (outbox) | Never a change without its message, never a message without its change | [ADR 0001](../adr/0001-outbox-with-debezium.md) |
| **Everything can come twice** | A lost answer or a restart repeats calls and messages. Each function says what a second one does | *Repeated* in the function tables |
| **The database decides races** | Two people want the last piece: one statement with a condition, not two programs that look first | *At the same moment* in the function tables |
| **"I do not know" is an answer** | When a service is down, the page says so. It never says "sold out" or "signed out" instead | *When something else is down* in every file |
| **Other people's data is not shown** | An order, cart or member that is not yours is usually answered like one that does not exist: 404 | [ADR 0008](../adr/0008-store-staff-identity-and-access.md) |

Inside, all Java services are built the same way: `domain` holds the rules without any technology, `application` holds the functions, `infrastructure` holds the database, the messages and the web. oms-gateway is the exception; it only passes things on.

## Who may do what

1. **The gateway knows the session.** The browser has only a cookie; the token stays on the server.
2. **The gateway adds the token** to each request that needs a sign-in; the public shop pages get none. It lives 5 minutes and says who the person is, but no shop and no role.
3. **Each service checks the token itself,** and then its own question: is this the customer's own cart? Is this person a member who has this store?
4. **Services call each other with their own token,** and each internal address names who may call it.

The members are kept in stores-service. inventory-service and order-service have a copy, updated by messages, so they can answer while stores-service is down.

## From the product to the order

*Lan buys two shirts from the store "Áo Đẹp".* The services for the checkout are **built, but off**. The real page is not built; today the page uses a demo.

| Step | What happens | Function |
|---|---|---|
| 1 | Mai, a manager of the store, creates the product. A message tells inventory-service, which creates a stock row with 0 pieces | [Create a product](stores-and-products.md#create-a-product) |
| 2 | Mai adds 10 pieces | [Add or take out stock](stock.md#add-or-take-out-stock) |
| 3 | Lan signs in and puts 2 shirts into the cart. cart-service asks stores-service for the product; the stock is read when Lan opens the cart. Nothing is held yet | [Add an item](cart.md#add-an-item) |
| 4 | Lan types the address and sees the delivery fee | [Show the delivery fee](orders.md#show-the-delivery-fee) |
| 5 | Lan orders. cart-service checks that the prices are still the ones Lan saw, locks the cart and sends `PlaceCheckout` | [Start a checkout](cart.md#start-a-checkout) |
| 6 | order-service asks stores-service whether the store is open and what the items cost now, checks the fee, creates one order per store and asks to hold the stock | [Check and place a checkout](orders.md#check-and-place-a-checkout) |
| 7 | inventory-service holds 2 pieces and answers | [Hold stock for an order](stock.md#hold-stock-for-an-order) |
| 8 | All stock is held: the checkout is placed, the cart is closed, and the pieces are sold | [Decide the checkout](orders.md#decide-the-checkout-from-the-stock-replies), [End a checkout](cart.md#end-a-checkout), [Sell the held stock](stock.md#sell-the-held-stock) |
| 9 | The store sees the order and has 5 minutes to accept it. A store can also accept automatically; then there is nothing to wait for | [Accept an order](orders.md#accept-an-order) |

**If anything is missing in step 6 or 7,** for example one store has only one shirt left, nothing is ordered from any store: all holds are released, the cart opens again with everything in it, and the page can say why. **If the store rejects the order in step 9, or does not
answer,** only this store's order is rejected, and its pieces go back into the stock.

The same as pictures: [cart.md](../flows/cart.md), [checkout-placement.md](../flows/checkout-placement.md), [order-stock-reservation.md](../flows/order-stock-reservation.md).

## What is not there yet

| Missing | Where it is described |
|---|---|
| Pages for the real checkout and for the customer's own orders, with cancelling; the services are there | [checkout.md](../requirements/checkout.md), [customer-orders.md](../requirements/customer-orders.md) |
| Cancelling an order by the store. Everything after "accepted": preparing, delivery, cash, returns | [store-orders.md](../requirements/store-orders.md), [customer-orders.md](../requirements/customer-orders.md), [delivery-and-cash.md](../requirements/delivery-and-cash.md) |
| A delivery area per store: every store delivers everywhere | [stores.md](../requirements/stores.md) |
| A real delivery partner; there is only a simulated one | [delivery-and-cash.md](../requirements/delivery-and-cash.md) |
| A confirmed email, and "forgot password" | open question 77 |
| A search over all shops | open question 34 |
| Discounts (promotion-service) | [vision.md](../vision.md) |
| Alarms and everything else a real environment needs | [running-it.md](running-it.md#missing-for-a-real-environment) |

## Where to look first

| I want to | Go to |
|---|---|
| Understand what a function is for | [requirements/](../requirements/README.md) |
| Know what the software does in a special case | The table of the function in this folder |
| Call an endpoint or read a message | [integration.md](../integration.md) |
| Know why it was built this way | [adr/](../adr/README.md) |
| Look up a rule | [business-rules.md](../business-rules.md) |
| Change a service | Its own `CLAUDE.md`, then the [skills](../../.claude/skills) for changes across services |
| Start the system | [running-it.md](running-it.md) |
