# By the numbers

A quantitative snapshot of the Acme Bank API Mock repository: code size,
test coverage surface, API shape, business-rule thresholds, and git
activity. All figures are computed from the source tree and `origin/main`
history.

> Data collected on 2026-08-30 from `origin/main` (commit
> `fbf2a165`). Counts cover the current tree state and the full main-branch
> history at that point.

## Repository at a glance

| Metric | Value |
| --- | --- |
| Commits on `origin/main` | 7 |
| First commit | 2026-08-23 |
| Latest commit | 2026-08-30 |
| Pull requests merged | 3 (#1, #2, #4) |
| Human committers | 1 |
| Bot-authored commits | 1 (Cursor Agent) |
| Python source files (`app/`) | 12 |
| Non-empty source files | 7 |
| Test files (`tests/`) | 8 |
| Test functions | 42 |
| API routes | 6 |
| Transfer validation rules | 8 |
| Seeded fictional accounts | 4 |

The single human committer appears under two display names in git history
(`Takafumi Ikeda` on merge commits and `ikeike443` on direct commits) but
shares one email address, so they are counted once. The Cursor Agent
commit is a bot contribution and is not counted as a person. See
[Contributors](how-to-contribute--contributors) for the contributor
roster.

## Code size

| Area | Files | Lines |
| --- | --- | --- |
| Python source (`app/`) | 12 | 658 |
| Tests (`tests/`) | 8 | 643 |
| Static dashboard (`app/static/`) | 3 | 344 |

Source and test line counts are nearly balanced (658 vs 643), which
reflects the project's test-first posture for the transfer domain. The
five `__init__.py` package markers in `app/` are empty and contribute no
lines.

### Source lines per module

Only the seven non-empty source modules are charted; package `__init__.py`
markers are omitted because they hold no code.

```mermaid
xychart-beta
    title "Source lines per module (app/)"
    x-axis ["transfers", "main", "database", "accounts", "auth", "schemas", "notifications"]
    y-axis "Lines" 0 --> 200
    bar [184, 175, 83, 68, 68, 48, 32]
```

`app/transfers/service.py` and `app/main.py` together hold 359 of the 658
source lines (55%). Transfers is the business-critical module; `main.py`
carries the HTTP layer, auth gates, and static-file mounting. See
[Architecture](overview--architecture) for how these modules fit
together and [Transfer rules](features--transfers) for what the
largest module actually does.

## Testing surface

| Test file | Functions | Lines |
| --- | --- | --- |
| `tests/test_transfers.py` | 22 | 253 |
| `tests/test_transfers_api.py` | 9 | 159 |
| `tests/e2e/test_ui.py` | 1 | 105 |
| `tests/test_api_transfers.py` | 3 | 39 |
| `tests/conftest.py` | — | 40 |
| `tests/test_auth.py` | 3 | 20 |
| `tests/test_accounts.py` | 4 | 27 |

Transfer logic attracts the most testing attention: the two transfer test
files hold 31 of 42 test functions (74%). The single browser E2E test in
`tests/e2e/test_ui.py` exercises the dashboard flow end to end through
Playwright. See [Testing](how-to-contribute--testing) for the
boundaries between unit, HTTP, and browser tests.

## API surface

Six routes are registered in `app/main.py`:

| Route | Method | Purpose |
| --- | --- | --- |
| `/` | GET | Serve the Japanese-language dashboard |
| `/health` | GET | Liveness check |
| `/auth/login` | POST | Issue a session token |
| `/auth/step-up` | POST | Request a one-time step-up code |
| `/accounts/{account_id}` | GET | Account lookup (owner-gated) |
| `/transfers` | POST | Create a transfer |

Interactive docs are served at `/docs` once the server is running. See
[Getting started](overview--getting-started) for local endpoints.

## Business-rule thresholds

The transfer pipeline enforces eight rules in a fixed order; the first
failure aborts the transfer with no partial state written.

| Constant | Value | Source |
| --- | --- | --- |
| Default daily transfer limit | ¥1,000,000 | `app/transfers/service.py` |
| Step-up authentication threshold | ¥500,000 | `app/transfers/service.py` |
| Step-up code length | 6 digits | `app/auth/service.py` |
| Step-up code TTL | 5 minutes | `app/auth/service.py` |
| Step-up code reuse | single use | `app/auth/service.py` |

Two boundary conditions are documented in `docs/business-rules.md`: a
transfer that brings the daily total to exactly the limit is allowed, and
a transfer of exactly the step-up threshold requires step-up
authentication. See [Transfer rules](features--transfers) and
[Authentication](features--authentication) for the full rule chain.

## Seeded data

`app/database.py` seeds four fictional accounts on startup. Amounts are
integer JPY.

| ID | Owner | Balance | Frozen | Daily limit |
| --- | --- | --- | --- | --- |
| 1 | Alice Tanaka | 2,000,000 | no | 1,000,000 |
| 2 | Bob Yamada | 500,000 | no | 1,000,000 |
| 3 | Carol Suzuki | 100,000 | yes | 1,000,000 |
| 4 | Acme Corp Escrow | 10,000,000 | no | 5,000,000 |

Account 3 is seeded frozen deliberately, so the frozen-account rule has a
case to exercise out of the box. All data is fictional and lives only in
the in-memory SQLite database; restarting the process discards it.

## Transparent limitations

- Counts reflect the tree and history at the data-collection commit; they
  drift as the repository evolves.
- Line counts are raw `wc -l` totals and include blanks and comments; they
  are a size proxy, not a complexity measure.
- The bot commit (Cursor Agent) is counted separately from human
  committers and is never presented as a person.
- No individual contributor leaderboard or personal commit counts are
  reported here; see [Contributors](how-to-contribute--contributors)
  for the roster.
- Branch and stash history outside `origin/main` is not included.
