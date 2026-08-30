# Deployment

The Acme Bank API is a local development sandbox. It is not designed for
production deployment. This page documents how the service is packaged, how
CI runs, and the deployment limitations that follow from the sandbox
architecture.

## Packaging

The project is defined in `pyproject.toml` as a setuptools package:

| Property | Value | Source |
| --- | --- | --- |
| Name | `acme-bank-api` | `pyproject.toml` |
| Version | `0.1.0` | `pyproject.toml` |
| Python requirement | `>=3.12` | `pyproject.toml` |
| Runtime dependencies | `fastapi>=0.115`, `uvicorn[standard]>=0.30`, `pydantic>=2.7` | `pyproject.toml` |
| Dev dependencies | `pytest>=8.0`, `pytest-cov>=5.0`, `httpx>=0.27`, `playwright>=1.50` | `pyproject.toml` |
| Package discovery | `app*` | `[tool.setuptools.packages.find]` in `pyproject.toml` |
| Static assets | `app/static/*` included as package data | `[tool.setuptools.package-data]` in `pyproject.toml` |

The recommended install is editable mode with dev extras:

```bash
pip install -e ".[dev]"
```

## Running the service

The application is served by Uvicorn from the ASGI app object in
`app/main.py`:

```bash
uvicorn app.main:app --reload
```

The service listens on `http://127.0.0.1:8000` by default. The `--reload`
flag enables auto-restart on code changes for development.

The E2E test in `tests/e2e/test_ui.py` starts the server programmatically
with `uvicorn app.main:app --host 127.0.0.1 --port 8765`, polling
`/health` until the server is ready.

## CI

Continuous integration is defined in `.github/workflows/ci.yml`. The
workflow is named `CI` and triggers on:

- Push to `main`
- Push to `claude/**` branches
- Any pull request

### CI job: `test`

The single `test` job runs on `ubuntu-latest` and performs these steps:

| Step | Action | Details |
| --- | --- | --- |
| Checkout | `actions/checkout@v4` | |
| Setup Python | `actions/setup-python@v5` | Python `3.12` |
| Install dependencies | `pip install -e ".[dev]"` | Installs the package in editable mode with dev extras |
| Install browser | `python -m playwright install --with-deps chromium` | Installs Chromium and system libraries |
| Run tests with coverage | `python -m pytest --cov=app --cov-report=term-missing` | Piped through `tee coverage.txt` with `set -o pipefail` |
| Upload E2E artifacts | `actions/upload-artifact@v4` | Uploads `test-results/` as `e2e-artifacts`; `if: always()` and `if-no-files-found: ignore` |
| Coverage to job summary | Appends coverage report to `$GITHUB_STEP_SUMMARY` | `if: always()` |

The `if: always()` conditions on the artifact upload and summary steps
ensure they run even when tests fail.

### Test configuration

`pyproject.toml` configures pytest with `testpaths = ["tests"]`. The test
suite has three layers:

| Layer | Files | What it covers |
| --- | --- | --- |
| HTTP integration | `tests/test_auth.py`, `tests/test_accounts.py`, `tests/test_api_transfers.py`, `tests/test_transfers_api.py` | Route behavior, auth gates, ownership, status codes |
| Service unit | `tests/test_transfers.py` | Business rules at the `TransferService` layer |
| Browser E2E | `tests/e2e/test_ui.py` | Full login-to-transfer flow via Playwright |

The test fixtures in `tests/conftest.py` provide a `TestClient` backed by a
fresh in-memory database for each test, using `database.reset_database()` and
`main._build_services()`.

## Deployment limitations

The service is a sandbox and must not be deployed as a production banking
system. The following limitations are structural.

### In-memory database

`app/database.py` creates a `:memory:` SQLite connection with
`check_same_thread=False`. All data — accounts, balances, transfers — is
lost when the process exits. There is no persistent database, no migration
system, and no connection pooling. The connection is a single shared global
(`_connection`) in `app/database.py`, which is not safe for horizontal
scaling.

### No production server configuration

The service is run via `uvicorn app.main:app --reload`, which is a
development server. There is no production WSGI/ASGI server configuration,
no worker process management, no graceful shutdown handling, and no
reverse proxy configuration. The `--reload` flag is a development feature
and should not be used in any shared environment.

### No secrets management

PINs are hardcoded in seed data in `app/database.py`. There is no
environment variable or secrets manager integration for credentials,
tokens, or database configuration. The `STEP_UP_CODE_TTL_MINUTES` and
`STEP_UP_AUTH_THRESHOLD` constants in `app/auth/service.py` and
`app/transfers/service.py` are compile-time constants with no runtime
configuration.

### No health monitoring beyond liveness

`GET /health` in `app/main.py` returns a static `{"status": "ok"}`. It does
not check database connectivity (since the database is in-memory and always
available), background worker health, or external dependencies. There is
no readiness probe or metrics endpoint.

### Single-process state

Authentication sessions (`AuthService._sessions`), step-up challenges
(`AuthService._step_up_challenges`), and notifications
(`NotificationService._notifications`) are all in-memory Python objects.
Running multiple worker processes or instances would result in
inconsistent state — a token issued by one process would not be recognized
by another. The service is strictly single-process.

### No Dockerfile or deployment manifest

The repository contains no `Dockerfile`, `docker-compose.yml`, Kubernetes
manifests, or any infrastructure-as-code. The only execution path is local
`uvicorn` or the CI test job.

### No TLS or network hardening

The service binds to `127.0.0.1` by default. There is no TLS termination,
no CORS configuration, and no rate limiting middleware. See
[Security](security) for the full list of sandbox security boundaries.

## Related pages

- [Security](security) — sandbox security boundaries and threat model
- [Getting started](overview--getting-started) — local setup and running the server
- [Architecture](overview--architecture) — persistence lifecycle and service boundaries
- [API overview](api) — service wiring and endpoint summary
