# Getting started

This page covers local setup, running the FastAPI service, using the dashboard,
and running the test suite. The supported runtime is Python 3.12 or newer.

## Prerequisites

- Python 3.12+
- pip
- Chromium for browser E2E tests

The project declares its dependencies in `pyproject.toml`. The package uses
setuptools and can be installed in editable mode.

## Install

From the repository root:

```bash
pip install -e ".[dev]"
python -m playwright install chromium
```

For a Linux machine that does not have browser libraries installed, use:

```bash
python -m playwright install --with-deps chromium
```

## Run the service

```bash
uvicorn app.main:app --reload
```

Open these local endpoints:

| URL | Purpose |
| --- | --- |
| `http://127.0.0.1:8000/` | Japanese-language sandbox dashboard |
| `http://127.0.0.1:8000/docs` | FastAPI interactive API documentation |
| `http://127.0.0.1:8000/health` | Health check |

The dashboard is prefilled with the demo account `1` and PIN `1234`.

## Run checks

```bash
pytest
pytest --cov=app
pytest tests/e2e
```

Set `E2E_HEADFUL=1` to show the browser during the Playwright test. Set
`E2E_ARTIFACTS_DIR` to change the default `test-results/ui/` output directory.
The browser test writes a success screenshot and a video; a failure writes a
failure screenshot before re-raising the test error.

## CI

`.github/workflows/ci.yml` runs on pull requests and pushes to `main` or
`claude/**`. It installs Python dependencies, installs Chromium with system
dependencies, runs pytest with coverage, uploads `test-results/` as an
`e2e-artifacts` artifact, and writes the coverage report to the GitHub job
summary.

See [Testing](how-to-contribute--testing) for test boundaries and
[Tooling](how-to-contribute--tooling) for the project configuration.
