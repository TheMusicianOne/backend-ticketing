# Fake payment provider

**Status:** Implemented
**Location:** `fake-payment-provider/` (Python 3.12, FastAPI, port 8081)
**Decision notes:** [0003](../docs/decisions/0003-checkout-and-payments.md) (decision 9)

## Purpose

Stands in for a real PSP (Mollie, Stripe) so the backend can be developed, tested and load-tested against realistic behaviour, including failures on demand. Its contract mirrors how real PSPs work; the backend must not rely on anything a real provider wouldn't do.

## Configuration

| Variable | Default | Meaning |
|---|---|---|
| `FAKE_PSP_API_KEY` | `test_fake_psp_key` | Bearer token required on `/v1/*` and `/admin/*` |
| `FAKE_PSP_WEBHOOK_SECRET` | `whsec_local_dev_secret` | HMAC secret for webhook signatures |
| `FAKE_PSP_PUBLIC_BASE_URL` | `http://localhost:8081` | Base of `checkoutUrl`, as browsers reach it |

## API

JSON uses camelCase. Missing or wrong API key → `401`. Validation errors → `422`.

| Method and path | Auth | Success | Errors |
|---|---|---|---|
| `POST /v1/payments` + `Idempotency-Key` | API key | `201` new, `200` same key and same body | `422` same key, different body |
| `GET /v1/payments/{id}` | API key | `200` | `404` |
| `POST /v1/payments/{id}/cancel` | API key | `200` | `404`, `409` not open |
| `POST /v1/payments/{id}/refunds` + `Idempotency-Key` | API key | `200` (also when already refunded) | `404`, `409` not paid |
| `GET /checkout/{id}` | None | HTML page with Approve / Decline | `404` |
| `POST /checkout/{id}/approve`, `/decline` | None | `200` | `404`, `409` not open |
| `GET /health` | None | `200` | |
| `GET`/`PUT /admin/chaos` | API key | `200` | `422` out of range |

```json
// POST /v1/payments
{ "amountCents": 9100, "currency": "EUR", "description": "Order 13", "webhookUrl": "https://api.example/webhooks/payments" }

// Payment
{ "id": "tr_ec0fc53eb805fa4e", "status": "open", "amountCents": 9100, "currency": "EUR",
  "description": "Order 13", "checkoutUrl": "...", "webhookUrl": "...", "createdAt": "..." }
```

## Payment states

```text
open ──approve──▶ paid ──refund──▶ refunded
  │ ──decline──▶ failed
  └──cancel───▶ canceled
```

Transitions are atomic (`PaymentStore.transition` under a lock). A repeated transition never sends a second webhook.

## Webhooks

On every transition, if the payment has a `webhookUrl`: POST `{eventId, paymentId, status, createdAt}` with header `Payment-Signature: t=<unix>,v1=<hex HMAC-SHA256(secret, "<t>." + body)>`. Sent in the background; retried after 1, 2 and 4 s (4 attempts, 5 s timeout each) on errors and non-2xx answers.

## Chaos settings

`PUT /admin/chaos` replaces all settings; omitted ones return to 0.

| Setting | Effect |
|---|---|
| `createLatencyMs` | Delay before answering `POST /v1/payments` |
| `createErrorRate` | Share of creates that fail with `500` **before** creating |
| `createLostResponseRate` | Share of creates that **create the payment** but answer `503` |
| `webhookDelayMs` | Delay before sending a webhook |
| `webhookDropRate` | Share of webhooks never sent |
| `webhookDuplicateRate` | Share of webhooks sent twice with the same body |

## Known gaps

Payments live **in memory**: a restart forgets them. No 3-D Secure, no authorize/capture, no partial refunds, webhook retries last seconds rather than days.

## Tests

`tests/test_store.py`, `test_payments_api.py`, `test_checkout.py`, `test_webhooks.py`, `test_chaos.py`, `test_refunds.py`.
