# ADR 0009 — Staff sign-in through an OMS form and auth-service

Status: Accepted (2026-12-15). Built: 7a, 7b, 7c (auth-service), and of 7d (oms-gateway) everything but sign-up,
change password and sign out everywhere; the rest of the rollout is below. Partly supersedes ADR 0008's *Browser sessions*
section (its sign-in, T2 in `plans/store-staff-auth.md`) and amends its T9. Everything else in ADR 0008 stands: Keycloak as the
identity provider, tokens carrying only the user, membership owned by stores-service and projected by event, the
status codes. Rules: BR-USR-07..13, BR-MER-06, BR-MER-07, BR-MER-10.

## Context
ADR 0008 planned staff sign-in on Keycloak's own pages: oms-gateway redirected the browser to Keycloak (OIDC
authorization code) and back. The product wants the sign-in, sign-up and account screens to be OMS's own, with
Keycloak never visible to the client, and a service that owns the business side of accounts (change password, later
forgot password and one-time codes).

Alternatives considered:
- **A. Keycloak's pages behind our domain, with an OMS theme** (ADR 0008 as planned): standard OIDC, the password never
  passes through our code; the screens are a Keycloak theme, not React.
- **B. A + an account service** for business account features, Keycloak still showing the password screens:
  recommended at the time; rejected by the product decision for C.
- **C. OMS's own form; a service sends the credentials to Keycloak (resource owner password grant).** Chosen
  (2026-12-15).

## Decision
**Components.**
- **oms-web** shows its own sign-in, sign-up and change-password pages under `/seller/…`. The browser talks only to
  **oms-gateway**, on the same origin, under `/auth/**` and `/v1/**`.
- **oms-gateway** (Spring Cloud Gateway on WebFlux, on a supported Spring Boot and Spring Cloud line from its first commit, no database, no oms-core; see *Gateway technology*) stays the only edge and the only owner of the session:
  a Redis session behind an httpOnly, SameSite=Lax cookie (`OMS_SESSION`, `Secure` outside local), CSRF by cookie to
  header (also on the login and sign-up POSTs) plus an Origin allow-list. It keeps the access and refresh tokens in Redis
  (AES-GCM, separate from the session) and relays the access token on `/v1/**`, except on the anonymous storefront
  reads. Tokens never reach the browser. Keycloak rotates refresh tokens (`revokeRefreshToken`, no reuse): each refresh
  answers a new refresh token and the old one stops working. Reusing a rotated-out refresh token is refused and kills that sign-in's whole refresh
  chain, so a copied refresh token and the real session cannot both keep going: once either uses a token the other has
  already rotated, neither can refresh again (the user signs in again; access tokens already issued last until they
  expire). On a refused refresh the gateway ends that Keycloak session through auth-service's sign-out with the refused
  token, whether reused or the newest: Keycloak answers 204 and ends the user session, which the dead chain alone leaves
  open for up to its idle timeout. The gateway runs at most one refresh per session
  at a time, across its instances, and a refresh lost between Keycloak and the gateway signs the user out. API routes answer a missing or ended session with 401, never a redirect; the
  gateway never routes `/internal/**`, `/actuator/**` or `/v1/*/admin/**` (ADR 0008 named `/v1/store/admin/**`; this widens it to every service). It is an edge
  component: no domain model and no business data, so it is exempt from system rule 3's domain and application layers;
  it enforces edge policies only (session, CSRF, the per-address limits of BR-USR-10, the BR-USR-12 audit), and any
  other rule belongs to a context.
- **auth-service** (new, internal only, oms-core, hexagonal, no database; a Redis counter of its own for the
  per-(handle, address) limit, its Redis user and ACL outside local in open question 75) is the only component that talks to Keycloak:
  the password grant on client `oms-auth`, refresh and logout, and the admin API on client `oms-auth-admin` for the staff and platform-admin check after a
  sign-in (BR-USR-13), sign-up, change password and signing out every session. It answers only the gateway (`/internal/v1/auth/**`, a
  client-credentials token with audience `oms-auth-internal` and `azp` = `oms-gateway`, the latter checked by an
  authorization rule of its own: 403 for any other client). The `userId` of every account
  action comes from the gateway session, never from the browser.

**Gateway technology** (decided 2026-12-22). oms-gateway is reactive: Spring Cloud Gateway on WebFlux (Netty), starting
on Spring Boot 4.2 and Spring Cloud 2026.0 with Java 21, and moving to each newer supported line. Only the gateway uses
this line: it shares no build with oms-core or the services, which stay on their own line until their upgrade (open
question 75). Compared:
- **Spring Cloud Gateway on Spring MVC with virtual threads.** Simpler blocking code, the style of the other
  services, and a slow service holds no platform thread either. Not chosen: the proxied routes need their own timeouts
  (20 s, 70 s for the import); the WebFlux variant documents a per-route `response-timeout`, and we did not rely on
  the MVC variant having it (a 2024 report said it was not built there). The `/auth/**` handlers call
  auth-service through their own client either way.
- **Plain WebFlux with our own proxy.** One framework fewer to patch, but the proxy (hop-by-hop headers, `Host`,
  `Content-Length` with `Transfer-Encoding`, streaming, cancel on disconnect, 503/504 mapping) would be our own security
  code at the internet edge.
- **Plain Spring MVC on Tomcat's platform threads.** Under load (a hung service's request rate × its timeout reaching
  the pool, e.g. 10 per second × 20 s = Tomcat's default 200 threads) one hung service holds every worker thread and
  stops all routes, unless each route gets its own bulkhead.

Costs accepted with the reactive model, each with its check: no blocking call on a Netty thread (BlockHound in the
tests; log appenders asynchronous); `requestId` and `userId` carried through Reactor's context into every log line (Micrometer context
propagation, pinned by a test). Spring Cloud Gateway's own risks are closed by configuration: its actuator `gateway`
endpoint is off and the management port is never exposed; routes are fixed in configuration, none defined at run time;
its `Forwarded` and `X-Forwarded-*` headers are off (no service reads them).

**Keycloak clients.** `oms-auth`: confidential, direct grant only, audience `oms-api`, scope `basic` (tokens carry no
name or email). `oms-auth-admin`: service account only, with fine-grained admin permissions on the members of the `staff` group
only (no admin role; see *Consequences*). `oms-gateway`: service account only, audience
`oms-auth-internal` only (its `oms-api` audience is removed, or its token would pass `/v1` as a user). `oms-admin` (T9)
is unchanged (public, PKCE, used directly inside the network, so every admin action records the admin's `sub`): platform admins keep signing in on Keycloak's own page and are refused on the OMS form (BR-USR-13).
Resource servers need no change: same issuer, audience `oms-api`, `sub` = `UserId`.

**Accounts and passwords** (business rules BR-USR-08..13): open self sign-up with a free handle, no email collected;
password policy in Keycloak, with a list of common passwords; sign-in limits per IP and per (handle, IP) with a temporary Keycloak lockout as the
backstop; a password change signs out every other session; forgot password later (an admin reset meanwhile); a one-time
code for OWNERs later; the client IP of failed account actions in an audit log for 30 days.

**Security controls for the password grant** (the ones this choice makes ours):
- One answer and one timing floor for every credential failure, so a sign-in never tells whether an account exists
  (sign-up does tell when a handle is taken: accepted, and limited per address); the reason class goes to a WARN line,
  never the handle. Every answer oms-gateway gives a sign-in after the password was sent is a 200 with a session or the same
  401, padded to the same time, also when the gateway itself fails to store the session.
- Capacity: each auth-service instance runs at most 100 sign-ins at a time (a bulkhead taken before anything that depends on the
  handle or password); beyond that it answers 503 at once, so a flood of guesses within the per-address limits cannot
  take the threads that refresh and sign-out need. Sign-up and change password have no such cap (accepted
  2026-12-22): sign-up is limited per address at the gateway and change password needs a signed-in user; each gets
  its own cap if `tomcat.threads.busy` nears the maximum. The gateway's per-address limits fail closed when Redis is
  down.
- The password never in a log line, `toString`, exception message or metric: oms-core's request logging is off in
  auth-service, every DTO holding a secret redacts `toString`, Spring's codec and handler loggers are pinned at INFO in
  both services, no Bean Validation on password fields (the rejected value would be logged).
- A new session id at sign-in and after a password change; CSRF on the sign-in itself.
- The client IP for the limits comes only from the trusted proxy hops, never from a client header.
- A password change that cannot tell whether the new password was set signs the user out (`PASSWORD_CHANGE_UNKNOWN`).

## Rollout
Replaces steps 7 and 8 of ADR 0008; steps 1–6 are built, steps 9–11 are unchanged.
- 7a. Workspace: this ADR, the business rules, the plan.
- 7b. development: the realm (clients, brute force, password policy, user profile, session idle) and its smoke checks.
- 7c. auth-service: sign-in, refresh, sign-out; then sign-up, change password, sign-out everywhere.
- 7d. oms-gateway: routes, header hygiene, path guard, errors; then the session, CSRF, token store and relay, the auth
  endpoints. With it, in development's realm: refresh-token rotation and the common-password list, and the matching
  auth-service tests and sign-in bulkhead, before the gateway ships.
- 8. oms-web: the sign-in, sign-up and change-password pages, the CSRF header, 401 handling, the membership picker, the
  staff orders page.

## Consequences
- The password passes through oms-gateway and auth-service, so their logging is part of the security boundary; the
  log-capture tests in both services are release blockers.
- The resource owner password grant is removed in OAuth 2.1. Keycloak 26 still supports it; a Keycloak upgrade must be
  checked for it. Two-step sign-in, lockout and reset email are wired by us instead of coming with Keycloak's pages.
- Users must learn that the OMS form is where their password goes, which a look-alike page could copy (phishing).
- auth-service is a new single point of failure for sign-in, refresh and account actions; with Keycloak and the gateway
  it must run highly available outside local (open question 75). Relayed tokens keep working until they expire.
- auth-service's admin right is narrowed by fine-grained admin permissions to the members of a `staff` group (no admin
  role): it can never read or change a platform admin or a service account, grant a role or impersonate. Within
  `staff` it manages everything (credentials, required actions, enable/disable). A platform admin must never be put in
  `staff`.
