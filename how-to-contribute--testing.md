# Testing

The project has three test layers that mirror the source layout: service
unit tests, HTTP integration tests, and a browser E2E test. All tests live
under `tests/` and are configured in `pyproject.toml`
(`[tool.pytest.ini_options]` sets `testpaths = ["tests"]`).

## The three layers

| Layer | Files | What it exercises | How it runs |
| --- | --- | --- | --- |
| Service (unit) | `tests/test_transfers.py`, `tests/test_accounts.py` | Domain services directly, with a fresh in-memory database | `pytest tests/test_transfers.py` |
| HTTP (integration) | `tests/test_transfers_api.py`, `tests/test_api_transfers.py`, `tests/test_auth.py` | FastAPI routes through `TestClient`, including auth and ownership gates | `pytest tests/test_transfers_api.py` |
| Browser (E2E) | `tests/e2e/test_ui.py` | A real Chromium browser driving a live uvicorn process through the dashboard | `pytest tests/e2e` |

There is no separate `accounts` HTTP test file; account endpoint coverage
lives in `tests/test_accounts.py`, which uses the same `TestClient` fixtures
as the other HTTP tests.

## Fixtures and isolation

`tests/conftest.py` provides the shared fixtures. Each test gets a fresh,
isolated in-memory database:

- `client` calls `database.reset_database()` and then `main._build_services()`
  so the FastAPI app's service singletons point at the new connection. This is
  the single most important isolation mechanism — without it, tests would
  share state across cases.
- `auth_headers` logs in the seeded Alice account (account `1`, PIN `1234`)
  and returns `{"Authorization": "Bearer <token>"}`.
- `make_auth_headers` is a factory for acting as a different seeded account
  (e.g. Bob/account `2` for insufficient-balance, Carol/account `3` for the
  frozen rule).

Service-layer tests in `tests/test_transfers.py` build their own
`TransferService` against a freshly reset connection rather than using the
`client` fixture, because they call the service directly without HTTP.

The seed data comes from `app/database.py` (`_seed`). Account 3 is seeded
frozen so the frozen-account rule has something to exercise out of the box.
See [Architecture](overview--architecture) for the persistence lifecycle.

## What each layer covers

### Service layer (`tests/test_transfers.py`)

This is the most thorough file. It exercises `TransferService.create_transfer`
directly and covers every business rule in `docs/business-rules.md`,
including boundary conditions:

- Successful transfer moves funds and records a row.
- Amount validation (zero and negative).
- Self-transfer rejection.
- Frozen source cannot send; frozen account can receive.
- Missing source and destination accounts.
- Balance boundaries (entire balance succeeds; balance plus one fails).
- Step-up authentication: just below threshold needs no code, at threshold
  without code fails, wrong code fails, valid code succeeds, code is
  single-use.
- Daily limit: cumulative transfers over the limit fail, exactly at the
  limit succeeds, failed transfers do not count toward the limit.
- Side effects: a successful transfer records a row and notifies both
  parties; a failed transfer has no side effects (no balance change, no
  transfer row, no notifications).

### HTTP layer

- `tests/test_transfers_api.py` — the hardened transfer API: health,
  step-up endpoint, successful transfer, unowned source returns 403, missing
  destination returns 404, insufficient balance returns 422, frozen source
  returns 403, threshold without code returns 401, threshold with valid code
  succeeds.
- `tests/test_api_transfers.py` — auth and ownership gates: transfer
  requires authentication, cannot be started from another account, unowned
  source is rejected with 403.
- `tests/test_accounts.py` — account lookup, 404 for missing account, 401
  without auth, 403 when viewing another user's account.
- `tests/test_auth.py` — login with valid credentials returns a token,
  wrong pin is rejected, step-up requires authentication.

> The HTTP layer deliberately does not re-test rules that cannot be reached
> through the ownership gate (for example, a non-existent *source* account
  is rejected with 403 before any existence check could leak which account
  IDs exist). Those rules are covered at the service layer. See
  [Security](security) for the ownership model.

### Browser layer (`tests/e2e/test_ui.py`)

A single test, `test_user_can_log_in_and_complete_a_transfer`, starts a real
uvicorn process on `127.0.0.1:8765`, drives Chromium through the Japanese
dashboard, logs in as account `1`, verifies the balance, completes a
¥10,000 transfer, and asserts the updated balance. It writes a success
screenshot and a video under the artifacts directory, and a failure
screenshot on error. See [Debugging](how-to-contribute--debugging) for artifact handling.

## Running tests

```bash
# All tests
pytest

# With coverage
pytest --cov=app
pytest --cov=app --cov-report=term-missing

# Just one layer
pytest tests/test_transfers.py
pytest tests/test_transfers_api.py
pytest tests/e2e
```

CI runs `python -m pytest --cov=app --cov-report=term-missing` and pipes the
output to `coverage.txt`, then writes it to the GitHub job summary. Run the
same command locally to match CI exactly.

## Browser E2E options

```bash
python -m playwright install chromium   # first time only
pytest tests/e2e
```

Environment variables:

- `E2E_HEADFUL=1` — show the browser window (adds `slow_mo` for visibility).
- `E2E_ARTIFACTS_DIR=<path>` — override the default `test-results/ui/`
  output directory for screenshots and videos.

Each run writes screenshots and a browser video under the artifacts
directory. On failure it writes `transfer-failure.png` before re-raising.
See [Debugging](how-to-contribute--debugging) for how to read these.

## Adding a test

Follow the existing split:

- **Pure business logic** (no HTTP): add a function to the matching
  `tests/test_<domain>.py`, build the service with a fresh connection, and
  assert on the service return value or raised exception. Use the
  `transfer_service` fixture pattern as a template.
- **HTTP behavior** (status codes, auth, ownership): add a function to
  `tests/test_<domain>_api.py` (or `tests/test_accounts.py` /
  `tests/test_auth.py`), use the `client` and `auth_headers` /
  `make_auth_headers` fixtures, and assert on `response.status_code` and
  `response.json()["detail"]`.
- **UI behavior**: extend `tests/e2e/test_ui.py`. Prefer Playwright role and
  test-id selectors (the dashboard uses `data-testid` attributes such as
  `account-balance`) over brittle CSS paths.

See [Patterns and conventions](how-to-contribute--patterns-and-conventions) for the test
style the codebase expects, and [Tooling](how-to-contribute--tooling) for the pytest and
Playwright configuration.

## Related pages

- [Development workflow](how-to-contribute--development-workflow)
- [Debugging](how-to-contribute--debugging)
- [Patterns and conventions](how-to-contribute--patterns-and-conventions)
- [Tooling](how-to-contribute--tooling)
- [Transfer rules](features--transfers)
- [Security](security)
