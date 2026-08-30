# Debugging

This page covers how to inspect service state, reproduce failures, and read
the artifacts the test suite produces. The service is small and runs
in-process, so most debugging is direct: print the database, call a service
method, or watch the browser.

## Inspecting in-memory state

All state lives in the single in-memory SQLite connection from
`app/database.py`. From a Python shell or a scratch test you can read it
directly:

```python
from app import database
from app.accounts.service import AccountService

conn = database.get_connection()
rows = conn.execute("SELECT id, owner_name, balance, is_frozen FROM accounts").fetchall()
for r in rows:
    print(dict(r))
```

`conn.row_factory = sqlite3.Row` is set in `_create_connection`, so rows
behave like dicts. The two tables are `accounts` and `transfers` (see
`_create_schema` in `app/database.py`).

To start from a clean slate, call `database.reset_database()` and then
`main._build_services()` — this is exactly what the `client` fixture in
`tests/conftest.py` does. Do not assume a fresh import gives you isolated
state; the module-level `_connection` is reused.

## Reproducing a service-layer failure

Service-layer tests build the service directly, which makes failures easy
to reproduce in a REPL:

```python
from app import database
from app.accounts.service import AccountService
from app.auth.service import AuthService
from app.notifications.service import NotificationService
from app.transfers.service import TransferService

conn = database.reset_database()
svc = TransferService(
    account_service=AccountService(conn),
    auth_service=AuthService(conn),
    notification_service=NotificationService(),
    connection=conn,
)
svc.create_transfer(source_account_id=1, destination_account_id=2, amount=10_000)
print(svc.accounts.get_account(1).balance)
```

Each transfer rule raises a specific exception (see
`app/transfers/service.py` and `docs/business-rules.md`). If a test fails,
check which exception type it expected versus what was raised — the
exception class names map directly to the business rules. See
[Transfer rules](features--transfers) for the validation order.

## Reproducing an HTTP failure

HTTP tests use `fastapi.testclient.TestClient`. To reproduce a failing HTTP
test interactively, mirror the `client` fixture:

```python
from app import database, main
from fastapi.testclient import TestClient

database.reset_database()
main._build_services()
client = TestClient(main.app)

resp = client.post("/auth/login", json={"account_id": 1, "pin": "1234"})
token = resp.json()["token"]
headers = {"Authorization": f"Bearer {token}"}

print(client.get("/accounts/1", headers=headers).json())
```

If you skip `reset_database()` and `_build_services()`, you may be hitting
leftover state from a previous test in the same process. The service
singletons (`main.account_service`, `main.transfer_service`, etc.) are
rebuilt by `_build_services`, so they must be refreshed whenever the
connection is reset.

## Mapping HTTP status codes to errors

`app/main.py` translates service exceptions to HTTP status codes via the
`_TRANSFER_ERROR_STATUS` table. If an endpoint returns an unexpected code,
check that table first:

| Exception | Status |
| --- | --- |
| `AccountNotFoundError` | 404 |
| `InvalidAmountError` | 422 |
| `SelfTransferError` | 422 |
| `SourceAccountFrozenError` | 403 |
| `SourceAccountNotFoundError` | 404 |
| `DestinationAccountNotFoundError` | 404 |
| `InsufficientBalanceError` | 422 |
| `DailyLimitExceededError` | 422 |
| `StepUpAuthenticationRequiredError` | 401 |

Auth and ownership failures are raised directly in `app/main.py` (401 for
missing/invalid tokens, 403 for acting on another account). See
[Security](security) and the [API reference](api).

## Debugging the dashboard UI

The dashboard has no build step. Edit `app/static/index.html`,
`app/static/app.js`, and `app/static/styles.css`, then reload
`http://127.0.0.1:8000/`. `app.js` keeps a small `state` object (`token`,
`accountId`, `account`) and calls the API with `fetch`; errors surface via
`setMessage(selector, message, type)`.

To watch the UI flow step by step, run the browser test headful:

```bash
E2E_HEADFUL=1 pytest tests/e2e
```

This launches a visible Chromium window with a short `slow_mo` so you can
see each interaction. See [Web dashboard](features--web-dashboard) for
the UI structure.

## Reading E2E artifacts

The browser test writes artifacts to `test-results/ui/` by default
(overridable with `E2E_ARTIFACTS_DIR`):

- `transfer-success.png` — full-page screenshot after a successful transfer.
- `transfer-failure.png` — full-page screenshot captured in the `except`
  block before the test re-raises.
- `videos/` — a Playwright browser video of the run.

CI uploads the whole `test-results/` directory as an `e2e-artifacts` artifact
(see `.github/workflows/ci.yml`). Download the artifact from the GitHub run
to inspect a failure that only reproduces in CI. The `docs/ui/` directory in
the repo holds the committed `transfer-success.png` used by the README.

## Common pitfalls

- **Stale service singletons**: after `reset_database()`, always call
  `main._build_services()` (or build a local service with the new
  connection). Otherwise the app still points at the old, closed connection.
- **Daily limit uses UTC midnight**: `_transferred_today` in
  `app/transfers/service.py` filters `transfers.created_at` by the current
  UTC date prefix. A test that depends on the daily total can behave
  differently near UTC midnight.
- **Step-up codes are single use**: `verify_step_up_code` deletes the
  challenge after one successful verification. Reusing a code raises
  `StepUpAuthenticationRequiredError`.
- **Frozen accounts can receive**: the frozen check only applies to the
  source. If a test expects a frozen destination to fail, that is a bug in
  the test, not the service.
- **Ownership gate before existence**: the API returns 403 (not 404) for an
  unowned source account, intentionally, to avoid leaking which account IDs
  exist. See [Security](security).

## Related pages

- [Testing](how-to-contribute--testing)
- [Development workflow](how-to-contribute--development-workflow)
- [Patterns and conventions](how-to-contribute--patterns-and-conventions)
- [Tooling](how-to-contribute--tooling)
- [Transfer rules](features--transfers)
- [Security](security)
