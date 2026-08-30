# Acme Bank API Mock

Acme Bank API Mock is a local FastAPI service for exercising online banking
flows. It combines a REST API, a Japanese-language sandbox dashboard, an
in-memory SQLite database, mock authentication, transfer validation, and
browser-level E2E coverage.

## What the project contains

- **API**: account lookup, login, step-up authentication, and transfers.
- **Dashboard**: a small static UI served from the same FastAPI process.
- **Business rules**: balance, account state, daily limit, and step-up checks.
- **Persistence**: a seeded in-memory SQLite database for local development.
- **Testing**: pytest unit and HTTP tests plus a Playwright browser flow.

All accounts, credentials, and balances are fictional. The service is a
development mock, not a production banking system.

## Quick links

- [Architecture](overview--architecture)
- [Getting started](overview--getting-started)
- [Glossary](overview--glossary)
- [API reference](api)
- [Transfer rules](features--transfers)
- [Testing](how-to-contribute--testing)
- [Security](security)

## Repository map

| Path | Purpose |
| --- | --- |
| `app/main.py` | FastAPI application, routes, authentication gates, and static UI mounting |
| `app/database.py` | Shared in-memory SQLite connection, schema, and seed data |
| `app/accounts/` | Account reads and balance mutation |
| `app/auth/` | Mock sessions and step-up challenges |
| `app/transfers/` | Transfer validation and execution |
| `app/notifications/` | In-memory success notifications |
| `app/static/` | Login and dashboard assets |
| `tests/` | Unit, HTTP, and browser tests |
| `.github/workflows/ci.yml` | Test, coverage, browser setup, and artifact workflow |
