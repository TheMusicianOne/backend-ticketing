# Seat listing without the redundant count

**Status:** Draft
**Packages:** `seat/`, `load-tests/`
**Related:** [catalog.md](catalog.md), [load test 05](../docs/load-tests/05-index-event-status-id.md)

## Purpose

Load test 05 showed that after the `(event_id, status, id)` index, about 9 of the ~12 ms of database work per fan's "look" is spent **counting** available seats, and the count runs twice: once in "Seat overview" (`size=1`, read only for `totalElements`) and again inside every page request, because Spring's `Page` always counts. The page request doesn't need a total. Removing the second count should roughly halve the counting work per look.

## Proposed change

Two options, to be decided before implementing:

| Option | API change | Effect |
|---|---|---|
| A. A `Slice`-based listing: `content`, `page`, `size`, `hasNext`, no totals | Breaking for `GET /events/{id}/seats` | One query per page (`LIMIT size + 1`), no count |
| B. Keep `Page` by default; add `?count=false` returning a slice-shaped response | Additive | Existing clients unaffected; the simulator opts in |

A dedicated count endpoint, `GET /events/{id}/seats/count?status=AVAILABLE` → `{ "count": 14168 }`, would make "Seat overview" explicit instead of abusing `size=1`.

## Business rules (after the change)

1. The listing request runs exactly one SQL query for the seats, no `count(*)`.
2. `hasNext` is `true` when more matching seats exist after this page.
3. Sorting, filtering and the maximum page size (100) are unchanged.

## Acceptance criteria

- [ ] With SQL logging on, a listing request issues no `count` query.
- [ ] `hasNext` is correct on the last page, an exactly-full last page, and an empty result.
- [ ] Existing catalog tests still pass (option B) or are updated (option A).
- [ ] `BuyerSimulation` uses the new count endpoint and the count-free listing.
- [ ] Load test 06 repeats test 05's profile on a fresh 40,000-seat event and is recorded in `EXPERIMENTS.md`, compared with test 05.

## Out of scope

Keyset pagination (`id > last seen`), which would also make deep pages as cheap as the first one. Separate spec if pursued.
