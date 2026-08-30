# Security

This page documents the authentication and authorization behavior of the
Acme Bank API, the security boundaries of the sandbox, and the known
limitations that make it unsuitable for production use. The service is a
development mock: all accounts, credentials, and balances are fictional.

## Authentication

### Session tokens

Login is handled by `AuthService.login()` in `app/auth/service.py`. The
caller supplies an `account_id` and `pin`. The service looks up the account's
PIN from the `accounts` table in `app/database.py` and compares it as a
plaintext string. On success it generates an opaque token and stores it in
an in-memory dict (`self._sessions: dict[str, int]`) mapping token to
account ID.

Tokens are sent as `Authorization: Bearer <token>` on protected requests.
The helper `_require_authenticated_account()` in `app/main.py` strips the
`Bearer ` prefix and calls `AuthService.account_for_token()` to resolve the
account ID. Unknown or expired tokens return `401`.

### Step-up authentication

Step-up codes provide a second factor for large transfers. The flow is
implemented in `app/auth/service.py`:

1. `POST /auth/step-up` (in `app/main.py`) calls
   `AuthService.request_step_up_code()`, which generates a random six-digit
   code and stores it with a 5-minute expiry (`STEP_UP_CODE_TTL_MINUTES = 5`).
2. The code is returned directly in the HTTP response. In a real system it
   would be delivered out-of-band (SMS/email); here it is returned in the
   response body for sandbox convenience.
3. `POST /transfers` passes `step_up_code` to
   `TransferService.create_transfer()` in `app/transfers/service.py`, which
   calls `AuthService.verify_step_up_code()`. Verification checks the code
   matches and has not expired, then deletes the challenge (single-use).

The step-up threshold is `STEP_UP_AUTH_THRESHOLD = 500_000` in
`app/transfers/service.py`. Transfers at or above this amount without a
valid code raise `StepUpAuthenticationRequiredError`, which maps to `401`.

## Authorization

### Ownership enforcement

The API enforces that a caller may only act on their own account. This is
checked in `app/main.py` for each protected endpoint:

| Endpoint | Ownership check | Failure status |
| --- | --- | --- |
| `GET /accounts/{account_id}` | `account_id != authenticated_account_id` | `403` |
| `POST /auth/step-up` | `payload.account_id != authenticated_account_id` | `403` |
| `POST /transfers` | `payload.source_account_id != authenticated_account_id` | `403` |

The transfer ownership check runs before the transfer service is invoked.
This means a caller cannot probe for the existence of account IDs they do
not own — a non-existent `source_account_id` returns `403` (ownership) rather
than `404` (not found). This is an intentional information-leak prevention
measure, documented in `test_create_transfer_with_unowned_source_returns_403`
in `tests/test_transfers_api.py`.

### Destination accounts

There is no ownership restriction on the destination account. A caller may
transfer to any existing account, including accounts owned by other users.
The destination existence check in `TransferService.create_transfer()` in
`app/transfers/service.py` returns `DestinationAccountNotFoundError` (mapped
to `404`) if the destination does not exist.

## Sandbox security boundaries

The following are deliberate sandbox simplifications, not production-grade
controls. Each is a known limitation.

### Plaintext PIN storage

PINs are stored as plaintext in the `accounts` table in `app/database.py`.
The seed data uses trivially guessable PINs (`"1234"` for accounts 1-3,
`"9999"` for account 4). `AuthService.login()` in `app/auth/service.py`
compares the supplied PIN directly against the stored value with no hashing,
salting, or rate limiting.

### In-memory session store

Session tokens are held in `AuthService._sessions`, a plain Python dict in
`app/auth/service.py`. There is no expiry, no refresh mechanism, no
revocation endpoint, and no persistent session store. Restarting the
process discards all sessions, logging out every user.

### Step-up codes returned in-band

`AuthService.request_step_up_code()` in `app/auth/service.py` returns the
code directly to the caller via the `StepUpResponse` body. The code is also
stored in memory. There is no out-of-band delivery channel. Anyone who can
authenticate as the account can obtain the step-up code, so the step-up
factor provides no real additional security in the sandbox.

### No rate limiting or brute-force protection

There is no lockout, throttling, or delay on `POST /auth/login` or
`POST /auth/step-up`. An attacker can attempt unlimited PINs or step-up
codes. The step-up code is six digits (1,000,000 combinations) with no
attempt limit.

### No transport security

The service is designed for `http://127.0.0.1:8000` local access. There is
no TLS configuration, HSTS, or secure cookie handling. The dashboard in
`app/static/app.js` stores the token in a JavaScript variable (`state.token`)
and sends it as a Bearer header; it is not placed in a cookie.

### No CSRF protection

Because authentication uses a Bearer header rather than cookies, the API
itself is not vulnerable to classical CSRF. However, the dashboard in
`app/static/app.js` makes `fetch` calls to same-origin endpoints with the
token in a header, which is the expected pattern for Bearer auth.

### No input sanitization beyond schema validation

Request validation is limited to Pydantic type checking in `app/schemas.py`
(e.g. `amount: int = Field(gt=0)`). There is no additional sanitization,
output encoding, or injection-hardening. SQL queries in
`app/accounts/service.py`, `app/transfers/service.py`, and
`app/database.py` use parameterized statements (`?` placeholders), which
mitigates SQL injection for the current query set.

### No audit logging

There is no authentication event log, transfer audit trail beyond the
`transfers` table, or security event recording. `NotificationService` in
`app/notifications/service.py` records in-memory transfer notifications but
these are not persisted or exported.

## Threat model summary

| Threat | Status | Notes |
| --- | --- | --- |
| Credential brute force | Not mitigated | No rate limiting on login |
| Token theft | Not mitigated | Tokens are opaque but transmitted in plaintext over HTTP |
| Step-up bypass | Partially mitigated | Code is required for large transfers, but is returned in-band |
| Account enumeration (source) | Mitigated | Ownership gate returns `403` before existence check |
| Account enumeration (destination) | Not mitigated | `404` reveals non-existent destination IDs |
| SQL injection | Mitigated | All queries use parameterized placeholders |
| XSS in dashboard | Not specifically mitigated | Dashboard renders API responses via `textContent` (not `innerHTML`), which reduces but does not eliminate risk |
| Privilege escalation | Mitigated | No admin roles exist; every caller is scoped to their own account |

## Related pages

- [API overview](api) — authentication model and service wiring
- [Endpoints](api--endpoints) — per-route auth and error behavior
- [Authentication](features--authentication) — session tokens and step-up codes in depth
- [Architecture](overview--architecture) — request flow and service boundaries
- [Glossary](overview--glossary) — Bearer token, step-up, frozen account
