# Fun facts

Non-obvious but genuinely useful things about Acme Bank API Mock that are
not covered elsewhere in the wiki. Each fact is traceable to source.

> Data collected on 2026-08-30 from `origin/main` (commit `fbf2a165`).

## A frozen account can receive, but never send

The frozen-account check in `app/transfers/service.py` is applied only to
the source account. A frozen destination is fine, so you can transfer
money *into* account 3 but account 3 can never initiate a transfer. This
asymmetry is intentional and is exercised by the seeded frozen account.
See [Transfer rules](features--transfers).

## The daily limit resets at UTC midnight, not local time

`TransferService._transferred_today` sums completed outgoing transfers
using `datetime.now(timezone.utc).date().isoformat()` as a prefix match.
The daily window therefore rolls over at UTC midnight, regardless of the
server's local timezone or the dashboard's Japanese locale. See
[Transfer rules](features--transfers).

## Both transfer boundaries are inclusive on the low side

Two boundary conditions are documented in `docs/business-rules.md` and
encoded in the tests:

- A transfer that brings the daily total to *exactly* the limit is
  allowed; one unit over is rejected.
- A transfer of *exactly* the ¥500,000 step-up threshold requires
  step-up authentication; one yen less does not.

So a ¥500,000 transfer needs a step-up code, and a ¥1,000,000 transfer
that exactly fills a default daily limit is the last allowed transfer of
the day.

## Step-up codes are six digits, five minutes, single use

`AuthService.request_step_up_code` generates a six-digit code with a
five-minute TTL (`STEP_UP_CODE_TTL_MINUTES = 5`). `verify_step_up_code`
deletes the challenge after a successful verification, so the same code
cannot be reused even within its validity window. See
[Authentication](features--authentication).

## One module owns all the cross-domain dependencies

`TransferService` is the only service that depends on the others: it
reads balances through `AccountService`, verifies step-up codes through
`AuthService`, and emits events through `NotificationService`. The
account, auth, and notification services are self-contained. See
[Architecture](overview--architecture).

## Balances are integer JPY, with no decimal type anywhere

Money is stored and moved as integer JPY in the SQLite `accounts.balance`
and `transfers.amount` columns. There is no `Decimal`, no currency code,
and no rounding logic, because the domain never deals with fractional
yen. See [Glossary](overview--glossary).

## The transfer is one atomic SQLite transaction

`create_transfer` wraps the source debit, destination credit, and
transfer-row insert in a single `BEGIN`/`commit` block with a rollback on
any exception. No partial state is ever written: a failed transfer leaves
balances and the transfers table untouched. See
[Transfer rules](features--transfers).

## Account 3 is frozen on purpose

`app/database.py` seeds account 3 (Carol Suzuki) with `is_frozen = 1`
specifically so the frozen-account business rule has a case to exercise
out of the box, without any test setup. The comment in the seed code
calls this out explicitly.

## Transparent limitations

- These facts describe the code at the data-collection commit and will
  drift if the referenced constants or logic change.
- Each fact is sourced to a file or doc; follow the cross-links for the
  full context rather than treating the summary here as authoritative.
