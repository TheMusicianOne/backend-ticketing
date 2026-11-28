# CLAUDE.md

Guidance for Claude Code in this repository. Read this first, then the spec for whatever you're changing (`specs/`).

## What this is

A ticket-sales backend: customers hold seats for a limited time, check out, pay through a payment provider, and receive tickets. The core requirement is **correctness under concurrency**: a seat is never sold twice, a customer is never charged twice, and a customer who paid always gets tickets.

It is a portfolio project, deployed to one Hetzner server, monitored, and load-tested. The owner is a junior backend engineer who uses this project to learn, so **how** you help matters as much as what you produce (see "Working agreement").

## Working agreement

- **Core logic is written by the owner.** For services, repositories, concurrency, payment flows, jobs and anything a spec calls a business rule: give a plan, hints, the pitfalls, and review their code. Don't write the implementation unless explicitly asked.
- **Full code is fine for** boilerplate, configuration, Docker/CI/Compose, migrations' scaffolding, test helpers and test files (when asked), scripts and docs.
- **One step at a time.** When guiding multi-step work, give the next step, wait, then the next. Don't dump a ten-step plan to execute at once.
- **Explain the why** briefly when introducing a concept (a Spring feature, a SQL behaviour, a concurrency rule). Interview-ready understanding is the goal.
- Never push to `main` without being asked: **every push to `main` deploys to the live server**.

## Repository layout

```text
src/main/java/io/github/themusicianone/ticketing_backend/
  auth/  user/            registration, login, JWT, /users/me, AdminBootstrap
  event/ venue/ seat/     catalog: venues, events, seats, seat generation
  hold/                   seat holds, SeatHoldStrategy (+3 implementations), HoldExpiryJob
  order/                  checkout, orders, tickets
  payment/                PaymentGateway (stub + HTTP), webhooks, reconciliation, refunds
  common/                 PageResponse, GlobalExceptionHandler
src/main/resources/db/migration/   Flyway migrations (V1..V8)
src/test/java/...                  integration tests (Testcontainers)
fake-payment-provider/             FastAPI payment provider (own venv, own tests)
load-tests/                        separate Gradle project: Gatling, seed-users.sh, check-consistency.sh
monitoring/                        Prometheus config, Grafana provisioning
specs/                             one spec per feature: WHAT the system must do
docs/decisions/                    decision notes 0001-0005: WHY it's built this way
docs/load-tests/                   load test reports and EXPERIMENTS.md
compose.yaml  Caddyfile  Dockerfile  .github/workflows/ci.yml
```

## Commands

```bash
# Build and test (Java). Integration tests need Docker running (Testcontainers).
./gradlew build
./gradlew test --tests '*HoldControllerTest'

# Run locally: dependencies in Docker, app from Gradle
docker compose up -d
ADMIN_EMAIL=admin@example.com ADMIN_PASSWORD=local-admin-password ./gradlew bootRun

# Run everything in Docker (as on the server)
docker compose --profile full up -d --build

# Payment provider tests
cd fake-payment-provider && source .venv/bin/activate && pytest -v

# Load tests (seed tokens first; they expire after 1 hour)
./load-tests/seed-users.sh http://localhost:8080 200 10 tokens-local.csv
./gradlew -p load-tests gatlingRun --simulation ticketing.BuyerSimulation -DeventId=<id> -DtokensFile=tokens-local.csv
./load-tests/check-consistency.sh <event-id>     # must print all zeros
```

Ports: app 8080, provider 8081, PostgreSQL 5432, Prometheus 9090, Grafana 3000.
After changing the provider's code, rebuild its container (`--build`), or the app keeps talking to the old version.

## Stack notes (Spring Boot 4 era: check before assuming older APIs)

- Java 21, Spring Boot 4.1, Spring Framework 7, Hibernate 7, **Jackson 3 (`tools.jackson.*` packages)**.
- Tests use **`RestTestClient`**, not `TestRestTemplate`.
- `HttpStatus.UNPROCESSABLE_CONTENT` (not `UNPROCESSABLE_ENTITY`).
- Retries use Spring Framework 7's built-in `@Retryable` / `@EnableResilientMethods` (`org.springframework.resilience.annotation`), no Spring Retry library.
- `RestClient` needs `spring-boot-starter-restclient`; the resource server starter is `spring-boot-starter-security-oauth2-resource-server`.

## Conventions

**Structure**
- Feature packages (`hold/`, `order/`, ...), not layer packages.
- Request/response DTOs are records with a static `from(Entity)` factory. Entities never leave the service layer.
- Entities have no setters for state that changes through conditional updates (status, timestamps).

**Database**
- **Flyway owns the schema.** `spring.jpa.hibernate.ddl-auto=validate`. Every schema change is a new `V<n>__description.sql`. **Never edit a migration that has been applied** (checksum mismatch, and the server already ran it).
- Index names: `idx_<table>_<columns>`. Constraints: `chk_<table>_<rule>`.
- State changes that can race use **conditional updates**: `UPDATE ... SET status = :new WHERE id = :id AND status = :expected`, checking the returned row count. Annotate with `@Modifying(flushAutomatically = true, clearAutomatically = true)`. A `@Modifying` query needs a transaction.
- Lock rows in **ascending ID order**, and change **the hold before its seats**, to avoid deadlocks.

**Transactions and external calls**
- **Never call the payment provider inside a transaction.** Short transaction, then the network call, then another short transaction (see `CheckoutService`).
- A decision that requires an external action later (a refund) is **recorded in the database in the same transaction** that made it, and carried out by a job (outbox idea).
- Every call to the provider carries a **stable idempotency key** (`order-<id>`, `refund-order-<id>`), so retries are safe.

**Jobs**
- Scheduled jobs (`HoldExpiryJob`, `PaymentReconciliationJob`, `RefundJob`) take **the current time as a parameter** in the service method, so tests can pass a future time.
- Each job is switchable with `app.<area>.<job>.enabled` and **is off in tests** (`IntegrationTest` sets the properties).
- Jobs process **small batches**, one `try` per item, so one failure doesn't stop the rest.

**Errors and security**
- Errors are `ProblemDetail` (`application/problem+json`) via `GlobalExceptionHandler`. Domain code throws domain exceptions (`SeatNotAvailableException`); the handler maps them to HTTP.
- **Deny by default**: rules live in `SecurityConfig`, ending in `anyRequest().authenticated()`.
- **Identity comes from the token's `sub` claim**, never from a request body.
- Someone else's hold/order returns **`404` with the same message as a missing one**, never `403`.

**Secrets**
- Never commit `.env`, `tokens*.csv` or anything with real secrets. `compose.yaml` reads secrets as `${NAME:-local-default}`.

## Testing conventions

- Integration tests extend **`IntegrationTest`** (Testcontainers PostgreSQL, `RestTestClient`, `adminToken()`, `customerToken()`). Order/payment tests extend **`OrderTestSupport`**.
- **The database is shared across tests and never emptied.** Don't assert on global counts; create fresh events per test, and clear leftovers in `@BeforeEach` where a job query could pick up other tests' rows (see `PaymentReconciliationTest`).
- Check outcomes **in the database with SQL** (`jdbc`), not only via HTTP responses.
- Race tests (`HoldRaceTest`) start requests on virtual threads behind a `CountDownLatch`, and assert no `5xx` plus database invariants.
- Provider behaviour: `StubPaymentGateway` (default in tests, `setStatus`), `@MockitoBean PaymentGateway` for errors, or the JDK `HttpServer` fake in `HttpPaymentGatewayRetryTest`.
- A feature isn't done until its spec's acceptance criteria have tests.

## Specs and decision notes

- **`specs/<feature>.md` is the source of truth for behaviour**: endpoints, rules, status codes, edge cases. Read it before changing a feature. If code and spec disagree, ask which is right; don't silently pick one.
- Changing behaviour means **updating the spec in the same change**.
- New feature: copy `specs/TEMPLATE.md`, status `Draft`, agree on it before implementing.
- `docs/decisions/` explains **why**. Add a new decision note for a significant choice; don't rewrite old ones (add a "Superseded by" line instead).

## Load testing rules

- One change at a time, compared with a reference run under identical conditions. Record every run in `docs/load-tests/` and add a row to `EXPERIMENTS.md`.
- Fresh event, fresh tokens, chaos settings at 0, warm-up period, no deploy during a run, consistency check after.
