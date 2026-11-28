# Catalog: venues, events and seats

**Status:** Implemented
**Packages:** `venue/`, `event/`, `seat/`, `common/`

## Purpose

Admins create venues, events and seat layouts. Anyone can browse them.

## Endpoints

| Method and path | Access | Success | Errors |
|---|---|---|---|
| `POST /venues` | Admin | `201` + `Location` | `400` |
| `GET /venues/{id}` | Public | `200` | `404` |
| `POST /events` | Admin | `201` + `Location` | `400` invalid or unknown venue |
| `GET /events` | Public | `200` paged | |
| `GET /events/{id}` | Public | `200` | `404` |
| `POST /events/{id}/seats` | Admin | `201` | `400`, `404` event, `409` duplicate seat |
| `POST /events/{id}/seats/generate` | Admin | `201` | `400`, `404` event, `409` duplicate seats |
| `GET /events/{id}/seats?status=&page=&size=` | Public | `200` paged | `404` event |

```json
// POST /venues
{ "name": "Doornroosje", "city": "Nijmegen" }

// POST /events
{ "name": "Concert", "startsAt": "2099-10-01T20:00:00Z", "venueId": 1 }

// POST /events/{id}/seats/generate
{ "sections": [ { "name": "Floor", "rows": 20, "seatsPerRow": 50, "priceCents": 4550 } ] }

// SeatResponse
{ "id": 31, "eventId": 3, "section": "Floor", "rowLabel": "1", "seatNumber": 3, "priceCents": 4550, "status": "AVAILABLE" }
```

## Business rules

1. Venue `name` and `city` are required, not blank.
2. An event needs a non-blank `name` (max 200), a `startsAt` in the future, and an existing `venueId` (unknown venue → `400`).
3. Generated seats are numbered per row: row labels `1..rows`, seat numbers `1..seatsPerRow`, all `AVAILABLE`, at the section's price. Sections are validated individually.
4. A seat is unique per event, section, row and number (database constraint → `409`).
5. Seat status is one of `AVAILABLE`, `HELD`, `SOLD`. Only holds and orders change it (see [seat-holds.md](seat-holds.md)).
6. Seat lists are sorted by ID, filterable by `status`, page size at most 100.
7. Listing available seats of one event must use the index `(event_id, status, id)` (V8). Don't add queries that filter seats by event and status without checking `EXPLAIN ANALYZE`.

## Acceptance criteria

- [x] Created venues and events can be fetched from their `Location`.
- [x] Invalid input returns `400` with an `errors` map.
- [x] Lists are paginated and respect the maximum page size.
- [x] Customers can't create catalog data (`403`).

## Tests

`VenueControllerTest`, `EventControllerTest`, `SeatControllerTest`, `AuthorizationTest`.

## Out of scope

Editing or deleting events, seat maps, multiple price categories per row.
