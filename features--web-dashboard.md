# Web dashboard

Active contributors: Takafumi Ikeda

The web dashboard is a small Japanese-language static UI served from the
same FastAPI process. It lets a user log in with a demo account, view their
balance, and initiate a transfer, including the step-up flow for large
amounts. All accounts, credentials, and balances are fictional.

## Purpose

Provide a clickable front end for the sandbox API so the banking flows can
be exercised end to end without an external client. The dashboard is served
as static files and talks to the same REST endpoints documented in
[Authentication](features--authentication), [Accounts](features--accounts), and
[Transfers](features--transfers).

## Directory layout

| Path | Role |
| --- | --- |
| `app/static/index.html` | Login panel and dashboard markup. `lang="ja"`. |
| `app/static/app.js` | Client state, API calls, and DOM rendering. |
| `app/static/styles.css` | Layout, theme tokens, and responsive rules. |

The files are mounted by `app/main.py`: `GET /` returns `index.html`, and
`/static` is mounted with `StaticFiles` for `app.js` and `styles.css`.

## Key abstractions

- `state` (`app/static/app.js`) — a module-level object holding `token`,
  `accountId`, and `account`. Login stores the token; logout clears it.
- `api(path, options)` (`app/static/app.js`) — a `fetch` wrapper that
  attaches `Authorization: Bearer <token>` when a token is present, sets
  `Content-Type: application/json` for bodies, parses JSON, and throws an
  `Error` with the server `detail` message on a non-OK response.
- `yen` (`app/static/app.js`) — an `Intl.NumberFormat("ja-JP", { style:
  "currency", currency: "JPY", maximumFractionDigits: 0 })` formatter used
  to render balances and transfer amounts as `￥…`.

## How it works

The page has two panels toggled by `showLogin` / `showDashboard`:

1. **Login panel** (`#login-panel`) — prefilled with account `1` and PIN
   `1234`. Submitting calls `POST /auth/login`, stores the token and
   account ID, then calls `GET /accounts/{id}` to render the dashboard.
2. **Dashboard** (`#dashboard`) — shows the owner name, available balance,
   frozen/available status pill, and daily limit. The transfer form posts to
   `POST /transfers`. When the entered amount is at least `500000`, the
   step-up area appears; the "コードを発行" button calls
   `POST /auth/step-up` and fills the code input with the returned code.

The transfer submit handler sends `source_account_id`, `destination_account_id`,
`amount`, and `step_up_code` (or `null`), reloads the account on success,
and shows a success message. Logout clears `state` and resets the form.

The step-up visibility threshold (`500000`) in `app.js` and the hint text in
`index.html` mirror `STEP_UP_AUTH_THRESHOLD` in
`app/transfers/service.py`. Keep them in sync if the threshold changes.

## Integration points

- **Login**: `POST /auth/login` → `LoginResponse`. See
  [Authentication](features--authentication).
- **Step-up**: `POST /auth/step-up` → `StepUpResponse`. The dashboard
  auto-fills the code because the sandbox returns it directly.
- **Account**: `GET /accounts/{account_id}` → `AccountResponse`. See
  [Accounts](features--accounts).
- **Transfer**: `POST /transfers` → `TransferResponse`. See
  [Transfers](features--transfers).
- **Static mount**: `app/main.py` serves `index.html` at `/` and mounts
  `/static` via `StaticFiles(directory=STATIC_DIR)`.

## Entry points for modification

- To change copy, edit `app/static/index.html` (Japanese strings) and the
  message text set by `setMessage` in `app/static/app.js`.
- To change the theme, edit the CSS custom properties at the top of
  `app/static/styles.css` (`--green`, `--paper`, etc.).
- To add a new screen, add a `<section>` to `index.html` and a toggle in
  `app.js`, following the `showLogin`/`showDashboard` pattern.
- To add a new API call, use the `api()` helper so auth headers and error
  handling stay consistent.
- If the step-up threshold changes in `app/transfers/service.py`, update the
  `500000` literal in `app.js` (`updateStepUpVisibility`) and the hint text
  in `index.html`.

## Key source files

- `app/static/index.html` — login and dashboard markup, Japanese copy.
- `app/static/app.js` — `state`, `api`, `yen`, and event handlers.
- `app/static/styles.css` — theme tokens and responsive layout.
- `app/main.py` — `web_app()` route and `/static` mount.
- `tests/e2e/test_ui.py` — Playwright flow covering login and a transfer.

## Related pages

- [Authentication](features--authentication) — login and step-up endpoints.
- [Accounts](features--accounts) — balance display source.
- [Transfers](features--transfers) — transfer form behavior and rules.
- [Getting started](overview--getting-started) — running the dashboard
  locally and the Playwright test.
- [Glossary](overview--glossary) — Sandbox.
