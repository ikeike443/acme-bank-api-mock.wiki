# Configuration

Acme Bank API Mock has no configuration file and reads no application
settings from the environment at runtime. Behavior is governed by Python
constants in the source, by seed data in `app/database.py`, and by a small
number of environment variables that only affect the browser E2E test.

This page lists every value a contributor may need to find or change. When a
value is also mirrored in the static UI, that is called out so the two stay
in sync.

## Runtime constants

### Transfer thresholds

Defined in `app/transfers/service.py`.

| Constant | Value | Unit | Purpose |
| --- | --- | --- | --- |
| `DAILY_TRANSFER_LIMIT_DEFAULT` | `1_000_000` | JPY | Default daily outgoing transfer limit. Note: every seeded account overrides this with its own `daily_limit`, so this constant is currently not read by any code path. It exists as documentation of the intended default. |
| `STEP_UP_AUTH_THRESHOLD` | `500_000` | JPY | Transfers with `amount >= STEP_UP_AUTH_THRESHOLD` require a valid step-up code. |

The step-up threshold is mirrored in the dashboard UI:

- `app/static/app.js` — `updateStepUpVisibility` hides the step-up code
  field when `amount < 500000`.
- `app/static/index.html` — the step-up area is hidden by default and
  revealed by `app.js`.

Changing `STEP_UP_AUTH_THRESHOLD` without updating `app.js` will desync the
UI prompt from the server rule. See [Pitfalls](background--pitfalls).

### Authentication

Defined in `app/auth/service.py`.

| Constant | Value | Unit | Purpose |
| --- | --- | --- | --- |
| `STEP_UP_CODE_TTL_MINUTES` | `5` | minutes | Lifetime of a step-up challenge. `request_step_up_code` sets `expires_at = now + TTL`; `verify_step_up_code` rejects codes past `expires_at`. |

The `expires_in_minutes` field of `StepUpResponse` (`app/schemas.py`) is a
hardcoded default of `5` and is not derived from `STEP_UP_CODE_TTL_MINUTES`.
Changing the constant does not change the API response value.

### Session tokens

`AuthService.login` (`app/auth/service.py`) mints an opaque session token
from a UUID. Tokens are kept in an in-memory `dict[str, int]` mapping token
to account id. There is no expiry for session tokens; they live until the
process exits or `reset_database()` rebuilds the service.

## Seed data

Defined in `app/database.py`, function `_seed`. The database is reseeded on
every fresh connection (startup and each `reset_database()` call).

| id | owner_name | balance (JPY) | is_frozen | daily_limit (JPY) | pin |
| --- | --- | --- | --- | --- | --- |
| 1 | Alice Tanaka | 2,000,000 | false | 1,000,000 | `1234` |
| 2 | Bob Yamada | 500,000 | false | 1,000,000 | `1234` |
| 3 | Carol Suzuki | 100,000 | **true** | 1,000,000 | `1234` |
| 4 | Acme Corp Escrow | 10,000,000 | false | 5,000,000 | `9999` |

Notes:

- Account 3 is seeded frozen so the frozen-source business rule has a
  ready-made fixture. It can still receive funds.
- Account 4 has a higher daily limit (`5,000,000`) and a different PIN
  (`9999`), useful for testing the daily-limit and credential rules.
- All amounts are integer JPY. The `balance` and `daily_limit` columns are
  `INTEGER NOT NULL` in the schema.

## Database connection

Defined in `app/database.py`.

| Setting | Value | Source |
| --- | --- | --- |
| Database | `:memory:` SQLite | `_create_connection` |
| `check_same_thread` | `False` | `_create_connection` |
| `row_factory` | `sqlite3.Row` | `_create_connection` |
| Lifecycle | Single module-level connection | `_connection` global |

`check_same_thread=False` is required because FastAPI serves requests on
threads from a thread pool while the connection is shared module-wide.
SQLite's default same-thread check would raise otherwise. See
[Pitfalls](background--pitfalls) for the concurrency caveat this
introduces.

`get_connection()` lazily creates the connection on first access.
`reset_database()` closes any existing connection and creates a fresh one;
tests call it (then `main._build_services()`) to start each case from known
data.

## HTTP and server settings

| Setting | Value | Source |
| --- | --- | --- |
| App title | `Acme Bank API` | `app/main.py` `FastAPI(title=...)` |
| App version | `0.1.0` | `app/main.py` `FastAPI(version=...)` and `pyproject.toml` |
| Static mount path | `/static` | `app/main.py` `app.mount("/static", ...)` |
| Dashboard route | `/` | `app/main.py` `@app.get("/")` |
| Interactive docs | `/docs` | FastAPI default (enabled) |
| Health route | `/health` | `app/main.py` `@app.get("/health")` |

The README and getting-started docs run the server with
`uvicorn app.main:app --reload` on the default port `8000`. No port or host
is configured in the application; it is supplied on the uvicorn command
line. The E2E test launches its own server on `127.0.0.1:8765` (see below).

## Environment variables

The application itself reads no environment variables. The only env vars
in the project affect the Playwright browser test in
`tests/e2e/test_ui.py`.

| Variable | Default | Effect |
| --- | --- | --- |
| `E2E_HEADFUL` | unset (headless) | Set to `1`, `true`, or `yes` to run the browser visibly with a `slow_mo` of 100 ms. |
| `E2E_ARTIFACTS_DIR` | `test-results` | Base directory for screenshots and videos; the test writes under `<dir>/ui/`. |

CI (`.github/workflows/ci.yml`) does not set either variable, so browser
tests run headless with artifacts under `test-results/ui/`.

## Pydantic validation constraints

Defined in `app/schemas.py`.

| Model | Field | Constraint |
| --- | --- | --- |
| `TransferRequest` | `amount` | `Field(gt=0)` — must be strictly positive. This mirrors the service-layer `InvalidAmountError` check. |
| `TransferRequest` | `step_up_code` | `str \| None = None` — optional. |
| `StepUpResponse` | `expires_in_minutes` | `int = 5` — hardcoded default, not bound to `STEP_UP_CODE_TTL_MINUTES`. |

All other fields are plain typed attributes with no extra constraints.

## Related pages

- [Data models](reference--data-models) — the table and object shapes these values
  populate.
- [Dependencies](reference--dependencies) — the libraries that run this code.
- [Transfers](features--transfers) — how the thresholds are enforced.
- [Authentication](features--authentication) — session and step-up
  lifecycle.
- [Pitfalls](background--pitfalls) — sync and concurrency traps around
  these values.
