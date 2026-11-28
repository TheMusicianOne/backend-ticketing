# Authentication and authorization

**Status:** Implemented
**Packages:** `auth/`, `user/`, `SecurityConfig`, `JwtConfig`, `TokenService`, `AdminBootstrap`
**Decision notes:** [0001](../docs/decisions/0001-authentication.md)

## Purpose

Customers register and log in to hold and buy seats. Admins manage venues, events and seats. Browsing is public.

## Endpoints

| Method and path | Access | Success | Errors |
|---|---|---|---|
| `POST /auth/register` | Public | `201` + `UserResponse` | `400` invalid, `409` email taken |
| `POST /auth/login` | Public | `200` + token | `400` invalid, `401` wrong credentials |
| `GET /users/me` | Authenticated | `200` + `UserResponse` | `401` |

```json
// POST /auth/register, POST /auth/login
{ "email": "fan@example.com", "password": "correct-horse-battery" }

// UserResponse
{ "id": 12, "email": "fan@example.com", "role": "CUSTOMER" }

// Login response
{ "accessToken": "eyJ...", "tokenType": "Bearer", "expiresIn": 3600 }
```

## Business rules

1. Registration always creates a `CUSTOMER`. A `role` field in the request is ignored.
2. Emails are trimmed and lowercased (`Locale.ROOT`) before storing and comparing. `CHECK (email = lower(email))` and a unique index enforce it.
3. Passwords are 12 to 72 characters (bcrypt ignores bytes beyond 72), stored with `DelegatingPasswordEncoder` as `{bcrypt}...`.
4. Login errors for an unknown email and a wrong password are identical: `401`, detail `"Invalid email or password"`.
5. Tokens are HS256 JWTs, valid 1 hour, issuer `ticketing-backend`, with claims `sub` (user ID), `email`, `roles` (list). The secret comes from `JWT_SECRET` (at least 32 bytes).
6. The first admin is created at startup from `ADMIN_EMAIL` and `ADMIN_PASSWORD`, only if both are set and no user with that email exists.
7. Access rules (deny by default):

| Rule | Paths |
|---|---|
| Public | `POST /auth/**`, `GET /events/**`, `GET /venues/**`, `GET /actuator/health`, `GET /actuator/prometheus` (blocked from the internet by Caddy), Swagger, `POST /webhooks/payments` (signature-checked instead) |
| `ROLE_ADMIN` | `POST /venues`, `POST /events`, `POST /events/*/seats/**` |
| Authenticated | Everything else |

8. Sessions are stateless, CSRF is off (no cookies are used).
9. A user's identity always comes from the token's `sub`, never from a request body.
10. `GET /users/me` loads the user from the database, so it reflects current data.

## Edge cases

| Situation | Expected behaviour |
|---|---|
| Token signed with another key, tampered payload, `alg: none`, or expired (beyond 60 s skew) | `401` |
| Customer calls an admin endpoint | `403` |
| Unmapped route without a token | `401` |
| Same email registered in different case | `409` |

## Acceptance criteria

- [x] Registration returns the user without any password field, and stores a bcrypt hash.
- [x] Login returns a token whose claims match the user and role.
- [x] Forged, tampered, unsigned and expired tokens are rejected.
- [x] Unknown email and wrong password are indistinguishable.

## Tests

`AuthControllerTest`, `AuthorizationTest`, `UserControllerTest`.

## Out of scope / known gaps

Refresh tokens, token revocation, rate limiting on login, email verification, timing-safe handling of unknown emails, `ProblemDetail` bodies for `401`/`403`.
