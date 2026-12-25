# Resilience & observability — how the OMS does it today (snapshot)

Moved out of `SKILL.md` so the rules load without it. This is a hand-written snapshot, not a rule: before relying on
a line, check it against `architecture/generated/<service>.md` and the code — code wins. A gap listed here without an
open-question number is not yet in `architecture/open-questions.md`.

## OMS today (verified in code)
**Failure handling**
- **Kafka** (`ProductCreatedConsumer`, `ProductUpdatedConsumer`, and the stock command consumers `ReserveStockConsumer` / `ConfirmStockReservationConsumer` / `ReleaseStockReservationConsumer`): `KafkaErrorHandlingConfig` sends contract errors to `<topic>.DLT` at once, retries database connection failures without limit and other failures 6 times before the DLT. DLT records keep their headers (incl. `correlationContext`); there is no alerting or replay tool (open questions 17, 40). The consumers are idempotent (catalog: version gate; stock commands: order header), so retries are safe. One exception: a timeout or deadlock on `MerchantMemberChanged` is retried without limit (as in order-service), because a dead-lettered removal leaves access open. A stock command's timeouts get the bounded retries (a cancelled statement, SQLState 57014, is excluded from the connection failures); a command in a DLT gets no reply.
- **SQS** (`SqsReservationExpireConsumer`):
  - acknowledges on success; a throw makes the message reappear after the 90 s visibility timeout (listener and Terraform);
  - there is no DLQ or redrive policy (open question 18);
  - stale ticks are dropped (inventory-service#28).
- **Expiry** isolates failures per inventory (`REQUIRES_NEW`); a failing inventory is logged and retried next tick.
- **S3** (`S3Config`): SDK defaults as well.
- **Excel import**:
  - `ImportProductService` checks merchant/store (404), one import per store (409) and a server slot (waits, 503 + Retry-After); the handler's exceptions become `ImportResult{status: FAILED}` with HTTP 200 — rule messages kept, anything else a generic message (details only in the log, WARN for rule failures, ERROR + stack for internal ones);
  - products and outbox rows are written in **one transaction** (`TransactionTemplate` in `StoreProductImportHandler.process`; the S3 read and validation run before it), so FAILED means nothing was written. The catch stays outside the transaction: a catch-all inside it would commit products without their events.

**Observability**
- **auth-service**: Actuator (health, metrics) on the management port 9088, Micrometer counters and timers (`auth.*`, the resilience4j breaker states, Tomcat threads), alerts listed in its `CLAUDE.md`; Keycloak calls bounded by a per-request deadline (JDK `HttpClient`, the response cancelled at the deadline), four circuit breakers (sign-in reads only its two; sign-up has its own, sign out everywhere and the password reset share one), Redis with 200 ms command and 500 ms connect timeouts and fail-open; graceful shutdown of its session-end pool.
- **customer-service**: Actuator (health, metrics) on the management port 9098; `customer.security.denied`, `customer.profile.conflict` and the signing-key gauge; busy or unreachable database → 503 `CUSTOMER_BUSY` + `Retry-After` (pool wait 3 s, transaction 5 s, `socketTimeout` 30 s); graceful shutdown; alerts listed in its `CLAUDE.md`.
- **stores-service**: Actuator (health, metrics) on the management port 9048; counters for refused calls, busy members, refused cart reads, unreadable schedules and the merchant limit (`store.security.denied`, `store.access.denied`, `store.member.busy`, `store.cart_items.refused`, `store.schedule.unreadable`, `store.merchant.limit_reached`) and the signing-key gauge; no business or latency alerts, no liveness or readiness groups.
- **inventory-service**: Actuator (health, metrics) on the management port 9058; counters for the membership copy (`inventory.access.projection.*`), refusals (`inventory.access.denied`, `inventory.security.denied`), refused cart reads (`inventory.availability.refused`) and failed signing-key fetches, none for stock; `socketTimeout` 15 s; a WARN at startup when the database pool is too small for its listeners and permits; no liveness or readiness groups. No service has tracing.
- Logging:
  - plain-text Logback defaults;
  - `oms-core` `RequestResponseLoggingFilter` logs each request and response line (method, URI, status, duration, headers redacted);
  - **MDC** (oms-core `logging`): every line is prefixed with `[%X]` (`logging.pattern.correlation`). REST: `RequestIdFilter` keeps a valid `X-Request-Id` (`^[A-Za-z0-9._-]{1,64}$`) or generates a UUID, echoes it, puts `requestId`; `MdcRequestFieldsInterceptor` adds the path/query values configured in `app.logging.mdc.fields` (`MdcProperties`: format `uuid`/`code`/`pattern` (linear regex, values ≤ 64), sources `path`/`query` (raw query string only; caller-chosen, never for tenant ids), `propagate`; oms-core defaults for the common ids, services merge their own; a value failing its format or containing control characters is skipped; a broken entry, a case-only duplicate (env-var override) or a request source on a reserved key (`requestId`, `eventId`, `kafka*`, `sqsMessageId`) fails startup). Kafka listeners open `KafkaMdc.open(record, mdcPropagation)` (`requestId` from the producer's `correlationContext` header — ADR 0004, validated by `MdcPropagation.restore` — else `topic-partition-offset`; plus `eventId`, `merchantId`, `storeId` and `productId` or — stock commands — `orderId` from the payload); the SQS tick uses its message id; expiry adds `inventoryId` per inventory. In application code only `MdcScope` writes MDC (snapshot/restore); the oms-core filter and interceptor manage their own keys; stores-service and inventory-service have no executor/`@Async`, so no `TaskDecorator`; auth-service's session-end executor copies the MDC with one;
  - the `requestId` crosses services in the outbox → Kafka header `correlationContext` (ADR 0004); only correlation keys (`propagate: true`, no request source) travel; outbound HTTP: oms-core 1.2.0 `RequestIdClientInterceptor` adds `X-Request-Id` (only the MDC `requestId`) to every client built from the injected `RestClient.Builder` (`app.http-client.propagate-request-id`, default on); order-service's `order-quote` client is built on it; auth-service's Keycloak calls use the JDK `HttpClient` and send none;
  - user-controlled text in log lines (query names/values, header values, the `logError` message argument, the Kafka DLT line) goes through `LogSanitizer.escape`; stack traces still print raw exception messages (logging 4xx without a stack trace, open question 47, would remove most of them).
- `GlobalExceptionHandler.logError` logs handled exceptions at ERROR with a stack trace, including 404 and 400 (open question 47). Real errors drown in client mistakes. A failed `@Valid` is one WARN line with field and rule from oms-core 1.3.1 on; a service on 1.3.0 still logs the rejected value, unless it overrides the method (inventory-service, order-service).
- `hibernate.show_sql: true` prints all SQL to stdout.
- stores-service and inventory-service have no `server.shutdown: graceful`; consumers and in-flight requests are cut on stop (auth-service and customer-service have it).

## Known gaps
- Outbound `X-Request-Id`: only order-service's `order-quote` client sends it (oms-core `RequestIdClientInterceptor`); stores-service's clients are interfaces without an adapter.
- Kafka DLTs exist but have no alerting or replay (open question 17); no SQS DLQ (open question 18).
- Import failures are 200 FAILED (by design, BR-CAT-13); a client must read `status`, not the HTTP code.
- No timeouts configured for AWS SDK clients; no graceful shutdown in stores-service and inventory-service.

## Outbox kind and heartbeat (moved from rule 10)
- Both outboxes are delete-after-insert: inventory, and stores-service since stores-service#59.
- Slot lag is a health signal only while the heartbeat works (both connectors: `heartbeat.action.query` into `debezium_heartbeat`; proven locally by Verify f in `development` `docs/connectors.md`, *First application* 2026-11-09 for inventory and 2026-11-11 for stores). Task `RUNNING` does not prove the heartbeat: Debezium 2.2 is expected to only log most heartbeat query failures (not tested yet: First application 2026-11-09; runbook test in `development` `docs/connectors.md`) — also alert on `max(beat_at)` (open question 55).
