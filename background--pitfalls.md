# Pitfalls

Known limitations, traps, and "looks like a bug but is intentional" spots
in Acme Bank API Mock. None of these are bugs to fix blindly; most are
deliberate sandbox trade-offs. Where a fix would be needed for production,
that is noted.

## Concurrency: single shared connection across threads

`app/database.py` creates one `sqlite3.Connection` with
`check_same_thread=False` and shares it module-wide. FastAPI serves
requests on a thread pool, so concurrent requests share the same
connection. SQLite allows this but does not serialize writes for you beyond
its own locking; interleaved statements from two requests on one
connection can produce surprising transaction semantics (e.g. one thread's
`BEGIN`/`commit` affecting another's).

This is acceptable for a local single-user mock. It would be wrong for a
multi-user service, which would need a connection pool or a serialized
write path.

**Where.** `app/database.py` `_create_connection`; `app/main.py` service
singletons.

## No real authentication or credential storage

PINs are stored in plaintext in the `accounts` table and compared with
plain `==` in `AuthService.login`. Session tokens are unexpired opaque
UUIDs kept in a process-local `dict`. Step-up codes are six random digits
generated and verified in-process, and the `/auth/step-up` endpoint returns
the code in the response body.

These are deliberate sandbox choices (see
[Design decisions](background--design-decisions)). Do not ship them. A production
system needs hashed PINs/passwords, an identity provider, token expiry and
rotation, and an out-of-band step-up delivery channel.

**Where.** `app/auth/service.py`; `app/database.py` seed `pin` column.

## State is lost on restart

The database is `:memory:` and the session/step-up/notification stores are
in-memory Python objects. Stopping the process discards all accounts,
balances, transfers, sessions, step-up challenges, and notifications. There
is no on-disk database file and no migration system.

`reset_database()` (`app/database.py`) also discards everything; tests rely
on this for isolation, but calling it from running code would wipe live
state.

**Where.** `app/database.py`; `app/auth/service.py`; `app/notifications/service.py`.

## `DAILY_TRANSFER_LIMIT_DEFAULT` is effectively dead code

`DAILY_TRANSFER_LIMIT_DEFAULT = 1_000_000` is defined in
`app/transfers/service.py` but no code path reads it. Every account gets its
`daily_limit` from the seeded `accounts` row, and there is no code path that
falls back to the constant. Changing it has no effect on behavior; it exists
as documentation of the intended default. If you want it to matter, you
would need to use it as a fallback when an account has no `daily_limit`.

**Where.** `app/transfers/service.py`.

## `STEP_UP_AUTH_THRESHOLD` is mirrored in the UI

The server enforces step-up at `amount >= 500_000`
(`STEP_UP_AUTH_THRESHOLD` in `app/transfers/service.py`). The dashboard
independently hides/shows the step-up field at `amount < 500000`
(`app/static/app.js`, `updateStepUpVisibility`). These two values are not
linked; changing one without the other desyncs the UI prompt from the
server rule. A user could be prompted for a code the server does not require,
or not prompted for one the server does require (and then get a 401).

**Where.** `app/transfers/service.py`; `app/static/app.js`;
`app/static/index.html`.

## `expires_in_minutes` is not bound to the real TTL

`StepUpResponse.expires_in_minutes` defaults to `5` in `app/schemas.py`,
while the actual challenge lifetime is `STEP_UP_CODE_TTL_MINUTES = 5` in
`app/auth/service.py`. They happen to match, but the response value is a
hardcoded default, not derived from the constant. Changing the constant will
not change what the API tells clients, so clients could be told the wrong
expiry.

**Where.** `app/schemas.py` `StepUpResponse`; `app/auth/service.py`
`STEP_UP_CODE_TTL_MINUTES`.

## Daily limit window is UTC midnight, not local time

`_transferred_today` computes the daily total as all completed outgoing
transfers whose `created_at` starts with today's UTC date
(`datetime.now(timezone.utc).date().isoformat()`). For users in a timezone
east or west of UTC, the "day" boundary is not their local midnight. This
is a deliberate, simple choice but can surprise users who expect a
calendar-day limit in their own timezone.

**Where.** `app/transfers/service.py` `_transferred_today`.

## No reservation or hold for in-flight transfers

Balance is checked at transfer time against the current `accounts.balance`.
There is no hold, reservation, or lock for concurrent in-flight transfers.
Two concurrent transfers from the same account could both pass the balance
check and then both commit, overdrawing the account (subject to the
single-connection caveat above). This is fine for a single-user mock and
wrong for a real bank.

**Where.** `app/transfers/service.py` `create_transfer`;
`app/accounts/service.py` `adjust_balance`.

## `status` is always `"completed"`

The `transfers` table has a `status` column, and `_transferred_today` filters
on `status = 'completed'`, but the code only ever writes `"completed"`.
There is no pending, failed, or reversed status, and no transfer is ever
updated after insert. Any feature relying on non-completed statuses (e.g.
async settlement, reversals) would need new write paths and a status
machine, and would need to revisit the daily-limit query.

**Where.** `app/transfers/service.py`; `app/database.py` schema.

## Frozen check is source-only

A frozen account cannot send but can receive. The frozen check in
`create_transfer` only inspects the source account; the destination is
never checked for frozen state. This is intentional (see
`docs/business-rules.md` rule 3 and the test `test_frozen_account_can_receive`),
but it means a frozen account can still accumulate incoming funds, which
may not match a real bank's policy.

**Where.** `app/transfers/service.py`; `tests/test_transfers.py`.

## No foreign keys or indexes in the schema

The `transfers` table references `accounts` by id but defines no foreign-key
constraint, and there are no indexes. Orphaned rows are impossible in the
current code (existence is checked before insert), but nothing enforces it
at the database level. The daily-limit sum is a full table scan filtered by
`source_account_id` and a `created_at LIKE` prefix. With the small seeded
dataset this is irrelevant; at scale it would need an index on
`(source_account_id, status, created_at)`.

**Where.** `app/database.py` `_create_schema`.

## Account existence can leak via the service layer

The hardened HTTP API prevents account-id enumeration through the ownership
gate (a non-existent source returns 403, not 404; see
[Design decisions](background--design-decisions)). But the `TransferService` itself
raises `SourceAccountNotFoundError` and `DestinationAccountNotFoundError`
with the account id in the message. Any caller using the service directly
(not through `app/main.py`) gets the specific error and message. This is by
design for testability, but means the leak prevention is an HTTP-layer
concern, not a service-layer one.

**Where.** `app/transfers/service.py`; `app/main.py` `_TRANSFER_ERROR_STATUS`;
`tests/test_transfers_api.py`.

## E2E test hardcodes a port and seeded credentials

`tests/e2e/test_ui.py` starts uvicorn on `127.0.0.1:8765` and logs in with
account `1` / PIN `1234`. If that port is in use the test fails to start.
The test also depends on the seed data; changing the seed PINs or ids would
break it. The browser test additionally prefers a locally installed Chrome
at `~/.agent-browser/browsers/...` if present, otherwise uses the
Playwright-bundled Chromium.

**Where.** `tests/e2e/test_ui.py`.

## Related pages

- [Design decisions](background--design-decisions) — the rationale behind these
  trade-offs.
- [Configuration](reference--configuration) — the values involved in
  the sync pitfalls.
- [Authentication](features--authentication) — the mock auth model.
- [Transfers](features--transfers) — the rules and their boundaries.
