# Feature pages

Active contributors: Takafumi Ikeda

This section documents the Acme Bank API Mock domain features. Each page
covers one area of the service, traces its claims to source files under
`app/`, and cross-links the related foundation pages.

## Pages

- [Accounts](features--accounts) — account lookup, balance mutation, and the
  ownership gate that protects account reads.
- [Authentication](features--authentication) — mock session tokens and one-time
  step-up challenges for large transfers.
- [Transfers](features--transfers) — the business-rule pipeline that validates and
  executes money movements between accounts.
- [Notifications](features--notifications) — in-memory stand-in for a real
  push/email/SMS provider, fed by successful transfers.
- [Web dashboard](features--web-dashboard) — the Japanese-language static UI served
  from the same FastAPI process.

## How the domains fit together

```mermaid
graph TD
    HTTP[app/main.py HTTP routes] --> Auth[AuthService]
    HTTP --> Accounts[AccountService]
    HTTP --> Transfers[TransferService]
    Transfers --> Auth
    Transfers --> Accounts
    Transfers --> Notifications[NotificationService]
    Accounts --> DB[(In-memory SQLite)]
    Transfers --> DB
    HTTP --> Static[app/static dashboard]
```

The HTTP layer in `app/main.py` is a thin translation between HTTP and the
domain services. `TransferService` is the only service that depends on the
others: it reads balances through `AccountService`, verifies step-up codes
through `AuthService`, and emits events through `NotificationService`.

## Related pages

- [Architecture](overview--architecture) — system shape and request flow.
- [Glossary](overview--glossary) — domain terms used across these pages.
- [Getting started](overview--getting-started) — running the service and tests.
