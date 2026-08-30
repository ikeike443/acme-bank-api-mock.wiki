# Architecture

Acme Bank API Mock is a single FastAPI process with a thin HTTP layer and
domain services behind it. The process owns one in-memory SQLite connection
and a set of in-memory authentication sessions and notifications.

## System shape

```mermaid
graph TD
    Browser[Browser dashboard] -->|HTTP JSON| API[app/main.py]
    Client[API client] -->|HTTP JSON| API
    API --> Schemas[app/schemas.py]
    API --> Auth[AuthService]
    API --> Accounts[AccountService]
    API --> Transfers[TransferService]
    Transfers --> Auth
    Transfers --> Accounts
    Transfers --> Notifications[NotificationService]
    Accounts --> DB[(In-memory SQLite)]
    Transfers --> DB
    API --> Static[app/static]
```

## Request flow

The dashboard calls the login route first. The returned opaque token is sent
as an `Authorization: Bearer <token>` header on account, step-up, and transfer
requests. `app/main.py` resolves the token to an account and enforces account
ownership before calling the domain services.

```mermaid
sequenceDiagram
    participant U as Browser
    participant A as app/main.py
    participant H as AuthService
    participant T as TransferService
    participant D as SQLite
    participant N as Notifications
    U->>A: POST /auth/login
    A->>H: login(account_id, pin)
    H-->>A: session token
    A-->>U: token
    U->>A: POST /transfers + Bearer token
    A->>H: account_for_token(token)
    A->>T: create_transfer(...)
    T->>D: validate and update balances
    T->>N: notify sender and recipient
    T-->>A: completed transfer
    A-->>U: transfer response
```

## Source layout

| Area | Key files | Responsibility |
| --- | --- | --- |
| HTTP and static content | `app/main.py`, `app/schemas.py`, `app/static/` | Route handling, request validation, auth gates, and dashboard |
| Storage | `app/database.py` | Schema creation, seed data, and shared connection lifecycle |
| Accounts | `app/accounts/service.py` | Account lookup and signed balance updates |
| Authentication | `app/auth/service.py` | Session tokens and one-time step-up challenges |
| Transfers | `app/transfers/service.py` | Business validation, balance movement, transfer rows, and notifications |
| Notifications | `app/notifications/service.py` | In-memory recipient messages |

## Persistence and lifecycle

`app/database.py` creates a `:memory:` SQLite database on first access. The
schema has `accounts` and `transfers` tables. Startup seeds four fictional
accounts. Tests call `reset_database()` and rebuild the services so each test
starts from known data.

The application does not have a migration system, external database, queue,
or external notification provider. Restarting the process discards all
accounts changes, transfers, sessions, and notifications.

## Related pages

- [Transfer processing](features--transfers) describes validation order and side effects.
- [Authentication](features--authentication) describes sessions and step-up codes.
- [Data models](reference--data-models) lists the SQLite rows and Python objects.
