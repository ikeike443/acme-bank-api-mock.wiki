# Tooling

This page covers the project configuration and tooling: `pyproject.toml`,
pytest, Playwright, and the CI workflow. There is no linter, formatter, or
type checker configured — the project relies on pytest for correctness and
on the runtime being Python 3.12+.

## pyproject.toml

The whole project is defined in `pyproject.toml` at the repository root.

- **Name and metadata**: `name = "acme-bank-api"`, `version = "0.1.0"`,
  `requires-python = ">=3.12"`, `readme = "README.md"`.
- **Runtime dependencies**: `fastapi>=0.115`, `uvicorn[standard]>=0.30`,
  `pydantic>=2.7`.
- **Dev extras** (`[project.optional-dependencies].dev`): `pytest>=8.0`,
  `pytest-cov>=5.0`, `httpx>=0.27`, `playwright>=1.50`. Install with
  `pip install -e ".[dev]"`.
- **Build system**: setuptools (`requires = ["setuptools>=68"]`,
  `build-backend = "setuptools.build_meta"`).
- **Package discovery**: `[tool.setuptools.packages.find]` with
  `include = ["app*"]`, so only the `app` package tree is installed.
- **Package data**: `[tool.setuptools.package-data]` with
  `app = ["static/*"]`, so the dashboard assets ship with the package.
- **pytest config**: `[tool.pytest.ini_options]` with
  `testpaths = ["tests"]`.

There is no `requirements.txt`, no `setup.py`, no `tox.ini`, and no separate
lint/type-check config. Everything starts from `pyproject.toml`.

## pytest

pytest is configured entirely through `pyproject.toml`:

```toml
[tool.pytest.ini_options]
testpaths = ["tests"]
```

There is no `pytest.ini` or `conftest` at the repo root; the only
`conftest.py` is `tests/conftest.py`, which provides the `client`,
`auth_headers`, and `make_auth_headers` fixtures (see
[Testing](how-to-contribute--testing)).

Common commands:

```bash
pytest                                  # all tests
pytest --cov=app                        # with coverage
pytest --cov=app --cov-report=term-missing   # what CI runs
pytest tests/test_transfers.py          # one file
pytest tests/e2e                        # browser only
```

Coverage is measured against the `app` package. CI captures the
`term-missing` report so uncovered lines are visible in the job summary.

## Playwright and the browser test

The browser E2E test in `tests/e2e/test_ui.py` uses Playwright's sync API.
Chromium is installed out of band (not a pip dependency beyond the
`playwright` package):

```bash
python -m playwright install chromium
# or, on Linux without browser libraries:
python -m playwright install --with-deps chromium
```

The test launches its own uvicorn subprocess on `127.0.0.1:8765` and polls
`/health` until it is ready, so it does not depend on a manually started
server. Environment variables:

- `E2E_HEADFUL=1` — show the browser (adds `slow_mo`).
- `E2E_ARTIFACTS_DIR=<path>` — override the default `test-results/ui/`
  artifacts directory.

Artifacts (screenshots and a video) are written under that directory; see
[Debugging](how-to-contribute--debugging) for how to read them. The test prefers a locally
installed Chrome at `~/.agent-browser/browsers/...` if present, otherwise
uses the Playwright-managed Chromium.

## CI

CI is defined in `.github/workflows/ci.yml`. The workflow is named `CI` and
triggers on:

- `push` to `main` and `claude/**` branches.
- all `pull_request` events.

The single `test` job runs on `ubuntu-latest` and does, in order:

1. `actions/checkout@v4`
2. `actions/setup-python@v5` with `python-version: "3.12"`
3. `pip install -e ".[dev]"`
4. `python -m playwright install --with-deps chromium`
5. `python -m pytest --cov=app --cov-report=term-missing` piped through
   `tee coverage.txt` (with `set -o pipefail` so a test failure fails the
   step).
6. `actions/upload-artifact@v4` uploads `test-results/` as `e2e-artifacts`
   (`if: always()`, `if-no-files-found: ignore`), so artifacts are available
   even when tests fail.
7. The coverage report is appended to `$GITHUB_STEP_SUMMARY` as a fenced
   code block (`if: always()`).

To reproduce CI locally, run the same install and test commands. The
coverage report CI posts is exactly `coverage.txt`, which is the
`term-missing` output you get from `pytest --cov=app --cov-report=term-missing`.

## .gitignore

`.gitignore` excludes `__pycache__/`, `*.pyc`, `.pytest_cache/`, `.coverage`,
`htmlcov/`, `test-results/`, `*.egg-info/`, `.venv/`, and `venv/`. The
`test-results/` exclusion is why E2E artifacts are local-only and uploaded
via the CI artifact step rather than committed. The committed dashboard
screenshot lives under `docs/ui/` (referenced by `README.md`), which is not
ignored.

## What is intentionally absent

- No linter (ruff, flake8) or formatter (black, isort) is configured.
- No type checker (mypy, pyright) is configured.
- No pre-commit hooks.
- No dependency lock file; versions are lower-bounds in `pyproject.toml`.
- No Dockerfile or deployment manifest in this repo (see
  [Deployment](deployment)).

If you want to add any of these, add the config to `pyproject.toml` (under
`[tool.ruff]`, etc.) rather than introducing a separate config file, to keep
the single-source-of-truth pattern.

## Related pages

- [Testing](how-to-contribute--testing)
- [Debugging](how-to-contribute--debugging)
- [Development workflow](how-to-contribute--development-workflow)
- [Patterns and conventions](how-to-contribute--patterns-and-conventions)
- [Getting started](overview--getting-started)
- [Deployment](deployment)
