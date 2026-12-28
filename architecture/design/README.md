# Technical design

How each function works inside the services and the web: for developers, testers and architects who know the business function and want to know
what the software does. What a function is for, its page and its acceptance criteria: [functional specification](../requirements/README.md).

It describes what is built today and decides nothing. When it disagrees with the code, the code is right; the rules are decided in
[business-rules.md](../business-rules.md), the reasons are in the [ADRs](../adr/README.md), the full list of endpoints and messages is in
[integration.md](../integration.md) and [generated/](../generated/), and the notes for changing one service are in its `CLAUDE.md`.

**How to read a function**

| Part | Meaning |
|---|---|
| Business function | The id in the functional specification, and the rules |
| Started by | The call, message or job that starts it |
| Code | The classes, from the entry point to the database. Without the package: names are unique in a service |
| Steps | What happens, in this order |
| Time | How long the calls to other services may take together |
| Transaction | What is written together, and how long it may take |
| At the same moment | What happens when two actors do this at once |
| Repeated | What a second call or a second copy of a message does |
| Errors | What the caller gets |
| When it fails | What happens to a message or a job that does not work |
| Messages sent | What goes into the outbox in the same transaction |
| Tests | Where the behaviour is proven |

A part that does not apply is left out; a part that only one function needs explains itself. **States** are those of the functional specification: *Built*; *Built, off*; *Not built*.

| Part of the system | File |
|---|---|
| Overview: the programs, the ideas, from a product to an order. Start here | [overview.md](overview.md) |
| Sign-in and the gateway: a request, the session, sign-up, password | [sign-in-and-gateway.md](sign-in-and-gateway.md) |
| Customer profile: read, save, delete | [customer-profile.md](customer-profile.md) |
| Stores and products: merchants, members, stores, products, import | [stores-and-products.md](stores-and-products.md) |
| Cart and checkout: items, notes, the checkout from the cart's side | [cart.md](cart.md) |
| Orders: delivery fee, placement, the store's decision | [orders.md](orders.md) |
| Stock: reading, changing, holding, following products and members | [stock.md](stock.md) |
| The web: which page does which function, and what all pages share | [web.md](web.md) |
| Messages between the services: the way, errors, who sends what | [messages.md](messages.md) |
| Running it: ports, start, jobs, connections, what is missing for a real environment | [running-it.md](running-it.md) |
