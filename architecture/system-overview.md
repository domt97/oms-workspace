# System Overview

```mermaid
flowchart LR
    subgraph stores-service
        SAPI[REST /v1/store/merchants/...] --> SUC[Use cases]
        SUC --> SDB[(Postgres: store)]
        SUC --> OB[(outbox_events)]
    end
    OB -- WAL --> DBZ[Debezium<br/>Kafka Connect]
    DBZ -- ProductCreated --> K[(Kafka)]
    K --> PC[ProductCreatedConsumer]
    K -.-> SC[Stock command consumers]
    subgraph inventory-service
        PC --> IUC[Use cases]
        SC --> IUC
        IAPI[REST /v1/inventory/...] --> IUC
        SQS[SqsReservationExpireConsumer] --> IUC
        IUC --> IDB[(Postgres: inventory)]
    end
    EB[EventBridge 1 min] --> Q[(SQS reservation-expire)] --> SQS
    ORD[order-service<br/>intake + placement, stock saga] -. ReserveStock / Confirm / Release commands .-> K
    K -. StockReserved / … replies (inventory outbox → connector inventory-outbox-cdc) .-> ORD
    WEB[oms-web<br/>storefront + Seller Centre] -- /v1, /auth --> GW
    GW -- /v1/store --> SAPI
    GW -- /v1/inventory --> IAPI
    GW -- /v1/order --> ORD
    SUC -. checkItemDetail .-> IAPI
    GW[oms-gateway<br/>routes, session] -- /internal/v1/auth --> AUTH[auth-service<br/>sign-in, sessions, accounts]
    AUTH --> KC[Keycloak]
    AUTH --> RC[(Redis: sign-in counters)]
    GW -- /v1/customer --> CUS[customer-service<br/>profile] --> CDB[(Postgres: customer)]
    GW -- /v1/cart --> CART[cart-service<br/>cart] --> KDB[(Postgres: cart)]
    CART -- cart-items --> SAPI
    CART -- availability --> IAPI
    CART -. PlaceCheckout (off, cart outbox → connector cart-outbox-cdc) .-> K
    K -. PlaceCheckout (listener off) .-> ORD
    K -. CheckoutPlaced / CheckoutRejected .-> CART
    CART -- by-key/expire --> ORD
```

## Tech stack (all services)

Java 17 · Spring Boot 3.2.3 · Spring Data JPA / Hibernate 6.4 · PostgreSQL 16 + Flyway ·
MapStruct 1.6.3 · Lombok · SpringDoc OpenAPI · Kafka (spring-kafka) · Spring Cloud AWS SQS ·
AWS SDK v2 (S3; stores-service signs presigned PUTs and the oms-web Seller Centre uploads import files straight to S3; real-environment setup: open question 57) · Gradle; `oms-core` pinned by version from GitHub Packages (composite build locally, ADR 0005) · LocalStack for local AWS ·
Keycloak 26 as the identity provider (OIDC, ADR 0008): it runs locally in `development`. stores-service (except the three storefront reads), inventory-service (except its one storefront read) and order-service (its store-order paths) check the token and the caller's membership; order-service's delivery quotes, customer-service and cart-service check the token and serve only its user. Staff and customers sign in with one account on OMS's own form through `oms-gateway` and `auth-service` (ADR 0009, 0010), one session for both parts of oms-web; the gateway runs on a supported Spring Boot line, not 3.2.3 (ADR 0009).

auth-service is the exception to the data and messaging parts: no database, JPA, Flyway, Kafka, SQS or S3, and no
`core` profile (its own Redis counter and Keycloak client instead). customer-service and cart-service use Postgres and Flyway with plain
JDBC, and no JPA, MapStruct, SQS, S3 or `core` profile; customer-service has no Kafka either, cart-service reads order-service's replies with spring-kafka and sends `PlaceCheckout` through its outbox (off).

Shared configuration: every service except auth-service, customer-service and cart-service includes the Spring profile `core` (`spring.profiles.include`), which loads oms-core's
`application-core.yaml` (springdoc, AWS client settings; OpenAPI JSON at `/api-docs`). A profile file wins over the service's
`application.yaml`, so those values are overridden with environment variables or in `application-localdev.yaml`.

Front end (`oms-web`): React 19 · TypeScript (strict) · Vite · no runtime dependencies besides React;
layered `domain → ports → adapters / features → app` with the layer rule enforced by a test (`oms-web/docs/architecture.md`).

## Logging (MDC)

Text logs; every line starts with the MDC (`logging.pattern.correlation: "[%X] "`, both services). Keys (`oms-core` `MdcKeys`):
`requestId` (one per flow: the HTTP request's id, carried to Kafka consumers in the `correlationContext` header, ADR 0004;
`topic-partition-offset` for a record without it; the message id for SQS), the request values configured in `app.logging.mdc.fields`
(defaults: `merchantId`, `storeId`, `productId`, `collectionId`, `inventoryId`, `storeAvailabilityId` as UUID path variables), and for messages `eventId`, `kafkaTopic`/`kafkaPartition`/`kafkaOffset`,
`sqsMessageId`; inventory's stock command consumers add `orderId` from the payload (a key of inventory-service, not in `MdcKeys`). Search by `requestId` across services: stores-service's request and inventory's consumer and DLT lines share it
(the browser's `X-Request-Id` when valid). All records of one Excel import share the import's id; to isolate one record use `eventId` or
`kafkaOffset`. `eventId` (the payload `eventId`, equal to the Kafka header `id`) still joins stores' DEBUG "Outbox event queued"
line (`logging.level.com.dotran.oms.store.infrastructure.persistence.OutboxEventPersistenceAdapter: DEBUG`). A Kafka record keeps its
`requestId` across retries and on the DLT line (the recoverer reopens the scope); Spring Kafka's own retry lines have no MDC; cart-service replaces them with its own, which has it.
`show_sql` lines bypass Logback.

`app.logging.mdc.fields` (oms-core `MdcProperties`): one entry per MDC key, merged into oms-core's defaults by each service.
Each entry has a `format` (`uuid`, `code` = `^[A-Za-z0-9._-]{1,64}$`, or `pattern` + a linear regex, values capped at 64), `sources`
(`path`, `query` = raw query string, caller-chosen, never for tenant ids) and `propagate`. A value that fails its format or has control
characters is not logged; a broken entry, a key differing only by case (environment variables lowercase map keys: use YAML or
`SPRING_APPLICATION_JSON`) or a request source on a reserved key (`requestId`, `eventId`, `kafka*`, `sqsMessageId`) fails startup. `propagate: true`
carries a key across services through the outbox header (ADR 0004; default: `requestId`). Only correlation keys may propagate: a key with a
request source (entity or tenant ids) or a message key fails startup. Never configure personal data. Body and payload values go through `MdcScope` in code.

## Service layout convention

```
com.dotran.oms.<context>/
├── domain/          model, valueobject, enums, event, exception — no Spring
├── application/     usecase (inbound ports), service (@UseCase impl), repository + client (outbound ports),
│                    command, dto, mapper, event (outbox factory), impex, jobs
└── infrastructure/  rest (@WebAdapter, dto, mapper, exception), persistence (@PersistenceAdapter, entity, jpa),
                     message (consumers + dto = ACL), mapper, cloud, swagger
```

Naming: `XxxUseCase` interface → `XxxService` implementation; `XxxCmd` input; `XxxDto` output;
`XxxRequest`/`XxxResponse` at the REST edge; `SpringDataXxxRepository` + `XxxPersistenceAdapter`.

Tests: JUnit per layer, mirrored package structure (domain model tests, service tests, adapter tests, controller tests).

## Multi-tenancy

Merchant isolation (`CLAUDE.md` rule 4, `vision.md`): merchant → store; customers are platform users.
- In stores-service, only `stores` has `merchant_id`; child tables are scoped by `store_id`.
- Every inventory-service table has `merchant_id`.

stores-service takes the merchant from the path (`/v1/store/merchants/{merchantId}/...`); so does inventory-service (`/v1/inventory/merchants/{merchantId}/...`), except its storefront read (open question 6).
Merchants are owned by stores-service (table `merchants`, FK from `stores`); inventory only stores the `merchant_id` it receives with `ProductCreated`.
