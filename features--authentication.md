# Authentication

Active contributors: Takafumi Ikeda

The authentication domain provides mock session tokens and one-time step-up
challenges. There is no integration with a real identity provider, SMS
gateway, or email service — everything is generated and verified in-process.
This is sufficient for the sandbox but is not a real authentication system.

## Purpose

`AuthService` issues opaque session tokens on login and verifies them on
protected requests. It also generates and validates six-digit step-up codes
that the transfer service requires for large transfers.

## Directory layout

| Path | Role |
| --- | --- |
| `app/auth/__init__.py` | Empty package marker. |
| `app/auth/service.py` | `AuthService`, `InvalidCredentialsError`, `StepUpChallenge`, and `STEP_UP_CODE_TTL_MINUTES`. |

## Key abstractions

- `AuthService` (`app/auth/service.py`) — holds two in-memory dicts:
  `_sessions` mapping tokens to account IDs, and `_step_up_challenges`
  mapping account IDs to a `StepUpChallenge`.
- `StepUpChallenge` (`app/auth/service.py`) — a dataclass with a six-digit
  `code` and an `expires_at` timestamp.
- `InvalidCredentialsError` (`app/auth/service.py`) — raised by `login`
  when the account ID is unknown or the PIN does not match.
- `STEP_UP_CODE_TTL_MINUTES = 5` (`app/auth/service.py`) — step-up codes
  expire five minutes after issuance.

## How it works

### Login and sessions

`login(account_id, pin)` selects the `pin` column for the account and
compares it to the supplied PIN. On a match it mints an opaque token and
stores `token -> account_id` in `_sessions`. On any mismatch (unknown
account or wrong PIN) it raises `InvalidCredentialsError` with the same
message, so the error does not leak which account IDs exist.

`account_for_token(token)` returns the account ID for a token, or `None`
for an unknown token. The HTTP layer uses this to resolve the bearer token
and reject invalid or expired tokens with 401.

### Step-up codes

`request_step_up_code(account_id)` generates a random six-digit string and
stores it with a five-minute expiry. It returns the code so the sandbox
dashboard can display it directly (a real system would deliver it out of
band).

`verify_step_up_code(account_id, code)` checks the challenge exists, has
not expired, and matches. Codes are single use: a successful verification
deletes the challenge. A missing, expired, already-used, or incorrect code
returns `False`.

## Integration points

- **HTTP login**: `POST /auth/login` in `app/main.py` calls `login` and
  returns a `LoginResponse` (`token`, `account_id`). Invalid credentials
  become HTTP 401.
- **HTTP step-up**: `POST /auth/step-up` in `app/main.py` requires an
  authenticated session, enforces that the requested `account_id` matches
  the caller, and returns a `StepUpResponse` (`account_id`, `code`,
  `expires_in_minutes=5`).
- **HTTP auth gate**: `_require_authenticated_account` in `app/main.py`
  parses the `Authorization: Bearer <token>` header and calls
  `account_for_token`. Every account and transfer route runs through this.
- **Transfers**: `TransferService.create_transfer`
  (`app/transfers/service.py`) calls `verify_step_up_code` for transfers at
  or above the step-up threshold. See [Transfers](features--transfers).

## Entry points for modification

- To change the token format, edit `login`. Note the dashboard stores the
  token and sends it back as a bearer header, so keep it an opaque string.
- To change step-up code length, TTL, or single-use behavior, edit
  `request_step_up_code` / `verify_step_up_code` and
  `STEP_UP_CODE_TTL_MINUTES`. The `StepUpResponse.expires_in_minutes`
  default in `app/schemas.py` should stay consistent with the TTL.
- To plug in a real provider, replace the in-memory dicts with calls to
  that provider; the public method signatures used by `app/main.py` and
  `TransferService` should stay the same.

## Key source files

- `app/auth/service.py` — `AuthService`, `StepUpChallenge`,
  `InvalidCredentialsError`, `STEP_UP_CODE_TTL_MINUTES`.
- `app/schemas.py` — `LoginRequest`, `LoginResponse`, `StepUpRequest`,
  `StepUpResponse`.
- `app/main.py` — `login`, `request_step_up`, and
  `_require_authenticated_account`.
- `tests/test_auth.py` — login and step-up HTTP tests.
- `tests/test_transfers.py` — step-up boundary and single-use tests at the
  service layer.

## Related pages

- [Transfers](features--transfers) — consumes step-up verification.
- [Accounts](features--accounts) — owns the `pin` column that `login` reads.
- [Web dashboard](features--web-dashboard) — calls login and step-up endpoints.
- [Glossary](overview--glossary) — Bearer token, Step-up authentication.
