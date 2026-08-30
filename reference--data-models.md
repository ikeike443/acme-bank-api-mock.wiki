# Data models

This page documents the two SQLite tables, the Python dataclasses returned
by the services, and the Pydantic models used at the HTTP boundary. It is a
field-level reference; for how the models are produced and consumed, see
[Transfers](features--transfers), [Accounts](features--accounts),
and [Authentication](features--authentication).

All money is integer JPY. Timestamps are stored as ISO-8601 UTC strings in
SQLite and as timezone-aware `datetime` objects in Python where a
`datetime` is used.

## SQLite tables

Schema is created by `_create_schema` in `app/database.py`. There is no
migration system; the schema is recreated from scratch on every fresh
connection.

### `accounts`

| Column | Type | Constraints | Notes |
| --- | --- | --- | --- |
| `id` | `INTEGER` | `PRIMARY KEY` | Account id; also used as the login `account_id`. |
| `owner_name` | `TEXT` | `NOT NULL` | Human-readable owner name. |
| `balance` | `INTEGER` | `NOT NULL` | Current balance in JPY. Mutated only by `AccountService.adjust_balance`. |
| `is_frozen` | `INTEGER` | `NOT NULL DEFAULT 0` | Stored as 0/1; read as `bool` in Python. A frozen account cannot send transfers but can receive them. |
| `daily_limit` | `INTEGER` | `NOT NULL` | Max sum of completed outgoing transfers per UTC day. |
| `pin` | `TEXT` | `NOT NULL` | Mock PIN used by `AuthService.login`. Stored in plaintext; see [Pitfalls](background--pitfalls). |

Seed rows are listed in [Configuration](reference--configuration#seed-data).

### `transfers`

| Column | Type | Constraints | Notes |
| --- | --- | --- | --- |
| `id` | `INTEGER` | `PRIMARY KEY AUTOINCREMENT` | Transfer id; returned as `TransferResponse.id`. |
| `source_account_id` | `INTEGER` | `NOT NULL` | Debit account. |
| `destination_account_id` | `INTEGER` | `NOT NULL` | Credit account. |
| `amount` | `INTEGER` | `NOT NULL` | JPY amount moved. |
| `status` | `TEXT` | `NOT NULL` | Always `"completed"` in the current code; no other status is ever written. |
| `created_at` | `TEXT` | `NOT NULL` | ISO-8601 UTC timestamp from `datetime.now(timezone.utc).isoformat()`. |

There are no foreign-key constraints or indexes defined. The daily-limit
query in `TransferService._transferred_today` filters `transfers` by
`source_account_id`, `status = 'completed'`, and a `created_at LIKE` prefix
match on the current UTC date. Without an index this is a full scan; the
table is small and in-memory, so this is not a current concern.

## Python dataclasses

### `Account`

Defined in `app/accounts/service.py`. Built by `AccountService.get_account`
from a SQLite row.

| Field | Type | Source |
| --- | --- | --- |
| `id` | `int` | `accounts.id` |
| `owner_name` | `str` | `accounts.owner_name` |
| `balance` | `int` | `accounts.balance` |
| `is_frozen` | `bool` | `bool(accounts.is_frozen)` |
| `daily_limit` | `int` | `accounts.daily_limit` |

Note: `Account` does not carry `pin`. The PIN is read directly in
`AuthService.login` and never leaves the auth module.

### `Transfer`

Defined in `app/transfers/service.py`. Built by
`TransferService.create_transfer` after a successful commit.

| Field | Type | Source |
| --- | --- | --- |
| `id` | `int` | `cursor.lastrowid` from the `transfers` insert |
| `source_account_id` | `int` | request |
| `destination_account_id` | `int` | request |
| `amount` | `int` | request |
| `status` | `str` | always `"completed"` |
| `created_at` | `str` | ISO-8601 UTC string, same value stored in the row |

### `StepUpChallenge`

Defined in `app/auth/service.py`. Held in `AuthService._step_up_challenges`,
keyed by account id. Not exposed over the API.

| Field | Type | Notes |
| --- | --- | --- |
| `code` | `str` | Six-digit string from `random.choices(string.digits, k=6)`. |
| `expires_at` | `datetime` | `datetime.now(timezone.utc) + timedelta(minutes=STEP_UP_CODE_TTL_MINUTES)`. |

### `Notification`

Defined in `app/notifications/service.py`. Held in
`NotificationService._notifications`.

| Field | Type | Notes |
| --- | --- | --- |
| `id` | `int` | Monotonically increasing, starting at 1. |
| `recipient_id` | `int` | Account id that receives the message. |
| `message` | `str` | Human-readable text. |
| `created_at` | `datetime` | `datetime.now(timezone.utc)`, set by the `field` default factory. |

## Pydantic models

Defined in `app/schemas.py`. These are the request/response shapes for the
HTTP layer in `app/main.py`. See [API endpoints](api--endpoints) for
which model each route uses.

### `LoginRequest`

| Field | Type |
| --- | --- |
| `account_id` | `int` |
| `pin` | `str` |

### `LoginResponse`

| Field | Type |
| --- | --- |
| `token` | `str` |
| `account_id` | `int` |

### `StepUpRequest`

| Field | Type |
| --- | --- |
| `account_id` | `int` |

### `StepUpResponse`

| Field | Type | Default |
| --- | --- | --- |
| `account_id` | `int` | — |
| `code` | `str` | — |
| `expires_in_minutes` | `int` | `5` |

### `AccountResponse`

| Field | Type |
| --- | --- |
| `id` | `int` |
| `owner_name` | `str` |
| `balance` | `int` |
| `is_frozen` | `bool` |
| `daily_limit` | `int` |

### `TransferRequest`

| Field | Type | Constraint |
| --- | --- | --- |
| `source_account_id` | `int` | — |
| `destination_account_id` | `int` | — |
| `amount` | `int` | `Field(gt=0)` |
| `step_up_code` | `str \| None` | default `None` |

### `TransferResponse`

| Field | Type |
| --- | --- |
| `id` | `int` |
| `source_account_id` | `int` |
| `destination_account_id` | `int` |
| `amount` | `int` |
| `status` | `str` |
| `created_at` | `str` |

## Error hierarchy

`app/transfers/service.py` defines a `TransferError` base and eight
subclasses, each mapped to an HTTP status in `app/main.py`
(`_TRANSFER_ERROR_STATUS`). They carry only a message; no extra fields.

| Exception | HTTP status |
| --- | --- |
| `InvalidAmountError` | 422 |
| `SelfTransferError` | 422 |
| `SourceAccountFrozenError` | 403 |
| `SourceAccountNotFoundError` | 404 |
| `DestinationAccountNotFoundError` | 404 |
| `InsufficientBalanceError` | 422 |
| `DailyLimitExceededError` | 422 |
| `StepUpAuthenticationRequiredError` | 401 |

`AccountNotFoundError` (`app/accounts/service.py`) and
`InvalidCredentialsError` (`app/auth/service.py`) are not part of the
`TransferError` hierarchy. `AccountNotFoundError` is re-wrapped by the
transfer service; `InvalidCredentialsError` is handled directly in the
`/auth/login` route.

## Related pages

- [Configuration](reference--configuration) — the values that populate these
  models.
- [Transfers](features--transfers) — how `Transfer` rows are produced.
- [Accounts](features--accounts) — how `Account` is read and mutated.
- [Authentication](features--authentication) — sessions and
  `StepUpChallenge`.
- [API endpoints](api--endpoints) — request/response models per route.
- [Design decisions](background--design-decisions) — why money is
  integer JPY and other shape choices.
