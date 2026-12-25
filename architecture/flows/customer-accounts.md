# Flow: Customer accounts (sign-up, sign-in, profile)

Status: **built** (ADR 0010, without its part 2: confirmed email, forgot password). The account and the session are the
ones of the Seller Centre (`store-staff-access.md`). Rules: BR-USR-08, 10, 14, 15, 17, 18, BR-MER-11.

## A new shopper

```mermaid
sequenceDiagram
    actor L as Lan (storefront)
    participant G as oms-gateway
    participant A as auth-service
    participant C as customer-service

    L->>G: POST /auth/sign-up
    G->>G: per-address limit (30 per hour)
    G->>A: create the account
    A-->>L: 201 (no session yet)
    L->>G: POST /auth/login (sent by oms-web itself)
    G-->>L: 200 + session cookie
    L->>G: GET /v1/customer/me
    G->>C: + Bearer token
    C-->>L: 404 CUSTOMER_PROFILE_NOT_FOUND
    L->>G: PUT /v1/customer/me {name, phone} + X-Expected-User
    G->>C: + Bearer token
    C-->>L: 201 profile
```

After a sign-in on its sign-in or sign-up page the storefront reads the profile; without one it shows the profile form,
which can be skipped ("Not now"). A sign-in that renews an ended session in place goes straight on. So someone who already works for a merchant signs in with the same account and starts at `GET /v1/customer/me`. The
answers in full: `integration.md`, *REST — customer-service*.

**Staying signed in** (BR-USR-17): the storefront's catalog reads never touch the session, so oms-web calls `GET /auth/me`
while the shopper is active, at most every 5 minutes (30 seconds after a call without an answer) and never when idle. That call pushes the 30 minutes back. A 503
never signs the shopper out.

## Races

| Race | Outcome |
|------|---------|
| Two tabs create the profile | The primary key lets one in; the other gets 200 for the same content, 409 `PROFILE_CHANGED` for other content |
| Two tabs edit it | The same content as stored: 200, nothing written. Else the update applies only to the `revision` the form was loaded with, or 409 `PROFILE_CHANGED` |
| An edit whose answer was lost is sent again | 200, nothing written: the content is already stored |
| A create meets a profile being deleted at that moment | The insert finds the old row and the read after it does not: one retry, then 409 `PROFILE_CHANGED`; sent again after the delete: 201 |
| An edit after the profile was deleted | 404; a revision is never reused, so an old one never matches a new profile |
| Lan's form is open and Minh signs in from another tab | `X-Expected-User` differs from the token's user: 409 `SIGNED_IN_USER_CHANGED`, nothing written |
| Lan's page reads the profile when Minh is signed in | The answer's `customerId` is not Lan's: oms-web shows nothing of it and asks who is signed in |
| Two merchant registrations by one user at the limit | A conditional update of that user's counter row, in the registration's transaction: one passes, the other gets 409 |

Saving an old *create* form after a delete creates a new profile: the customer sent the data again.

## What goes wrong

| Failure | Effect |
|---------|--------|
| customer-service down | The account page says "try again", a sign-in goes on without the profile form, checkout's name and phone stay empty; browsing and the Seller Centre go on |
| Sign-up worked, a later step failed | The account exists and the page says so; signing in leads to the profile form |
| Redis down | Signed-in pages answer 503, never shown as signed out; browsing goes on |
| Keycloak or auth-service down | No sign-in or sign-up; signed-in pages answer 503 within 5 minutes; browsing goes on |
