# Plan: auth-service step 7c part 2 — sign-up, change password, sign out everywhere

**Status (2026-12-20):** plan approved (review level 2, two rounds); **D1–D5 confirmed by the user 2026-12-19 (all as
recommended)**; D4 refines BR-USR-09 (recorded in `business-rules.md`). Part 1 is merged on auth-service `develop`
(#1, #2); **PR 2a (sign-up, sign out everywhere) is merged (#4)**, built as below (the 403 rule already applied); the
controller's 400s (a missing or invalid address header, a malformed body) are not audited: there is no address. Next: PR 2b, change password. Sources: ADR
0009; BR-USR-07..12 (all 🟢); plan `store-staff-auth.md` §3 *Gateway* (browser contract), §6 (budgets), §10 7c (design)
and 7d (gateway session handling); the realm and `smoke.sh` of `development`. Delete this file when part 2 ships.

## 0. Keycloak facts relied on
Proven by `development` `docker/keycloak/smoke.sh` (Keycloak 26.8.2, the 7b `staff`-group permission):
- `oms-auth-admin` creates a user with `groups: ["/staff"]` and a password credential: 201, id in `Location` (A9);
  without a group: 403; a create body's realm or client roles are not given (A10).
- An existing handle: 409; `platform.admin`'s handle: 409 (A8; pinned by `AccountActionsIT`). A 403 to a create can
  therefore only mean a broken `staff` permission (the body is fixed): a misconfiguration, never HANDLE_TAKEN.
- A password the policy refuses: 400 and **no user left** (A6): no "create without a credential" fallback is needed.
- `PUT users/{id}/reset-password` (`temporary: false`): 204; policy or history (last 3 including the current) refused: 400 (A7).
- `POST users/{id}/logout`: 204 (A9). Reading or resetting `platform.admin`: 403 (A10).

**Proven by the new integration tests, not by smoke** (they run against the same realm): that `POST users/{id}/logout`
ends every session (session count via the master admin), that it is 403 or 404 for a platform admin, the 400 body shape of a
policy refusal, and the status for `platform.admin`'s handle.

## 1. Contract (`/internal/v1/auth`, oms-gateway only, as today: 401/403/415/413, JSON, `no-store`)

| Method | Path | Request | Answers |
|--------|------|---------|---------|
| POST | `users` (sign-up) | `{username, password}` + `X-Oms-Client-Ip` | 201 `{userId}`; 400 VALIDATION; 409 HANDLE_TAKEN; 422 PASSWORD_POLICY; 503 AUTH_UNAVAILABLE + Retry-After |
| POST | `users/{userId}/password` | `{currentPassword, newPassword}` + `X-Oms-Client-Ip` | 200 `{outcome: CHANGED, otherSessionsSignedOut, accessToken, accessExpiresIn, refreshToken, refreshExpiresIn}`; 200 `{outcome: CHANGED_SIGNED_OUT, otherSessionsSignedOut}`; 400 VALIDATION; 401 SESSION_ENDED (the user is no longer staff: drop the session); 422 CURRENT_PASSWORD_INVALID; 422 PASSWORD_POLICY; 429 RATE_LIMITED + Retry-After; 503 AUTH_UNAVAILABLE + Retry-After (nothing changed); 503 PASSWORD_CHANGE_UNKNOWN (the reset was sent; whether it applied is unknown) |
| POST | `users/{userId}/sessions/sign-out` | `{}` (JSON, like every POST here) | 204; 503 AUTH_UNAVAILABLE + Retry-After |

**D1 (confirmed 2026-12-19): the error code says "changed or not", not an `outcome` field on errors** (§3 line 260 said "every
answer carries `outcome`"). Errors stay oms-core's `ErrorResponse`. The gateway reads change-password answers through
an **allow-list** of (status, parsed `code`): 200 with `outcome` as given; 400 VALIDATION, 401 SESSION_ENDED, 422
CURRENT_PASSWORD_INVALID, 422 PASSWORD_POLICY, 429 RATE_LIMITED, 503 AUTH_UNAVAILABLE = not changed (session kept, except
401); **anything else** (503 PASSWORD_CHANGE_UNKNOWN, a 500, a body it cannot parse, a timeout, a connection error) =
unknown (session deleted). auth-service guarantees the other side (§2, *after the reset is sent*). A contract test pins
the list.

`userId` comes from the gateway session, never the browser (ADR 0009); auth-service trusts it like `X-Oms-Client-Ip`
(only the gateway's token passes) and reads the account first, so it acts on `staff` members only.

## 2. Domain and application
- `NewPassword` (BR-USR-09): 12..128 characters, not equal to the handle (**D4**, below), redacted `toString`.
  Keycloak's policy and history of 3 stay the backstop. Sign-in's `Password` (1..128) is unchanged and is the type of
  the current password.
- **D4 (confirmed by the user 2026-12-19; refines BR-USR-09): "not equal to the handle" ignores letter case.** BR-USR-09 says "not equal to the handle"; handles
  are lower case, so `Owner.Name` as a password for `owner.name` passes a case-sensitive check (Keycloak's own
  `notUsername` may be case-sensitive: smoke A7 only logs it). Refused, comparing **ASCII case only** (`İ` and the
  Kelvin sign are not folded).
- `UserId` from the path: a UUID, else 400 VALIDATION.
- `AuthBudgets` gains `signUp` 6 s, `passwordChange` 12 s, `signOutEverywhere` 4 s (§6), each checked positive.
- Port `AccountAdmin` (Keycloak admin writes with the held admin token): `create(Handle, NewPassword, Deadline) →
  UserId`, `resetPassword(UserId, NewPassword, Deadline)`, `signOutEverywhere(UserId, Deadline)`. Results: the value, or
  `HandleTakenException`, `PasswordPolicyException`, `AccountNotVisibleException` (403/404),
  `GrantNotSentException` (nothing sent: breaker refused, no admin token held, no time left), `AdminWriteRefusedException`
  (any other definite 4xx: admin 401 → early token fetch requested; MISCONFIGURED → ERROR + metric), and
  `IdentityProviderUnavailableException` **only for "sent, outcome unknown"** (5xx, 429, IO, timeout, the answer over the
  cap; also a create applied whose id cannot be read: a retry answers 409). Change-password reads these as the reset
  table below.
- `AccountDirectory` gains `profile(UserId, Deadline) → StaffProfile(handle, platformAdmin) | NotVisible`; sign-in's
  `read` is **unchanged** (a missing or odd `username` can never turn a staff sign-in into `check_unavailable`).
- `AuditLog` gains `SIGN_UP_REFUSED` (reasons INVALID_INPUT, HANDLE_TAKEN, PASSWORD_POLICY) and
  `PASSWORD_CHANGE_REFUSED` (reasons CURRENT_PASSWORD_INVALID, RATE_LIMITED, PASSWORD_POLICY), with the client address
  and, for password changes, the `userId` (BR-USR-07 allows the subject in logs); never the handle (BR-USR-12).

### Sign-up (`SignUpService`)
1. Parse: `Handle.parse`, `NewPassword.of(password, handle)`, `ClientIp.parse`. 400 VALIDATION, nothing echoed, audited
   (INVALID_INPUT: BR-USR-12 audits a refused sign-up).
2. **D2 (confirmed 2026-12-19): no auth-service counter.** BR-USR-10's sign-up limit is per address (10 per hour), which ADR 0009
   puts at the gateway (7d), like sign-in's 60/min; §10's "the counter" is dropped. A per-(handle, address) counter does
   not stop someone who tries many handles, and sign-up tells whether a handle is taken by rule (BR-USR-08).
3. `AccountAdmin.create` → 201 `{userId}`. HANDLE_TAKEN (409; a 403 is a misconfiguration → 503),
   PASSWORD_POLICY: audited. Not sent → 503. Sent, unknown → 503: the user may exist; a retry then answers HANDLE_TAKEN
   on the user's own handle. oms-web words HANDLE_TAKEN after a failed attempt as "that name is taken — if you just
   tried it, try signing in". No timing floor (taken is told by rule).
4. No session: the gateway signs in afterwards (§3).
- Two sign-ups of one handle at once: Keycloak's unique username gives one 201 and one 409 (integration test).

### Change password (`ChangePasswordService`), the §10 order
1. Parse: `UserId`, `Password` (current), the new password (checked in step 3), `ClientIp`.
2. `AccountDirectory.profile`. NotVisible or platform admin → **401 SESSION_ENDED** with a WARN and
   `auth.password_change{outcome=not_staff}` (a user deleted or moved while a gateway session lives: the gateway drops
   it, no retry). Failure → 503 AUTH_UNAVAILABLE.
3. `NewPassword.of(new, handle)` → 422 PASSWORD_POLICY (audited). New = current → 422 PASSWORD_POLICY.
4. The sign-in counter, same key (handle, address) and limit (5 per 15 min) → 429 + Retry-After, audited. Fails open.
5. Verify the current password: password grant on `oms-auth`.
   - `invalid_grant` → 422 CURRENT_PASSWORD_INVALID, audited, counted (not floored: the caller holds this user's
     session). **D5 (confirmed 2026-12-19):** a temporarily locked account (Keycloak's brute-force lock, BR-USR-10) also answers
     `invalid_grant`, so a signed-in user is then told "current password invalid". BR-USR-10 says "a user already
     signed in is not affected": this is about signing in, so accepted: oms-web adds "or try again in a few
     minutes".
   - Not sent → 503, attempt given back. Sent, failed → 503 AUTH_UNAVAILABLE (nothing changed yet).
   - An unusable 200 → 503; its session is ended after the answer (as sign-in).
   - Success → counter `DEL`; the verification grant's refresh token is kept to end it.
6. Fewer than 7 s left → 503 AUTH_UNAVAILABLE.
7. `resetPassword` — the outcome table:

   | Reset result | Meaning | Answer |
   |---|---|---|
   | 204 | changed | go on (8) |
   | `GrantNotSentException` (breaker, no admin token, no time) | not changed | 503 AUTH_UNAVAILABLE |
   | 400 with a password-policy error (history) | not changed | 422 PASSWORD_POLICY, audited |
   | 403/404 (left `staff` since step 2) | not changed | 401 SESSION_ENDED |
   | admin 401, any other 4xx, a 400 that is not a policy error | not changed | 503 AUTH_UNAVAILABLE, ERROR + metric (MISCONFIGURED) |
   | 5xx, 429, IO, timeout, answer over the cap | **unknown** | 503 PASSWORD_CHANGE_UNKNOWN, then 8 is still tried |

   **Once the reset answered 204 or its result is unknown, only 200 CHANGED, 200 CHANGED_SIGNED_OUT or 503
   PASSWORD_CHANGE_UNKNOWN can leave** (a catch-all around steps 8 and 9 maps any unexpected exception to 503
   PASSWORD_CHANGE_UNKNOWN; a unit test drives every exception type there and asserts no 4xx, no AUTH_UNAVAILABLE and
   no 500). A reset refused with a definite answer (the table's not-changed rows) leaves as its row says.
8. `signOutEverywhere` (ends every session of the user, the verification one included). A second try only if it failed
   and enough time is left; that try gets its own deadline ending `app.keycloak.minimum-left` + 1 s before the
   request's, so step 9's grant keeps its time. The reset likewise gets a deadline ending early enough for one step-8
   try after an unknown result. Runs also after an **unknown**
   reset (BR-USR-11: a session opened with the old password must not outlive a change that did apply; harmless if it
   did not, the gateway deletes its own session on unknown anyway).
9. Unknown reset → 503 PASSWORD_CHANGE_UNKNOWN (oms-web: "we could not confirm the change: sign in again — with the
   new password, else the old — then use *sign out everywhere*"). Otherwise a new password grant with the new password
   → 200 CHANGED with its tokens; the grant fails → 200 CHANGED_SIGNED_OUT (the user signs in again). Both carry
   `otherSessionsSignedOut` (false when 8 failed: ERROR + `auth.password.sign_out_failed`; oms-web tells the user and
   offers *sign out everywhere*, BR-USR-11).
- **The verification session** (step 5's grant) is ended by step 8 when it succeeds. On every other exit after step 5
  (6, a not-changed reset, 8 failed (after a changed or an unknown reset)) it is ended through `IdentityProvider.endSession` on the session-end
  executor **after the answer**, outside every breaker, on its own sign-out budget, like sign-in's refused sessions.
- **BR-USR-11 "within 5 minutes":** logout-all ends the sessions, so their refresh tokens are refused at once; access
  tokens already relayed live until they expire, at most `accessTokenLifespan` 300 s (realm `oms`). A realm change
  above 300 s breaks the rule: a note in the auth-service `CLAUDE.md` pitfalls and in `RealmCopyDriftIT`'s scope.
  A first sign-out try that timed out but completes late in Keycloak can end the new session of step 9: the user signs
  in again (accepted).
- **Budget:** a startup check (like `requireSignInBudget`) that the password budget holds read + grant + 7 s.
- **Concurrency:** auth-service has no per-user guard; the gateway holds the lease `oms:gw:pwchange:{userId}` (7d).
  Without it: the last reset wins, and the other request ends with CHANGED_SIGNED_OUT or a new session that the other's
  step 8 ends — no state is lost, the user signs in again. The same with a sign-out-everywhere during a change.

### Sign out everywhere (`SignOutEverywhereService`)
`AccountAdmin.signOutEverywhere(userId)`: 204 → 204. NotVisible → 204 with a WARN (nothing of ours to end).
Anything else → 503 AUTH_UNAVAILABLE.

## 3. Infrastructure
- `KeycloakHttp`: `postJson`, `putJson` with a bearer token (same deadline, cap, no-redirect rules).
- `KeycloakErrorMapper.adminWrite`: 2xx OK; 409 CONFLICT; 400 with a password-policy error (the error key, whichever field the integration test pins, read only,
  never relayed; exact shape pinned by the integration test) POLICY; other 400 and other 4xx MISCONFIGURED; 401
  ADMIN_TOKEN_REFUSED; 403/404 NOT_VISIBLE (on create a misconfiguration); 429/5xx UNAVAILABLE.
- `KeycloakAccountAdmin`: the held admin token (never fetched on a request). The create body is fixed: `username`,
  `enabled: true`, `groups: ["/staff"]`, one password credential `temporary: false`, nothing else. The id from
  `Location` must end in `/admin/realms/<realm>/users/<lower-case UUID>`; else the user exists but its id is unknown:
  `IdentityProviderUnavailableException` (503, a retry answers 409), a breaker failure and the misconfigured metric.
- **D3 (confirmed 2026-12-19): two new breakers, shipped config, not read by sign-in's availability:**
  - `keycloak-sign-up` (create only): anyone with the sign-up form can trip it; it must not block the session actions.
  - `keycloak-account` (reset, logout-all): only signed-in users reach it.
  - **Breaker outcomes:** the answers each operation expects are successes, being answers about the user, not about
    Keycloak's health (create: 201, 409, a policy 400; reset: 204, a policy 400, 403/404; sign out everywhere: 204,
    403/404). Failures: 429, 5xx, IO, timeout, an answer over the cap, and any other answer (MISCONFIGURED). Not
    sent and an admin 401 (an early token fetch is requested, as for sign-in) are ignored.
  - Sign-in's breakers (`keycloak-token`, `keycloak-admin`) see only change-password's own grants, for signed-in users.
- Controller: three handlers; `X-Oms-Client-Ip` required on sign-up and change-password.
- Exception handler: HANDLE_TAKEN 409, PASSWORD_POLICY 422, CURRENT_PASSWORD_INVALID 422, PASSWORD_CHANGE_UNKNOWN 503
  with Retry-After; neutral messages ("try again later", not "sign-in") on 429 and 503 for every endpoint; nothing echoed.
- Metrics: `auth.sign_up{outcome}`, `auth.password_change{outcome}`, `auth.sign_out_everywhere{outcome}`,
  `auth.password.sign_out_failed`. Alerts (a 403 to a create counts as `auth.keycloak.misconfigured`, already > 0),
  `auth.password_change{outcome=unknown}` > 0, `auth.password.sign_out_failed` > 0,
  `{outcome=misconfigured}` > 0, a new breaker open.

## 4. Invariants kept
- Nothing secret logged: `NewPassword`, the requests and the Keycloak JSON bodies redact `toString`; the secret-logging
  tests at DEBUG and TRACE send all three new requests (create, reset and logout bodies included) and fail on the
  handle, both passwords or a token; the address only on audit lines.
- Sign-in's "one answer" invariant: no new call feeds `keycloak-token` or `keycloak-admin` except change-password's
  grants, for signed-in users only; the new breakers are not read by sign-in.

## 5. Tests
- Unit: `NewPassword` (12/128, handle per D4); the three services, every branch above; the reset table row by row; the
  catch-all after the reset (every exception type → no 4xx, no AUTH_UNAVAILABLE); the 7 s check; the conditional second
  sign-out try; the verification session ended on every exit (6, not-changed reset, 8 failed, unknown, unusable grant);
  CHANGED_SIGNED_OUT carrying `otherSessionsSignedOut`; `KeycloakAccountAdmin` against a stub (bodies exact, `Location`,
  every status, breaker classification per status); breaker isolation (sign-up failures leave sign-out-everywhere and
  sign-in available; account-write failures leave sign-in available); controller slice (codes, Retry-After, the `{}`
  POST, validation, D1's allow-list as a contract test); budgets startup check; redaction; secret logging.
- Integration (Keycloak 26.8.2 + Redis): sign-up then sign-in; taken handle 409; `platform.admin`'s handle (pinned
  409); two concurrent sign-ups of one handle → 201 + 409; policy 422 and no user left, and the 400 body shape; change
  password (old refused after, new works, another session's refresh token refused, history refused, session count = 1
  after CHANGED, 0 after CHANGED_SIGNED_OUT); wrong current password 422 and counted (6th → 429); sign out everywhere
  (two sessions' refresh tokens refused, count 0); a platform admin's sign-out-everywhere → 204, nothing done.

## 6. PRs (auth-service, from `develop`) and docs
- **PR 2a** `feature/sign-up`: `AccountAdmin`, both breakers, sign-up, sign out everywhere.
- **PR 2b** `feature/change-password`: change password.
- Each PR updates the auth-service `CLAUDE.md` in the same PR: the endpoints table, "Two breakers" → four, the alerts,
  the audit events (invariant 4), the layout, the `accessTokenLifespan` pitfall.
- Workspace docs PR after each: `integration.md` (rows), ADR 0009 status, and `store-staff-auth.md` §3 line 260 (D1),
  §10 line 606 (D2: no counter in sign-up) and line 619 (D1: the gateway's allow-list), the sign-in plan's leftovers.

## 7. User steps
D1–D5 confirmed; approve the plan after its review; then PR 2a.
