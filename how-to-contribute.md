# How to contribute

This section is the contributor guide for the Acme Bank API Mock. It covers
how to branch, install, run, test, debug, and extend the service, and how to
follow the patterns the existing code uses. The project is small and
sandbox-oriented, so most changes touch one domain folder under `app/` and
one matching test file under `tests/`.

Active contributors: Takafumi Ikeda

## Before you start

- The supported runtime is Python 3.12 or newer (declared in `pyproject.toml`
  via `requires-python = ">=3.12"`).
- All accounts, credentials, and balances are fictional. The service is a
  development mock, not a production banking system. See
  [Glossary](overview--glossary) for the sandbox definition.
- There is no real identity provider, SMS gateway, email service, or
  external database. Everything runs in-process against an in-memory SQLite
  database. See [Architecture](overview--architecture) for the system
  shape.

## Where to put changes

| Kind of change | Where it lives |
| --- | --- |
| HTTP route, auth gate, request/response model | `app/main.py`, `app/schemas.py` |
| Business logic for one domain | `app/<domain>/service.py` |
| Schema, seed data, connection lifecycle | `app/database.py` |
| Dashboard UI | `app/static/index.html`, `app/static/app.js`, `app/static/styles.css` |
| Tests | `tests/` (unit/HTTP) or `tests/e2e/` (browser) |
| CI | `.github/workflows/ci.yml` |
| Project config | `pyproject.toml` |

The four domains are `accounts`, `auth`, `transfers`, and `notifications`.
Each owns a `service.py`. The transfer domain is the most business-critical;
its rules are documented in `docs/business-rules.md` and summarized in
[Transfer rules](features--transfers).

## Contributor workflow at a glance

1. Branch off `main` (see [Development workflow](how-to-contribute--development-workflow)).
2. Install in editable mode with dev extras.
3. Run the service and the test suite locally.
4. Make your change, following the service and test patterns in
   [Patterns and conventions](how-to-contribute--patterns-and-conventions).
5. Add or update tests (see [Testing](how-to-contribute--testing)) and debug with
   [Debugging](how-to-contribute--debugging).
6. Open a pull request. CI runs pytest with coverage and the browser E2E
   suite (see [Tooling](how-to-contribute--tooling) for the configuration).

## Pages in this section

- [Development workflow](how-to-contribute--development-workflow) — branching, installing,
  running, and opening a change.
- [Testing](how-to-contribute--testing) — the three test layers, fixtures, and coverage.
- [Debugging](how-to-contribute--debugging) — how to inspect state, reproduce failures, and
  read E2E artifacts.
- [Patterns and conventions](how-to-contribute--patterns-and-conventions) — the service
  layer, error translation, and test layout the codebase expects.
- [Tooling](how-to-contribute--tooling) — `pyproject.toml`, pytest, Playwright, and CI.

## Related pages

- [Getting started](overview--getting-started) — install and run commands.
- [Architecture](overview--architecture) — request flow and source layout.
- [API reference](api) — endpoints and status codes.
- [Transfer rules](features--transfers) — the business-rule pipeline.
- [Security](security) — authentication, ownership, and sandbox limits.
- [Deployment](deployment) — running the service outside local dev.
