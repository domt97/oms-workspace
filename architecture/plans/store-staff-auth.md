# Plan: store staff identity and access (ADR 0008)

The feature-impact analysis behind ADR 0008, kept as the working plan for its rollout: the role matrix, the race and
failure tables, and the per-repo plans that each step's `/ship` plan starts from.

- **Authority.** ADR 0008 holds the decision and ADR 0009 the staff sign-in (it supersedes ADR 0008's browser sessions, T2 here, and amends T9), `architecture/business-rules.md` the rules (BR-MER-06..10, BR-USR-03,
  BR-USR-06..13) and `architecture/contracts/events/MerchantMemberChanged.schema.json` the event. Where this plan
  and those disagree, they win; a step's approved `/ship` plan wins for that step's detail.
- **Decisions U1–U15** were made by the user on 2026-11-29. Their content is recorded in those files as rules and the
  ADR, not under the U labels; the labels and examples below are kept because the plan's tables cite them.
- **Lifetime.** Update a step's section when its PR changes the plan; delete this file when the last rollout step ships.
- **Step numbers** are this plan's 1–14 (§12). ADR 0008 folds plan steps 10–13 into its step 10 and calls plan step 14
  its step 11.
- Paths are relative to the workspace root.

---

### 1. Summary and assumptions

**What it does.** Store users sign in on OMS's own form (ADR 0009, which replaced the plan to sign in on Keycloak's pages) through a new **web gateway (BFF)** and a new internal **auth-service**, the only caller of Keycloak. The gateway keeps an httpOnly session cookie and passes the user's access token on to the services. Every service becomes an OAuth2 resource server and trusts only the token's `sub`, typed as `UserId`.

stores-service owns who may act for which merchant and store, in a new `MerchantMember` aggregate:
- the OWNER is created at self-registration;
- MANAGER and STAFF members join by invitation.

stores-service publishes each membership as a compacted snapshot event, `MerchantMemberChanged`. order-service, and later inventory-service, keep a local projection of it and check it in every store-scoped use case. No access gives 404, and nothing is written.

Adjacent holes closed in the same plan:
- stores-service seller endpoints and open self-registration (open question 33);
- inventory's unscoped seller writes (open question 6);
- `/internal/**` without service credentials (question 65, closed by step 14);
- unauthenticated actuator metrics.

**What exists today (verified)**
- **No authentication anywhere.**
  - No service has Spring Security (`repos/order-service/build.gradle:3,45-52`, and the build files of stores-service and inventory-service).
  - oms-core has none either. Its only mention is a comment, "a future security chain" (`repos/oms-core/src/main/java/com/dotran/oms/core/rest/logging/RequestIdFilter.java:22`).
- **order-service trusts the path.**
  - `StoreOrderController.java:40-44,48`.
  - The use cases lock the order by the path ids (`AcceptOrderService.java:49-55`, `RejectOrderService.java:48-56`).
  - Cross-scope access already gives 404 or an empty list (`StoreOrderTenancyIT.java:74-97`).
- **A decision records only the kind of actor.** `actor VARCHAR(20)`, no CHECK (`V3__orders.sql:110-121`), values `STORE` or `SYSTEM` (`OrderDecisionTransactions.java:48-49,79`; `AcceptOrderService.java:72`).
- **The Seller Centre has no sign-in.**
  - "No login yet (Q36)" (`repos/oms-web/src/features/seller/merchants/MerchantsPage.tsx:9`).
  - Merchants and stores live in localStorage (`src/adapters/local/localAdapters.ts:114-136`).
  - The storefront uses a mock id `mock-<phone>` (`localAdapters.ts:11-28`).
  - There is no `/v1/order` call (`architecture/generated/oms-web.md:7-33`) and no staff orders page.
  - oms-web already plans "an httpOnly session cookie via the gateway" (`repos/oms-web/docs/architecture.md:193-194,234`; `src/adapters/http/client.ts:5`).
- **The other services trust the caller too.**
  - stores-service trusts the path merchant. Self-registration is public. `order-quote` is open (`OrderQuoteInternalController.java:23-24`).
  - inventory adjust loads the row by id, then checks the merchant and store the caller sent (`AdjustStockService.java:30-33`, `Inventory.java:143-146`). A foreign row gives 400 and an unknown one 404, so the answer reveals whether an id exists.

**Technical decisions (new ADR 0008)**

| # | Decision |
|---|---|
| T1 | OIDC with JWT resource servers. Each chain validates `iss`, `exp` and its own `aud`: `oms-api` on `/v1/**`, `oms-internal` on `/internal/**`. Only `sub` is trusted for identity. The one exception: the `platform-admin` realm role, read from `realm_access.roles` and required on `/v1/store/admin/**` in the filter chain. |
| T2 | **Superseded by ADR 0009 (2026-12-15).** Staff sign in on OMS's own form; `oms-gateway` (Spring Cloud Gateway on a supported Spring Boot line, no oms-core) owns the Redis session (httpOnly, SameSite=Lax `OMS_SESSION`), CSRF and the tokens, and relays the access token; a new internal `auth-service` is the only Keycloak caller (password grant on `oms-auth`, admin API on `oms-auth-admin`). JavaScript never sees a token. Detail: §10 *oms-gateway* and *auth-service*. |
| T3 | Authorization comes from stores-service's membership, projected by event. Not token claims: they go stale and tie us to the IdP. Not a synchronous call: if stores-service is down, staff must still be able to accept inside the 5-minute window (BR-ORD-08). |
| T4 | `UserId extends BaseId<String>` in oms-core: 1–255 characters, no control characters, stored as `VARCHAR(255)`. Precedent: `SKU extends BaseId<String>`. |
| T5 | oms-core 1.3.0 ships plain classes only: no beans, no conditions (§10). Spring Security is `compileOnly`. Each service owns its `SecurityConfig`. |
| T6 | No token or an invalid token → 401. Not a member, another merchant, or a store the member does not hold → 404. A member of the store whose role is too low → 403. |
| T7 | `userId` goes into the MDC (pattern format, no `@`) and is never propagated to other services (ADR 0004:13-14,37-38). |
| T8 | No change for merchant status: order-service does not check it (open question 32). What a suspended merchant's members may do is business question Q35 (❓, `business-rules.md`), not decided here. |
| T9 | Admins are people. A public Keycloak client `oms-admin` (PKCE, audience `oms-api`, realm role `platform-admin`) is used directly inside the network, so every admin action records the admin's `sub`. Service accounts are off on `oms-gateway` and `oms-admin`. Amended by ADR 0009: `oms-gateway` now has a service account (audience `oms-auth-internal` only) to call auth-service; platform admins are refused on the OMS form (BR-USR-13). |

**Decided by the user (2026-11-29)**

- **U1 — membership rules.** Recorded as BR-MER-07 (now 🟢), BR-MER-08 and BR-MER-09.
  - (a) Registering a merchant needs a signed-in user, who becomes its OWNER (answers Q36).
  - (b) Exactly one OWNER. Only the platform admin can transfer it (answers Q38).
  - (c) A user joins a merchant only by accepting an invitation.
  - (d) A MANAGER may invite STAFF (answers Q39).
  - (e) A user may belong to several merchants, with one role in each (answers Q40).
  - (f) A MANAGER may edit STAFF.
  - (g) A MANAGER grants only stores it holds itself, and handles only STAFF whose stores are all among its own.
  - (h) A MANAGER never edits another MANAGER. Nobody edits their own membership or the OWNER's. The OWNER edits every MANAGER and STAFF.
  - (i) The OWNER changes only through the admin endpoint.
  - (j) An invitation never makes anyone OWNER.
- **U2 — what each role may do outside orders.**
  - OWNER: everything, including creating stores and managing members.
  - MANAGER, for its own stores: settings, catalog, collections, stock adjustments and orders.
  - STAFF: the orders of its stores, plus read-only access to store, catalog and stock.
- **U3 — limits.** An invitation is valid for 7 days and can be used once. A MANAGER or STAFF member holds at most 100 stores. The OWNER covers all stores.
- **U4 — IdP.** Keycloak, locally and in production. Local AWS is the LocalStack community image 3.8.1 (`docker-compose.yml:162,167`), which has no Cognito.
- **U5 — revocation.** A removed member loses access when the projection applies the event (seconds). The 5-minute token lifetime matters only for an account disabled at the IdP.
- **U6 — user id.** The IdP subject is written to logs and to `order_transitions.actor_user_id`.
- **U7 — status codes change in place, with no `/v2`.** Covers the order, stores and inventory endpoints. An approved exception to `sa-api-design` rule 8; precedent: the import-file row (2026-11-14) in the decided table of `business-rules.md`.
- **U8 — identity ships before the public catalog.** The listed anonymous reads stay.
- **U9 — BR-ORD-08 stays as it is.** No grace for an IdP outage, the same as Q-G.
- **U10 — transfer.** On an admin transfer the old OWNER's membership becomes REMOVED; the new OWNER may invite them back. Example: the admin moves PhoMart from Lan to Tuan; Lan loses access at once; Tuan may invite her back as MANAGER of Q1.
- **U11 — members without stores.** A member with no stores has no store access. Only the OWNER may change or remove such a member. A MANAGER can invite or grant only with at least one store. Example: Hoa (STAFF) loses her last store; after that Minh (MANAGER of Q1) can no longer touch her membership, only Lan can.
- **U12 — an invitation is re-checked at accept.** It counts only if its creator could still create it now: the creator is ACTIVE, and is the OWNER or a MANAGER who holds every store in it. Otherwise the accept gets 409 `INVITATION_INVALID` and the invitation stays PENDING, so it can be revoked. Example: Minh invites Hoa for Q1; Lan then takes Q1 from Minh; Hoa's accept gets 409. The creator's row is locked `FOR SHARE`.
- **U13 — the invitation code is a bearer code.** Single use, valid 7 days, revocable, at least 128 bits of entropy. The invitation list shows `accepted_by_user_id`.
- **U15 — member and invitation lists** (confirmed after round 5). The OWNER sees all; a MANAGER sees itself, the STAFF it may handle and the invitations it could create, and may revoke a STAFF invitation for its stores, also one the OWNER created; STAFF sees neither.
- **U14 — store operations.** Close and reopen a store, availability windows, business hours and import uploads belong to the MANAGER (for its own stores) and the OWNER. `GET /v1/store/merchants/{m}` is open to any member. The full endpoint-to-role matrix is in §3.

**Rules used**

| Status | Rules |
|---|---|
| 🟢 built on | BR-USR-03 (amended, §14), BR-MER-06 (amended), BR-MER-05 (orders only), BR-ORD-06, BR-ORD-08, BR-ORD-17, BR-USR-02, BR-CAT-04 |
| 🟢 decided 2026-11-29 | BR-MER-07 (U1, U11, U12), new BR-MER-08 (U1, U10), BR-MER-09, BR-MER-10 (U3, U12, U13), BR-USR-06 (U2, U14), BR-USR-07 (U6) |
| ❓ still open, not needed here | Q35, Q37 |

**Assumptions**
- No shared environment and no production data exist (ADR 0003:28; was open question 72), so there is nothing to audit or backfill.
- PlaceCheckout stays off (`repos/order-service/src/main/resources/application.yaml:81`).

### 2. Affected contexts

| Context | Why | Size |
|---|---|---|
| oms-core | `UserId`; `ForbiddenException` (403) and `UnauthenticatedException` (401); security helper classes, including a realm-roles converter; MDC key `userId` | M |
| development | Keycloak (port 8180, realm export with the `oms-gateway`, `oms-admin`, `order-service` and `ops` clients); the compacted topic `MerchantMemberChanged`; running the gateway locally | M |
| oms-gateway (new repo, edge only, no database) | Sign-in, session, CSRF, token relay. Routes `/v1/store`, `/v1/inventory`, `/v1/order` and `/auth/**`. Never routes `/internal/**`, `/actuator/**` or `/v1/store/admin/**` | M |
| stores-service | Members, invitations, registration creates the OWNER, membership and store-list endpoints, the event, admin endpoints, enforcement, the internal chain, `owner_id` nullable | L |
| order-service | Resource server, the `store_access` projection and its consumer, the access check in 4 use cases, `actor_user_id`, a separate management port, client credentials for `order-quote` | M |
| inventory-service | Projection, merchant-scoped seller paths (three steps), actor on stock movements, internal chain | M |
| oms-web (two PRs) | PR 1: calls go through the gateway; sign-in; CSRF header; 401 handling; membership picker; registration behind sign-in; staff orders page; `ownerId` nullable. PR 2: the new inventory paths | M |

### 3. Contract changes

**REST: order-service** (`architecture/generated/order-service.md:9-12`)
- All 4 endpoints need a token. Without one: 401 `ErrorResponse`, code `UNAUTHENTICATED`. When the service has no usable signing key (Keycloak down and none loaded yet): 503, code `AUTH_UNAVAILABLE`, with `Retry-After` (oms-core 1.3.0, every secured endpoint of every service).
- No access gives 404 "Order not found", the same answer as a missing order (`StoreOrderQueryService.java:29`, `OrderExceptionHandler.java:69-74`).
- The list for a non-member becomes **404 instead of an empty 200** (`integration.md`, order-service REST section; `StoreOrderController.java:63-64`). This is BREAKING, approved under U7, and nothing calls these endpoints today.
- Response bodies do not change.

**REST: stores-service, new endpoints** (stores-service PR A). All of them need a token **in every mode** (M1).
- `GET /v1/store/me/memberships`: keyset paging (pageSize 1..50, opaque `after`), scoped to the signed-in user.
- `GET /v1/store/merchants/{m}/stores`: keyset paging, filtered to the caller's stores.
- Members:
  - `GET …/members`: paged.
  - `PUT …/members/{memberId} {role, storeIds, version}`:
    - 409 `MEMBER_CHANGED` when the version is stale and the body differs (the same role and stores again → 200, nothing written; D-A6, 2026-12-13);
    - 400 for role `OWNER` (rule i);
    - 403 when editing your own membership (rule h); the OWNER's or another MANAGER's id is a 404 for a MANAGER, which cannot see those rows (U15, Q1 2026-12-13);
    - 403 when a MANAGER sends an empty `storeIds` (U11).
  - `POST …/members/{memberId}/remove`: no version; the OWNER repeating it → 200, nothing written; a MANAGER → 404 (the removed STAFF holds no store, so the MANAGER no longer sees it; Q5 2026-12-13).
- Invitations:
  - `POST …/invitations {role, storeIds}` → 201 `{invitationId, code, expiresAt}`.
    - The code is 32 random bytes in base64url (256 bits, U13) and is shown once; only its SHA-256 is stored.
    - Role OWNER → 400.
    - A MANAGER with an empty `storeIds` → 403.
  - `GET …/invitations`: includes `acceptedByUserId` (U13).
  - `POST …/invitations/{invitationId}/revoke`.
  - `POST /v1/store/invitations/accept {code}`:
    - unknown, revoked or expired code → 404;
    - already accepted → 409 `INVITATION_USED`;
    - already an active member → 409 `ALREADY_MEMBER`;
    - creator no longer entitled → 409 `INVITATION_INVALID`, and the invitation stays PENDING (U12);
    - (No `MEMBER_CHANGED`: the accepter's row is locked before it is read and the client sends no version, so a reactivation cannot be stale; a lock wait that runs out is 503 `MEMBER_BUSY`.)
- Admin endpoints: require the `platform-admin` role from an `oms-admin` token (T9). They are not routed by the gateway and are called directly inside the network.
  - `POST /v1/store/admin/merchants/{m}/owner {userId}`: assigns an OWNER when there is none, or transfers ownership.
    - On a transfer, the old OWNER becomes REMOVED (U10). The new OWNER's `merchant_member_stores` rows are deleted, and the new OWNER's event carries `allStores=true, storeIds=[]`.
    - Both snapshots go to the outbox.
    - Any 23505 → 409.
  - `POST /v1/store/admin/merchant-members/republish {merchantId?, after?}`: at most 500 rows or 5 s per call; returns `nextCursor`.

**REST: stores-service, changed** (stores-service PR B; BREAKING for the Seller Centre, `integration.md` → *Front-end consumers*, Seller Centre row; approved under U7)
- Every existing seller endpoint needs a token and the role in the matrix below.
- `POST /v1/store/merchants` requires a token and creates the OWNER.
- The three anonymous GETs (U8) match exactly what the storefront calls (`storesService.ts:44,62-63,68`). Their use cases check no membership.
- `ownerId` on create-store (M3):
  - The request field becomes optional; today it is `@NotNull UUID` (`CreateStoreRequest.java:32-33`), mapped with `idMapper.toCustomerId` (`StoreRestMapper.java:31`), which already returns null for null (`oms-core IdMapper.java:52-53`).
  - The value sent is stored; if none is sent, the column holds NULL.
  - The response `ownerId` may be `null`.
  - The column becomes nullable in V12 (expand, PR A). Dropping the field later is a separate BREAKING step (open question 31).

**Endpoint-to-role matrix** (U2, U14)

How to read it:
- "of s" means the member holds store `s`; the OWNER holds all stores.
- A caller who is not a member, or who does not hold `s`, gets 404. A member who holds `s` but whose role is not listed gets 403.
- Line numbers in the first table are rows of `architecture/generated/stores-service.md:9-31`.

stores-service, existing endpoints:

| # | Method and path (prefix `/v1/store`) | Who may call |
|---|---|---|
| 10 | `POST /merchants` | any signed-in user (becomes OWNER) |
| 11 | `GET /merchants/{m}` | any member of `m` (U14) |
| 12 | `POST /merchants/{m}/stores` | OWNER |
| 13 | `GET …/stores/{s}` | anonymous (U8) |
| 14 | `POST …/stores/{s}/availability` | OWNER, MANAGER of s (U14) |
| 15 | `POST …/availability/{id}/cancel` | OWNER, MANAGER of s (U14) |
| 16 | `PUT …/business-hours` | OWNER, MANAGER of s (U14) |
| 17 | `PUT …/close` | OWNER, MANAGER of s (U14) |
| 18 | `GET …/collections` | OWNER, MANAGER, STAFF of s |
| 19 | `POST …/collections` | OWNER, MANAGER of s |
| 20 | `GET …/collections/{c}` | OWNER, MANAGER, STAFF of s |
| 21 | `POST …/collections/{c}/add-products` | OWNER, MANAGER of s |
| 22 | `GET …/collections/{c}/products` | OWNER, MANAGER, STAFF of s |
| 23 | `POST …/collections/{c}/remove-products` | OWNER, MANAGER of s |
| 24 | `PUT …/configs` | OWNER, MANAGER of s |
| 25 | `POST …/products` | OWNER, MANAGER of s |
| 26 | `POST …/products/import` | OWNER, MANAGER of s |
| 27 | `POST …/products/import-uploads` | OWNER, MANAGER of s (U14) |
| 28 | `GET …/products/search` | anonymous (U8) |
| 29 | `GET …/products/{p}` | anonymous (U8) |
| 30 | `PUT …/products/{p}` | OWNER, MANAGER of s |
| 31 | `PUT …/reopen` | OWNER, MANAGER of s (U14) |
| 9 | `POST /internal/…/order-quote` | service token, audience `oms-internal` (step 14) |

stores-service, new endpoints. The member and invitation rows follow U1 (d, f, g, h, i, j), U11 and U12, and add no new rule.

| Method and path | Who may call |
|---|---|
| `GET /me/memberships` | signed-in user (own memberships only) |
| `GET /merchants/{m}/stores` | any member (sees the stores it holds) |
| `GET /merchants/{m}/members` | OWNER: all members. MANAGER: itself and the STAFF it may handle. STAFF: 403 |
| `PUT` and `POST …/remove` on `…/members/{id}` | OWNER: any MANAGER or STAFF. MANAGER: STAFF whose stores (at least one) are all its own |
| `POST …/invitations` | OWNER: MANAGER or STAFF. MANAGER: STAFF, with at least one store, all its own |
| `GET …/invitations`, `POST …/{id}/revoke` | OWNER: all. MANAGER: the invitations it could create |
| `POST /invitations/accept` | any signed-in user holding the code |
| `/admin/**` | `platform-admin` role (T9) |

order-service: all 4 endpoints are open to the OWNER, and to a MANAGER or STAFF member of s (BR-USR-03).

inventory-service:

| Endpoint | Who may call |
|---|---|
| new `GET …/merchants/{m}/stores/{s}/inventories/{id}` | OWNER, MANAGER, STAFF of s |
| new `GET …/products/{p}/inventories` | OWNER, MANAGER, STAFF of s |
| new `GET …/inventories/{id}/stock-movements` | OWNER, MANAGER, STAFF of s |
| new `POST …/inventories/{id}/stock-adjustments` | OWNER, MANAGER of s (U2) |
| old `POST /v1/inventory/inventories/{id}` (adjust) | removed in PR C |
| old `GET …/stock-movements/{id}` | removed in PR C |
| old `GET …/products/{p}` | anonymous (U8) |
| old `GET …/inventories/{id}` | removed in PR B (no caller) |
| `POST /internal/v1/inventory/inventories` | `oms-internal` service token (step 14) |

**REST: inventory-service** (three steps; BREAKING for the Seller Centre, approved under U7)
- New paths:
  - `GET /v1/inventory/merchants/{m}/stores/{s}/inventories/{id}`;
  - `GET …/products/{productId}/inventories` (200 `[]` when there is none);
  - `POST …/inventories/{id}/stock-adjustments` (no merchant or store in the body);
  - `GET …/inventories/{id}/stock-movements` (paged).
- Old paths:
  - The old adjust `POST /v1/inventory/inventories/{inventoryId}` (`InventoryController.java:53`) and `GET /v1/inventory/inventories/stock-movements/{inventoryId}` (`StockMovementController.java:29,44`) stayed until oms-web PR 2 had moved, and are removed in PR C. **Decided 2026-12-24:** they needed a token and the membership from PR B on, instead of staying anonymous until PR C. oms-web, their only caller, already reached them through the gateway with the member's token, so it kept working; left anonymous, any signed-in user with an inventory's id could have changed another merchant's stock through the gateway.
  - `GET /v1/inventory/inventories/{inventoryId}` (`InventoryController.java:71`) has no caller (`architecture/generated/oms-web.md:9-11`) and is removed in PR B. Kept with a token, it would still let any signed-in user read any row.
  - `GET /v1/inventory/inventories/products/{productId}` (`:84`) stays anonymous for the storefront (U8).
- Doc drift: the Seller Centre row of `integration.md` → *Front-end consumers* lists `GET {inventoryId}` as an oms-web call; oms-web never calls it (`inventoryService.ts:43,51,60`).

**REST: internal** (question 65, closed)
- `/internal/**` requires a client-credentials token with audience `oms-internal`. order-service sends one to `order-quote`.

**Gateway** (ADR 0009)
- Browser endpoints, all JSON, `Cache-Control: no-store`, every error an `ErrorResponse` with a `code`; every `/auth/**` POST: 415 unless JSON (not logout and sign-out-everywhere, whose body is not read), 413 above 4 KB; every POST, PUT, PATCH and DELETE on `/auth/**` and `/v1/**`: 403 `CSRF_INVALID` for a bad CSRF token, a missing Origin or an Origin outside the allow-list:
  - `GET /auth/csrf` → 204 and the `XSRF-TOKEN` cookie;
  - `POST /auth/sign-up {username, password}` → 201 `{userId}` (no session); 400 `VALIDATION`, 409 `HANDLE_TAKEN`, 422 `PASSWORD_POLICY`, 429 `RATE_LIMITED`, 503 `AUTH_UNAVAILABLE`;
  - `POST /auth/login {username, password}` → 200 `{userId, displayName}`, a new session id and a rotated XSRF token; 400, 401 `INVALID_CREDENTIALS` (one body and one timing floor for every credential failure), 429, 503;
  - `GET /auth/me` → 200 `{userId, displayName}` (refreshes first when less than 60 s are left); 401 `UNAUTHENTICATED`, 503;
  - `POST /auth/logout` → 204 for every session state (also when Redis is down: the cookie is expired); 403 `CSRF_INVALID` is its only refusal;
  - `POST /auth/password {currentPassword, newPassword}` → 200 `{signedIn, otherSessionsSignedOut}`; 400, 422 `CURRENT_PASSWORD_INVALID` or `PASSWORD_POLICY`, 429, 409 `PASSWORD_CHANGE_IN_PROGRESS`, 401 `UNAUTHENTICATED` (the account left staff: session deleted; or no session any more, also a form sent twice), 503 `AUTH_UNAVAILABLE` (nothing changed, session kept); 503 `PASSWORD_CHANGE_UNKNOWN` (session deleted);
  - `POST /auth/sign-out-everywhere` → 204, own session deleted; 503 `AUTH_UNAVAILABLE`, session kept.
  - Every 429 and 503 carries `Retry-After`: auth-service's value is passed through; the gateway's own 429 gives the rest of the window; its own 503s give 1 s when waiting for a refresh lease timed out, 2 s during a password change (R4) and 5 s otherwise (Redis down, an invalid address, no service token, a downstream service down).
- On `/v1/**` the gateway relays the session's access token; every other `/v1` request without a valid session → 401 `UNAUTHENTICATED` (ADR 0009). The anonymous storefront routes (U8) are exactly the GETs `/v1/store/merchants/*/stores/*`, `…/products/search`, `…/products/*` and `/v1/inventory/inventories/products/*`: the gateway never reads the session and never relays a token on them. A downstream service down → 503 `SERVICE_UNAVAILABLE`, too slow → 504 `GATEWAY_TIMEOUT`; `/v1` bodies above 1 MB → 413. The gateway never answers with a 302.
- auth-service (internal, `/internal/v1/auth/**`, `@Hidden`; only the gateway's client-credentials token, audience `oms-auth-internal`, `azp` = `oms-gateway`): `sign-ins` (header `X-Oms-Client-Ip`), `refreshes`, `sign-outs`, `users` (sign-up), `users/{userId}/password`, `users/{userId}/sessions/sign-out`. A change-password 200 carries `outcome`: `CHANGED` (with tokens) or `CHANGED_SIGNED_OUT`. Its errors are `ErrorResponse`s whose (status, code) say whether anything changed: 400 VALIDATION, 401 SESSION_ENDED, 422 CURRENT_PASSWORD_INVALID, 422 PASSWORD_POLICY, 429 RATE_LIMITED and 503 AUTH_UNAVAILABLE mean not changed; so do the four (status, code) pairs auth-service gives before its controller runs: 401 UNAUTHENTICATED and 403 FORBIDDEN (oms-core's `SecurityErrorHandler`: the gateway's own token refused) and 413 PAYLOAD_TOO_LARGE and 415 UNSUPPORTED_MEDIA_TYPE (`RequestGuardFilter`, a hand-written body without `errors`). On **every** route the gateway answers 401 UNAUTHENTICATED and 403 FORBIDDEN from auth-service as 503 `AUTH_UNAVAILABLE` with an ERROR line and `gateway.auth_client.refused`, never as a wrong password or an ended session, and keeps the session (also on a password change); 503 PASSWORD_CHANGE_UNKNOWN, any other answer and no answer mean unknown. The gateway reads every auth-service answer by (status, code), never by status alone. Sign-in may also answer 503 AUTH_UNAVAILABLE + `Retry-After: 1` when auth-service's sign-in bulkhead is full (ADR 0009).

**Event: `MerchantMemberChanged`** (new)
- Schema `architecture/contracts/events/MerchantMemberChanged.schema.json`. stores-service PR A, which publishes the event, rewrites its description to start with "Published by stores-service", the sentence the contract check reads (`scripts/extract_facts.py`, `PUBLISHED_BY_RE`).
- Producer: the stores outbox, aggregate `MerchantMember`, key `memberId` (UUID, `V7__add_outbox_events_table.sql:6`).
- Consumers: order-service (group `order-merchant-member-changed`) and inventory-service (group `inventory-merchant-member-changed`).
- Payload: as in the schema. The version is the committed row version and strictly increases per member. No email and no name.
- The topic uses `cleanup.policy=compact`.
- Debezium does not emit tombstones on delete (`tombstones.on.delete=false`, `postgres-cdc.json:15`) and routes by `event_type` (`:29-31`), so the connector needs no change.

### 4. Data changes

**stores-service `V12__merchant_members.sql`**
- `SET LOCAL lock_timeout = '5s'`.
- `stores`:
  - add `uk_stores_id_merchant UNIQUE (id, merchant_id)`, as done before at `V3:24-25`;
  - `ALTER COLUMN owner_id DROP NOT NULL` (column defined at V1:18, M3); `StoreEntity`'s `@Column(nullable = false)` (`:50-51`) becomes nullable.
- New table `merchant_members`:
  - `id` primary key;
  - `merchant_id`, foreign key to `merchants`;
  - `user_id VARCHAR(255)`;
  - `role` and `status`, each with a CHECK;
  - `version BIGINT`;
  - timestamps as `TIMESTAMPTZ`;
  - unique `(merchant_id, user_id)`, kept forever;
  - unique `(id, merchant_id)`;
  - an index on `(user_id, merchant_id)`;
  - `uk_merchant_members_one_owner UNIQUE (merchant_id) WHERE role = 'OWNER' AND status = 'ACTIVE'`.
- New table `merchant_member_stores (member_id, store_id, merchant_id)`:
  - primary key `(member_id, store_id)`;
  - foreign keys `(member_id, merchant_id)` and `(store_id, merchant_id)`;
  - an index on `store_id`.

**stores-service `V13__merchant_invitations.sql`**
- New table `merchant_invitations`:
  - `id`, `merchant_id`, `role`;
  - `code_hash BYTEA UNIQUE`;
  - `status`: `PENDING`, `ACCEPTED` or `REVOKED`;
  - `expires_at` (+7 days);
  - `created_by_member_id`, a foreign key to `(id, merchant_id)` of `merchant_members`;
  - `accepted_by_user_id`;
  - `revoked_by_member_id` (who revoked it), a foreign key to `(id, merchant_id)` of `merchant_members`;
  - timestamps; rows are kept (history, no purge).
- New table `merchant_invitation_stores`, with composite foreign keys.
- No email is stored.

**order-service** (V6 and V7 shipped with order PR A; order PR B adds no migration)
- `V6__store_access.sql`, table `store_access`:
  - `member_id UUID` primary key;
  - `user_id VARCHAR(255)`;
  - `merchant_id UUID`;
  - `role`, with a CHECK;
  - `all_stores BOOLEAN`;
  - `store_ids UUID[] DEFAULT '{}'`;
  - `active BOOLEAN`;
  - `version BIGINT CHECK (version >= 0)`;
  - `updated_at TIMESTAMPTZ`;
  - unique `uk_store_access_user_merchant (user_id, merchant_id)`;
  - named CHECKs: at most 100 stores; an active row has `all_stores` exactly for the OWNER; `all_stores` means an empty list; an inactive row has neither (`ck_store_access_*`).
  - Rows are never deleted: a REMOVED member's row (and version) stops an older snapshot from restoring access.
- `V7__order_transitions_actor_user.sql`:
  - `SET LOCAL lock_timeout = '5s'`;
  - add `actor_user_id VARCHAR(255) NULL` and `CONSTRAINT ck_order_transitions_actor_user CHECK (actor_user_id IS NULL OR actor = 'STORE')`.
  - The CHECK is added directly. Every existing row has NULL, so a NOT VALID-then-VALIDATE split would save nothing (`sa-data-persistence` rule 2).
  - It is safe during a rolling deploy: old code writes NULL, and the history insert names its columns (`OrderPersistenceAdapter.java:79-82`).
  - NULL means a SYSTEM action, or a row written before identity existed.

**inventory-service** (latest today is V5)
- V6: `merchant_member_access`, the same shape as order-service's `store_access`.
- V7: `stock_movements.actor_user_id VARCHAR(255) NULL`. The hold insert names its columns (`SpringDataStockMovementRepository.java:24-25`), so it is unaffected.

**Backfill**
- None: all data is local.
- Merchants without an OWNER, including any registered anonymously before stores PR B, get one through admin assign-owner, or are recreated.

### 5. End-to-end flow

```mermaid
sequenceDiagram
    participant B as Browser (oms-web)
    participant G as oms-gateway
    participant K as Keycloak
    participant S as stores-service
    participant DB as Debezium/Kafka
    participant O as order-service
    B->>G: GET /auth/me (no session) -> 401
    B->>G: GET /auth/csrf -> XSRF-TOKEN cookie
    B->>G: POST /auth/login {username, password} (X-XSRF-TOKEN, Origin)
    G->>G: CSRF, Origin, per-address limit
    G->>K: via auth-service: password grant, client oms-auth, scope basic (ADR 0009)
    K-->>G: tokens (aud oms-api), kept in Redis
    G-->>B: session cookie (httpOnly, SameSite=Lax, new id) + rotated XSRF-TOKEN
    B->>G: POST /v1/store/merchants (cookie + X-XSRF-TOKEN)
    G->>S: same + Authorization: Bearer (Cookie stripped)
    S->>S: tx: insert merchant (saveAndFlush), OWNER member v0, outbox MerchantMemberChanged
    S-->>DB: WAL -> topic MerchantMemberChanged (compacted, key memberId)
    DB-->>O: consumer: upsert store_access WHERE stored.version < incoming.version
    B->>G: POST /v1/order/merchants/{m}/stores/{s}/orders/{id}/accept
    G->>O: Bearer token
    O->>O: JWT check (iss, aud, exp; JWKS cached)
    O->>O: tx: applyLocal; access check (user_id, merchant_id, active, all_stores OR store = ANY(store_ids))
    alt no access
        O-->>B: 404, nothing locked or written
    else member
        O->>O: lockVisible FOR UPDATE; guarded transition (actor STORE, actor_user_id)
        O-->>B: 200
    end
```

### 6. Consistency and failure handling

**Writes in stores-service**
- **Every writer of `merchant_members`** writes its snapshot to the outbox in the same transaction: registration, edit, remove, invitation accept, assign-owner, transfer and republish. The outbox write is `MANDATORY` (`OutboxEventPersistenceAdapter.java:53-97`).
- Every row write is a version-guarded native statement: `UPDATE … SET …, version = version + 1 WHERE id = :id AND version = :v RETURNING version`, following `StoreProductPersistenceAdapter.java:184-186`.
- Because of the row lock, the version order equals the commit order. Debezium reads one slot, so the versions on a key are strictly increasing.

**Acting-member check under lock (M5)**
- Every member write (edit, remove, invite, revoke, and each existing seller write from PR B) locks the **acting member's** row `FOR SHARE` for every role, OWNER included.
- That lock is taken in the same id order as the other member rows the transaction touches.
- Under the lock it re-checks the actor's status and role.
  - The actor has become REMOVED (for example, an old OWNER after a transfer) → 404, nothing written.
  - The actor's role no longer allows the action → 403; the actor no longer holds the store → 404 "Store not found".

**Global lock order**
1. The merchant row, `FOR NO KEY UPDATE` (never `FOR UPDATE`: that blocks the `FOR KEY SHARE` every member insert takes through its foreign key, and a transfer and an accept would deadlock). Taken only by assign-owner and transfer; registration inserts a new merchant.
2. The invitation row, `FOR UPDATE`. Taken only by accept and revoke.
3. All member rows the transaction touches, one statement per row, in ascending lowercase-UUID-string order (Postgres's uuid order; `UUID.compareTo` is not): acting member and creator `FOR SHARE`, targets `FOR NO KEY UPDATE`; a row needed twice is locked once, in the stronger mode. Every decision uses the rows as locked, never an earlier read.
- Republish locks one member row per transaction.
- **Transfer, edit and remove never lock an invitation** (accept and revoke lock the invitation before member rows; the reverse order would let them deadlock). A future "remove a member and revoke its invitations" must lock the invitations first.
- Member writes run with `lock_timeout` 2 s. A lock wait that runs out answers 503 `MEMBER_BUSY` with `Retry-After: 1` (built in A1: classified by SQL state in the member services and around the acting member's lock in `SellerAccessGuard` only, mapped in `StoreExceptionHandler`; stores `CLAUDE.md`).

**When a version guard misses**
- A writer that holds the row lock cannot miss its own guard (republish and every other writer lock the row first): there the guard is an assertion (500 if it ever fires).
- **Member edit:** the `PUT` carries the version the client saw, so a stale one is a 409 `MEMBER_CHANGED` (D-A6), unless the body equals the member's current role and stores (200, nothing written, so a retry after a lost answer is harmless). A background republish can cause one; oms-web reloads the member.
- **Republish:** one transaction per member; a member whose lock wait runs out **stops the call** with the cursor before it (`{published, nextCursor, busy}`), so no member is passed over.
- **Accept that reactivates a member:** the row is locked first and decided as locked, so its guard cannot miss (an assertion, as everywhere); there is no `MEMBER_CHANGED` code. The invitation stays PENDING whenever an accept fails (the transaction rolls back).
- **Assign-owner or transfer:** a 23505 on the target (for example, the same user's accept committed meanwhile) → 409 `OWNER_CONFLICT`, everything rolled back. Lock waits that run out (55P03, 40P01, 57014, transaction timeout) → 503 `MEMBER_BUSY` in every member write.

**Transfer (U10)**
1. Lock the merchant row (`FOR NO KEY UPDATE`).
2. Lock both member rows in the global order; decide on them as locked (the target already OWNER → 200, nothing written).
3. Set the old OWNER to REMOVED (version + 1) **first**.
4. Then promote the new OWNER: insert, reactivate or change the role (version + 1); delete its `merchant_member_stores` rows; its event says `allStores=true, storeIds=[]`.
5. Write both snapshots to the outbox.

The old OWNER goes first because `uk_merchant_members_one_owner` is partial, so Postgres cannot defer it, and it is checked after every row.

**Registration**
- `saveAndFlush` on the merchant; a `uk_merchants_code` race is already answered with 409 (`MerchantPersistenceAdapter.java:31-36`).
- Then the OWNER row, then the outbox row.

**Invitation accept** (U12, U13)
1. Lock the invitation row; it must be PENDING and not expired.
2. Lock, in the global order and one statement per row, the creator's member row `FOR SHARE` and the accepting user's existing row for this merchant (if any) `FOR NO KEY UPDATE` (§6 lock order, item 3). The creator accepting their own invitation is one row: locked once, `FOR NO KEY UPDATE`, then 409 `ALREADY_MEMBER`.
3. Re-check the creator: still ACTIVE, and either the OWNER, or a MANAGER who holds every store in the invitation (and the role is STAFF). If not → 409 `INVITATION_INVALID`, nothing written, the invitation stays PENDING.
4. Apply the membership (the user's row, if any, is already locked in step 2):
   - no member row → insert as ACTIVE, version 0;
   - a REMOVED row → reactivate the same `memberId`, version + 1;
   - an ACTIVE row → 409 `ALREADY_MEMBER`.
5. Set the invitation to ACCEPTED (`accepted_by_user_id`) with the guard `WHERE status = 'PENDING' AND expires_at > now`.

Two users submitting the same code: the invitation row lock plus the guard let one succeed; the other gets 409 `INVITATION_USED`.

A transfer Lan → Tuan racing Tuan's accept of Lan's invitation (Tuan has a REMOVED row): both lock the two member rows in id order, so one waits for the other instead of deadlocking. If the transfer commits first, the accept finds Lan REMOVED → 409 `INVITATION_INVALID`; if the accept commits first, the transfer finds Tuan ACTIVE and promotes that row.

**Consumers in order-service and inventory-service**
- **Upsert:** one statement, `INSERT … ON CONFLICT (member_id) DO UPDATE … WHERE stored.version < EXCLUDED.version AND stored.merchant_id = EXCLUDED.merchant_id AND stored.user_id = EXCLUDED.user_id`, following `SpringDataProductCatalogVersionRepository.java:18-27`.
- **No row updated** → re-read the row, still locked by the upsert. A merchant or user mismatch is checked first → poison, sent to the DLT at once. Then an older or equal version → INFO, skip.
- **Shape** (the schema's `allOf`): an ACTIVE OWNER has `allStores: true` and no stores; an ACTIVE MANAGER or STAFF `allStores: false`; a REMOVED member `allStores: false` and no stores. Consumers refuse a wrong ACTIVE shape (DLT) but never refuse a REMOVED snapshot for its shape: it is stored with no stores.
- **JSON types are checked**, never coerced (`"true"` is not a boolean).
- A rejoin keeps its `memberId`, so it updates the existing row.
- A unique violation on `(user_id, merchant_id)` is a `DataIntegrityViolation`: not retried, sent to the DLT (`KafkaErrorHandlingConfig.java:67-71`).
- An unknown role → a new non-retryable exception, sent to the DLT at once.
- A database that is down is retried without limit (`:66,109-113`). A tombstone is ignored with a WARN.
- **A lock, statement or transaction timeout is also retried without limit on this topic** (a dead-lettered revocation would leave access open). One listener thread per instance, so a record in retry holds back that instance's other member updates: each failed attempt logs a WARN and counts `failed{kind}`. Classify by SQL state: Spring reports a lock timeout as `UncategorizedSQLException` (55P03).
- **The DLT is shared.** Both services route a failure to `<topic>.DLT` (`KafkaErrorHandlingConfig.java:43-45`), so both write to `MerchantMemberChanged.DLT` and both declare it (1 partition, `app.kafka.dlt-replicas`). A replay filters on the `kafka_dlt-original-consumer-group` header.
- **Settings:**
  - `app.kafka.merchant-members.enabled`, default true.
  - A 5 s transaction timeout, set explicitly.
  - `max.poll.records=5`: 5 × (20 s Hikari wait + 5 s) + 60 s backoff = 185 s, below `max.poll.interval.ms` of 300 s (the same reasoning as `application.yaml:85-86`).

**Order use cases**
- The access check runs inside the existing REST transaction, after `applyLocal` and **before** `lockVisible`, and throws `NotFoundException`. A non-member never takes the row lock.
- Reject validates the reason first (`RejectOrderService.java:51-52`), so a bad reason gets 400 before any access check. That reveals nothing.
- The deadline job is unchanged: actor SYSTEM, user id null.
- Metric tags stay STORE or SYSTEM (`AcceptOrderService.java:77`, `OrderDecisionTransactions.java:119`).
- No compensation is needed: this is choreography with a read model, and nothing writes across services.

**Race table**

| Actors | Mechanism |
|---|---|
| Two users accept the same order | Row lock + `ALREADY_DONE`; the first `actor_user_id` is kept (`OrderPersistenceAdapter.java:244-247`) |
| Member removed while a request is in flight | Allowed within the projection lag (U5) |
| New member before the projection has it | 404, fail closed; the UI says "access is being set up" |
| Two consumer instances, a rebalance, redelivery | One key per partition; strict version guard |
| Republish against a live edit | The row lock serialises them; whichever waits works on the committed row (republish publishes the edited state at version + 1). A lock wait that runs out stops republish with the cursor kept (`busy`), or gives the edit 503 `MEMBER_BUSY` |
| Concurrent assign-owner or transfer | Merchant row `FOR NO KEY UPDATE` serialises them: the second sees the first's OWNER and transfers again (both 200), or writes nothing when both name the same user; the partial unique index is a backstop → at most one OWNER |
| An acting member's write (an old OWNER's or a MANAGER's edit, invite or revoke) racing a transfer or an edit of that member (M5) | Acting row `FOR SHARE` against the other's `FOR NO KEY UPDATE` (they conflict), then a re-check under the lock: the actor, now REMOVED or changed, gets 404 or 403 and nothing is written; or the actor's write commits first and the other follows |
| A transfer racing an invitation accept by the same user | Unique `(merchant_id, user_id)` → the loser gets 409 (assign-owner maps any 23505 to 409; accept answers `ALREADY_MEMBER`) |
| One user accepts two invitations to the same merchant | Unique `(merchant_id, user_id)` → the second insert waits, then 23505 → 409 `ALREADY_MEMBER`; with a REMOVED row, its row lock → the second sees ACTIVE → 409 `ALREADY_MEMBER` |
| Revoke vs revoke, revoke vs accept | Invitation row `FOR UPDATE` first; the second sees the final status (200 nothing written, or 404/409) |
| Republish vs invite or revoke | Republish's `FOR NO KEY UPDATE` on the actor waits on its `FOR SHARE` (≤ 2 s, then republish stops `busy`), or the reverse (503) |
| Two users accept the same code | Invitation row lock + PENDING guard → one succeeds, the other gets 409 `INVITATION_USED` |
| An invitation accept while the OWNER removes stores from the creator (U12) | Creator row `FOR SHARE` + re-check → 409 `INVITATION_INVALID`, invitation stays PENDING |
| A MANAGER grants stores while the OWNER shrinks that MANAGER's stores | Both member rows locked in id order |
| Concurrent member edits | Version guard → 409 |
| Two registrations with the same code | `uk_merchants_code` → 409 (already handled) |

**Failure table**

| Dependency | What happens | Behaviour | Recovery / how we notice |
|---|---|---|---|
| IdP | Down | No sign-in or refresh: sign-in answers 503 `AUTH_UNAVAILABLE`, and a session gets 503 once its access token expires (within 5 min; ADR 0009). Services keep validating with the keys they loaded, for up to 65 min (5 min cache + 1 h outage tolerance) and retry the key fetch at most every 30 s. An instance that has no keys yet (started during the outage) answers 503 `AUTH_UNAVAILABLE` with `Retry-After`. Waiting orders are rejected ACCEPT_TIMEOUT (U9) | IdP high availability; alert on gateway sign-in and refresh failures, on `security.jwks.fetch.failures` > 0 for 5 min and on denials with reason `KEYS_UNAVAILABLE` |
| IdP (service tokens) | Down | order-service caches its `order-quote` client token until 30 s before it expires. A token fetch has a 2 s timeout, counted inside the 20 s quote budget. Once the cached token expires, quotes fail and checkouts get `STORE_UNAVAILABLE` (only relevant after D1, PlaceCheckout on) | IdP high availability |
| Gateway | Down | Seller Centre and storefront APIs are down | Two or more instances; sessions in Redis |
| Redis (gateway) | Down or slow (command 200 ms, connect 500 ms, `REJECT_COMMANDS`) | `/auth/**` and `/v1` with a cookie → 503 `AUTH_UNAVAILABLE` (a 401 would loop to a sign-in that also needs Redis); `/auth/login` and `/auth/sign-up` → 503 before auth-service is called (the per-address limits fail closed); logout → 204 and the cookie expired; anonymous routes keep working | Redis high availability; `gateway.redis.unavailable` |
| auth-service | Down or slow | Sign-in, sign-up, refresh and account actions → 503 (four breakers in the gateway: `auth-sign-in`, `auth-sign-up`, `auth-account`, `auth-session`; failures are I/O, timeouts and 5xx without a code; never retried); relayed tokens keep working until they expire. auth-service refusing the gateway's own token (401 UNAUTHENTICATED, 403 FORBIDDEN) → 503 `AUTH_UNAVAILABLE` on every route, session kept, ERROR | Two or more instances; breaker state; `gateway.auth_client.refused` > 0 |
| auth-service | Sign-in flood | Its sign-in bulkhead (100 at a time) answers 503 + `Retry-After: 1` at once, so refresh and sign-out keep their threads (ADR 0009) | `auth.sign_in{outcome=busy}` |
| Redis (auth-service) | Down | The per-(handle, address) counter fails open with a WARN and a metric; Keycloak's brute-force lock still applies | Redis high availability |
| Debezium / Kafka | Down or lagging | Grants and **revocations** are delayed | Alert on member consumer lag > 60 s (no alert backend yet, open question 70) |
| Debezium slot | Lost | The gap's events are lost | Republish |
| Member event | In the DLT | That grant or revocation stays stale | DLT alert (open question 17), then republish |
| stores-service | Down | Order access is unaffected (the projection is local) | — |
| Gateway → service | Slow | The import route times out at 70 s (the import takes about 60 s, `storesService.ts:21`); other routes at 20 s (above oms-web's own 15 s); the `/auth/**` routes at their auth-service deadline + 2 s (sign-in 7 s, refresh and `/auth/me` 6 s, sign-out 5 s, sign-out everywhere 6 s, sign-up 8 s, password 14 s) | — |

**Edge cases**
- No token, a malformed or expired one, wrong `iss` or `aud`, no `sub`, or a client-credentials token on `/v1/**` → 401, nothing written. A token in the query string is not accepted.
- A non-member, a member without the store, or a removed member → 404. A member who holds the store but whose role is too low → 403.
- An OWNER sending a store id of another merchant: the query finds nothing → an empty list, or 404.
- Wrong merchant or store on inventory's new paths → 404, and no movement row is written.
- Duplicate `storeIds` are removed. A store of another merchant → 404; the composite foreign keys are the backstop.
- An empty `storeIds`: allowed only for the OWNER. The member then has no store access (U11).
- An unknown role in an event → DLT.
- An invitation code that is unknown, revoked or expired → 404. Already used → 409 `INVITATION_USED`. Creator no longer entitled → 409 `INVITATION_INVALID`.
- A `sub` longer than 64 characters, containing `@` or containing control characters is not logged. A `sub` longer than 255 → 401.
- A cold projection: 404 for everyone until it has caught up.
- `VITE_API_BASE_URL` must stay empty, i.e. same origin (`.env.example:6-7`).
- Key rotation: a service fetches the keys at most once per 30 s, so a token signed with a key it has not fetched yet gets 401 until its next fetch. Rule: add the new key in Keycloak at a lower priority than the active one, wait at least 10 minutes, then raise its priority; keep the old key enabled (passive) for at least the access-token lifespan before disabling it (oms-core `README.md`, *Security*).
- Create-store without `ownerId` → 201, with `ownerId: null` in the response.

### 7. Volume and performance (estimates)
- **Members:** about 25k rows (5,000 merchants × about 5), a few hundred events a day.
- **Staff polling:** 2,000 stores polling every 10 s is about 200 requests/s at peak. Each request adds one RS256 verification and one lookup on `uk_store_access_user_merchant`. The gateway adds one Redis read.
- **Member writes:** at most two locked member rows each.
- **Republish:** bounded per call, safe to run twice, no advisory locks.
- **Scaling:** N instances split the partitions by `memberId`.
- **Connection pools:**
  - order-service has 20 (`application.yaml:24`); the comment at `:22` changes from 6 listener threads to 7.
  - inventory-service has 10; its rule `3c + 3` becomes `3c + 4` (`application.yaml:76-78` and its `CLAUDE.md`), which is fine at c = 1.
- **Capacity limit:** the gateway and Keycloak's token endpoint. Both scale horizontally.

### 8. Tenancy and security
- **New queries and their scope:**
  - projection: `user_id` + `merchant_id`;
  - members and invitations: `merchant_id` + `id`;
  - stores named in a request body: `findByMerchantIdAndStoreId`, and every requested id must be found;
  - inventory: `id` + `merchant_id` + `store_id`.
- **Cross-merchant requests** → 404, nothing written. A test walks every handler (§11).
- **Ids in request bodies:** only the admin endpoint takes a `userId`.
- **Secrets:** only from the environment or a secret manager; local values only in `.example` files.
- **No PII:** no email, name or phone is stored, logged or put in an event (BR-USR-07). `/auth/me` shows the display name only to its owner.
- **Invitation codes** are bearer secrets: 256 bits, stored only as a hash, shown once, never logged.
- **Gateway:**
  - strips `Cookie` and `X-XSRF-TOKEN`;
  - forwards no ID-token claims;
  - relays no token on the anonymous routes;
  - answers 401, never a 302, on `/v1/**`.
- **Redaction:** `authorization` and `cookie` are already redacted (`RequestLoggingProperties.java:20-26`); add `x-xsrf-token`.
- **Services** are stateless with CSRF off (bearer only). Swagger only with `oms.security.public-docs=true` (localdev).
- **Admin** (`/v1/store/admin/**`): only inside the network, with an `oms-admin` token holding the `platform-admin` role. The role is checked in the filter chain.
- **Actuator (order-service):**
  - moves to `management.server.port` 9068, with `health,metrics`;
  - `SecurityConfig` permits only `/actuator/health/**` and `/actuator/metrics/**`, and only when the request's socket port (`getLocalPort()`) equals `local.management.port` read per request (never a header, a literal 9068 or the configured port; denied when unknown or equal to `local.server.port`);
  - the gateway does not route it.

### 9. Observability

**Logs**
- One WARN for each 401, 403 or 503 `AUTH_UNAVAILABLE`: `requestId`, path, reason (`MISSING_TOKEN`, `INVALID_TOKEN`, `FORBIDDEN`, `KEYS_UNAVAILABLE`) and exception class, never the token.
- One WARN for each failed signing-key fetch: host and exception class.
- One INFO for each access denied as 404: `userId`, `merchantId`, `storeId`.
- Consumer: INFO for each snapshot applied or skipped (`memberId`, `version`), WARN for each failed delivery attempt, ERROR when a record goes to the DLT (a mismatch included). Never the member's user id.
- A WARN at startup when a service runs in `optional` or `open` mode.
- One INFO for each `INVITATION_INVALID`, with `invitationId` and the creator's `memberId`.

**Metrics:** `order.security.denied{reason}` (from the `OmsSecurity` denial listener); `security.jwks.fetch.failures` (from `OmsSecurity#keyFetchFailures()`, failed key fetches since the last success) and `security.jwks.age` (`OmsSecurity#keysAge()`, information only: it also grows on an idle instance); `order.access.projection.applied`, `.skipped` and `.failed{kind}` (inventory-service: its own prefix); consumer lag; gateway sign-in and refresh failures.

**Alerts** (no alert backend yet, open question 70): member consumer lag > 60 s; `order.access.projection.failed` or `inventory.access.projection.failed` rising for 5 min; `security.jwks.fetch.failures` > 0 for 5 min; any denial with reason `KEYS_UNAVAILABLE`; any record in `MerchantMemberChanged.DLT`; a spike in 401s; gateway refresh failures.

### 10. Implementation plan per repo (domain → application → infrastructure → tests)

**oms-core** (`feat/security-support` → `master`; the user merges release 1.3.0)
1. `domain/id/UserId`; JSON is a plain string, as in the `MerchantMemberChanged` contract.
2. Two new exceptions, both mapped **inside** `GlobalExceptionHandler` and logged at WARN without a stack trace:
   - `exception/ForbiddenException extends BusinessException`, code `FORBIDDEN` → 403;
   - `exception/UnauthenticatedException`, code `UNAUTHENTICATED` → 401. `CurrentUserArgumentResolver` throws it when there is no principal.
   - No Spring Security exception is ever thrown inside MVC: there is no `@PreAuthorize`, and roles are checked only in the filter chain.
3. `MdcKeys.USER_ID`, a reserved key with a fixed pattern, no sources and `propagate=false`.
4. `security/*`: plain classes, never beans.
   - `OmsSecurity`: one immutable object per service, declared by the service as a bean with
     `OmsSecurity.builder(props).denialListener(...).build()`. Its methods `internalChain`, `v1Chain` and `otherChain` build
     the service's three `@Order`ed chains. `otherChain` denies every path it does not list, so a forgotten chain is closed.
     `OmsSecurityProperties` (`oms.security.*`) holds:
     - `v1-mode` (`enforce` or `optional`) and `internal-mode` (`enforce` or `open`), both defaulting to enforce;
     - `anonymous-paths`: method + Ant pattern; a token that is present is still validated;
     - `authenticated-paths`: these need a token in **every** mode (M1);
     - `role-paths`, e.g. `/v1/store/admin/** → platform-admin`, checked with `hasAuthority('ROLE_platform-admin')` in the chain (the converter adds the `ROLE_` prefix); `/admin/**` also requires `azp = oms-admin`;
     - `roles-claim`, default `realm_access.roles`; `public-docs` (default off) and `other-permit-paths`.
     - The issuer and one audience validator per chain; `/error` is permitted.
   - `OmsTokenKeys`: the signing keys, our own code (the nimbus-jose-jwt 9.24 of Boot 3.2.3 has no fetch rate limit). At most one fetch per 30 s per instance, 3 s per download, 5 min cache, 1 h outage tolerance; requests with usable keys never wait. No usable key → 503 `AUTH_UNAVAILABLE`; an unknown key id with keys loaded → 401.
   - `RealmRolesConverter`: Spring's default `JwtGrantedAuthoritiesConverter` reads only `scope`/`scp`, so this one is wired as the `JwtAuthenticationConverter`'s authorities converter. A token without `realm_access` (every gateway and service token: the realm maps `platform-admin` only into `oms-admin` tokens) gives no authorities, never an error.
   - One error handler for 401, 403 and 503 (`ErrorResponse` written with the application's `ObjectMapper`), `AudienceValidator`, `SubjectValidator`, `CurrentUserArgumentResolver`.
   - `UserIdMdcFilter`: **not a bean**, added only through `addFilterAfter(BearerTokenAuthenticationFilter)`. As a bean, Boot would also register it in the servlet chain.
   - No client-credentials helper: its only caller is order-service's `order-quote` client, so it lives there (order-service PR C).
5. Spring Security stays `compileOnly`. An `implementation` dependency would reach every service's runtime classpath (`build.gradle:36-38`). A service that uses it adds the resource-server starter and excludes `UserDetailsServiceAutoConfiguration`.
6. Semver: 1.3.0, MINOR. Reserving the MDC key `userId` is startup validation the semver table calls MAJOR; accepted as MINOR by the owner because no service configures `userId` (README exception note).
7. `CLAUDE.md`: add the `security` package to the package table.

**development** (`feat/identity` → `master`)
- Keycloak on port 8180 (`start-dev --import-realm`), with its own volume and a fixed hostname `http://localhost:8180`.
- `docker/keycloak/realm-oms.json`:
  - fixed user ids, and a local admin user holding realm role `platform-admin`;
  - client `oms-gateway`: confidential (PKCE not required; step 7 may add it with `OAuth2AuthorizationRequestCustomizers.withPkce()`), audience mapper `oms-api`, scopes `basic`, `profile`, `roles` (no `email`: the token is relayed to every service, BR-USR-07), no `platform-admin` in its tokens, redirect `http://localhost:5173/auth/login/oauth2/code/oms`, post-logout `http://localhost:5173/*`, service accounts **off**; *(Superseded by step 7b: `oms-gateway` is now a service account only, ADR 0009.)*
  - client `oms-admin`: public, PKCE S256 required, audience `oms-api`, scopes `basic`, `profile`, `roles`, the only client whose tokens carry `platform-admin`, redirect exactly `http://localhost:8199/cb` for `get-token.sh`, service accounts **off**;
  - clients `order-service` and `ops`: service accounts on, audience `oms-internal`;
  - secrets only in `.example` files.
- `create-topics.sh`:
  - add per-topic config: `MerchantMemberChanged` with `cleanup.policy=compact`;
  - for an existing topic, read `cleanup.policy` and alter it to `compact` when it differs. Done: `ensure_topic` in `create-topics.sh` sets and corrects any config.
- Docs: `docs/connectors.md`, `docs/local-data.md` (also how to get an `oms-admin` token), `CLAUDE.md`.

**development, step 7b** (`feat/auth-clients` → `master`; ADR 0009)
- Realm: client `oms-auth` (confidential, direct grant only, every other flow and the service account off, `fullScopeAllowed: false`, audience `oms-api`, scope `basic` only); client `oms-auth-admin` (service account only, default scopes `basic` and `kc-admin-api` — without the latter Keycloak 26.8 answers every admin call 401 — and **no** admin role); fine-grained admin permissions v2 on (`adminPermissionsEnabled`): its only grant is `view-members`, `manage-members` and `manage-membership` on the group `staff` (fixed id), which holds the staff users and never a platform admin or a service account, so it cannot read or change a platform admin, grant roles, impersonate or read clients (`manage-users` was verified to let it map `platform-admin`, and a deny rule by user id to let other clients reach the admin — both dropped); the built-in `admin-cli`'s password grant and the `account`, `account-console` and `security-admin-console` clients off; `oms-gateway` becomes service-account only with audience `oms-auth-internal` (its `oms-api` mapper removed: otherwise its token would pass `/v1` as a user); `loginWithEmailAllowed: false`; user profile with email and names optional, `VERIFY_PROFILE` off, no required action on by default; `passwordPolicy` per BR-USR-09; brute force per BR-USR-10 (`permanentLockout: false`, `failureFactor` 30, `waitIncrementSeconds` 60, `maxFailureWaitSeconds` 300, `maxDeltaTimeSeconds` 900, the quick-login check off); `ssoSessionIdleTimeout: 2100` (the gateway's 30-minute idle ends the session); `revokeRefreshToken: false` (to turn on with 7d, `refreshTokenMaxReuse: 0`, ADR 0009: the gateway then runs one refresh per token set across instances); `bruteForceStrategy: MULTIPLE`.
- With 7d (development `feat/gateway-realm` → `master`): `revokeRefreshToken: true`, `refreshTokenMaxReuse: 0`, and `passwordBlacklist(oms-common-passwords-v1.txt)` added to `passwordPolicy` (BR-USR-09; the name is versioned because Keycloak caches a list by name). The list (decided 2026-12-21): SecLists `Passwords/Common-Credentials/Pwdb_top-1000000.txt`, filtered, committed in `docker/keycloak/password-blacklists/` and mounted read-only outside the `keycloak_data` volume (the filter, count, mount path and variable: development `docs/local-data.md`, *Keycloak*); the compose guard refuses to start without the file. No password the repos hold (`local-password`, the IT and smoke passwords) may be on it. The realm imports only when it does not exist, so the change needs a `keycloak_data` volume reset. Smoke checks: E1 the new realm values; K1 a listed password refused on create and on reset with `invalidPasswordBlacklistedMessage` (an unlisted one passes); K2 each refresh answers a new token and a rotated-out one gets `invalid_grant`; K3 after that reuse the newest refresh token is refused too while the user session stays, and `/logout` with the refused token, the reused one (K3) or the newest one (K3b), answers 204 and ends it (the gateway's clean-up after a refused refresh); K4 `/logout` with a token rotated out by an ordinary refresh answers 204 and leaves the user no session (ADR 0009).
- With 7d, an auth-service PR (`feature/realm-rotation-tests` → `develop`): the realm copy and the list file (`RealmCopyDriftIT` compares both) in one shared Keycloak container builder; ITs that a listed password answers 422 PASSWORD_POLICY on sign-up (no user created) and on change password (the old password still works), pinning `invalidPasswordBlacklistedMessage` (the mapper already maps every `invalidPassword…` code); that a rotated-out refresh token answers 401 SESSION_ENDED; K3 and K3b (sign-out with the reused token and with the newest refused one); and **the K4 gate**: sign-out with a rotated-out token, and with the token of a session already over, answers 204 and counts as a breaker success (development's smoke K4 shows Keycloak answers 204 and ends the session). Also the change-password allow-list rows for the answers given before the controller (§3), an `X-Request-Id` echo test, and its `CLAUDE.md` (the list, its 422, the rare refusal of an unlisted password by Keycloak's Bloom filter, and that raising an `AUTH_*_BUDGET` must raise the gateway's timeout too). Done: auth-service `RealmCopyDriftIT`, the shared Keycloak container builder and the ITs above.
- With 7d, an auth-service PR (`feature/sign-in-bulkhead` → `develop`; ADR 0009, decided 2026-12-21): a semaphore of 100 taken with `tryAcquire` (no wait) at sign-in step 2, before anything that depends on the handle or password, and released in a `finally` only after the answer, floor included; full → 503 AUTH_UNAVAILABLE + `Retry-After: 1`, not counted and not floored, `auth.sign_in{outcome=busy}`. Tests: request 101 gets a fast 503 with `Retry-After: 1` and the counter is never called; the permit is released on every path. Its `CLAUDE.md`: the capacity note, sign-in step 2, the 503 row, the alert. Done: auth-service `SignInBulkhead` (also a startup check that the cap stays below `server.tomcat.threads.max`).
- Secrets in `keycloak.env.example` and the compose guard; `get-token.sh` gets an `oms-auth` password-grant helper; the realm import needs a `keycloak_data` volume reset.
- Keycloak's event log: events and the `jboss-logging` listener off, admin events off (a failed sign-in event carries the username typed and an address); `KC_LOG_LEVEL` keeps `org.keycloak.services.resources.admin` at ERROR (its `Password policy not met for user …` warning); a smoke check greps the log (open question 78).
- Smoke checks: lockout; a refresh still works for a user temporarily locked (BR-USR-10: a signed-in user is not affected); a pending required action; a disabled user; `totp`; `/logout`; `basic` only (no name or email in tokens); an admin-created user gets a token; no user left after a policy failure on create; client credentials refused for `oms-auth`; the `oms-gateway` token's audience is exactly `oms-auth-internal` and stores `/v1` refuses it; a real admin call with `oms-auth-admin`; the quick-login setting.
- Built (2026-12-15, `development` `feat/auth-clients`): `smoke.sh` runs every check above plus the admin permission's limits, the `staff`/platform-admin overlap, the realm read back after a reset and the log grep.

**auth-service, step 7c** (new repo, `new-service` steps; port 8088, management 9088; ADR 0009)
- Built: sign-in, refresh, sign-out, sign-up, sign out everywhere and change password. The detail of each: auth-service `CLAUDE.md`.
- Hexagonal, oms-core 1.3.0, no database (oms-core's JPA starter excluded as a dependency; a startup test proves no DataSource starts). Internal chain ENFORCE with `oms.security.service-audience: oms-auth-internal` plus an authorization rule of its own for `azp` = `oms-gateway` (403 for another client; oms-core's role paths are `/v1` only; question 79, closed: each service keeps its own rule).
- Domain: `Handle` (BR-USR-08; reserves `service-account-`), `Password` (redacted), `TokenGrant`. Application: `PasswordChange` (the two 200 outcomes only), `SignIn`, `RefreshSession`, `SignOut`, `SignUp`, `ChangePassword`, `SignOutEverywhere`; port `IdentityProvider`; deadlines sign-in 5 s, refresh 4 s, sign-out 3 s, sign-out everywhere 4 s, sign-up 6 s, password 12 s; each Keycloak call bounded by the budget left. Infrastructure: the Keycloak adapter (the JDK `HttpClient`, each call cut at the request's deadline; four breakers, `keycloak-token` for the grant, refresh and logout, `keycloak-admin` for the admin token only, `keycloak-sign-up` for the create and `keycloak-account` for the account actions, the last two never read by sign-in; the admin token fetched by a scheduler, never on a request), `@Hidden` internal controllers, the request guard (JSON only, 4 KB, before `FormContentFilter`), the per-(handle, IP) counter (its own Redis prefix `oms:auth:signin:` + an HMAC of handle and address; its ACL user outside local in open question 75; IPv6 keyed by /64; Lua `INCR` with its expiry, counted before the Keycloak call, deleted on success, failing open with a WARN), the error mapping, the timing floor, the audit logger.
- Display name: the user's handle (no names are collected), returned with the tokens and kept in the gateway session.
- Sign-in order (Q7 confirmed: after the password is sent, every failure is the same 401; no staff pre-check before the grant, dropped because the probe showed `oms-auth-admin` cannot search users under the 7b permission): parse; 503 up front while a breaker is open or no admin token is held; the counter (429); the grant (a failure before the password is sent → 503, the attempt given back); the account read, cut at the timing floor minus 0.1 s; a refused session ended after the answer, outside every breaker. The detail: auth-service `CLAUDE.md`, *Sign-in*.
- After a successful grant auth-service reads the user and its composite realm roles with `oms-auth-admin`: any non-2xx (403 = outside `staff`, e.g. a platform admin; 404; 5xx) or a `platform-admin` role is refused as a credential failure, and that Keycloak session is ended through `oms-auth`'s `/logout` with the grant's refresh token (the admin logout is 403 outside `staff`) (BR-USR-13). Change password reads the user first, before verifying the current password or sending a reset: outside `staff` or a platform admin → 401 SESSION_ENDED (the gateway drops the session), a failed read → 503 AUTH_UNAVAILABLE. Sign-up creates the user into `/staff`; a 409 on create (an existing handle, also a platform admin's) is `HANDLE_TAKEN`; a 403 can only mean a broken `staff` permission (the body is fixed): a misconfiguration, 503. Keycloak's own error descriptions (e.g. "Account disabled") are never relayed: only `error` is read.
- Credential failures: one 401 and one timing floor for unknown, wrong password, disabled, locked, setup pending and platform-admin accounts; a WARN with the reason class, never the handle.
- Change password: read the user and refuse a platform admin; verify the current password with a grant (counted); fewer than 7 s left → 503 AUTH_UNAVAILABLE (nothing changed); reset with `temporary=false` (Keycloak applies the policy); sign out every session (BR-USR-11), at most 2 tries; a new grant → `CHANGED` (with `otherSessionsSignedOut: false`, an ERROR line and a metric if the sign-out failed; oms-web then tells the user and offers "Sign out everywhere", BR-USR-11), else `CHANGED_SIGNED_OUT`. Once the reset answered 204 or its result is unknown, the only answers are `CHANGED`, `CHANGED_SIGNED_OUT` or 503 PASSWORD_CHANGE_UNKNOWN; a reset Keycloak clearly refused answers as not changed (a history 400 → 422 PASSWORD_POLICY, 403/404 → 401 SESSION_ENDED, otherwise 503 AUTH_UNAVAILABLE). The reset always comes before the sign-out. A user the sign-out no longer sees (left `staff` during the change) gets `CHANGED_SIGNED_OUT` and no new session.
- Sign-up: normalise (ASCII lower case) and validate the handle and the new password (BR-USR-09, the handle compared ignoring ASCII case); no counter in auth-service (the gateway owns BR-USR-10's per-address limit); create the user with its credential, no email or names; 409 → `HANDLE_TAKEN`; a policy failure → 422; Keycloak leaves no user behind after a policy failure (pinned by auth-service's integration test). Never delete by username.
- Logging: oms-core's request logging off (`app.logging.http.enabled: false`), its own access line without headers or IP; every DTO, command, result and Keycloak form holding a secret redacts `toString` (unit tested); `org.springframework.web.client`, `…servlet.mvc.method.annotation`, `org.springframework.http`, `org.springframework.web.method.HandlerMethod` and `…mvc.method.annotation.ExceptionHandlerExceptionResolver` pinned at INFO (as stores-service); `handleHttpMessageNotReadable` overridden (400, class only); no Bean Validation on password fields (exception to `sa-api-design` rule 4, as stores' invitation code); `logError` and `logDenied` log the class only.
- PRs: skeleton (the user creates the repo and pushes it); PR 1 internal chain, sign-in, refresh, sign-out (in two: 1a refresh, sign-out, the gateway rule and the Keycloak adapter; 1b sign-in); PR 2 sign-up, change password, sign-out everywhere.

**oms-gateway, step 7d** (as built: its `CLAUDE.md`; new repo; `master` + `develop`, `develop` the default; ports 8078, management 9078; no oms-core; Spring Cloud Gateway on WebFlux, the line in ADR 0009 *Gateway technology*)
- An edge component (G13, confirmed by the user): no domain model and no business data, so exempt from system rule 3's domain and application layers, from `new-service` steps 4, 5 and 7 and from the `coreVersion` pin; it enforces edge policies only (session, CSRF, BR-USR-10's per-address limits, the BR-USR-12 audit). On the supported Spring Boot and Spring Cloud line of ADR 0009 *Gateway technology* from its first commit, unlike the services (still Boot 3.2.3; their move is open question 75): `spring-cloud-starter-gateway-server-webflux`, properties under `spring.cloud.gateway.server.webflux.*`, reactive Spring Session Data Redis (its repository only, without its web filter: the gateway decides when a session is read, written and answered as a cookie).
- Routes `/v1/store/**` → 8048, `/v1/inventory/**` → 8058, `/v1/order/**` → 8068; the anonymous storefront reads (U8) relay no token; timeouts 20 s, 70 s for the import, the `/auth/**` handlers their auth-service deadline + 2 s (`/auth/me` 6 s, as a refresh).
- Path guard (a WebFilter before security): only `/v1/{store,inventory,order}/**` and the `/auth/**` handlers; `/internal/**`, `/actuator/**`, `/v1/*/admin/**` and any other `/auth/**` path → 404, matched on decoded segments; `//`, `.` and `..` (raw or encoded), `%2f`, `%5c`, `\`, `%25`, `%00` → 400.
- Header hygiene: strip the client's `Cookie`, `X-XSRF-TOKEN`, `Authorization`, `Forwarded`, `X-Forwarded-*` and `X-Oms-Client-Ip` from the outbound request (to a service and to auth-service) only, never from the incoming request, so the client address is resolved first (Limits); strip a downstream `Set-Cookie`; `X-Request-Id` kept when it matches `^[A-Za-z0-9._-]{1,64}$`, else a new UUID, also on calls to auth-service. Its own copy of oms-core's `ErrorResponse` (a contract test pins the shape); codes `UNAUTHENTICATED`, `AUTH_UNAVAILABLE`, `CSRF_INVALID` and those of §3.
- Session: Spring Session in Redis (`OMS_SESSION`, HttpOnly, SameSite=Lax, `Secure` set explicitly outside local, 30 minutes idle) holding `{userId, displayName, tokenSetId}` only; tokens in `oms:gw:tokens:{tokenSetId}` (AES-GCM, key from the environment, TTL = the refresh expiry, a generation for compare-and-swap); at sign-in and after a password change `changeSessionId()` and every attribute overwritten, never invalidate-and-create, except when that session ended meanwhile: a sign-in then gets a new one, a password change none (`signedIn: false`: it does not undo a sign-out that came before its new session is stored); `NoOpServerSecurityContextRepository`; a password-change lease `oms:gw:pwchange:{userId}` (`SET NX PX 20000`, above the 14 s route timeout and the steps around it; compare-and-delete) → 409; the session is read again under the lease, so a form sent twice is a 401 and not a counted wrong password. No secret in Redis (an integration test reads every key).
- CSRF: cookie to header (`XSRF-TOKEN` / `X-XSRF-TOKEN`, the plain request handler; the cookie gets `Secure` explicitly outside local through the repository's cookie customizer, as `OMS_SESSION`, because TLS ends before the gateway), on every POST including sign-in and sign-up; rotated at sign-in and sign-out; plus an Origin allow-list (never compared with Host).
- Relay: `SessionRelay` refreshes through auth-service when less than 60 s are left (Lua compare-and-swap on the generation); Keycloak rotates refresh tokens (ADR 0009), so a second refresh with the same token is refused: at most one refresh per token set across instances (a Redis lease `oms:gw:refresh:{tokenSetId}`, `SET NX PX` 10 s, above the 6 s refresh route timeout plus the store step, like the password-change lease; compare-and-delete), and the gateway never retries a refresh call. A request that finds the lease held relays the current access token while it has more than 5 s left; otherwise (the common case after more than 5 minutes idle) it waits for the generation to change, bounded by the lease or the request's own deadline, whichever ends first, and relays the new token, or answers 503 `AUTH_UNAVAILABLE`, never 401. A refused refresh deletes the token set and the session only when both the `tokenSetId` and the generation still equal those read before the call (Lua compare) → 401, then ends the Keycloak session through `sign-outs` with the refused token after the answer (ADR 0009) and counts `gateway.refresh.refused` (alert on a rise). When the compare fails (another instance stored a newer token), the gateway re-reads the token set and relays the new access token: no deletion, no `sign-outs`, no 401. auth-service unreachable → the current token while still valid, else 503. Accepted: when Keycloak rotated but the gateway never stored the new token (an auth-service timeout or 5xx after sending, Redis failing for longer than the store step's three retries (about 1.5 s), or the gateway dying before the compare-and-swap), the stored refresh token is stale, the next refresh is refused, and the user signs in again; the clean-up above ends that orphaned Keycloak session too.
- Limits (BR-USR-10, decided 2026-12-21): a WebFilter straight after Spring Security's CSRF and Origin checks, with its own Lua fixed-window counter, not `RedisRateLimiter` (its token bucket lets 120 through in the first minute and cannot express 10 per hour): sign-in 60 per clock minute and sign-up 10 per clock hour per address, IPv6 keyed by /64. As built the limiter is the first step of the handler, not a WebFilter: the same order, and an unknown path is never counted. Keys `oms:gw:limit:signin:{epochMinute}:` and `oms:gw:limit:signup:{epochHour}:` + an HMAC of the address (`OMS_GATEWAY_LIMITER_KEY`), the window taken from Redis `TIME` inside the Lua script (one clock for every instance); `INCR`, then `PEXPIREAT` the window's end (+ 5 s) when the key has no expiry; a 429 carries `Retry-After` = the rest of the window. Every request that reaches the limiter counts, whatever its answer (also 409 HANDLE_TAKEN, so probing for taken handles stays limited); a request refused by CSRF or Origin is not counted, and one with an invalid address cannot be (no key: refused with 503 before the limiter). Fail closed: Redis down → 503 before auth-service is called. The client IP comes only from the gateway's own `ClientAddresses`: the n-th entry of `X-Forwarded-For` from the right (n = the known proxy hops outside local; locally the socket address), 503 with fewer entries; not Spring Cloud Gateway's `XForwardedRemoteAddressResolver`, which looks names up in DNS on the Netty thread and falls back to the proxy's own address; `server.forward-headers-strategy: none`; SCG's `XForwardedHeadersFilter` and `ForwardedHeadersFilter` off (`spring.cloud.gateway.server.webflux.x-forwarded.enabled: false`, `…forwarded.enabled: false`, a config test), so a service receives no `Forwarded` or `X-Forwarded-*` header. It is normalised (`getHostAddress()`, `%zone` removed, IPv4-mapped → IPv4) and checked against auth-service's `ClientIp` grammar; an invalid address → 503, auth-service not called.
- Change-password outcomes: an allow-list of (status, parsed `code`) keeps the session (§3: the "not changed" answers, except 401 SESSION_ENDED, which deletes it and answers 401 `UNAUTHENTICATED`), as does its own breaker refusing before sending; `CHANGED_SIGNED_OUT` → session deleted, 200 `{signedIn: false, otherSessionsSignedOut}` (when false the user sees the warning after signing in again); a `CHANGED` whose tokens are unusable or cannot be stored → the same answer, never `PASSWORD_CHANGE_UNKNOWN`: the change is certain; anything else → session deleted, 503 `PASSWORD_CHANGE_UNKNOWN`. A contract test pins the list. The gateway never retries a `POST /auth/**`.
- Logging: no Reactor Netty wiretap or access log; one line per request (method, path without query, status, duration, `requestId`, `userId` when known); `reactor.netty`, `io.lettuce.core`, `org.springframework.web.reactive.function.client`, `org.springframework.web.server.adapter`, `org.springframework.http.codec`, `org.springframework.core.codec`, `org.springframework.cloud.gateway`, `org.springframework.session`, `org.springframework.security` and `org.springframework.web.HttpLogging` pinned at INFO (a config test per pin); the request line and the `oms.gateway.audit` appender are asynchronous (no file or console write on a Netty thread); the auth DTOs redact `toString`; never log a query string, token, cookie, password, display name or secret; the audit logger `oms.gateway.audit` (BR-USR-12; its own appender, the only place an address appears) records the gateway's ADDRESS_LIMIT refusals on `/auth/login` and `/auth/sign-up` once per address and window (the first 429 of a window key; `event=SIGN_IN_FAILED|SIGN_UP_REFUSED reason=ADDRESS_LIMIT`); other refusals are a WARN without the address plus a metric; auth-service audits its own.
- Actuator on 9078 only (health, metrics; the `gateway` endpoint off); routes fixed in configuration, none defined at run time; Redis and auth-service left out of readiness; readiness waits for the first service token.
- Refinements from the 7d analysis (2026-12-21):
  - R1 every auth-service answer is classified by (status, code) on every route.
  - R2 whenever a session's `tokenSetId` is replaced or the session deleted, the old set is deleted and its Keycloak session ended through `sign-outs` after the answer (a bounded executor: 8 at a time, queue 500).
  - R3 a compare-and-swap miss after a successful refresh re-reads the session's current set and relays it; only with no session or no set: `sign-outs` with the new token, then 401.
  - R4 while `oms:gw:pwchange:{userId}` is held, a refused refresh deletes nothing and answers 503 + `Retry-After: 2`.
  - R11 the four breakers of §6. R12 the gateway's service token (client credentials of `oms-gateway`) is fetched only by a scheduler, 30 s before expiry, 2 s timeout; none held → `/auth/**` and refreshes 503.
  - R13 the four answers auth-service gives before its controller (§3) join the change-password "not changed" list: auth-service's test PR first, then gateway PR 2b, each pinned by its contract test.
  - R14 a refreshed `userId` must equal the session's. R15 a token set left after an idle session expiry lives to its TTL (accepted). R17 sign-up never signs the user in. R22 `displayName` comes only from sign-in. R23 a double login or a login over an existing session never answers 500 (R2 ends the replaced set).
  - R18 its own copy of `ErrorResponse` (`timestamp`, `status`, `error`, `errors`, `path`, `code`; `code` left out when null, `errors` written as null; the parser ignores missing and unknown fields, as auth-service's filter bodies have no `errors`), pinned by contract fixtures with auth-service's DTOs; `X-Request-Id` is a response header, not a body field.
  - R20 every `/auth/**` route timeout = auth-service's budget + 2 s, pinned by a test.
  - R21 every gateway key under `oms:gw:*`; the token set is a hash `{gen, ct}`, `ct` = AES-256-GCM of the tokens and their expiries with AAD = `tokenSetId`; a failed decrypt deletes the set and the session → 401, ERROR, `gateway.tokens.decrypt_failed`.
  - R24 sign-in after the password is sent: relayed answers are a 200 with a stored session, 401 INVALID_CREDENTIALS, 429 RATE_LIMITED, 503 AUTH_UNAVAILABLE, 400 VALIDATION, 413 PAYLOAD_TOO_LARGE and 415 UNSUPPORTED_MEDIA_TYPE (401 UNAUTHENTICATED and 403 FORBIDDEN → 503, §3). (a) A 200 whose store step (write, encrypt, session save, `changeSessionId`) fails or misses its single 100 ms deadline, counted from the 200's arrival, and (b) a timeout, I/O error or 5xx without a code after the body was sent both answer the same 401 INVALID_CREDENTIALS ((a) also ends the new session through `sign-outs`). Every 401 on `/auth/login` is padded to 1.15 s from when the `sign-ins` call was sent. Accepted: in (a) and (b) auth-service has already cleared the (handle, address) counter, and in (b) the Keycloak session lives to its idle timeout.
  - R25 two outbound clients. The proxied routes use Spring Cloud Gateway's own Reactor Netty client (`spring.cloud.gateway.server.webflux.httpclient.*`: connect 1 s, `response-timeout` 20 s and per-route `response-timeout` metadata 70 s for the import, pool acquire 1 s, `max-idle-time` below the services' keep-alive timeout so an idle connection the service already closed is not reused); the `/auth/**` handlers use a `WebClient` (connect 1 s, response = the route timeout, pending-acquire 1 s). `server.shutdown: graceful`, 20 s.
  - Body limits: a WebFilter on the limited routes counts the bytes as they stream, so a `Transfer-Encoding: chunked` body is limited like one with `Content-Length` (Spring Cloud Gateway's `RequestSize` filter checks `Content-Length` only); over the limit → 413 `PAYLOAD_TOO_LARGE`. A `Content-Length` over the limit is refused before any byte is read or forwarded; a chunked body that passes the limit midway cancels the request already started to the service (which sees a truncated body and acts on nothing), and the error handler maps the limit exception to 413, never 500 or 502.
  - Secrets from the environment, defaults only in `localdev`: `OMS_GATEWAY_CLIENT_SECRET`, `OMS_GATEWAY_TOKEN_KEY` (32 bytes), `OMS_GATEWAY_LIMITER_KEY` (≥ 32 bytes). Spring defaults overridden: `NoOpServerRequestCache`, `NoOpServerSecurityContextRepository`; `/auth/csrf` subscribes to the deferred CSRF token so the cookie is written. Raw paths with `;` are refused with 400 like the other encodings.
- PRs: skeleton (the user creates the repo and pushes `master` and `develop`, `develop` the default; CI from auth-service without the oms-core steps, on Java 21; `CLAUDE.md`); PR 1 `feature/edge-routes`: routes, header hygiene, path guard, request id, errors, timeouts, body limits, actuator, the logging rules and BlockHound (done: oms-gateway `CLAUDE.md`); PR 2a `feature/session-relay`: session, CSRF, token store, sign-in, `/auth/me`, logout, relay and lease, limits, audit (done: oms-gateway `CLAUDE.md`); PR 2b `feature/account-actions`: sign-up, change password, sign out everywhere (done: oms-gateway `CLAUDE.md`).

**stores-service**
- **PR A is shipped in three slices** (decided 2026-12-12), each merged and green before the next:
  - **A1** (`feature/store-members`): coreVersion 1.3.0; Spring Security (v1 `optional`, internal `open`; `/me/**`, `GET …/merchants/*/stores` and `/admin/**` need a token); V12; `MerchantMember` with the OWNER only (registration with a token, admin assign/transfer, republish); `GET /me/memberships`, `GET …/merchants/{m}/stores`; the event; the first `@WebMvcTest`, contract and `integrationTest` suites and their CI job. In A1 "at most one" ACTIVE OWNER (a merchant registered without a token has none until the admin assigns one).
  - **A2**, in two PRs (decided 2026-12-13): **A2a** V13 invitations, invite, list and revoke (no member, no event); **A2b** accept (the first MANAGER/STAFF members and their snapshots, `INVITATION_INVALID`, `ALREADY_MEMBER`, `INVITATION_USED` for a used code, also on a retry after a lost 200).
  - **Decided 2026-12-13 for A2:** no `MEMBER_CHANGED`; a MANAGER naming a store it does not hold → 404 "Store not found" (as an unknown store, T6); more than 100 distinct stores → 400; U15 to the letter (a MANAGER sees and revokes only the invitations it could create **now**); no cap on pending invitations (7-day expiry, a member's token needed); `revoked_by_member_id` records who revoked; invitations are kept (no purge). Not decided by a rule and stated instead: invitations ignore the merchant's status (Q35) and may name a closed store; create has no `Idempotency-Key` (a replay would need the stored code: after a lost 201, a retry creates a second invitation, which is listed and revocable).
  - **A3**: list, edit and remove members (U1 f–h, U11, U15) with the acting member's `FOR SHARE`; the stale-edit 409 code is decided there (D-A6). Remove must delete the member's `merchant_member_stores` rows in the same transaction (D-A4) and test it: every locking read builds a `MerchantMember`, which refuses a REMOVED member that still holds stores (a 500).
  - **Decided 2026-12-13 for A3:** D-A6 the stale-edit code is 409 `MEMBER_CHANGED`, checked after "nothing changed" (200, nothing written) so a retry is harmless; Q1 a MANAGER targeting the OWNER's or another MANAGER's id → 404 (403 only for its own id); Q2 the OWNER may change a member MANAGER ↔ STAFF; Q3 a MANAGER may move a STAFF between its own stores; Q4 editing a REMOVED member → 404 (an edit never reactivates; only an invitation does); Q5 removing a REMOVED member: OWNER 200 nothing written, MANAGER 404; Q6 the member list shows ACTIVE members only; Q7 a rejoined MANAGER's old pending invitations count again if it holds the stores again (U12 as written; 7-day expiry); remove carries no version; one PR; V14 `idx_merchant_members_merchant (merchant_id, id)` for the list. Not decided by a rule and stated instead: edit and remove ignore the merchant's status (Q35) and may grant a closed store.
  - Lock modes and order, guard misses and the busy mapping: §6 (*Global lock order*, *When a version guard misses*).
  - **Decided 2026-12-12:** `merchant_members.updated_by_user_id` records who made the last content change (a republish leaves it; never in the event); a transfer to the current OWNER answers 200 and writes nothing; removing a member deletes its `merchant_member_stores` rows (the current set only); stores logs security denials without a metric until a PR of its own adds actuator (decided 2026-12-23: not in PR B; **done**, management port 9048); republish returns `{published, nextCursor, busy}` and stops at a busy member so none is passed over.
  - `MEMBER_BUSY` is classified by SQL state in the member services only, and since PR B around the acting member's lock of a seller write (other failures keep their handling).
  - Member user ids also refuse an unpaired surrogate (order-service dead-letters it; oms-core's `UserId.isValid` accepts it: an oms-core gap to fix with the other oms-core security findings).
- The master list of PR A (all three slices together):
  - Domain: `MerchantMember`, the role and status types, `MerchantInvitation` (with the creator check of U12), exceptions.
  - Application:
    - `MerchantAccessPolicy` (U1, U2, U11, U12, U14 matrix);
    - `CreateMerchantService` (merchant + OWNER + event);
    - use cases: members, invitations, me, store list, assign-owner and transfer, republish;
    - `OutboxEventHelper.createMerchantMemberChanged`.
  - Persistence: V12 and V13.
  - Event: emits exactly the shape in the schema's `allOf` (an ACTIVE OWNER with `allStores: true` and no stores, an ACTIVE MANAGER or STAFF with `allStores: false`, a REMOVED member with its last role, `allStores: false` and no stores); a contract test with an ACTIVE OWNER, an ACTIVE MANAGER and a REMOVED old OWNER. When the schema's description changes ("Published by stores-service"), re-copy it byte-equal into order-service and inventory-service (`src/contractTest`).
  - REST: controllers; a `SecurityConfig` with v1 `optional` and internal `open`.
    - `authenticated-paths`: `/v1/store/me/**`, `/v1/store/merchants/*/members/**`, `/v1/store/merchants/*/invitations/**`, `/v1/store/invitations/**`, `/v1/store/admin/**`, and `GET /v1/store/merchants/*/stores`.
    - The member policy and the `platform-admin` role are enforced from PR A on.
    - Only the existing endpoints run in `optional` mode.
  - `StoreExceptionHandler`: 503 `MEMBER_BUSY` with `Retry-After`.
  - A new `integrationTest` suite (Testcontainers, as in `repos/inventory-service/build.gradle:99-131`).
- **PR B** (`feature/store-members-enforce`, branched from `develop` after PR A is merged)
  - v1 `enforce`, with the three anonymous GETs.
  - The acting user in every command; the policy checked first, with the acting row locked `FOR SHARE` on writes.
  - Product import is not transactional (stores `CLAUDE.md`): the acting row's `FOR SHARE` is taken as the first statement of its one `TransactionTemplate` step.
  - `ImportProductService` turns every `BusinessException` into a FAILED import with 200 (`ImportProductService.java:148-176`); `ForbiddenException` extends it, so the per-step membership re-check rethrows `ForbiddenException`, `MemberAccessNotFoundException` and `MemberBusyException` (not every `NotFoundException`: others stay a FAILED import). While the step holds it, an OWNER edit of that MANAGER, or a transfer, that waits longer than 2 s answers 503 `MEMBER_BUSY`; the step has its own deadline (30 s).
  - Registration requires a token.
  - `ownerId` optional.
  - A config test that the committed `application.yaml` is `enforce`.

**order-service**
- **PR A** (`feature/store-access-projection`): `coreVersion` 1.3.0; V6 and V7; message DTO, mapping, consumer, listener config; the DLT `NewTopic`; the non-retryable exceptions (mismatch, unknown role); the `StoreAccessRepository` port and JDBC adapter; the pool comment.
- **PR B** (`feature/store-staff-auth`):
  - starter and `SecurityConfig` (enforce / enforce: **decided 2026-12-13**, Q1, `/internal` ENFORCE instead of "open until 65", since order-service has no `/internal` endpoint and a future one should start closed; Q2 no anonymous paths; Q3 the management port without an address);
  - `StoreAccessGuard` in `StoreOrderQueryService`, `AcceptOrderService` and `RejectOrderService`; it reads `store_access` by `(user_id, merchant_id)` **without a row lock** (a `FOR SHARE` under staff polling would make the consumer's upsert time out);
  - `actorUserId` through `OrderTransition`, `INSERT_HISTORY` and `OrderDecisionTransactions.reject` (NULL for SYSTEM rows: `ck_order_transitions_actor_user`; a future customer cancel, Q-A, that records a customer subject must relax that CHECK);
  - `@CurrentUser` on the controller;
  - management port 9068;
  - OpenAPI bearer scheme.
  - **Decided 2026-12-13:** Q4 an OWNER listing a store id its merchant does not have → 200 empty (no stores table in order-service; the query is merchant-scoped); Q5 a tagless counter `order.access.denied` for guard refusals; Q6 a staff decision requires a non-null user in code (`AcceptOrderService`, `RejectOrderService`, `OrderDecisionTransactions.reject`) while the CHECK stays lenient for rolling deploys. Not decided by a rule and stated instead: the guard ignores the merchant's status (order-service has none; Q35).
- **PR C** (question 65, closed; built as `ServiceTokenClient`): a client-credentials interceptor on the `order-quote` client's clone only (`StoresOrderQuoteClient.java:65`).
  - The token is cached until 30 s before it expires.
  - A fetch has a 2 s timeout inside the quote budget and runs outside any transaction.

**inventory-service**
- **PR A** (`feature/store-access-projection`, **done**): the projection (table `merchant_member_access`) and the actor column; the pool comments; Actuator (health, metrics) on the management port 9058, moved here from later work because a copy that stops updating must be visible. PR B adds Spring Security and must then permit health and metrics on that port only, as stores-service does; it also adds the access query and writes `actor_user_id`.
- **PR B** (`feature/scoped-seller-access`, **done**). How it works: inventory-service `CLAUDE.md` → *Who may do what*.
  - scoped controllers and use cases (`findByIdAndMerchantIdAndStoreId`), `StockAccessGuard`, the actor on a manual adjust; movement pages ordered by time (V8), because the ids do not follow it;
  - `GET /v1/inventory/inventories/{id}` removed: a removal, BREAKING under sa-api-design rule 8 and covered by U7, with no caller (`architecture/generated/oms-web.md:9-11`); fix the Seller Centre row of `integration.md` → *Front-end consumers* in the same PR;
  - v1 `enforce`, with exactly one anonymous path: `GET /v1/inventory/inventories/products/*`. The two old seller paths needed a token and the membership until PR C (§3, decided 2026-12-24);
  - internal stays `open`.
- **PR C** (`feature/remove-old-stock-paths`, **done**):
  - after oms-web PR 2, the old adjust and stock-movements paths are removed; an adjust without a key is refused inside the use case too;
  - the idempotency key on the new adjust (BR-INV-12; it closed open question 84) shipped before it, in a PR of its own (`feature/stock-adjust-idempotency`, **done**);
  - **a go-live gate:** it had to ship before D1 (PlaceCheckout on) and before any shared deployment.
- **Step 14** (built 2026-12-24): internal `enforce` in stores-service and inventory-service, each naming the clients it accepts (`app.security.internal-clients`), after order-service PR C sends its token.

**oms-web**
- **PR 1**, three parts, each a branch from `develop`; stores-service PR B waits for all three.
  - **1a** (`feature/staff-sign-in`): **built.** How it works: oms-web `docs/architecture.md` §6.1.
  - **1b** (`feature/store-orders`): **built.** How it works: oms-web `docs/architecture.md` §6.2. Decided 2026-12-23: an open orders page keeps checking in a hidden tab, so it stays signed in for up to the realm's 10 h (`ssoSessionMaxLifespan`) instead of 30 idle minutes.
  - **1c** (`feature/members-invitations`): **built.** How it works: oms-web `docs/architecture.md` §6.3. It only hides what a role may not do: stores-service refuses it (PR B); for stock, inventory-service does (PR B).
- **PR 2** (`feature/inventory-scoped-paths` → `develop`): **built.** How it works: oms-web `docs/architecture.md` §6.4. Decided 2026-12-24: an unanswered change can only be sent again as it is; its key is lost with the page or the session, also from another tab.

### 11. Test strategy

**oms-core** (a Spring web context per configuration with MockMvc and `springSecurity()`; `WebApplicationContextRunner` for the no-Spring-Security check)
- enforce: 401 without a token.
- optional: 200 without a token, 401 with an invalid one, the user resolved with a valid one.
- An `authenticated-paths` entry: 401 without a token in **optional** mode.
- An anonymous GET is 200 in enforce mode, while POST on the same path and an unlisted GET are 401.
- A role path: 403 without `platform-admin`, 200 with it (`RealmRolesConverter`); 403, not 500, for a token with no `realm_access` claim.
- A wrong audience on each chain is rejected.
- The resolver without a principal gives 401, not 500.
- A `FilteredClassLoader` without Spring Security starts.
- Signing keys (served by a local HTTP server): Keycloak down after a load → 200; down with nothing loaded → every request 503, none 401; unknown key ids → every one 401 with at most one fetch per 30 s; a stalling server → requests end within about 3 s.
- `ErrorResponse` bodies carry `X-Request-Id`.
- `UserId` and the MDC format.

**Domain**
- Each U1, U2, U11, U12 and U13 rule, positive and negative.
- Reactivation; expiry and single use; transfer order (old OWNER REMOVED first, the new OWNER's store rows cleared, two snapshots).

**Use cases** (Mockito, negative assertions)
- A non-member: never `lockVisible`, never a transition, never an outbox row.
- Every policy violation: never an update, never an outbox row.
- A stale creator: 409, the invitation unchanged.
- Republish skip path: two misses → no outbox row.
- The deadline job passes a null user.

**SQL and integration tests**
- **stores-service** (new suite):
  - V12 and V13; the composite foreign keys; the partial OWNER index; `owner_id` NULL accepted;
  - a transfer where the new OWNER's id sorts below the old OWNER's;
  - republish against an edit, in both orders;
  - concurrent assign-owner;
  - concurrent accepts; two users with the same code;
  - an old-OWNER edit racing a transfer (M5): 404 or 403, nothing written;
  - a transfer racing an accept by the same user: 409, no 500;
  - an accept racing the OWNER shrinking the creator (U12);
  - a MANAGER grant racing an OWNER shrink;
  - a member-write lock timeout: 503 `MEMBER_BUSY`;
  - **`EndpointAccessMatrixIT`:**
    - MockMvc on the full context; it walks `RequestMappingHandlerMapping`;
    - every `/v1/store/merchants/{m}/**` handler answers 404 to a non-member's token and writes nothing, except the three anonymous GETs;
    - every handler also has an entry in an expected role table that mirrors §3, so a new handler without an entry fails the test.
- **order-service:**
  - `StoreAccessSqlIT`: versions, mismatch, remove then rejoin.
  - `FlywayMigrationIT`: V6, and V7 with its CHECK.
  - `StoreOrderTenancyIT`, extended: non-member, other store, removed member, OWNER; no history row and no outbox row in `WalSlot`.
  - `StoreOrderConcurrencyIT` with two users.
  - `AcceptDeadlineJobIT`: null user.
- **inventory-service:**
  - `MemberProjectionSqlIT`: versions, mismatch, rejoin.
  - `StockSqlIT` and `StockConcurrencyIT`, extended.
  - New paths with another store → 404, and no movement row.
- **Both consumers:** `KafkaErrorHandlingConfigTest`, extended. A mismatch or an unknown role → DLT at once. Database down → retried without limit.

**Controller slices**
- Existing `@WebMvcTest` classes import the service's `SecurityConfig` and use `jwt()`.
- New security slices: 401; wrong `iss` or `aud`; expired; no `sub`; 403 through each service's handler (not 500); the real anonymous lists, with inventory's 401 neighbour being a new scoped path without a token.
- stores-service PR A slice: each new path is 401 without a token in optional mode.
- The management-port matcher is tested with a MockMvc `RequestPostProcessor` that sets the local port (`sa-testing-strategy` rule 8). `CoreProfileConfigTest` asserts `management.server.port`.
- Manual check: curl 9068 and 8068.

**Contract:** byte-equal schema copies in order-service and inventory-service `src/contractTest`; stores-service validates with `networknt`.

**Gateway and auth-service (ADR 0009):** BlockHound installed in the gateway's tests (a blocking call on a Netty thread fails them; Gradle test `jvmArgs` `-XX:+AllowRedefinitionToAddDeleteMethods`; any `allowBlockingCallsInside` entry is named and justified in the gateway's `CLAUDE.md`); a downstream service receives no `Forwarded` or `X-Forwarded-*` header; `XSRF-TOKEN` is `Secure` outside local; a chunked body over a route's limit → 413 and the downstream stub gets no complete request; two clients behind the trusted proxy with different `X-Forwarded-For` get separate BR-USR-10 counters; every gateway log line of a request carries its `requestId` (and `userId` once known) across Reactor threads; the `gateway` actuator endpoint answers 404; token relay; no token on the anonymous routes; CSRF on every POST including sign-in; `/internal` denied; client headers stripped; `/v1/**` with a failed session → 401 `ErrorResponse`, never a 302; a new session id at sign-in and after a password change, one `OMS_SESSION` cookie; Redis timeouts: a stalled-Redis stub → 503 within 0.5 s, and a proxy delaying each command by 150 ms → the 401 for a correct and for a wrong password both at the floor ± 50 ms (R24); limits: a CSRF-refused request is not counted, a 409 HANDLE_TAKEN is, the clock-window boundary, Redis down → 503 with auth-service never called, an invalid address → 503; no service token held → 503 (R12); a refreshed `userId` that differs (R14); a failed decrypt (R21); the outbound timeouts (R25); 401 UNAUTHENTICATED and 403 FORBIDDEN from auth-service → 503 with the session kept; one test per race (two refreshes, logout vs refresh, password change vs an in-flight request, double submit; with rotation: the lease expiring mid-flight, waiters holding an expired token, a crash after rotation, sign-out with a rotated-out token, a refused refresh whose compare fails because another instance stored a newer token); every change-password outcome; the limits and a spoofed `X-Forwarded-For`; no secret in any Redis key; log-capture tests with everything at DEBUG: no password, token, secret, `Authorization` value, or IP outside the audit logger; credential failures give one body and one timing floor; Testcontainers Keycloak 26.8.2 for the Keycloak behaviour relied on.

**oms-web:** 1a: its `docs/architecture.md` §8. 1b: the same §8. 1c: the same §8.

**Not automated** (smoke list):
- the gateway in front of the real stores-, inventory- and order-service with a staff session (its tests use stubs): **done** (accept, reject and the deadline with step 8, 1b) for stores- and inventory-service (reads and writes), order-service (the list, accept, reject, the deadline; an unknown order → 404), a non-member (404), a token refresh, a password change and sign out everywhere. Repeat when the relay or a service's token check changes;
- Keycloak discovery, and key rotation done with the rule in §6 (no 401);
- the sign-in, sign-up, change-password and sign-out round trips through Vite on OMS's own pages (ADR 0009): one `OMS_SESSION` cookie with the gateway's own name (cookies ignore ports on `localhost`), a new session id after sign-in, `Secure` outside local, the XSRF header on every POST;
- getting an `oms-admin` token;
- compaction (`kafka-configs --describe --entity-type topics --entity-name MerchantMemberChanged` shows `cleanup.policy=compact`);
- the Debezium route ("Verify postgres-cdc");
- the listener container settings.

### 12. Rollout order

1. Workspace docs PR: ADR 0008, the schema, `integration.md`, `domain-map.md`, `business-rules.md`. **Done.**
2. development: Keycloak (with the `oms-admin` client) and the topic. **Done.**
3. oms-core 1.3.0, which the user merges. An rc first is optional. **Done.**
4. order-service PR A: the consumer, ahead of any producer. **Done.**
5. stores-service PR A: the producer, in three slices (§10): A1 (OWNER, admin, the event), A2 (invitations), A3 (member edit). The new paths need a token, and the policy and admin role are enforced; the existing endpoints are `optional` and internal is `open`.
6. order-service PR B, enforce / enforce. **This closes open question 72.**
7. Staff sign-in (ADR 0009): 7a the workspace docs; 7b development (the realm); 7c auth-service; 7d: the 7d workspace docs; development `feat/gateway-realm` (then a `keycloak_data` reset and the smoke checks); the auth-service test PR (K4 green before gateway PR 2a) and its bulkhead PR; the oms-gateway skeleton (the user pushes it), PR 1, PR 2a, PR 2b. oms-web PR 1 (step 8) may start coding once the 7d docs fix the contract and merges after gateway PR 2b and the Vite smoke; it uses `redirect: 'manual'`, reads `code` and `Retry-After`, sends the CSRF header from `client.ts` only (never on the S3 upload) and tells a 503 on import by its code.
8. oms-web PR 1: 1a sign-in, sign-up, change password, the member's merchants and stores (**done**); 1b orders (**done**); 1c invitations and members (**done**).
9. stores-service PR B, enforce. BREAKING; ships after oms-web PR 1 (1a, 1b and 1c). **Done.**
10. inventory-service PR A. **Done.**
11. inventory-service PR B. Only after PR A's consumer has caught up: lag 0 and no record of group `inventory-merchant-member-changed` in `MerchantMemberChanged.DLT`, and its ACTIVE rows equal the ACTIVE members of stores-service by member id and version (offsets can be committed without rows). **Done.**
12. oms-web PR 2. **Done.**
13. inventory-service PR C, required before D1 and before any shared deployment. It runs only next to an oms-web that has PR 2. **Done.**
14. Question 65 (closed): each caller sends a client token first, then each callee switches internal to `enforce`.

Flags: `oms.security.v1-mode` and `oms.security.internal-mode` (startup WARN when not `enforce`, plus a config test), and `app.kafka.merchant-members.enabled`.

### 13. Risks and open questions

**Risks**
- Revocation is eventual: the projection lag.
- A lost event is repaired only by compaction plus republish.
- The gateway and auth-service are single points of failure.
- The password grant (ADR 0009) is removed in OAuth 2.1; Keycloak 26 supports it, and each Keycloak upgrade must be checked for it.
- The password passes through the gateway and auth-service: their log tests are release blockers.
- An IdP outage rejects waiting orders (U9) and, after D1, checkouts.
- Merchants registered anonymously before stores PR B have no OWNER (local data).
- `coreVersion` jumps: inventory 1.0.0 → 1.3.0 and stores 1.1.0 → 1.3.0 (`gradle.properties:3`).

**Open questions this depends on**
- **34:** rewritten in step 1. Anonymous storefront reads remain until BR-USR-05 (U8), and the inventory read still returns exact counts and `merchantId` (a BR-CAT-04 gap).
- **58:** extended in step 1. The customer side: one login for both is decided (BR-USR-14); mapping `sub` to `CustomerId` is not designed here. This work guarantees that `UserId` is the IdP subject.
- **31:** drop `ownerId`.
- **33:** rewritten in step 1; the per-user registration limit stays open there.
- **57:** rewrite "auth does not exist yet"; upload URLs now need a MANAGER or OWNER.
- **52:** closed by inventory PR C: the paged movements path (PR B) is the only one.
- **65:** closed by step 14.
- **6:** narrowed by inventory PR B to the storefront read; the rest is question 34.
- **17 and 70:** the alerts in §9.
- **32 and 35:** unchanged.

**New open questions:** 75 (step 1; extended for ADR 0009), 77 (forgot password) and 78 (log backend with retention), both 2026-12-15; 84 (idempotent stock adjust), 2026-12-24, closed by inventory PR C.

**Doc drift found:**
- The Seller Centre row of `integration.md` → *Front-end consumers* lists `GET {inventoryId}`, which oms-web never calls.
- order-service `application.yaml:74-75` leaves identity out of the D1 gates (ADR 0007 already includes it).

### 14. Docs to update

**Done in step 1:** `business-rules.md` (BR-MER-06..10, BR-USR-03/06/07, the BR-ORD-06/08 notes, the decided rows), ADR 0008,
the schema, the planned `integration.md` row, `vision.md`, ADR 0007's D1 gate, ADR 0003, the two skill lines below and
open questions 33, 34, 58, 65 (closed by step 14), 72 (closed by order PR B) and 75.

**Other workspace docs**
- New flow: `flows/store-staff-access.md`.
- `domain-map.md`.
- `integration.md`:
  - the order-service REST section and the Seller Centre and shopper rows of *Front-end consumers* (the shopper row must keep the U8 anonymous reads);
  - the event row moves from Planned to built;
  - Front-end consumers rows for `/v1/order`, `/auth` and the new inventory paths.
- `flows/checkout-placement.md:34-35`.
- `system-overview.md:85`.
- `vision.md`: the roadmap.
- `glossary.md` (handle: done with ADR 0009).
- `delivery.md`: the new oms-gateway and auth-service repos, their branches and CI (no `core-pin` for the gateway).
- `CLAUDE.md`: `oms-gateway` and `auth-service` rows (with ports); the edge exception to system rule 3 stays in ADR 0009 and `sa-ddd-hexagonal` (the file's size budget).
- `integration.md` → *Synchronous calls between services*: gateway → auth-service; the `/auth/**` Front-end consumers row; `domain-map.md`: auth-service owns no data, Keycloak owns the users. Added by the PR that builds each (7c, 7d, 8).
- An owning expert agent for oms-gateway and auth-service (`identity-expert`), with the first auth-service PR.
- `repos.txt`: auth-service too.
- Facts extraction for oms-gateway and auth-service (`scripts/extract_facts.py:272` finds every `@SpringBootApplication`; check the generated file).

**Skills and agents** (level 1, `docs-reviewer`)
- `sa-multitenancy-security`: its `current-state.md`.
- `sa-api-design`: user-scoped `/me/…` paths; its `current-state.md`.
- `platform-expert` description.

**Open questions and ADRs**
- `open-questions.md`:
  - 72: deleted with order PR B (closed), and `integration.md`'s order-service REST section rewritten in the same PR;
  - rewrite 31, 6 and 57;
  - 52: deleted with inventory PR C (closed); 65: deleted with step 14 (closed).

**Service repos**
- Each service's `CLAUDE.md`.
- oms-core `CLAUDE.md` package table.
- oms-web `docs/architecture.md` (`:134, 146-150, 231, 234`).

**Routing**

| Repo | Branch | PR base |
|---|---|---|
| stores-service | `feature/store-members`, then `feature/store-members-enforce` | `develop` |
| order-service | `feature/store-access-projection`, `feature/store-staff-auth`, then a PR C branch | `develop` |
| inventory-service | PR A, B and C branches (`feature/…`) | `develop` |
| oms-web | `feature/staff-sign-in`, `feature/store-orders`, `feature/members-invitations`, then `feature/inventory-scoped-paths` | `develop` |
| oms-core | `feat/security-support` | `master` (the user merges) |
| development | `feat/identity`, then `feat/auth-clients` (ADR 0009), then `feat/gateway-realm` (7d) | `master` |
| oms-workspace | `docs/…` per step | `master` |
| oms-gateway | new repo; `feature/edge-routes`, `feature/session-relay`, `feature/account-actions` | `develop` |
| auth-service | new repo; 7d: `feature/realm-rotation-tests`, `feature/sign-in-bulkhead` | `develop` |

### 15. Review

Level 2 with `plan-reviewer`: 5 rounds, last verdict APPROVE. The edits after round 5 and U15 were not re-reviewed; each step's `/ship` plan review covers its detail. The ADR 0009 redesign of steps 7–8 (2026-12-15): `oms-architect` analysis with `plan-reviewer`, 3 rounds, each APPROVE WITH CHANGES; round 3 left 7 Must fix whose fixes the user accepted unreviewed, re-checked in each repo's `/ship` plan review.

**Key files**
- `repos/order-service/src/main/java/com/dotran/oms/order/infrastructure/rest/api/StoreOrderController.java`
- `repos/order-service/src/main/java/com/dotran/oms/order/application/service/order/AcceptOrderService.java`
- `repos/order-service/src/main/java/com/dotran/oms/order/infrastructure/config/KafkaErrorHandlingConfig.java`
- `repos/order-service/src/main/resources/db/migration/V3__orders.sql`
- `repos/oms-core/src/main/java/com/dotran/oms/core/rest/GlobalExceptionHandler.java`
- `repos/oms-core/src/main/java/com/dotran/oms/core/mapper/IdMapper.java`
- `repos/stores-service/src/main/java/com/dotran/oms/store/infrastructure/rest/dto/request/CreateStoreRequest.java`
- `repos/stores-service/src/main/java/com/dotran/oms/store/infrastructure/rest/mapper/StoreRestMapper.java`
- `repos/stores-service/src/main/java/com/dotran/oms/store/infrastructure/persistence/entity/StoreEntity.java`
- `repos/stores-service/src/main/java/com/dotran/oms/store/infrastructure/rest/exception/StoreExceptionHandler.java`
- `repos/inventory-service/src/main/java/com/dotran/oms/inventory/infrastructure/rest/api/InventoryController.java`
- `repos/development/docker/kafka/create-topics.sh`
- `repos/oms-web/vite.config.ts`
- `architecture/generated/stores-service.md`
- `architecture/business-rules.md`

---

