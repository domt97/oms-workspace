# ADR 0010 — Customer accounts: the staff login, plus a profile in customer-service

Status: Accepted (2026-12-24; decisions C1–C7 confirmed by the product owner). Built: steps 1 to 8 of the *Rollout*; not part 2.
Builds on ADR 0008 (identity) and ADR 0009 (sign-in through oms-gateway and auth-service), and extends the go-live gate
D1 of ADR 0007. Rules: BR-USR-02, 07, 08, 10, 14..18, BR-MER-11, BR-ORD-15. Flow: `flows/customer-accounts.md`.

## Context
A cart and an order need a signed-in customer (BR-USR-02), and one person uses one login for work and shopping
(BR-USR-14). oms-web's shopper sign-in, cart and orders are browser-local stand-ins. The account system built for staff
already works for a user without a membership: sign-up, sign-in, refresh, password change and sign-out never ask for one
("staff" is only the name of the Keycloak group a signed-up account is created in).

## Decision
**Decisions of the product owner.**

| | Decision | Not chosen |
|---|---|---|
| C1 | Shoppers sign in with a handle and a password. A new handle has at least one letter (BR-USR-08) | a phone number with an SMS code (cost per message, abuse, custom sign-in code); an email address |
| C2 | An email address is confirmed before the first real order, together with "forgot password" (BR-USR-16) | nothing; a phone number by SMS |
| C3 | The session lasts as long as for staff; browsing the storefront counts as activity (BR-USR-17) | longer for everyone; longer for shopping, with the password again for the Seller Centre |
| C4 | The profile holds a name and a phone, both required, no saved addresses (BR-USR-15) | saved addresses; name only |
| C5 | A customer can delete the profile; closing the whole login comes before public launch (BR-USR-18) | closing the login now (it may own a merchant, BR-MER-08); nothing |
| C6 | The staff account rules apply to shoppers; 30 sign-ups per hour and address instead of 10 (BR-USR-10) | the limit of 10; easier passwords for shoppers |
| C7 | One account registers at most 5 merchants (BR-MER-11) | 1; no limit |

**The profile lives in a new customer-service** (port 8098, management port 9098, database `customer`). auth-service has
no database by design, stores-service holds merchant data, and in order-service the profile would depend on the order
context.

**`CustomerId` is the UUID in the token's `sub`.** No mapping table and no lookup; it fits `PlaceCheckout` and
order-service's columns as they are. A `sub` that is not a UUID is refused, never a 500. A valid token proves a user,
**not a profile**: a context that needs one asks customer-service.

**The profile exists only once the customer saves it**: neither signing up nor reading creates it.

**A customer path never carries a customer id.** It is `/v1/<context>/me/…`, and the id comes from the token. A write
also carries `X-Expected-User`, the user the form was loaded for: another user signed in meanwhile gets 409 and nothing
is written. The header is only compared, never used as the id.

**One session and one cookie for both sides** (oms-gateway), with the same CSRF and Origin checks. Signing out of the
storefront also signs out the Seller Centre in that browser, and the button says so. Access does not come from the
session: a shopper on a seller path gets the membership check's 404.

**No link from a user id to a purchase on the merchant side** (technical default): no answer to a merchant, and no event
consumed on the merchant side, links a user id to an order, cart, checkout or profile, because member lists show user
ids. A later feature that needs more, such as a merchant's customer list, asks the product owner.

**The merchant limit** (BR-MER-11) is a counter row per user in stores-service. Existing merchants count: each one for the
user of its earliest member row (member rows are never deleted), if that row was created together with the merchant (within
a minute): a registration writes both in one transaction, while an OWNER the platform admin assigned later registered
nothing. A registration that fails, for example on a taken code, uses no place.

**`Store.ownerId` goes** (open question 31), because with this `CustomerId` it would link a store to a customer:
stores-service ignores a sent value and returns null, the stored values are cleared, and a later release drops the column.

**Personal data stays out of customer-service's logs.** oms-core 1.3.1 logs a failed `@Valid` without the typed values.
It does not cover the ways below, which customer-service closes itself:
- An exception message never holds a typed value: other refusals still log it, with a stack trace (open question 47).
- oms-core's request log is off: it prints query and form parameters, these two unredacted. A PUT that is not JSON is
  refused before Spring turns a form body into parameters.
- `HandlerMethod` and `ExceptionHandlerExceptionResolver` stay at INFO, also when Spring is at DEBUG, where they print the
  body's values.
- Every request, command, result and response object with the name or phone redacts `toString`: Spring MVC prints them at
  DEBUG, also when the save succeeds.
- Tomcat, Spring's JDBC classes and the Postgres driver stay at INFO: below it they print the raw request (with the token)
  and the values bound to a statement.
- Every database connection, Flyway's included, sets `logServerErrorDetail=false`: a constraint error otherwise quotes the
  whole row.

The full list, with the ways found while building it, is in customer-service's `CLAUDE.md`.

**No events yet.** The first consumer (cart-service, on a deleted profile) brings the first event.

## Rollout
Each step can be deployed alone.
1. oms-workspace: this ADR, the rules, the contracts.
2. oms-core 1.3.1: a failed `@Valid` logs field and rule, not the rejected values. Each service gets it with its next
   `coreVersion` bump.
3. stores-service: the merchant limit, then `Store.ownerId`.
4. development: the database `customer`.
5. customer-service, not reachable from outside, on oms-core 1.3.1 or later;
   then its row, facts and expert agent in oms-workspace.
6. oms-gateway: the route `/v1/customer/**`, the sign-up limit, and a refused sign-up that states the handle rule (the
   Seller Centre's form still allows digits only until step 8).
7. auth-service: a new handle needs a letter. Existing accounts keep signing in.
8. oms-web: real sign-up, sign-in and profile in the storefront; the mock sign-in and its stored data removed. Cart and
   orders stay a labelled demo.

Each repo's PR also corrects its own notes, order-service with its next change: order-service `CLAUDE.md` (gate D1),
oms-web `docs/architecture.md` (open question 58).

**Part 2, before the first real order** (its own design): a confirmed email and forgot password (open question 77). It
changes the realm and needs a local mail catcher.

**Before public launch:** closing a login (open question 88), an answer to Q37, the legal check (open
question 87) and a check of the sign-up limit against real numbers.

## Consequences
- Until part 2 a shopper who forgets the password needs the platform admin, who cannot tell who is asking.
- Anyone who knows a handle can keep that account locked, now shoppers' accounts too (accepted for staff, BR-USR-10).
- Browsing the storefront keeps the same person's Seller Centre session alive, up to its 10 hours.
- One more service to run for a small table; it pays off with saved addresses, deletion and the cart.
- The merchant limit holds per account, not per person (open question 33).
- cart-service will need `/v1/cart/me` and, with the real checkout, the event of a deleted profile; it does not ask for
  a profile (ADR 0011). order-service has `/v1/order/me/orders` with 404 for another customer's order and an index on
  customer and date; its history records a customer's cancel as `CUSTOMER` without a user id, because the order already names the customer.
