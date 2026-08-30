# Design decisions

This page records the rationale behind the main structural choices in Acme
Bank API Mock. Each point cites its evidence; points without a direct source
are labeled **(inferred)** and represent a reasonable reading of the code.

## Domain-organized services behind a thin API layer

**Decision.** The application is split into `accounts`, `auth`, `transfers`,
and `notifications` packages, each with a `service.py`. `app/main.py` is a
thin HTTP translation layer with no business logic.

**Evidence.** `docs/architecture.md` states the API layer "is responsible
for request/response validation ... translating service-layer exceptions
into HTTP status codes, and nothing else. It does not contain business
logic." The README lists the four domain packages. `app/transfers/service.py`
opens with the comment that it is "the most business-critical module in the
service."

**(Inferred)** The split keeps each business rule testable at the service
layer without HTTP, which is exactly how `tests/test_transfers.py` is
written: it constructs a `TransferService` directly and never goes through
FastAPI.

## In-memory SQLite as the persistence layer

**Decision.** A single in-memory SQLite database, shared via a
module-level connection, holds all state.

**Evidence.** `app/database.py` docstring: "The service uses a single
in-memory SQLite database. This is enough to give the rest of the
application ... a realistic persistence layer without the operational
overhead of a real database server." The README's Data section confirms "No
real customer data, credentials, or external services are involved."

**(Inferred)** SQLite is chosen over a plain in-memory `dict` so that
balance updates and the transfer insert can be wrapped in a real
transaction (see below), and so the daily-limit sum is a SQL query rather
than tracked state.

## Integer JPY for all money

**Decision.** Balances, amounts, and limits are Python `int` and SQLite
`INTEGER`, representing whole yen. There is no decimal type.

**Evidence.** `app/database.py` seed comment: "Amounts are in JPY."
`app/schemas.py` declares `amount: int` and `balance: int`. `TransferRequest`
constrains `amount` with `Field(gt=0)`.

**(Inferred)** JPY is the smallest-unit currency (no subdivision), so
integers avoid floating-point rounding entirely. This is the simplest
correct representation for a Japanese banking mock.

## Opaque in-memory session tokens

**Decision.** Login returns an opaque token (a UUID hex string) stored in
an in-memory `dict[str, int]`. There is no JWT, no expiry, and no identity
provider.

**Evidence.** `app/auth/service.py` docstring: "Sessions are opaque tokens
kept in memory ... This is sufficient for the sandbox but is not a real
authentication system." `AuthService.login` stores `self._sessions[token] =
account_id`; `account_for_token` is a dict lookup.

**(Inferred)** Opaque tokens keep the mock dependency-free. The lack of
expiry is acceptable because the process lifetime is the session lifetime.

## Step-up authentication as a one-time in-process code

**Decision.** Large transfers require a six-digit code generated locally
and verified in-process, rather than delivered via SMS or email.

**Evidence.** `app/auth/service.py` docstring: "step-up codes are generated
locally instead of being delivered through a real SMS/email provider."
`request_step_up_code` returns the code directly to the caller. The
`/auth/step-up` endpoint returns the code in the response body
(`StepUpResponse.code`), which the dashboard auto-fills into the form field
(see `app/static/app.js`).

**(Inferred)** Returning the code in the response is deliberately
convenient for local testing; a real system would never do this.

## Atomic transfer via a single SQLite transaction

**Decision.** The debit, credit, and transfer-row insert are wrapped in one
transaction; any exception rolls back and re-raises.

**Evidence.** Commit `b4673d0` ("Fix transfer error handling and add HTTP
integration tests") message: "Wrap balance updates and transfer insert in a
single SQLite transaction." `app/transfers/service.py` issues `BEGIN`, calls
`adjust_balance(..., commit=False)` twice, inserts the row, and `commit()`s,
with `except: self._conn.rollback(); raise`. `AccountService.adjust_balance`
accepts a `commit` flag precisely so the transfer can defer the commit.

**(Inferred)** Before this commit, the three statements committed
separately, so a crash between them could debit without crediting (or record
a transfer without moving money). The transaction makes the transfer
all-or-nothing.

## Explicit error-to-status-code mapping

**Decision.** Each `TransferError` subclass is mapped to a specific HTTP
status in `_TRANSFER_ERROR_STATUS` in `app/main.py`, rather than using a
generic handler.

**Evidence.** Commit `b4673d0` added `SourceAccountNotFoundError` and its
404 entry, replacing a prior comment noting that some exceptions "fall
through to a generic 500." The current `_TRANSFER_ERROR_STATUS` maps eight
exceptions. The route catches `tuple(_TRANSFER_ERROR_STATUS)` and looks up
the status by exception type.

**(Inferred)** Mapping by type (rather than a `status_code` attribute on the
exception) keeps the HTTP concern in the HTTP layer and the service free of
status codes.

## Ownership gate before existence checks

**Decision.** The hardened API requires the authenticated account to equal
`source_account_id` (for transfers) or the requested `account_id` (for
account views), and rejects mismatches with 403 before any existence check.

**Evidence.** Commit `d0fec9b` ("Fix transfer API HTTP tests for
auth/ownership hardening") explains that "a non-existent source is also
unowned, so the ownership gate rejects it with 403 before any existence
check could leak account IDs." `tests/test_transfers_api.py` asserts the 403
behavior for a non-existent source, and notes the source-not-found business
rule itself is covered at the service layer in `tests/test_transfers.py`.

**(Inferred)** This is an intentional information-leak prevention: the API
does not reveal which account IDs exist to an unauthenticated or
wrong-account caller. The service layer keeps the explicit existence error
for direct callers and tests.

## Validation order matches the business-rules doc

**Decision.** `create_transfer` checks rules in the exact order listed in
`docs/business-rules.md`: amount, self-transfer, source existence, frozen,
destination existence, balance, daily limit, step-up.

**Evidence.** `docs/business-rules.md` numbers the rules 1-8 in this order;
`app/transfers/service.py` implements them in this order. The test
`test_zero_amount_self_transfer_raises_invalid_amount` asserts that amount
validation runs before the self-transfer check (a zero self-transfer raises
`InvalidAmountError`, not `SelfTransferError`).

**(Inferred)** Fixing the order makes the rules deterministic and the error
messages unambiguous: a transfer can only fail on one rule, the first one
that applies.

## Notifications as an in-memory side effect

**Decision.** Successful transfers emit two in-memory notifications (to
sender and recipient); failed transfers emit none.

**Evidence.** `app/notifications/service.py` docstring: "In-memory stand-in
for a real push/email/SMS notification provider." `docs/business-rules.md`
rule 8: "Notifications are not emitted for transfers that fail validation."
`tests/test_transfers.py` `test_failed_transfer_has_no_side_effects`
asserts no notifications and no transfer row on failure.

**(Inferred)** Notifications fire after commit, so they only reflect
persisted transfers. Keeping them in-memory matches the sandbox scope and
avoids a queue dependency.

## Static dashboard served from the same process

**Decision.** The dashboard is a static HTML/CSS/JS bundle mounted at
`/static` and served at `/` by the same FastAPI process, calling the API
with `fetch`.

**Evidence.** Commit `1fc5c3a` ("Add sandbox web UI and browser E2E"):
"Serve a simple authenticated banking UI from FastAPI." `app/main.py`
mounts `StaticFiles` and serves `index.html` at `/`. `app/static/app.js`
uses `fetch` against the same-origin API.

**(Inferred)** Co-locating the UI avoids a separate frontend build and
origin/CORS concerns, keeping the mock self-contained.

## Related pages

- [Pitfalls](background--pitfalls) — the limitations these decisions introduce.
- [Architecture](overview--architecture) — the resulting system shape.
- [Configuration](reference--configuration) — the concrete values.
- [Transfers](features--transfers) — the rule ordering in detail.
