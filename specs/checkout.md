# Checkout

**Status:** Implemented
**Packages:** `order/` (`CheckoutController`, `CheckoutService`, `OrderService`)
**Decision notes:** [0003](../docs/decisions/0003-checkout-and-payments.md) (decisions 1 to 4)

## Purpose

Turn an active hold into a pending order with a payment at the provider, and give the customer the provider's checkout URL.

## Endpoint

| Method and path | Access | Success | Errors |
|---|---|---|---|
| `POST /holds/{holdId}/checkout` + header `Idempotency-Key` | Owner | `201` + `OrderResponse` | `400`, `404`, `409`, `422`, `503` |

```json
// OrderResponse
{
  "id": 13, "holdId": 7, "eventId": 3, "status": "PENDING", "totalCents": 9100,
  "checkoutUrl": "https://pay.example/checkout/tr_abc", "paymentDeadline": "2026-11-28T20:25:00Z",
  "createdAt": "2026-11-28T20:10:00Z"
}
```

## Business rules

1. `Idempotency-Key` is required, not blank, at most 100 characters → otherwise `400`. Keys are unique per user (`UNIQUE (user_id, idempotency_key)`).
2. Only the owner's `ACTIVE` hold whose `expiresAt` is still in the future can be checked out. Not found or not owner → `404`; not active or expired → `409`.
3. Flow, with **no transaction around the provider call**:
   1. Transaction: freeze the hold (`ACTIVE` → `PAYMENT_PENDING`, conditional), create a `PENDING` order with the hold's total and a **15-minute payment deadline**.
   2. No transaction: `PaymentGateway.createPayment` with idempotency key `order-<orderId>`.
   3. Transaction: attach `paymentId` and `checkoutUrl` to the order.
4. Same key, same hold → returns the existing order with `201`.
5. Same key, different hold → `422`.
6. Different key for a hold that already has an order → `409` (the hold is no longer active).
7. Same key while the first request is still running (order exists, no `checkoutUrl` yet) → `409`, "still in progress, retry".
8. If the provider call fails after retries (see [payments.md](payments.md)): the order becomes `FAILED`, the hold `RELEASED`, its seats `AVAILABLE`, and the answer is `503`.

## Edge cases

| Situation | Expected behaviour |
|---|---|
| 20 identical requests (same key) at the same moment | Exactly one order; every response is `201` with that order or `409` in progress |
| Crash between steps 1 and 3 | Order stays `PENDING` without payment; reconciliation expires it after its deadline (see [payments.md](payments.md)) |
| Hold expires during payment | It can't: a `PAYMENT_PENDING` hold is frozen |

## Acceptance criteria

- [x] Checkout returns a pending order with a checkout URL and a ~15-minute deadline.
- [x] Repeats and simultaneous duplicates never create a second order.
- [x] A provider failure leaves nothing stuck.

## Tests

`CheckoutControllerTest`, `CheckoutProviderFailureTest`, `PaymentReconciliationTest` (orders stuck without a payment).

## Known gaps

A provider failure fails the order instead of returning the hold to `ACTIVE`, so the customer has to hold seats again.
