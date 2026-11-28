# Payments: provider calls, webhooks, reconciliation and refunds

**Status:** Implemented
**Packages:** `payment/`, `order/OrderService`
**Decision notes:** [0003](../docs/decisions/0003-checkout-and-payments.md) (decisions 5 to 8)

## Purpose

Find out reliably whether each pending order was paid, confirm it exactly once, and give money back when a payment arrives too late.

## Provider client (`PaymentGateway`)

| Method | Used by | Notes |
|---|---|---|
| `createPayment(request)` | Checkout | `@Retryable`, see below |
| `getStatus(paymentId)` | Reconciliation | Throws `PaymentNotFoundException` on `404` |
| `cancel(paymentId)` | Reconciliation | Returns `false` when the provider answers `409` (no longer open) |
| `refund(paymentId, idempotencyKey)` | Refund job | Success also when already refunded |

Implementations: `StubPaymentGateway` (`app.payments.provider=stub`, default, used in tests) and `HttpPaymentGateway` (`http`). Configuration: `app.payments.*` (`PaymentProperties`).

**Retries (createPayment only):** retried on `ResourceAccessException`, `HttpServerErrorException` and `IOException` (timeouts can arrive wrapped); never on `4xx`. At most 3 attempts, backoff 200 ms × 2 with 50 ms jitter, max delay 2 s. Read timeout 3 s, so worst case about 10 s. Every attempt sends the same `Idempotency-Key`.

## Webhook endpoint

`POST /webhooks/payments`, public, header `Payment-Signature: t=<unix seconds>,v1=<hex HMAC-SHA256>`.

```json
{ "eventId": "evt_...", "paymentId": "tr_...", "status": "paid", "createdAt": "..." }
```

1. The signature is `HMAC-SHA256(secret, "<t>." + raw body bytes)`, verified on the **raw body before parsing**, compared in constant time. Missing, malformed or wrong → `401`.
2. `t` must be within **5 minutes** of now (past or future) → otherwise `401`.
3. Valid signature, invalid JSON → `400`.
4. The `eventId` is recorded (`payment_webhook_events`, `ON CONFLICT DO NOTHING`) in the **same transaction** as applying it. A duplicate event → `200`, nothing applied.
5. Unknown `paymentId` → `200` (recorded, so the provider stops retrying).

## Applying an outcome (`PaymentOutcomeService.apply`)

Webhooks and reconciliation both go through this one method.

| Provider status | Action |
|---|---|
| `paid` | `confirmOrder`: order `CONFIRMED`, hold `CONVERTED`, seats `SOLD`, one ticket per seat with a random 128-bit base64url code. If the order already ended → **mark for refund** |
| `failed` | `failOrder(FAILED)`: hold `RELEASED`, seats `AVAILABLE` |
| `canceled`, `expired` | `failOrder(EXPIRED)` |
| `open`, `refunded` | Nothing |

All order transitions are conditional on `status = PENDING`, so the first outcome wins and later ones change nothing.

## Reconciliation (`PaymentReconciliationJob`, every 60 s)

1. Pending orders **with** a payment, older than 1 minute (grace), batch of 100, oldest first:

| Provider says | Action |
|---|---|
| `paid` / `failed` / `canceled` / `expired` | Apply it |
| `open`, before the deadline | Nothing |
| `open`, after the deadline | **Cancel at the provider first**, then expire. If cancel answers "no longer open", read the status again and apply it (a last-second payment is confirmed) |
| Unknown payment, before the deadline | Nothing |
| Unknown payment, after the deadline | Expire |

2. Pending orders **without** a payment whose deadline passed (checkout interrupted by a crash): expire them, logging a warning.
3. One `try` per order; failures are logged and retried next run.

## Refunds (`RefundJob`, every 60 s)

1. When a `paid` outcome arrives for a `FAILED` or `EXPIRED` order, set `refund_required_at` (only if not already set), in the same transaction.
2. The job takes up to 50 orders with `refund_required_at` set and `refunded_at` empty, oldest first, calls `refund(paymentId, "refund-order-<orderId>")` outside any transaction, then sets status `REFUNDED` and `refunded_at`.
3. A failed refund stays waiting and is retried next run. A crash between the refund and the marking leads to a harmless second refund call.
4. A `CONFIRMED` order is never refunded. Constraint: `refunded_at` requires `refund_required_at`.

## Acceptance criteria

- [x] A paid webhook confirms the order once, even when duplicated or racing reconciliation (20 simultaneous `apply` calls → 3 tickets, not 60).
- [x] Forged, tampered, old and future webhooks are rejected and change nothing.
- [x] Lost webhooks are caught by reconciliation; abandoned payments are cancelled and released.
- [x] Late payments are refunded exactly once, with a stable key, even when the provider fails.
- [x] Timeouts and `5xx` are retried with the same key; `4xx` aren't.

## Tests

`PaymentWebhookTest`, `PaymentReconciliationTest`, `PaymentReconciliationEdgeCaseTest`, `HttpPaymentGatewayRetryTest`, `RefundTest`, `RefundEdgeCaseTest`, `OrderServiceTest`.

## Known gaps

Jobs run on every app instance (safe, but wasteful). The clock tolerance assumes synchronized clocks. No partial refunds.
