# Patterns and conventions

This page documents the structural patterns the codebase already follows, so
new changes stay consistent with it. The core idea: `app/main.py` is a thin
HTTP translation layer, each domain owns a `service.py` with its business
logic, and tests mirror that split.

## Layering

```text
HTTP (app/main.py, app/schemas.py)
        |  translates requests/responses, enforces auth + ownership
        v
Domain services (app/<domain>/service.py)
        |  holds business logic, raises domain exceptions
        v
Storage (app/database.py)  +  collaborators (other services)
```

- The HTTP layer does not contain business logic. It validates input with
  Pydantic models (`app/schemas.py`), resolves the Bearer token to an
  account, enforces ownership, calls one service method, and translates the
  returned exception into a status code.
- Domain services do not know about HTTP. They raise plain Python exceptions
  (subclasses of `TransferError` for transfers, `AccountNotFoundError` and
  `InvalidCredentialsError` elsewhere) and let the HTTP layer decide the
  status code.
- `TransferService` is the only service that depends on the others: it
  reads balances through `AccountService`, verifies step-up codes through
  `AuthService`, and emits events through `NotificationService`. The other
  services do not depend on each other.

See [Architecture](overview--architecture) for the diagram and request
flow.

## Service pattern

Each domain folder under `app/` contains an `__init__.py` and a `service.py`.
The service:

- Takes its dependencies (usually the SQLite `connection`, and for
  `TransferService` the collaborating services) via the constructor, with
  sensible defaults that fall back to `get_connection()` / a fresh service.
- Reads and writes through the shared connection rather than opening its own.
- Returns plain `dataclass` objects (`Account`, `Transfer`, `Notification`,
  `StepUpChallenge`) rather than ORM rows or dicts.
- Raises a specific exception class for each failure mode, with a message
  safe to surface to the client (the HTTP layer puts it in `detail`).

Example skeleton matching `app/transfers/service.py`:

```python
class TransferError(Exception):
    """Base class for all transfer validation/failure errors."""

class SomeRuleError(TransferError):
    """Raised when ..."""

class TransferService:
    def __init__(self, account_service=None, auth_service=None,
                 notification_service=None, connection=None):
        self._conn = connection or get_connection()
        self.accounts = account_service or AccountService(self._conn)
        # ...

    def create_transfer(self, source_account_id, destination_account_id,
                        amount, step_up_code=None) -> Transfer:
        # validate rules in order, raising specific exceptions
        # then mutate balances + insert row inside a transaction
        ...
```

## Error translation

`app/main.py` keeps an explicit `_TRANSFER_ERROR_STATUS` dict mapping each
transfer exception class to its HTTP status code, then catches the whole
tuple:

```python
_TRANSFER_ERROR_STATUS = {
    AccountNotFoundError: 404,
    InvalidAmountError: 422,
    SelfTransferError: 422,
    SourceAccountFrozenError: 403,
    SourceAccountNotFoundError: 404,
    DestinationAccountNotFoundError: 404,
    InsufficientBalanceError: 422,
    DailyLimitExceededError: 422,
    StepUpAuthenticationRequiredError: 401,
}

except tuple(_TRANSFER_ERROR_STATUS) as exc:
    status_code = _TRANSFER_ERROR_STATUS[type(exc)]
    raise HTTPException(status_code=status_code, detail=str(exc)) from exc
```

When you add a new business rule, add its exception class in the service,
append it to this dict, and add a test for the new status code. Keep the
exception message client-safe — it is returned verbatim in the `detail`
field. See [Security](security) for why some existence checks are
intentionally hidden behind the ownership gate.

## Auth and ownership gates

Every protected route in `app/main.py` starts with the same two steps:

1. `_require_authenticated_account(authorization)` resolves the Bearer token
   to an account id, raising 401 if the header is missing or the token is
   invalid.
2. The handler compares the route's target account (`account_id` for
   `GET /accounts/{account_id}`, `source_account_id` for `POST /transfers`,
   `account_id` for `POST /auth/step-up`) against the authenticated account
   and raises 403 if they differ.

New protected endpoints must follow this pattern. Do not skip the ownership
check even for read-only endpoints. See [Security](security).

## Request/response models

All request and response shapes live in `app/schemas.py` as Pydantic
`BaseModel` subclasses. Notable conventions:

- `TransferRequest.amount` uses `Field(gt=0)`, so FastAPI rejects
  non-positive amounts with a 422 before the service is even called. The
  service still re-checks `amount <= 0` defensively.
- Optional fields use `str | None = None` (e.g. `step_up_code`).
- Response models are explicit (`AccountResponse`, `TransferResponse`,
  etc.) and set as the route's `response_model`, so FastAPI validates and
  filters the output shape.

## Transactions and side effects

`TransferService.create_transfer` wraps the balance mutation and the
transfer-row insert in a single transaction:

```python
self._conn.execute("BEGIN")
self.accounts.adjust_balance(source_account_id, -amount, commit=False)
self.accounts.adjust_balance(destination_account_id, amount, commit=False)
cursor = self._conn.execute("INSERT INTO transfers ...", (...))
self._conn.commit()
```

`AccountService.adjust_balance` takes a `commit` flag so the transfer
service can stage both adjustments and commit once. Notifications are emitted
only after the commit succeeds, so a failed transfer has no side effects
(this is asserted in `tests/test_transfers.py`). When adding a new mutation,
follow the same pattern: validate first, mutate inside a transaction, emit
side effects only after commit.

## Test patterns

Tests mirror the source split and follow these conventions:

- **Service tests** (`tests/test_transfers.py`, `tests/test_accounts.py`)
  build the service against `database.reset_database()` and assert on return
  values or raised exceptions. They do not import `app.main`.
- **HTTP tests** (`tests/test_*_api.py`, `tests/test_accounts.py`,
  `tests/test_auth.py`) use the `client`, `auth_headers`, and
  `make_auth_headers` fixtures from `tests/conftest.py` and assert on
  `response.status_code` and `response.json()["detail"]`.
- Each test function is named `test_<scenario_in_snake_case>` and asserts
  one behavior. Boundary tests are explicit (e.g. "just below threshold",
  "exactly at daily limit", "balance plus one fails").
- Failed-transfer tests assert no side effects (balance unchanged, no
  transfer row, no notifications) — not just that an exception was raised.

See [Testing](how-to-contribute--testing) for the fixture details and [Debugging](how-to-contribute--debugging)
for reproducing failures.

## UI conventions

The dashboard in `app/static/` is plain HTML/JS/CSS with no framework or
build step:

- `app.js` keeps a `state` object and uses a small `api(path, options)`
  helper that attaches the `Authorization` header and throws on non-2xx.
- User-facing strings are in Japanese. Status messages use
  `setMessage(selector, message, type)` with `type` of `"error"` or
  `"success"`.
- Amounts are formatted with `Intl.NumberFormat("ja-JP", { currency: "JPY" })`.
- Stable elements use `data-testid` attributes (e.g. `account-balance`) so
  the E2E test can target them without brittle CSS. Add a `data-testid` when
  you introduce an element the browser test needs to assert on.

See [Web dashboard](features--web-dashboard) for the full UI flow.

## Related pages

- [Development workflow](how-to-contribute--development-workflow)
- [Testing](how-to-contribute--testing)
- [Debugging](how-to-contribute--debugging)
- [Tooling](how-to-contribute--tooling)
- [Architecture](overview--architecture)
- [Transfer rules](features--transfers)
- [API reference](api)
- [Security](security)
