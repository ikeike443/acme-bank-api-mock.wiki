# Glossary

## Account

An account row in `app/database.py` with an owner, integer JPY balance,
frozen flag, daily outgoing limit, and mock PIN.

## Bearer token

The opaque session token returned by `POST /auth/login`. Clients send it as
`Authorization: Bearer <token>` on protected requests.

## Daily transfer limit

The maximum sum of completed outgoing transfers for an account during the
current UTC calendar day. The default is ¥1,000,000.

## Frozen account

An account that cannot initiate transfers. It can still receive funds. Seeded
account 3 is frozen.

## Step-up authentication

A one-time six-digit challenge required for transfers of ¥500,000 or more.
Challenges expire after five minutes.

## Transfer

A completed movement of integer JPY between two existing accounts. Successful
transfers debit the source, credit the destination, insert a transfer row, and
create two notifications.

## Sandbox

The local-only environment represented by the dashboard badge. It uses
fictional accounts and in-memory state and must not be treated as a production
banking service.

See [Architecture](overview--architecture) and [Getting started](overview--getting-started)
for the system shape and local usage.
