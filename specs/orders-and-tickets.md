# Orders and tickets

**Status:** Implemented
**Packages:** `order/` (`OrderController`, `OrderService`, `TicketRepository`)

## Purpose

Customers see their orders and, once paid, the tickets that get them into the venue.

## Endpoints

| Method and path | Access | Success | Errors |
|---|---|---|---|
| `GET /orders?page=&size=` | Customer | `200` paged `OrderResponse` | `401` |
| `GET /orders/{orderId}` | Owner | `200` `OrderResponse` | `404` |
| `GET /orders/{orderId}/tickets` | Owner | `200` list of `TicketResponse` | `404` |

```json
// TicketResponse
{ "id": 31, "section": "Floor", "rowLabel": "1", "seatNumber": 3, "code": "wwE95JqtD5nvV_uqlEn4mw", "issuedAt": "..." }
```

`OrderResponse`: see [checkout.md](checkout.md).

## Business rules

1. `GET /orders` lists only the caller's orders, **newest first** (`createdAt` descending), default page size 20.
2. A customer without orders gets `200` with empty `content`, not `404`.
3. Someone else's order, or a missing one, → `404` with detail `"Order not found"` for both, on both `/orders/{id}` and `/orders/{id}/tickets`.
4. Tickets are returned as a plain list (an order has at most 6), sorted by seat ID, loaded with the seat in one query (`JOIN FETCH`, no N+1).
5. Orders that are `PENDING`, `FAILED`, `EXPIRED` or `REFUNDED` have no tickets: `200` with `[]`.
6. Ticket codes are unique (database constraint), at least 20 characters, and not derived from IDs.

## Order states

```text
PENDING ──paid──────────▶ CONFIRMED
   │ ──failed───────────▶ FAILED ──late payment──▶ (refund required) ──▶ REFUNDED
   └──canceled/expired──▶ EXPIRED ─┘
```

## Acceptance criteria

- [x] Owners see their order and tickets; others get an identical `404`.
- [x] Lists are paged and newest first.
- [x] Pending and failed orders show no tickets.

## Tests

`OrderControllerTest`, `OrderTicketsTest`.

## Out of scope

Admin views of all orders, ticket transfer, QR codes, cancelling a confirmed order.
