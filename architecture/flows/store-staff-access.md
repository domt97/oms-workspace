# Flow: Staff sign in and act for a merchant

Status: **built**. Decisions: ADR 0008 (membership, tokens), ADR 0009 (sign-in). Rules: BR-USR-03, BR-USR-06..13, BR-MER-06..10. Exact bodies and codes: `integration.md`.

```mermaid
sequenceDiagram
    actor U as Staff user (oms-web /seller)
    participant G as oms-gateway
    participant A as auth-service
    participant K as Keycloak
    participant S as stores-service
    participant D as Debezium / Kafka
    participant P as order- and inventory-service

    U->>G: POST /auth/login {username, password} (CSRF header, Origin)
    G->>G: CSRF, Origin, per-address limit
    G->>A: POST /internal/v1/auth/sign-ins (gateway's service token)
    A->>K: password grant, client oms-auth
    K-->>A: access token (5 min, aud oms-api) and refresh token
    A-->>G: tokens
    G->>G: tokens encrypted in Redis, new session
    G-->>U: session cookie (httpOnly) + new XSRF-TOKEN; never a token
    U->>G: POST /v1/store/merchants, or POST /v1/store/invitations/accept {code}
    G->>S: same call + Authorization: Bearer (cookie stripped)
    S->>S: one transaction: member written + outbox MerchantMemberChanged (full snapshot, version)
    S-->>D: WAL → topic MerchantMemberChanged (compacted, key = memberId)
    D->>P: each service keeps its own copy: upsert only WHERE stored version < event version
    U->>G: e.g. POST /v1/order/merchants/{m}/stores/{s}/orders/{id}/accept
    G->>P: + Bearer
    P->>P: token check (signature, issuer, audience, expiry), then the caller's row in its own copy
    alt not a member, or a store the member does not hold
        P-->>U: 404, nothing written
    else STAFF adjusting stock (inventory-service)
        P-->>U: 403
    else allowed
        P-->>U: 200, the user id kept with the change
    end
```

## Who decides what
- **Who the user is:** Keycloak. The token carries only the user (`sub`), no merchant, store or role (one exception: `platform-admin`, for `/v1/store/admin/**`).
- **What the user may do:** stores-service owns the memberships and checks its own table. order-service and inventory-service check their copy, so staff can still accept an order while stores-service is down.
- **The edge:** oms-gateway never routes `/internal/**`, `/actuator/**` or `/v1/*/admin/**`. On every seller call the service checks the token and the membership itself.
- **Exceptions:** the four storefront reads need no token (open question 34). auth-service accepts only the gateway's own token and takes the user from the gateway's session.

## Ordering and idempotency
- An event is a full snapshot with a version: a repeated or older one changes nothing.
- A removed member's row stays in the copies as inactive, so a late older event cannot bring the access back.
- stores-service locks the acting member's row during a seller write: a removal is entirely before the write (refused) or after it.

## What goes wrong
| Failure | Effect |
|---|---|
| A copy lags or its consumer is stuck | A new member gets 404 for a while; a removed member keeps access in that service. Alerts: open question 70 |
| Event lost (replication slot lost) or in `MerchantMemberChanged.DLT` | That member's access stays out of date in the copies, a removed member's too, until the platform admin republishes the memberships (`integration.md`, Members). Neither shows up as lag (open question 17) |
| Keycloak or auth-service down | No sign-in; a session answers 503 once its access token ends (within 5 min). Services keep checking tokens with the keys they loaded; one started during the outage has none and answers 503. Waiting orders are still rejected when their window ends (BR-ORD-08) |
| Redis down | The gateway cannot read sessions: 503 |
| oms-gateway down | No browser reaches the services; jobs and events keep running |
| Account disabled in Keycloak | Access ends with the access token, within 5 min; a removed membership ends it at once in stores-service, and in the copies when the event is applied |
