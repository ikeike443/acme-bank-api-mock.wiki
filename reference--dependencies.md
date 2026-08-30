# Dependencies

All dependencies are declared in `pyproject.toml`. The project targets
Python 3.12 or newer (`requires-python = ">=3.12"`). There is no
`requirements.txt` or lockfile; installs resolve the declared ranges.

## Runtime dependencies

Declared under `[project].dependencies`.

| Package | Constraint | Used by | Purpose |
| --- | --- | --- | --- |
| `fastapi` | `>=0.115` | `app/main.py` | The web framework. Provides `FastAPI`, routing, `Header`, `HTTPException`, `StaticFiles`, and `FileResponse`. |
| `uvicorn[standard]` | `>=0.30` | run command, E2E test | ASGI server. The `[standard]` extra pulls in the performant loop and tooling. Run as `uvicorn app.main:app`. The E2E test (`tests/e2e/test_ui.py`) launches `python -m uvicorn app.main:app` directly. |
| `pydantic` | `>=2.7` | `app/schemas.py`, FastAPI | Pydantic v2 powers request/response validation and the `BaseModel` schemas. `Field(gt=0)` on `TransferRequest.amount` relies on v2. |

`pydantic` is also an implicit transitive dependency of FastAPI; it is
listed explicitly so the v2 API and `Field` constraints are pinned.

## Development dependencies

Declared under `[project.optional-dependencies].dev` and installed with
`pip install -e ".[dev]"`.

| Package | Constraint | Used by | Purpose |
| --- | --- | --- | --- |
| `pytest` | `>=8.0` | all tests under `tests/` | Test runner. Configured via `[tool.pytest.ini_options]` with `testpaths = ["tests"]`. |
| `pytest-cov` | `>=5.0` | CI, coverage runs | Coverage plugin. CI runs `pytest --cov=app --cov-report=term-missing`; local usage is `pytest --cov=app`. |
| `httpx` | `>=0.27` | `tests/conftest.py` and HTTP tests | Backs `fastapi.testclient.TestClient`, used by the `client` fixture and all `tests/test_*_api.py` / `test_accounts.py` / `test_auth.py` tests. |
| `playwright` | `>=1.50` | `tests/e2e/test_ui.py` | Browser automation for the dashboard E2E test. Chromium is installed separately via `python -m playwright install chromium`. |

## Build system

Declared under `[build-system]`.

| Item | Value |
| --- | --- |
| Backend | `setuptools.build_meta` |
| Build requirement | `setuptools>=68` |

Packaging is configured for setuptools:

- `[tool.setuptools.packages.find]` includes only `app*`, so the `tests`
  package is not installed.
- `[tool.setuptools.package-data]` ships `app/static/*` inside the wheel,
  so the dashboard assets are available after install, not just from the
  source tree.

## Implicit and standard-library dependencies

The application leans on the Python standard library rather than extra
packages for several things. These are not in `pyproject.toml` but are worth
knowing:

| Module | Used for |
| --- | --- |
| `sqlite3` | The in-memory database in `app/database.py`. |
| `uuid` | Session token generation in `AuthService.login`. |
| `random` / `string` | Six-digit step-up code generation in `AuthService.request_step_up_code`. |
| `datetime` | Timestamps in transfers, notifications, and step-up expiry. |
| `pathlib` | Locating the static directory in `app/main.py`. |
| `dataclasses` | `Account`, `Transfer`, `StepUpChallenge`, `Notification`. |

## CI-specific tooling

`.github/workflows/ci.yml` installs the dev extras plus Chromium with system
dependencies (`python -m playwright install --with-deps chromium`). The
workflow itself does not add any extra Python packages; it relies entirely
on the dev extras above.

## Related pages

- [Configuration](reference--configuration) — runtime values these libraries
  consume or expose.
- [Getting started](overview--getting-started) — install and run
  commands.
- [Pitfalls](background--pitfalls) — version and packaging traps.
