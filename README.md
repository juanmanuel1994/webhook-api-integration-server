# Webhook Server

A production-ready FastAPI server that receives, validates, and processes webhooks from **Stripe**, **GitHub**, and **generic form services** (Typeform, custom HTML forms, etc.).

## Features

| Feature | Details |
|---|---|
| **HMAC-SHA256 signature validation** | Per-source verification with replay-attack protection |
| **SQLite persistence** | Every incoming event is stored; structured tables for payments, pushes, and form submissions |
| **Telegram notifications** | Instant alerts for payments, PRs, failures, and form submissions |
| **Google Sheets integration** | Automatic row appending for audit trails and dashboards |
| **Detailed logging** | Timestamped logs at DEBUG/INFO/WARNING level throughout |
| **Health endpoint** | `GET /health` for uptime monitoring |
| **Interactive docs** | Auto-generated Swagger UI at `/docs` |

---

## Project Structure

```
webhook_server/
├── main.py                  # FastAPI app, routes, HMAC validation
├── config.py                # Settings loaded from .env
├── database.py              # Async SQLite layer (aiosqlite)
├── notifier.py              # Telegram Bot API client + message formatters
├── sheets.py                # Google Sheets append helpers
├── handlers/
│   ├── stripe_handler.py    # Stripe event processing
│   ├── github_handler.py    # GitHub event processing
│   └── form_handler.py      # Form / contact submission processing
├── examples/
│   ├── stripe_payload.json          # payment_intent.succeeded
│   ├── stripe_failed_payload.json   # payment_intent.payment_failed
│   ├── github_push_payload.json     # push event
│   ├── github_pr_payload.json       # pull_request opened
│   ├── form_payload.json            # generic form submission
│   └── typeform_payload.json        # Typeform response shape
├── test_webhooks.py         # Local test script (sends signed requests)
├── .env.example             # Template for environment variables
└── requirements.txt
```

---

## Quick Start

### 1. Install dependencies

```bash
cd webhook_server
pip install -r requirements.txt
```

### 2. Configure environment

```bash
cp .env.example .env
# Edit .env and fill in your secrets
```

### 3. Run the server

```bash
python main.py
```

The server starts on `http://0.0.0.0:8000`.  
Swagger UI is available at `http://localhost:8000/docs`.

### 4. Run the test suite (separate terminal)

```bash
# All tests
python test_webhooks.py

# Single test
python test_webhooks.py stripe_success
python test_webhooks.py github_push
python test_webhooks.py form
python test_webhooks.py bad_signature   # should return 401
```

---

## Endpoints

| Method | Path | Description |
|---|---|---|
| `POST` | `/webhooks/stripe` | Stripe events (payment, subscription, invoice) |
| `POST` | `/webhooks/github` | GitHub events (push, PR, issue, release, workflow) |
| `POST` | `/webhooks/form` | Generic form / contact submissions |
| `GET` | `/health` | Server status |
| `GET` | `/docs` | Swagger UI |

---

## Signature Validation

### Stripe

Stripe sends a `Stripe-Signature` header in the format `t=<timestamp>,v1=<hmac>`.

The server:
1. Extracts the timestamp and signature.
2. Verifies `HMAC-SHA256(secret, f"{timestamp}.{raw_body}")`.
3. Rejects events older than 5 minutes (replay protection).

### GitHub

GitHub sends `X-Hub-Signature-256: sha256=<hmac>`.

The server verifies `HMAC-SHA256(secret, raw_body)` using `hmac.compare_digest` to prevent timing attacks.

### Form services

Expects `X-Webhook-Signature: sha256=<hmac>` — the same algorithm as GitHub. Set `FORM_WEBHOOK_SECRET` to the shared secret configured in your form tool.

---

## Handled Events

### Stripe

| Event | Actions |
|---|---|
| `payment_intent.succeeded` | Save to DB, Telegram alert, Sheets row |
| `payment_intent.payment_failed` | Save to DB, Telegram alert, Sheets row |
| `customer.subscription.created` | Log + Telegram |
| `customer.subscription.deleted` | Log + Telegram |
| `invoice.paid` | Log + Telegram |
| `checkout.session.completed` | Save to DB, Telegram, Sheets row |

### GitHub

| Event | Actions |
|---|---|
| `push` | Save to DB, Telegram, Sheets row |
| `pull_request` (opened/closed/merged) | Telegram, Sheets row |
| `issues` (opened/closed) | Telegram |
| `release` (published) | Telegram |
| `workflow_run` (failure/cancelled) | Telegram warning |
| `ping` | Acknowledge |

### Forms

| Event | Actions |
|---|---|
| `form.submitted` | Save to DB, Telegram, Sheets row |
| `contact.created` | Save to DB, Telegram, Sheets row |
| `lead.created` | Save to DB, Telegram, Sheets row |
| `form.updated` | Log + Telegram |

---

## Google Sheets Setup

1. Go to [Google Cloud Console](https://console.cloud.google.com/) and create a project.
2. Enable the **Google Sheets API**.
3. Create a **Service Account** and download the JSON key → save as `google_credentials.json`.
4. Open your target spreadsheet and **share it** with the service account email (Editor permission).
5. Create three sheet tabs: `Stripe Events`, `GitHub Events`, `Form Submissions` (or change the names in `.env`).
6. Set `GOOGLE_SHEETS_SPREADSHEET_ID` in `.env`.

**Columns written per sheet:**

*Stripe Events:* Timestamp | Event Type | Event ID | Payment Intent | Amount | Currency | Customer Email | Status

*GitHub Events:* Timestamp | Event Type | Repository | Branch/Title | Pusher/Author | Commits/URL | Head Message/Merged

*Form Submissions:* Timestamp | Form Name | Name | Email | Event ID

---

## Telegram Setup

1. Message [@BotFather](https://t.me/BotFather) → `/newbot` → copy the token.
2. Start a conversation with your bot (or add it to a channel as admin).
3. Call `https://api.telegram.org/bot<TOKEN>/getUpdates` to find your `chat_id`.
4. Set `TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_ID` in `.env`.

---

## Exposing the Server Publicly (for real webhooks)

Stripe and GitHub need a public HTTPS URL to deliver webhooks. Options:

**ngrok (development):**
```bash
ngrok http 8000
# Use the https URL: https://abc123.ngrok.io/webhooks/stripe
```

**Production:**
- Deploy behind nginx/Caddy with a TLS certificate.
- Or use a cloud platform: Railway, Render, Fly.io, etc.

---

## Database

All events are persisted in `webhooks.db` (SQLite). Tables:

- `webhook_events` — raw log of every incoming event
- `stripe_payments` — structured payment records
- `github_pushes` — push event details
- `form_submissions` — form submission records

Query from the terminal:
```bash
sqlite3 webhooks.db "SELECT source, event_type, status, created_at FROM webhook_events ORDER BY id DESC LIMIT 20;"
```

---

## Adding a New Webhook Source

1. Add a secret to `config.py` and `.env.example`.
2. Write a `_verify_*_signature()` function in `main.py`.
3. Add a `POST /webhooks/<source>` endpoint in `main.py`.
4. Create `handlers/<source>_handler.py`.
5. Add example payloads in `examples/` and tests in `test_webhooks.py`.
