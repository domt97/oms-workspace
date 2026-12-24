# ADR 0008 — Store staff identity and access: OIDC through a gateway, membership owned by stores-service

Status: Accepted (2026-11-29); its browser sign-in is superseded by ADR 0009 (2026-12-15). Built (rollout below). Rules: BR-MER-06..10, BR-USR-03, BR-USR-06,
BR-USR-07, BR-ORD-06, BR-ORD-08. Open questions it closed: 72, 65, 6, 52 (33 keeps its rate-limit and Q37 parts).

## Context
No service authenticates anyone. The seller endpoints of stores-service, inventory-service and order-service trust the
merchant and store ids in the path (or in the body), merchant self-registration is public, and `/internal/**` takes no
service credentials. oms-web's Seller Centre has no sign-in: the merchant id stands in for the session. Anyone who
knows a merchant, store and order id can list, accept or reject that store's orders (was open question 72).

The fix has to answer three questions together, or one hole just moves to the next: who a user is (sign-in), who may act
for which merchant and store (membership), and how every service checks that on every call.

Alternatives considered:
- **Merchant and store claims in the token** (set by the IdP from stores-service data): every change of a member's stores
  waits for a new token, and the IdP must read stores-service data. Rejected: stale for up to a token lifetime and ties
  authorization to one IdP.
- **A synchronous membership check against stores-service on each call:** simplest to keep fresh, but if stores-service
  is down, staff cannot accept an order inside its 5-minute window (BR-ORD-08). Rejected.
- **AWS Cognito as the identity provider:** nothing to run ourselves. Rejected: neither our pinned community
  LocalStack image nor its free Hobby plan has Cognito (paid plans only), so local sign-in would differ from
  production; password hashes cannot be exported, so leaving later forces password resets; it is priced per monthly
  active user. Keycloak's cost is running it highly available ourselves (open question 75).
- **Tokens in the browser** (SPA holding access tokens): exposes tokens to JavaScript. oms-web's own architecture already
  prefers an httpOnly session cookie through a gateway. Rejected.

## Decision
**Identity.**
- OIDC with Keycloak, locally and in production (the local AWS emulator has no Cognito).
- Every service is an OAuth2 resource server. Each security chain validates `iss`, `exp` and its own audience: `oms-api`
  on `/v1/**`, `oms-internal` on `/internal/**`. Only `sub` identifies the user, typed as `UserId` (oms-core,
  `BaseId<String>`, 1–255 characters); no merchant, store or role claims. The one exception is the realm role
  `platform-admin`, required on `/v1/store/admin/**` in the filter chain.
- Status codes: no or invalid token → 401; not a member, another merchant or a store the member does not hold → 404,
  nothing written; a member whose role is too low → 403. They change in place, without a `/v2` (approved exception to
  `sa-api-design` rule 8: no caller of the order endpoints, and oms-web moves first).

**Browser sessions: `oms-gateway`.** *Partly superseded by ADR 0009 (2026-12-15): staff sign in on OMS's own form, and the gateway calls a new auth-service, the only caller of Keycloak, instead of signing in with `oauth2Login`. Still standing: the session in Redis behind an httpOnly cookie, CSRF, the relayed token, the 401 that is never a redirect, the paths never routed, and `oms-admin` (except that `oms-gateway` now has a service account to call auth-service).*
- A new edge service (Spring Cloud Gateway, no database) signs the user in (`oauth2Login`, under `/auth/**`), keeps the
  session in Redis behind an httpOnly, SameSite=Lax cookie, enforces CSRF (cookie to header) and relays the access token
  to the services (`TokenRelay`). JavaScript never sees a token.
- API routes answer a missing or expired session with 401, never a redirect. The gateway never routes `/internal/**`,
  `/actuator/**` or `/v1/store/admin/**`.
- Platform admins are people: a public client `oms-admin` (PKCE, audience `oms-api`) is used directly inside the
  network, so every admin action records the admin's `sub`. Service accounts are off on `oms-gateway` and `oms-admin`.

**Membership: owned by stores-service, projected by event.**
- stores-service owns `MerchantMember` (merchant, user, role OWNER/MANAGER/STAFF, stores, ACTIVE/REMOVED, version) and
  invitations, with the rules in BR-MER-07..10 and BR-USR-06.
- Every change writes a snapshot event `MerchantMemberChanged` (key `memberId`, strictly increasing `version`) through
  the stores outbox, on a compacted topic, so a projection can always be rebuilt from it; an admin republish repairs a
  lost event. Contract: `contracts/events/MerchantMemberChanged.schema.json`.
- order-service and inventory-service keep a local projection and check it in every store-scoped use case, inside the
  existing transaction and before any row lock. A removed member loses access when the projection applies the event
  (seconds); the 5-minute token lifetime matters only for an account disabled at the IdP. A new member is refused (404)
  until the projection has the grant: the system fails closed.

**Shared code.** oms-core ships plain classes only (no beans, no auto-configuration): `UserId`, a 403 exception mapped
by `GlobalExceptionHandler`, a 401 exception for a missing user inside a request, the security chain helper with
per-chain modes (`enforce`, and `optional`/`open` only for the
rollout), a realm-roles converter and the MDC key `userId`. Spring Security stays `compileOnly`; each service owns its
`SecurityConfig`. `userId` is logged (the IdP subject, never email, name or phone) and is never propagated to other
services (ADR 0004).

**Service-to-service.** `/internal/**` requires a client-credentials token with audience `oms-internal`; order-service
sends one to stores-service's order-quote. Each callee also
names the clients it accepts (the token's `azp`; 403 for another one), with a rule of its own per service rather than in
oms-core: stores-service `order-service` and `ops`, inventory-service `ops`, auth-service `oms-gateway` (2026-12-24).

**Unchanged.** Store detail, product search and product detail, and inventory's product availability stay anonymous
until the public catalog has its own rules (BR-USR-05). The store-access check does not look at merchant status:
placement already rejects a suspended merchant (BR-MER-05), and what a suspended merchant's members may do is Q35 (open
question 32). BR-ORD-08 keeps no grace period: an IdP outage longer than the window rejects waiting orders, as after any outage.

## Rollout
Every step below is built. The working plan (role matrix, race and failure tables, files per repo) was deleted when the
last step shipped; code comments and the repos' `CLAUDE.md` that cite "the master plan", "plan 7d" or a label mean its
[last version](https://github.com/domt97/oms-workspace/blob/c476fb9/architecture/plans/store-staff-auth.md).
The plan numbered its steps 1–14: its 10–13 are step 10 here, its 14 is step 11.
The current flow: `architecture/flows/store-staff-access.md`. Where the labels live now:

| Label | Subject | Recorded in |
|---|---|---|
| U1 (a–j), U11 | who joins, who handles whom, members without stores | BR-MER-06, BR-MER-07, BR-MER-08, BR-MER-09 |
| U2, U14, U15 | what each role may do; who sees the member and invitation lists | BR-USR-06 |
| U3, U12, U13 | limits; an invitation is checked again when it is accepted; the code is a bearer code | BR-MER-10, BR-MER-07 |
| U4, U5, U7, U9 | Keycloak; revocation lag; status codes changed in place; no grace for an IdP outage | this ADR |
| U6 | the user id in logs and on order decisions | BR-USR-07 |
| U8 | the storefront's anonymous reads stay | this ADR (*Unchanged*), open question 34 |
| U10 | an OWNER transfer removes the old OWNER | BR-MER-08 |
| T1–T9 | the technical decisions (T2 replaced and T9 amended by ADR 0009) | this ADR, ADR 0009 |
| M5, C-L…, D-A…, D-B…, and Q1–Q7 of the member work | member locks, edits and invitations in stores-service | stores-service `CLAUDE.md` (*Members and access*, *Pitfalls*) |
| R1–R25 | the refinements of oms-gateway | its code and `CLAUDE.md`; the list itself only in the last version of the plan |

1. Workspace: this ADR, the event contract and its planned row in `integration.md`, the business rules, the D1 gate in
   ADR 0007.
2. development: Keycloak (realm export with the `oms-gateway`, `oms-admin`, `order-service` and `ops` clients) and the
   compacted `MerchantMemberChanged` topic.
3. oms-core 1.3.0 (the user merges the release).
4. order-service: the projection and its consumer, before any producer.
5. stores-service: members, invitations and the event. The new endpoints require a token and their policy from the
   start; the existing endpoints run in `optional` mode, internal in `open`.
6. order-service: enforce on the store-order endpoints (closes open question 72).
7. oms-gateway — replaced by ADR 0009's steps 7a–7d (the realm, auth-service, oms-gateway).
8. oms-web: sign-in through the gateway (on OMS's own form, ADR 0009), a membership picker, the staff orders page.
9. stores-service: enforce on every seller endpoint; registration requires a signed-in user (BREAKING for oms-web, which
   moved in step 8).
10. inventory-service: projection, then merchant-scoped seller paths; oms-web moves to them; then the old paths go
    (closes open questions 6 and 52; required before `PlaceCheckout` is switched on (D1) and before any shared
    deployment).
11. Each caller of `/internal/**` sends a client token, then each callee enforces it (closes open question 65).

## Consequences
- Revocation is eventual: it waits for the projection lag. A stuck consumer keeps a removed member's access; the alert on
  consumer lag and on the member DLT is the guard (open question 70).
- The gateway and the IdP (and, with ADR 0009, auth-service) are new single points of failure for every signed-in user;
  they must run highly available outside local.
- Every seller call adds a token check and one indexed lookup in the projection.
- Local development needs Keycloak and Redis running.
- During the rollout, inventory's old adjust and stock-movements endpoints stayed until oms-web had moved, from inventory's
  access check on with the token and the membership like the new ones; they are gone since step 10. Merchants registered before step 9 have no OWNER until the platform admin assigns one (local data only).
