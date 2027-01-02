# Running it

What has to run, where it listens, how to see that it works, and what is still missing for a real environment. How to read this folder: [README.md](README.md). The commands are in `development` (`docs/local-apps.md`, `docs/local-data.md`,
`docs/connectors.md`); branches, builds and releases are in [delivery.md](../delivery.md).

**There is no shared or real environment yet.** Everything here is the stack on a developer's computer.

## What runs

"Needs" is what a part needs to do all its work. Most of the services start without the services they call. inventory-service does not start without LocalStack, and
inventory-, order- and cart-service in Docker need the Kafka container.

| Part | Port | Actuator | Database | Needs |
|---|---|---|---|---|
| oms-web | 5173 | | | oms-gateway |
| oms-gateway | 8078 | 9078 | | Redis, Keycloak, auth-service |
| auth-service | 8088 | 9088 | | Keycloak; Redis for the sign-in counters |
| stores-service | 8048 | 9048 | `store` | Postgres, Keycloak, S3 for imports |
| inventory-service | 8058 | 9058 | `inventory` | Postgres, Keycloak, Kafka, SQS |
| order-service | 8068 | 9068 | `orders` | Postgres, Keycloak, Kafka, stores-service |
| customer-service | 8098 | 9098 | `customer` | Postgres, Keycloak |
| cart-service | 8108 | 9108 | `cart` | Postgres, Keycloak, Kafka, stores-, inventory- and order-service |
| Postgres | 5432 | | all five | |
| Kafka | 9092 | | | Zookeeper |
| Kafka Connect with Debezium | 9084 | | | Kafka, Postgres |
| Kafka UI (only when named) | 8080 | | | Kafka, Kafka Connect |
| Schema Registry (only when named; nothing uses it) | 9085 | | | Kafka |
| Keycloak | 8180 | | its own file | |
| Redis | 6379 | | | |
| LocalStack (S3, SQS, EventBridge) | 4566 | | | |

Only the gateway is meant for the outside. The services, and every actuator port, must not be reachable from a public network.

## Start it

1. `docker compose up -d` in `development/docker` starts the infrastructure.
2. `terraform apply` in `docker/infra/local` creates the bucket, the queue and the schedule. LocalStack forgets them at every restart.
3. The first time only, in this order (`docs/connectors.md`, *Secrets* and *First setup*): fill in the connectors' secrets file; create the topics; start stores-, inventory-, order- and cart-service once, so that they create their tables; then the publications and
   the connectors.
4. `./apps.sh up` builds and starts the seven services as containers, or start one of them from the IDE. All seven together need 10 GB of memory for Docker.
5. `npm run dev` in `oms-web`.

**A service with a database changes it itself** at its start (Flyway). A script that has run is never edited; a change is a new script.

## Only one, or several?

| Service | May several run? |
|---|---|
| All services | Yes. Stored data is guarded in the database, and the gateway's sessions in Redis. A job that runs in several instances takes other rows in each, or does the same work without harm. **Limits kept in memory count for each instance:** for example two instances could run two imports of one store at once |
| inventory-, order- and cart-service | Several instances share the messages. **On one computer never start a second one by accident**, for example one in the IDE and one in Docker: each gets only a part of the messages |

## Jobs

| Job | Service | How often | What it does |
|---|---|---|---|
| Reservation expiry | inventory-service | Every minute, started by EventBridge through SQS | [End old holds](stock.md#end-old-holds) |
| `AcceptDeadlineJob` | order-service | Every 10 s | [Reject an order nobody answered](orders.md#reject-an-order-nobody-answered) |
| `ReserveTimeoutJob` | order-service | Every 10 s | [End a checkout whose stock was not answered](orders.md#end-a-checkout-whose-stock-was-not-answered) |
| `StockCommandResendJob` | order-service | Every 10 s | [Repeat a stock command](orders.md#repeat-a-stock-command) |
| `DeliveryQuotePurgeJob` | order-service | Every hour | [Delete old delivery quotes](orders.md#delete-old-delivery-quotes) |
| `CheckoutJob` | cart-service | Every 10 s | [Follow up a checkout without an answer](cart.md#follow-up-a-checkout-without-an-answer) |
| `HousekeepingJob` | cart-service | Every 5 minutes | [Close and delete old carts](cart.md#close-and-delete-old-carts) |

There are also small timers that are no business jobs: auth-service and the gateway renew their own tokens, the gateway looks after its connection to Redis, and cart-service measures its oldest waiting carts once a minute.

## See that it works

- **Health:** `/actuator/health` on the actuator port of each service.
- **Numbers:** `/actuator/metrics` on the same port, for example `order.saga.…` and `cart.checkout.oldest.seconds`. **Nobody collects them, and nothing raises an alarm** (open question 70).
- **Logs:** plain text on the console. Each line starts with the request id, and the same id goes through all services and messages: search for it to follow one click. The rules for the ids: [system-overview.md](../system-overview.md#logging-mdc).
- **The services do not log** passwords, tokens, names, addresses, phone numbers, notes or what a customer buys. The database server's own log can still hold some of it (open question 71).
- **Messages:** Kafka UI on 8080 shows the topics, after `docker compose up -d kafka-ui` in `development/docker`; the connectors must be `RUNNING` (`docs/connectors.md`). A message in a `.DLT` topic needs a person ([messages.md](messages.md#when-a-message-does-not-work)).

## Database connections

Every service with a database has a fixed number of connections to Postgres. The local server allows 200 in all.

| Service | Connections of one instance |
|---|---|
| stores-service | 12 |
| inventory-service | 14 |
| order-service | 30 |
| customer-service | 10 |
| cart-service | 14 |
| **Together** | **80** |

So two instances of each fit on one server (160). The numbers follow from what may run at the same time in a service; for most services the reason is written next to the setting. The four connectors and people's own sessions need some more.

## Stop it

oms-gateway, auth-, customer- and cart-service finish the running requests first, for at most 20 s. stores-, inventory- and order-service cut them off: a caller may then not know whether a change was saved, and an import that is running is lost. In a database nothing
is saved by half. Work with several steps can stop between two of them. A message that was not confirmed comes again.

## What the switches do

| Switch | Service | Default |
|---|---|---|
| `CHECKOUT_ENABLED` | cart-service | off |
| `DELIVERY_QUOTES_ENABLED` | order-service | off |
| `PLACE_CHECKOUT_ENABLED` | order-service | off |

Together they are the checkout. They stay off until the conditions of gate D1 are met, and they are turned on and off in a fixed order: [ADR 0011](../adr/0011-cart-service.md), *Switches*. On a developer's computer order-service also needs the profile `mock-delivery`, the simulated delivery partner; without a partner it does not start with one of its
two switches on. The containers of `apps.sh` do not pass the switches on yet.

## Missing for a real environment

| What | Open question, or where it is described |
|---|---|
| Alarms, and somebody who gets them | 70 |
| A place where logs are kept, and for how long | 78 |
| Encrypted connections between the services | 81 |
| Access rules for Kafka: today everyone who reaches it can write every message, and everyone who reaches Kafka Connect can change the connectors | 82 |
| Keycloak, the gateway and auth-service in more than one copy; a supported Spring Boot version for the services that still run on 3.2.3 | 75 |
| Backups of the databases and of Keycloak | not decided, see [business-requirements.md](../business-requirements.md) |
| A real delivery partner | [delivery-and-cash.md](../requirements/delivery-and-cash.md) |
| Sizes of the topics and of Kafka | 30 |
| Protection against a full disk when a connector stands still | 55 |
| The bucket with its rules, and real AWS rights | 57 |
| A load test of the cart | 92 |
| How long personal data is kept, and the check by a lawyer | 59, 87 |
| A way to send failed messages again | 17 |
| Personal data in the log of the database server | 71 |
| Registering a merchant stays inside our network until new sellers are checked | 33 |
| A confirmed email, and "forgot password" | 77 |
| Closing a whole account | 88 |

Also missing, without a number of its own: a way to bring a release to an environment. CI builds and tests; it deploys nothing.
