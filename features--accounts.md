# Accounts

Active contributors: Takafumi Ikeda

The accounts domain owns reading account records and applying signed
balance changes. It is the single mutation path the transfer service uses
when moving money, so balance writes are centralized rather than scattered
across services.

## Purpose

`AccountService` provides read access to account rows and a single
`adjust_balance` mutation. Keeping balance mutation here means the transfer
service never writes SQL of its own; it asks `AccountService` to debit and
credit accounts within a transaction.

## Directory layout

| Path | Role |
| --- | --- |
| `app/accounts/__init__.py` | Empty package marker. |
| `app/accounts/service.py` | `Account` dataclass, `AccountNotFoundError`, and `AccountService`. |

## Key abstractions

- `Account` (`app/accounts/service.py`) — a dataclass with `id`,
  `owner_name`, `balance`, `is_frozen`, and `daily_limit`. It does not
  carry the PIN; the PIN stays in the row and is only read by
  `AuthService`.
- `AccountNotFoundError` (`app/accounts/service.py`) — raised by
  `get_account` when an `account_id` has no row. The transfer service
  re-wraps this into `SourceAccountNotFoundError` or
  `DestinationAccountNotFoundError`.
- `AccountService` (`app/accounts/service.py`) — constructed with a
  SQLite connection (defaults to the shared connection from
  `app/database.py`).

## How it works

`get_account(account_id)` runs a parameterized `SELECT` and maps the row to
an `Account`, converting the integer `is_frozen` column to a bool. It raises
`AccountNotFoundError` when the row is missing.

`account_exists(account_id)` is a convenience wrapper that returns a bool
instead of raising.

`adjust_balance(account_id, delta, *, commit=True)` runs
`UPDATE accounts SET balance = balance + ? WHERE id = ?`. The `delta` is
signed: the transfer service passes `-amount` for the source and `+amount`
for the destination. It does **not** re-validate the resulting balance;
callers are expected to have validated the transfer first. The `commit`
flag lets the transfer service stage two balance updates plus a transfer
row insert in one transaction and commit once at the end.

## Integration points

- **Transfers**: `TransferService` (`app/transfers/service.py`) calls
  `get_account` to load the source and destination, then calls
  `adjust_balance` twice inside a `BEGIN`/`commit` block. See
  [Transfers](features--transfers).
- **HTTP**: `GET /accounts/{account_id}` in `app/main.py` calls
  `get_account` and maps the result to an `AccountResponse`
  (`app/schemas.py`). The route enforces that the authenticated account can
  only read its own record.
- **Persistence**: rows live in the `accounts` table created and seeded by
  `app/database.py`. See [Architecture](overview--architecture).

## Entry points for modification

- To add account fields, extend the `SELECT` in `get_account`, the `Account`
  dataclass, the `accounts` table schema in `app/database.py`, and
  `AccountResponse` in `app/schemas.py`.
- To change how balances are mutated, edit `adjust_balance`. Note the
  transfer service relies on the `commit=False` behavior for atomic
  debit/credit/insert.
- To add new account-level rules (e.g. a minimum-balance check), the
  natural home is the transfer validation pipeline in
  `app/transfers/service.py`, not `AccountService`, which stays a thin
  data-access object.

## Key source files

- `app/accounts/service.py` — `Account`, `AccountNotFoundError`,
  `AccountService`.
- `app/database.py` — `accounts` table schema and seed data.
- `app/schemas.py` — `AccountResponse` Pydantic model.
- `app/main.py` — `GET /accounts/{account_id}` route and ownership gate.
- `tests/test_accounts.py` — HTTP tests for account lookup, auth, and
  ownership.

## Related pages

- [Transfers](features--transfers) — the caller of `adjust_balance`.
- [Authentication](features--authentication) — reads the `pin` column.
- [Architecture](overview--architecture) — persistence and lifecycle.
- [Glossary](overview--glossary) — Account, Frozen account.
