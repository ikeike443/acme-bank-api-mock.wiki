# Transfers

Active contributors: Takafumi Ikeda

The transfers domain is the most business-critical module in the service.
`TransferService.create_transfer` validates a proposed transfer against the
rules in `docs/business-rules.md`, then atomically debits the source,
credits the destination, records the transfer, and emits notifications.

## Purpose

Move integer JPY between two existing accounts while enforcing every rule
that protects the bank or its customers from a bad transfer. The first rule
that fails aborts the transfer; no partial state is written.

## Directory layout

| Path | Role |
| --- | --- |
| `app/transfers/__init__.py` | Empty package marker. |
| `app/transfers/service.py` | `TransferService`, the `TransferError` hierarchy, `Transfer` dataclass, and the `STEP_UP_AUTH_THRESHOLD` / `DAILY_TRANSFER_LIMIT_DEFAULT` constants. |

## Key abstractions

- `TransferService` (`app/transfers/service.py`) — depends on
  `AccountService`, `AuthService`, and `NotificationService`, plus a SQLite
  connection. All four are injected so tests can wire a fresh database.
- `Transfer` (`app/transfers/service.py`) — dataclass for a completed
  transfer row: `id`, `source_account_id`, `destination_account_id`,
  `amount`, `status`, `created_at`.
- `TransferError` hierarchy (`app/transfers/service.py`) — a base class
  plus eight specific errors, each mapped to an HTTP status code in
  `app/main.py`:
  - `InvalidAmountError` → 422
  - `SelfTransferError` → 422
  - `SourceAccountFrozenError` → 403
  - `SourceAccountNotFoundError` → 404
  - `DestinationAccountNotFoundError` → 404
  - `InsufficientBalanceError` → 422
  - `DailyLimitExceededError` → 422
  - `StepUpAuthenticationRequiredError` → 401
- `STEP_UP_AUTH_THRESHOLD = 500_000` (`app/transfers/service.py`) —
  transfers at or above this JPY amount require a valid step-up code.
- `DAILY_TRANSFER_LIMIT_DEFAULT = 1_000_000` (`app/transfers/service.py`)
  — default daily limit; seeded accounts carry their own `daily_limit`.

## How it works

`create_transfer` runs the rules in a fixed order, matching
`docs/business-rules.md`:

```mermaid
flowchart TD
    A[amount > 0?] -->|no| E1[InvalidAmountError]
    A -->|yes| B[source != dest?]
    B -->|no| E2[SelfTransferError]
    B -->|yes| C[source exists?]
    C -->|no| E3[SourceAccountNotFoundError]
    C -->|yes| D[source frozen?]
    D -->|yes| E4[SourceAccountFrozenError]
    D -->|no| E[dest exists?]
    E -->|no| E5[DestinationAccountNotFoundError]
    E -->|yes| F[amount <= balance?]
    F -->|no| E6[InsufficientBalanceError]
    F -->|yes| G[daily limit ok?]
    G -->|no| E7[DailyLimitExceededError]
    G -->|yes| H[amount >= threshold?]
    H -->|yes| I[valid step-up code?]
    I -->|no| E8[StepUpAuthenticationRequiredError]
    H -->|no| J[commit transfer]
    I -->|yes| J
    J --> K[notify both parties]
```

Validation details:

- **Amount**: `amount <= 0` raises `InvalidAmountError`. This runs first, so
  a zero-amount self-transfer fails on amount, not self-transfer.
- **Self-transfer**: `source_account_id == destination_account_id` raises
  `SelfTransferError`.
- **Source existence and frozen state**: `AccountNotFoundError` from
  `AccountService.get_account` is re-wrapped as
  `SourceAccountNotFoundError`. A frozen source raises
  `SourceAccountFrozenError`. A frozen account can still receive funds.
- **Destination existence**: a missing destination raises
  `DestinationAccountNotFoundError`.
- **Balance**: `amount > source.balance` raises
  `InsufficientBalanceError`. Balance is checked at transfer time; there is
  no reservation or hold for in-flight transfers.
- **Daily limit**: `_transferred_today` sums `amount` over completed
  transfers sent from the source since UTC midnight. If
  `already_transferred_today + amount > daily_limit`, it raises
  `DailyLimitExceededError`. A transfer that brings the total to exactly
  the limit is allowed; one unit over is rejected. Failed transfers do not
  count toward the total.
- **Step-up**: for `amount >= STEP_UP_AUTH_THRESHOLD`, a missing, expired,
  already-used, or incorrect `step_up_code` raises
  `StepUpAuthenticationRequiredError`. A transfer of exactly the threshold
  requires step-up; one unit less does not.

On success, the service opens a transaction with `BEGIN`, calls
`AccountService.adjust_balance(source, -amount, commit=False)` and
`adjust_balance(destination, +amount, commit=False)`, inserts a `transfers`
row with `status="completed"` and an ISO-8601 `created_at`, and commits. Any
exception triggers `rollback` and re-raises. After commit, it emits two
notifications via `NotificationService` — one to the sender and one to the
recipient.

## Integration points

- **Accounts**: reads and mutates balances through `AccountService`. See
  [Accounts](features--accounts).
- **Authentication**: verifies step-up codes through `AuthService`. See
  [Authentication](features--authentication).
- **Notifications**: emits success events through `NotificationService`.
  See [Notifications](features--notifications).
- **HTTP**: `POST /transfers` in `app/main.py` enforces that the caller's
  authenticated account equals `source_account_id` (403 otherwise), then
  calls `create_transfer`. The `_TRANSFER_ERROR_STATUS` map translates each
  service exception to its HTTP status code.
- **Persistence**: writes to the `transfers` table and updates the
  `accounts` table, both in `app/database.py`.

## Entry points for modification

- To add a business rule, insert the check into `create_transfer` in the
  correct order and add a new `TransferError` subclass plus an entry in
  `_TRANSFER_ERROR_STATUS` in `app/main.py`. Update
  `docs/business-rules.md` to match.
- To change the step-up threshold, edit `STEP_UP_AUTH_THRESHOLD`. The
  dashboard mirrors `500000` in `app/static/app.js` and
  `app/static/index.html`; update those to stay consistent.
- To change the daily-limit default, edit
  `DAILY_TRANSFER_LIMIT_DEFAULT` and the seed data in
  `app/database.py`.
- To support non-`completed` statuses (e.g. pending), the transaction
  block and `_transferred_today` (which filters on `status = 'completed'`)
  both need updating.

## Key source files

- `app/transfers/service.py` — `TransferService`, error hierarchy,
  `Transfer`, thresholds.
- `docs/business-rules.md` — the authoritative, ordered rule list.
- `app/main.py` — `POST /transfers` route and `_TRANSFER_ERROR_STATUS`.
- `app/schemas.py` — `TransferRequest`, `TransferResponse`.
- `tests/test_transfers.py` — service-layer rule and boundary tests.
- `tests/test_transfers_api.py` — HTTP-level integration tests.
- `tests/test_api_transfers.py` — auth and ownership gate tests.

## Related pages

- [Accounts](features--accounts) — balance reads and writes.
- [Authentication](features--authentication) — step-up verification.
- [Notifications](features--notifications) — success events.
- [Architecture](overview--architecture) — request flow for transfers.
- [Glossary](overview--glossary) — Transfer, Daily transfer limit,
  Step-up authentication.
