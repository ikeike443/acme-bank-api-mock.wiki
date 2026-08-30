# Lore

The history of Acme Bank API Mock as told by `origin/main`. Every era and
event below is dated from the git commit timestamp, not from file
metadata or recollection. The repository is young: all of its history
spans eight days in August 2026.

> Data collected on 2026-08-30 from `origin/main` (commit
> `fbf2a165`). Timestamps are the author dates recorded by git, shown in
> their original timezone.

## Timeline

```mermaid
timeline
    title Acme Bank API Mock history
    2026-08-23 : API and transfer tests land (PR #1)
    2026-08-29 : Transfer error handling hardened, HTTP tests added
    2026-08-30 : Sandbox web UI and browser E2E added
    2026-08-30 : E2E artifact capture wired into CI
    2026-08-30 : Dashboard preview documented
    2026-08-30 : Web UI branch merged (PR #4)
    2026-08-30 : Hardening branch merged (PR #2)
```

## Era 1 — Founding (2026-08-23)

**2026-08-23 13:43:29 +0900** — PR #1 merged
(`9689b767`, "Merge pull request #1 from
ikeike443/devin/1787454287-transfer-service-tests").

The repository arrived essentially fully formed. A single pull request
landed 23 files and 1,182 insertions: the entire FastAPI application
(`app/main.py`, `app/database.py`, `app/schemas.py`), the four domain
services (accounts, auth, transfers, notifications), the in-memory
SQLite schema and seed data, the CI workflow, the README, the
architecture and business-rules docs, and the first test suite. The
branch name records that the work began on a Devin sandbox
(`devin/1787454287`).

From the first commit the project committed to a domain-organized
layout and a test-first posture for transfers: `tests/test_transfers.py`
(253 lines, 22 functions) was the largest file in the initial drop. See
[Architecture](overview--architecture) for the shape that landed here
and [Transfer rules](features--transfers) for the business logic it
introduced.

## Era 2 — Hardening (2026-08-29)

**2026-08-29 03:29:46 +0000** — "Fix transfer error handling and add
HTTP integration tests" (`b4673d0c`, Cursor Agent).

Six days passed with no commits, then a single bot-authored commit
hardened the transfer path. It touched 5 files (169 insertions, 26
deletions), improving transfer error handling and adding HTTP-level
integration tests on top of the existing unit tests. This is the only
commit on `origin/main` authored by Cursor Agent rather than the human
maintainer; it is a bot contribution and is not counted as a person in
[By the numbers](by-the-numbers).

This commit seeded the work that would later merge as PR #2. See
[Testing](how-to-contribute--testing) for how HTTP integration
tests sit alongside the unit and browser suites.

## Era 3 — Dashboard day (2026-08-30)

Four commits landed on a single day, bringing the Japanese-language
sandbox dashboard and its browser-level coverage. All four are dated
2026-08-30.

**2026-08-30 06:59:18 +0000** — "Add sandbox web UI and browser E2E"
(`1fc5c3a2`). The largest commit by file count: 13 files, 580 insertions.
It introduced `app/static/` (the HTML, CSS, and JavaScript dashboard),
mounted it in `app/main.py`, and added the Playwright browser E2E test
in `tests/e2e/test_ui.py`. See [Web dashboard](features--web-dashboard)
for what this UI provides.

**2026-08-30 07:09:58 +0000** — "Capture and publish E2E artifacts"
(`d8e0da03`). 5 files, 43 insertions, 13 deletions. Wired the Playwright
run into CI so that screenshots and browser videos are captured under
`test-results/ui/` and uploaded as an `e2e-artifacts` artifact. This is
the commit that made browser failures debuggable from a CI run.

**2026-08-30 07:11:38 +0000** — "Document the dashboard preview"
(`cc250026`). 1 file, 10 insertions, 1 deletion. Added the dashboard
screenshot and explanatory text to the README.

**2026-08-30 16:13:49 +0900** — PR #4 merged
(`ba102ef80`, "Merge pull request #4 from
ikeike443/feature/simple-web-ui-e2e"). The web UI branch was merged:
15 files, 620 insertions, 13 deletions across the four commits above.

**2026-08-30 16:15:35 +0900** — PR #2 merged
(`fbf2a165`, "Merge pull request #2 from
ikeike443/cursor/transfer-api-hardening-c241"). The hardening work from
Era 2 was merged one minute after the web UI branch: 5 files, 168
insertions, 22 deletions. This is the latest commit on `origin/main` at
the data-collection point.

## Patterns in the history

- **Test-first for transfers.** The founding commit shipped more test
  code for transfers than any other single file, and every later era
  added more tests alongside features. See [By the numbers](by-the-numbers)
  for the test-to-source ratio.
- **Bot-assisted hardening.** One of seven commits is bot-authored
  (Cursor Agent), focused narrowly on error handling and integration
  tests rather than feature work. It is reported separately from human
  contributors.
- **Single-day dashboard sprint.** The entire dashboard, its browser
  E2E, artifact capture, and documentation landed in four commits on
  2026-08-30, then merged in two PRs at the end of the same day.
- **One human maintainer.** All human commits share one email address;
  the two display names (`Takafumi Ikeda`, `ikeike443`) are the same
  person. See [Contributors](how-to-contribute--contributors).

## Transparent limitations

- Only `origin/main` history is used. Branch, stash, and force-pushed
  history is not visible in this timeline.
- Author dates are taken as recorded by git; they reflect when the
  commits were authored, which may differ from when they were pushed or
  merged on the remote.
- The Devin sandbox branch name in PR #1 records a starting environment,
  not a credited contributor; no person is attributed from it.
- This page dates events, not people. No personal commit counts or
  leaderboard appear here.
