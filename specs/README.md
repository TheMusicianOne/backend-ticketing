# Specs

One spec per feature. A spec says **what the system must do**: endpoints, business rules, status codes, edge cases and acceptance criteria. Decision notes in `docs/decisions/` say **why** it's built that way.

## Rules

- A spec is the source of truth for behaviour. If code and spec disagree, that's a bug in one of them: decide which, and fix it.
- Changing behaviour means updating the spec in the same commit.
- Every acceptance criterion should be covered by a test. The "Tests" section of each spec lists where.
- New feature: copy `TEMPLATE.md`, set status `Draft`, agree on it, then implement. Set `Implemented` when its tests pass.

## Index

| Spec | Status | Summary |
|---|---|---|
| [auth.md](auth.md) | Implemented | Registration, login, JWTs, roles, `/users/me` |
| [catalog.md](catalog.md) | Implemented | Venues, events, seats, seat generation, paging |
| [seat-holds.md](seat-holds.md) | Implemented | Holding seats for 10 minutes, release, expiry, no double-booking |
| [checkout.md](checkout.md) | Implemented | Turning a hold into a pending order, idempotency |
| [payments.md](payments.md) | Implemented | Provider calls, retries, webhooks, reconciliation, refunds |
| [orders-and-tickets.md](orders-and-tickets.md) | Implemented | Viewing orders and tickets |
| [fake-payment-provider.md](fake-payment-provider.md) | Implemented | The FastAPI provider's API contract and chaos settings |
| [seat-listing-without-count.md](seat-listing-without-count.md) | Draft | Seat listing without the redundant count query |

## Shared conventions

- Errors are `application/problem+json` with `status`, `title`, `detail`, `instance`. Validation errors add an `errors` map of field to message.
- Paged lists return `{ content, page, size, totalElements, totalPages }`. Maximum page size is 100.
- Times are ISO-8601 instants in UTC. Money is integer cents, in EUR.
- "Owner" means the authenticated customer whose user ID (the token's `sub`) created the resource. Non-owners get `404`, identical to a missing resource.
