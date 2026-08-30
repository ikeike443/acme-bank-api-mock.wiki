# Notifications

Active contributors: Takafumi Ikeda

The notifications domain is an in-memory stand-in for a real
push/email/SMS provider. Successful transfers generate a notification for
both the sender and the recipient. There is no delivery mechanism: messages
are stored in a list and read back by account.

## Purpose

`NotificationService` records messages addressed to accounts and lets
callers list them. It exists so the transfer service has a single place to
emit success events without coupling to a real provider, and so tests can
assert that the right parties were notified.

## Directory layout

| Path | Role |
| --- | --- |
| `app/notifications/__init__.py` | Empty package marker. |
| `app/notifications/service.py` | `Notification` dataclass and `NotificationService`. |

## Key abstractions

- `Notification` (`app/notifications/service.py`) — a dataclass with an
  auto-incremented `id`, `recipient_id`, `message`, and a `created_at`
  timestamp defaulting to `datetime.now(timezone.utc)`.
- `NotificationService` (`app/notifications/service.py`) — holds a
  `_notifications` list and a `_next_id` counter. It takes no connection;
  all state is in-memory.

## How it works

`notify(account_id, message)` constructs a `Notification` with the next
integer ID, appends it, and returns it. IDs start at 1 and increment per
notification, not per account.

`list_for_account(account_id)` returns the subset of notifications whose
`recipient_id` matches, preserving insertion order.

Notifications are only created on success. A transfer that fails validation
raises before any notification is emitted, so failed transfers produce no
notifications.

## Integration points

- **Transfers**: `TransferService.create_transfer`
  (`app/transfers/service.py`) calls `notify` twice after the transaction
  commits — once for the sender (`"Transfer of {amount} to account {dest}
  completed."`) and once for the recipient (`"Received transfer of {amount}
  from account {source}."`). See [Transfers](features--transfers).
- **HTTP**: there is no notifications endpoint in `app/main.py`. Messages
  are only observable through `NotificationService` directly, which tests
  use to assert side effects.
- **Lifecycle**: because state is in-memory and per-instance, notifications
  are lost when the process restarts or the service is rebuilt (e.g. by
  tests calling `main._build_services()`).

## Entry points for modification

- To expose notifications over HTTP, add a route in `app/main.py` that
  calls `notification_service.list_for_account` for the authenticated
  account, and a response model in `app/schemas.py`.
- To plug in a real provider, replace the in-memory list with calls to
  that provider while keeping the `notify` / `list_for_account` signatures
  stable so the transfer service and tests are unaffected.
- To change notification content, edit the two `notify` calls in
  `app/transfers/service.py`. The exact message strings are asserted by
  `tests/test_transfers.py`.

## Key source files

- `app/notifications/service.py` — `Notification`, `NotificationService`.
- `app/transfers/service.py` — the two `notify` calls on success.
- `tests/test_transfers.py` — asserts both parties are notified and that
  failed transfers produce no notifications.

## Related pages

- [Transfers](features--transfers) — the only caller of `notify`.
- [Architecture](overview--architecture) — where notifications sit in
  the request flow.
- [Glossary](overview--glossary) — Transfer.
