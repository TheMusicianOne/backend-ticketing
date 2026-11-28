# Seat holds

**Status:** Implemented
**Packages:** `hold/`, `seat/`
**Decision notes:** [0002](../docs/decisions/0002-seat-holds-and-concurrency.md)

## Purpose

When a customer picks seats, nobody else can take them for 10 minutes while they check out. **A seat can never be held or sold to two customers.**

## Endpoints

| Method and path | Access | Success | Errors |
|---|---|---|---|
| `POST /events/{eventId}/holds` | Customer | `201` + `HoldResponse`, `Location: /holds/{id}` | `400`, `404` event, `409` |
| `GET /holds/{holdId}` | Owner | `200` | `404` |
| `DELETE /holds/{holdId}` | Owner | `204` | `404`, `409` not active |

```json
// Request
{ "seatIds": [17, 42] }

// HoldResponse
{ "id": 7, "eventId": 3, "status": "ACTIVE", "seatIds": [17, 42], "expiresAt": "2026-11-28T20:10:00Z" }
```

## Business rules

1. A hold is **all-or-nothing**: if any seat is unavailable, belongs to another event, or doesn't exist, nothing is held and the answer is `409`.
2. `seatIds`: 1 to 6 entries, no duplicates → otherwise `400`.
3. A customer may have at most **6 seats per event** across their `ACTIVE` and `PAYMENT_PENDING` holds → otherwise `409`.
4. A hold lasts **10 minutes** (`expiresAt`).
5. Releasing changes only the caller's own `ACTIVE` hold; seats become `AVAILABLE` again.
6. `HoldExpiryJob` runs every 30 s, expiring up to 500 due `ACTIVE` holds per batch and releasing their seats.
7. A hold in `PAYMENT_PENDING` is frozen: it can't be released and doesn't expire (checkout owns it).
8. Seat availability is decided by the database, using the configured `SeatHoldStrategy` (`app.holds.strategy`):

| Strategy | Mechanism |
|---|---|
| `conditional` (default) | `UPDATE seats ... WHERE id IN (...) AND event_id = ? AND status = 'AVAILABLE'`, compare row count |
| `optimistic` | Read, check, save with `@Version`; conflict → `409` |
| `pessimistic` | `SELECT ... FOR UPDATE` in ID order, then check |

9. Rows are locked in ascending ID order; release and expiry change the hold first, then its seats.

## States

```text
ACTIVE ──release──▶ RELEASED
   │ ──expiry───▶ EXPIRED
   └──checkout──▶ PAYMENT_PENDING ──paid──▶ CONVERTED
                        └──failed/expired──▶ RELEASED
```

Invariant (`chk_seats_hold_consistent`): an `AVAILABLE` seat has no `hold_id`; a `HELD` seat has one.

## Edge cases

| Situation | Expected behaviour |
|---|---|
| 200 customers hold the same seat at the same moment | Exactly one `201`, the rest `409`, no `5xx` |
| Overlapping multi-seat holds at the same moment | No seat in two holds, no half-finished holds |
| Customer releases while the job expires the same hold | One wins; the other changes nothing |
| Admin views a customer's hold | `404` |

## Acceptance criteria

- [x] All three strategies pass the race tests, 5 repetitions each.
- [x] Released and expired seats can be held again and don't count towards the limit.
- [x] Seats in a hold being paid for count towards the limit.

## Tests

`HoldControllerTest`, `HoldRaceTest` via `ConditionalUpdateRaceTest`, `OptimisticLockingRaceTest`, `PessimisticLockingRaceTest`; `CheckoutControllerTest` (frozen holds).

## Known gaps

Two simultaneous requests from the **same** customer can together exceed 6 seats. Expired holds keep their seats until the next job run (up to 30 s). Pessimistic lock waits have no timeout.
