# Sign-in and the gateway

Two services stand between the browser and everything else. **`oms-gateway`** is the only one a browser can reach: it keeps the sign-in, checks each request and passes it on.
**`auth-service`** talks to Keycloak, which holds the accounts and passwords; only the gateway may call it. How to read a function: [README.md](README.md). Decisions:
[ADR 0009](../adr/0009-staff-sign-in-through-oms-form.md) and [ADR 0010](../adr/0010-customer-accounts.md). Fields and error codes: [integration.md](../integration.md).

Customers and staff have the same kind of account and the same sign-in. Some classes are still named *Staff…*; they serve both.

| Function | Started by | State |
|---|---|---|
| [Pass a request on](#pass-a-request-on) | Every call of the web pages to `/v1/…` | Built |
| [Sign up](#sign-up) | Sign-up page | Built |
| [Sign in](#sign-in) | Sign-in page | Built |
| [Stay signed in](#stay-signed-in) | Every request with a session | Built |
| [Sign out](#sign-out) | Account page, Seller Centre | Built |
| [Sign out everywhere](#sign-out-everywhere) | Account page | Built |
| [Change the password](#change-the-password) | Account page | Built |

A new password after a forgotten one, a confirmed email address and closing the account are not built (ACC-07 to ACC-09).

## The parts

```mermaid
flowchart LR
    browser[browser, oms-web] -->|cookie| gw[oms-gateway]
    gw -->|access token| services[stores, inventory, order, customer, cart]
    gw -->|username, password, refresh token| auth[auth-service]
    auth --> kc[Keycloak]
    gw -->|its own token| kc
    gw --- r1[(Redis: sessions, tokens, limits)]
    auth --- r2[(Redis: wrong tries)]
```

The services talk over HTTP, and to Redis. No message is sent, and neither service has a database.

**Only the gateway may call auth-service:** it has a token of its own from Keycloak for this. A timer renews it, never a request. A new gateway is not ready for traffic until it has its first one.

## The data

| What | Where | Ends |
|---|---|---|
| Cookie `OMS_SESSION`: only a random id. Page scripts cannot read it | Browser | With the browser, or when signing out. A 401 never removes it: a newer sign-in in another tab may have set it |
| Cookie `XSRF-TOKEN`: must come back as a header with every change | Browser | With the browser; a new one at sign-in and sign-out |
| Session: user id, username, and which token set belongs to it | Redis | After 30 minutes without a request |
| Token set, encrypted: the access token (5 minutes) and the refresh token (works once) | Redis | With the refresh token |
| Counts of sign-ins and sign-ups per network address; the address is stored as a hash (of an IPv6 address the first half, /64) | Redis | After the minute or the hour |
| Count of password tries per username and network address, as a hash | Redis, written by auth-service | 15 minutes after the first try, or with a right password |
| Account, password, last 3 passwords, lock | Keycloak | |

**The browser never gets a token.** It has the cookie, the gateway has the tokens, and the services check the access token themselves.

## Rules every function follows

- **401 means "signed out", 503 means "I cannot say".** When Redis or auth-service is down, nobody is told that they are signed out.
- **Every change is checked twice, before the session is read:** the `Origin` must be one of our pages, and the `XSRF-TOKEN` cookie must come back as a header. So a foreign page cannot act for a signed-in person.
- **What must be finished is finished,** also when the browser has gone. A refresh, a sign-in or a password change that was cut in half would lose a session or leave one open that nobody holds.
- **auth-service is asked once.** Sign-ins, refreshes and account changes are never sent a second time after a lost answer.
- **A late request never undoes a newer one.** A session is deleted or changed only while it still has the token set the request started with.
- **No password, token, cookie or username is in a log line.** The network address is only in the audit log (BR-USR-12).

## Pass a request on

| | |
|---|---|
| **Business function** | None of its own; every page needs it. BR-USR-14 |
| **Started by** | `/v1/store/**`, `/v1/inventory/**`, `/v1/order/**`, `/v1/customer/**`, `/v1/cart/**` |
| **Code** | `RequestContextFilter` → `PathGuardFilter` → `BodyLimitFilter` → `SecurityConfig` with `CsrfSettings` and `SessionRelay` → the route in `application.yaml` → `OutboundRequestHeaders`, `DownstreamResponseHeaders` |
| **Steps** | 1. Give the request an id; it is on the log lines of every service.<br>2. Refuse unclear paths (400) and unknown ones (404). `/internal`, `/actuator` and `/v1/*/admin` are unknown here.<br>3. Limit the body: 1 MB, or 4 KB for `/auth`.<br>4. For a change: check `Origin` and `XSRF-TOKEN`.<br>5. Find the session and a valid access token ([Stay signed in](#stay-signed-in)).<br>6. Remove cookies and every header the browser must not set, add the token, and pass it on.<br>7. Remove cookies and sign-in headers from the answer. |
| **Without sign-in** | Exactly four reads, for the storefront: a store, its product list, a product, and the stock of a product. They are passed on without a token, also for a signed-in person, and do not keep a session alive |
| **Time** | 1 s to connect, 20 s until the answer starts, 70 s for the Excel import. An answer that stands still for 75 s is cut off |
| **At the same moment** | At most 500 connections per service and gateway instance; one waits 1 s for a free one, then 503. A service that hangs uses up only its own |
| **Repeated** | A request is never sent twice by the gateway |
| **Errors** | 400, 401, 403 `CSRF_INVALID`, 404, 413; 503 `SERVICE_UNAVAILABLE` (the service is down), 503 `AUTH_UNAVAILABLE` (the session cannot be checked), 504 (too slow); 500. After a 503 or 504 to a change it is not known whether the service did it |
| **Tests** | `PathGuardTest`, `EdgeErrorHandlerTest`, `EdgeRoutesIT`, `ProxiedWritesIT`, `CartRouteIT`, `CustomerRouteIT`, `EdgeDefaultsIT` |

The gateway does not know what a person may do. It only says who it is; each service decides by itself.

## Sign up

| | |
|---|---|
| **Business function** | [ACC-01](../requirements/accounts.md); BR-USR-08, BR-USR-09, BR-USR-10 |
| **Started by** | `POST /auth/sign-up` |
| **Code** | Gateway: `AccountController` → `AddressLimiter`, `AuthClient`. auth-service: `AuthController` → `SignUpService` → `KeycloakAccountAdmin` |
| **Steps** | 1. Count this network address: at most 30 in an hour.<br>2. Check the username, then the password.<br>3. Create the account in Keycloak, which also refuses common passwords. |
| **Time** | 6 s in auth-service; the gateway waits 8 s |
| **At the same moment** | Two people want one username: Keycloak lets one have it |
| **Repeated** | 409 `HANDLE_TAKEN`. After a lost answer the account may exist; the page then says so |
| **Errors** | 400; 409 `HANDLE_TAKEN`; 422 `PASSWORD_POLICY`; 429 `RATE_LIMITED`; 503 `AUTH_UNAVAILABLE` |
| **Tests** | `AccountServicesTest`, `KeycloakAccountAdminTest`, `AccountActionsIT` (auth-service); `AccountIT`, `AddressLimitIT` (gateway) |

Nobody is signed in by this call; the page signs in right after it. Every account, a customer's too, is created in the Keycloak group `staff`. auth-service can manage only the members of this group.

## Sign in

| | |
|---|---|
| **Business function** | [ACC-02](../requirements/accounts.md); BR-USR-10, BR-USR-12, BR-USR-13, BR-USR-14 |
| **Started by** | `POST /auth/login` |
| **Code** | Gateway: `AuthController` → `AddressLimiter`, `SignInFlow` → `AuthClient`, `TokenStore`, `StaffSessions`. auth-service: `AuthController` → `SignInService` → `RedisSignInLimiter`, `KeycloakIdentityProvider`, `KeycloakAccountDirectory` |
| **Steps** | 1. Gateway: count this network address, at most 60 in a minute.<br>2. auth-service: refuse at once when it is busy (100 sign-ins at the same time) or Keycloak is known to be down.<br>3. Count this username and address: after 5 tries in 15 minutes, 429.<br>4. Ask Keycloak with the password.<br>5. Check the account: a member of the group `staff`, and not a platform administrator.<br>6. Set the count back to 0 and give the tokens to the gateway.<br>7. Gateway: store the tokens and a session **with a new id**, end the old session of this browser, and set the cookie. |
| **Time** | 5 s in auth-service; the gateway waits 7 s. Storing: 0.1 s |
| **At the same moment** | Two sign-ins in one browser both work; the later one stays |
| **Repeated** | A new session each time |
| **Errors** | 401 `INVALID_CREDENTIALS`: one text for every reason; 400; 429 `RATE_LIMITED`; 503 `AUTH_UNAVAILABLE`, only when the password was not checked |
| **Tests** | `SignInServiceTest`, `SignInIT`, `SignInTimingIT` (auth-service); `SignInFlowTest`, `SignInIT`, `SlowRedisIT` (gateway) |

**Why every 401 looks the same and takes the same time** (about 1.15 s): a different text or a faster answer would tell a stranger that a username exists or that a password was right. So also a failure *after* the password was checked is answered with "wrong username or password": for example a slow Redis in the gateway, or a Keycloak so
slow that the check of the account is not finished about 0.9 s after the start. The person tries again.

There are three limits against guessing: per network address (60 in a minute), per username and address (5 in 15 minutes), and per account in Keycloak (30 wrong tries, then locked for at most 5 minutes at a time).

## Stay signed in

| | |
|---|---|
| **Business function** | [ACC-03](../requirements/accounts.md); BR-USR-17 |
| **Started by** | Every request that needs a session; `GET /auth/me` tells the page who is signed in |
| **Code** | Gateway: `SessionRelay` → `StaffSessions`, `TokenStore`, `AuthClient`. auth-service: `RefreshSessionService` |
| **Steps** | 1. Find the session by the cookie, and move its end to 30 minutes from now, at most once a minute.<br>2. Read the tokens. When the access token has more than 60 s left, use it.<br>3. Otherwise exchange the refresh token for new tokens and store them. |
| **Time** | 4 s in auth-service; the gateway waits 6 s |
| **At the same moment** | A page sends ten requests and the token is about to end: one of them takes a lease in Redis (10 s) and refreshes. The others use the old token while it has more than 5 s left, or wait for the new one. This also holds across several gateways. While the person's password is being changed, a refused refresh ends nothing: 503, try again after 2 s. A request that was sent with the cookie from before the change gets 401 afterwards; it is sent once more |
| **Repeated** | A refresh token works once. When Keycloak refuses it, the session ends here and in Keycloak |
| **When it fails** | auth-service cannot be reached: the old token is used until it ends, then 503, and the session stays. One exception: Keycloak had already replaced the refresh token and the answer was lost. Then the next refresh is refused, and the person signs in again |
| **Errors** | 401 no session; 503 `AUTH_UNAVAILABLE` |
| **Tests** | `RefreshIT`, `SignInIT`, `RedisDownIT` (gateway); `SessionServicesTest`, `RefreshRotationIT` (auth-service) |

The end after 10 hours comes from Keycloak: from then on it refuses the refresh. The storefront reports clicks and scrolling at most every 5 minutes (BR-USR-17), so the 30 minutes
can end up to 5 minutes early there. Pages that ask for news by themselves keep the session alive: [web.md](web.md#the-session-in-the-browser).

*Example: Lan leaves a product page open for 20 minutes and then opens her cart. The access token ended long ago, but the session still lives. The gateway gets a new token and Lan notices nothing. If she comes back after more than
30 minutes without doing anything, she has to sign in again.*

## Sign out

| | |
|---|---|
| **Business function** | [ACC-04](../requirements/accounts.md) |
| **Started by** | `POST /auth/logout` |
| **Code** | Gateway: `AuthController` → `StaffSessions`, `SessionEnder`. auth-service: `SignOutService` |
| **Steps** | 1. Delete the session (at most 1 s) and the cookie, and answer.<br>2. After the answer: delete the tokens and end the session in Keycloak. |
| **At the same moment** | A refresh that runs at the same time does not bring the session back; its new tokens are ended too |
| **Repeated** | 204 again |
| **When it fails** | The session cannot be deleted: it ends after 30 minutes. Keycloak cannot be told: its session ends by its own idle time. A metric counts both |
| **Errors** | 403 `CSRF_INVALID`. Otherwise always 204, also without a session or without Redis |
| **Tests** | `SignInIT`, `RefreshIT`, `RedisDownIT` (gateway) |

## Sign out everywhere

| | |
|---|---|
| **Business function** | [ACC-05](../requirements/accounts.md); BR-USR-11 |
| **Started by** | `POST /auth/sign-out-everywhere` |
| **Code** | Gateway: `AccountController` → `AuthClient`, `StaffSessions`. auth-service: `SignOutEverywhereService` → `KeycloakAccountAdmin` |
| **Steps** | 1. End all sessions of this person in Keycloak.<br>2. Only when that worked: delete this session and the cookie. |
| **Time** | 4 s in auth-service; the gateway waits 6 s |
| **At the same moment** | A password change that finishes just then in another browser keeps its new session |
| **Repeated** | Safe |
| **Errors** | 401; 503 `AUTH_UNAVAILABLE`: this session stays, so that the person can try again |
| **Tests** | `AccountIT`, `RedisDownIT` (gateway); `AccountServicesTest`, `AccountActionsIT` (auth-service) |

Other browsers can go on for up to 5 minutes: their access token is still valid, and the next refresh is refused.

## Change the password

| | |
|---|---|
| **Business function** | [ACC-06](../requirements/accounts.md); BR-USR-09, BR-USR-10, BR-USR-11, BR-USR-12 |
| **Started by** | `POST /auth/password` |
| **Code** | Gateway: `AccountController` → `PasswordChangeFlow` → `AuthClient`, `StaffSessions`, `TokenStore`. auth-service: `ChangePasswordService` → `KeycloakAccountDirectory`, `RedisSignInLimiter`, `KeycloakIdentityProvider`, `KeycloakAccountAdmin` |
| **Steps** | 1. Gateway: take the lease "this person's password is being changed" (20 s).<br>2. auth-service: read the account and check the rules for the new password.<br>3. Count the try; it shares its count with signing in. Then check the current password.<br>4. Set the new password.<br>5. End all sessions of this person.<br>6. Sign in with the new password.<br>7. Gateway: put the new tokens into the session, under a new id. |
| **Time** | 12 s in auth-service; the gateway waits 14 s. The new password is set only when at least 7 s are left |
| **At the same moment** | Two changes of one person: 409 `PASSWORD_CHANGE_IN_PROGRESS`. A sign-out or a new sign-in during the change stays as it is |
| **When it fails** | A failure after step 4 does not undo the new password. The answer is then 200 with `signedIn: false` (the person signs in again), or with `otherSessionsSignedOut: false` (the page offers "Sign out everywhere"), or 503 `PASSWORD_CHANGE_UNKNOWN` |
| **Errors, not changed** | 400; 401; 409; 422 `CURRENT_PASSWORD_INVALID` or `PASSWORD_POLICY`; 429 `RATE_LIMITED`; 503 `AUTH_UNAVAILABLE`. The session stays, except with 401 |
| **Errors, perhaps changed** | 503 `PASSWORD_CHANGE_UNKNOWN`: the session ends and the person signs in again |
| **Tests** | `ChangePasswordServiceTest`, `AuthControllerSliceTest`, `AccountActionsIT` (auth-service); `PasswordChangeIT`, `RedisDownIT` (gateway) |

**Changed, not changed, or not known:** both services have the same list of answers that surely mean "not changed". The session then stays, except after 401: that person is not signed in any more. It also stays when the request was
never sent (503 `AUTH_UNAVAILABLE`). The answer "changed" moves it to the new tokens. After any other answer, or a lost one, the gateway ends the session: a needless sign-in is better than a session that goes on although the password may be a
new one. A new entry goes into both lists together (`PasswordChangeFlow`, `AuthControllerSliceTest`).

## When something else is down

| What | What happens |
|---|---|
| Keycloak or auth-service | Nobody can sign up, sign in, change a password or sign out everywhere (503); signing out still works. A gateway that starts now does not become ready. Signed-in people go on until their access token ends, at most 5 minutes, then every page that needs the sign-in gets 503. The four open reads of the storefront work |
| Redis | The gateway cannot read sessions or count tries: 503 at once, also for signing in and signing up. Signing out answers 204. When only auth-service loses Redis, signing in goes on without the count per username; the other two limits stay |
| One of the other services | Its pages get 503 or 504; the rest works |
| oms-gateway | No page reaches a service. Jobs and messages between the services go on |

An outage alone signs nobody out: the sessions are still there afterwards, if their time is not over. Two exceptions: a refresh whose answer was lost, and a password change that was running when the outage began.

## Settings that matter

All of them with their reasons are in the `application.yaml` of the two services.

| Setting | Default | Meaning |
|---|---|---|
| `GATEWAY_ALLOWED_ORIGINS` | none | The addresses of our pages. Without it the gateway does not start |
| `GATEWAY_TRUSTED_PROXY_HOPS` | none | How many proxies stand before the gateway. A wrong number lets everybody share one limit, or lets anybody get around it |
| `OMS_GATEWAY_TOKEN_KEY` | none | Encrypts the tokens. A new key signs everybody out |
| `OMS_GATEWAY_LIMITER_KEY`, `OMS_AUTH_LIMITER_KEY` | none | Hash the addresses and usernames. A new key sets the counts back to 0 |
| `AUTH_*_BUDGET` (auth-service) | see *Time* | Raise the gateway's waiting time together with it; otherwise the gateway gives up while auth-service still works. A longer time for the password also needs a longer lease than 20 s |
| `AUTH_SIGN_IN_FLOOR` (auth-service) | 1 s | How long a refused sign-in takes. The gateway's 1.15 s must stay above it |
| `oms.gateway.session.idle-timeout` | 30 minutes | Must stay at least 4 minutes below Keycloak's 35 minutes, which count from the last refresh |

## Known limits

- The lock of an account after 30 wrong tries can be used against its owner: a stranger can keep it locked, 5 minutes at a time. Accepted; people who are signed in stay signed in, but cannot change their password meanwhile.
- A wrong password for an unknown username is answered faster inside Keycloak. The fixed answer time hides this, except under heavy load (open question 75).
- Running Keycloak, Redis and these two services without a single point of failure is not decided (open question 75).
- That the audit log is kept for 30 days (BR-USR-12) is not built.
- Nothing raises an alarm (open question 70).
