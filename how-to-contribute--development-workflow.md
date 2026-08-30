# Development workflow

This page describes how to branch, install, run, and ship a change to the
Acme Bank API Mock. The repository is small, so the loop is short: branch off
`main`, install once, run the service and tests, and open a pull request.

Active contributors: Takafumi Ikeda

## Branching

The default branch is `main`. CI in `.github/workflows/ci.yml` runs on
`pull_request` and on pushes to `main` and `claude/**`, so feature branches
off `main` are the normal unit of work.

```bash
git checkout main
git pull
git checkout -b feature/your-short-description
```

Existing branch names in the repo follow the `feature/`, `fix/`, and
`cursor/` prefixes (for example `feature/simple-web-ui-e2e`,
`fix/transfer-api-tests-auth`, `cursor/transfer-api-hardening-c241`). Match
that style. Keep branches focused on one area; the service is small enough
that most changes touch one domain folder under `app/` plus its test file.

## Install

From the repository root, install the package in editable mode with the dev
extras declared in `pyproject.toml`:

```bash
pip install -e ".[dev]"
```

The `dev` extra pulls in `pytest`, `pytest-cov`, `httpx`, and `playwright`.
For the browser E2E tests, also install Chromium:

```bash
python -m playwright install chromium
```

On a Linux machine without browser libraries, use
`python -m playwright install --with-deps chromium` (this is what CI does).

The package uses setuptools (`[tool.setuptools.packages.find]` includes
`app*`) and ships the static UI via `[tool.setuptools.package-data]`
(`app = ["static/*"]`), so an editable install makes the dashboard assets
available too. See [Tooling](how-to-contribute--tooling) for the full configuration.

## Run the service

```bash
uvicorn app.main:app --reload
```

The `--reload` flag restarts the process on source changes, which is useful
while editing `app/` or `app/static/`. Open:

- `http://127.0.0.1:8000/` — the Japanese-language sandbox dashboard.
- `http://127.0.0.1:8000/docs` — FastAPI interactive API docs.
- `http://127.0.0.1:8000/health` — health check.

The dashboard is prefilled with demo account `1` and PIN `1234`. The service
seeds four fictional accounts on startup (see `app/database.py`), so you can
make requests immediately. See [Getting started](overview--getting-started)
for the endpoint table and the [Web dashboard](features--web-dashboard)
page for the UI flow.

> The database is in-memory. Restarting the process discards all account
> changes, transfers, sessions, and notifications. There is no migration
> system or persistent store. See [Architecture](overview--architecture).

## Make your change

Pick the right location based on what you are changing:

- **A new endpoint or auth gate**: edit `app/main.py`, add a Pydantic model in
  `app/schemas.py`, and map any new service exception to an HTTP status code in
  the `_TRANSFER_ERROR_STATUS` table (or a similar mapping). Follow the
  [Patterns and conventions](how-to-contribute--patterns-and-conventions) for error
  translation.
- **A new business rule or domain behavior**: edit the relevant
  `app/<domain>/service.py`. Transfer rules must stay consistent with
  `docs/business-rules.md`; update that doc and
  [Transfer rules](features--transfers) if you change a rule.
- **Seed data or schema**: edit `app/database.py` (`_create_schema` and
  `_seed`). Note that tests call `reset_database()`, so seed changes affect
  every test.
- **Dashboard UI**: edit `app/static/index.html`, `app/static/app.js`, and
  `app/static/styles.css`. There is no build step; the files are served
  directly by FastAPI.

## Add tests

Every change should come with a test. The test layout mirrors the source
layout; see [Testing](how-to-contribute--testing) for the three layers and fixtures. At a
minimum:

- Service-layer logic goes in `tests/test_<domain>.py` against the service
  directly.
- HTTP behavior goes in `tests/test_<domain>_api.py` against the FastAPI
  `TestClient`.
- UI changes go in `tests/e2e/test_ui.py`.

## Run checks before opening a PR

```bash
pytest
pytest --cov=app
pytest tests/e2e
```

CI runs `python -m pytest --cov=app --cov-report=term-missing` and uploads
`test-results/` as an artifact, so run the same commands locally to avoid
surprises. See [Testing](how-to-contribute--testing) for what each layer covers and
[Debugging](how-to-contribute--debugging) when something fails.

## Open a pull request

Push your branch and open a pull request against `main`. CI will run the full
suite (see [Tooling](how-to-contribute--tooling)). If you added or changed a transfer rule,
mention the corresponding section of `docs/business-rules.md` in the PR
description and link [Transfer rules](features--transfers). If your
change affects auth or ownership behavior, link [Security](security).

## Related pages

- [Testing](how-to-contribute--testing)
- [Debugging](how-to-contribute--debugging)
- [Patterns and conventions](how-to-contribute--patterns-and-conventions)
- [Tooling](how-to-contribute--tooling)
- [Getting started](overview--getting-started)
- [Deployment](deployment)
