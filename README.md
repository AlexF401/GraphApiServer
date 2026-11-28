# graphapiserver

A small central service that sends email through Microsoft Graph, so your apps call one HTTP API and don't each need their own Graph setup.

> Status: send API, queue, scheduling, retries, failure log, Docker, and delegated (signed-in user) sending.

**New to Docker? Follow the [step-by-step setup guide](docs/SETUP.md).** It covers installing Docker, filling in settings, sending a test email, everyday commands and troubleshooting.

**Using it from another project?** Copy [integrations/EMAIL_SERVICE.md](integrations/EMAIL_SERVICE.md) into that project and point its `CLAUDE.md` / `AGENTS.md` at it. It tells a coding assistant how to send email through this service (env vars, endpoints, attachments, errors, and Python, JS, C#, PowerShell and curl examples).

## Setup

1. In Entra ID, set up the app registration for **delegated** sending: delegated `Mail.Send` permission and **Allow public client flows = Yes** (details in [docs/SETUP.md](docs/SETUP.md#step-3-set-up-the-app-registration-in-microsoft-entra)). No client secret is needed.
2. Copy `.env.example` to `.env` and fill in the tenant ID, client ID and one API key per calling app.
3. Run it with Docker (below), or directly with Python:

```bash
python -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --host 0.0.0.0 --port 8000
```

## Running with Docker

On each server:

```bash
git clone https://github.com/AlexF401/GraphApiServer.git && cd GraphApiServer
cp .env.example .env    # fill in tenant, client ID, secret, sender address and API keys
docker compose up -d --build
curl http://localhost:8000/health
```

- The queue lives in the `email-data` volume at `/data/emails.db`, so queued and failed emails survive restarts, upgrades and `docker compose down` (but not `down -v`).
- Each server has its own queue. Point each app at whichever server it should use.
- Logs, including every failed send: `docker compose logs -f`.
- Upgrade: `git pull && docker compose up -d --build`. Emails that were mid-send are retried on startup.
- The container runs as a non-root user, has a Docker health check on `/health`, and runs a single process (the queue worker lives inside it, so don't add uvicorn `--workers`).
- The API is plain HTTP on port 8000. If apps reach it over the internet rather than a private network, put it behind HTTPS (e.g. Caddy, nginx or a cloud load balancer), since API keys travel in a header.

Without compose:

```bash
docker build -t graphapiserver .
docker run -d --name graphapiserver --restart unless-stopped \
  --env-file .env -p 8000:8000 -v graphapiserver-data:/data graphapiserver
```

## Signing in (delegated mode)

By default (`AUTH_MODE=delegated`) the service sends **as a signed-in mailbox**. After starting it, sign in once per server:

```bash
docker compose exec graphapiserver python -m app.signin            # shows a code to enter at microsoft.com/devicelogin
docker compose exec graphapiserver python -m app.signin --status   # who is it signed in as?
docker compose exec graphapiserver python -m app.signin --sign-out
```

- The sign-in (an MSAL refresh token) is saved at `/data/token_cache.json` on the volume, readable only by the service user. It survives restarts, and access tokens are refreshed automatically.
- While nobody is signed in, or after the sign-in expires (password reset, revoked sessions, roughly 90 days with no sends, or Conditional Access policy), emails **stay queued** and their attempts aren't used up. They go out as soon as someone signs in again.
- `GET /health` includes `signed_in`. `GET /auth/status` (needs an API key) also shows the account.
- Mail is sent with `POST /me/sendMail`, so it always comes from the signed-in account.

To use app-only permissions instead, set `AUTH_MODE=application`, `CLIENT_SECRET` and `SENDER_ADDRESS`, and grant the **application** `Mail.Send` permission with admin consent. Application `Mail.Send` can send as *any* mailbox in the tenant, so limit it with an Exchange [RBAC for Applications](https://learn.microsoft.com/exchange/permissions-exo/application-rbac) scope.

## Sending an email

```bash
curl -X POST http://localhost:8000/emails \
  -H "X-API-Key: replace-with-long-random-key" \
  -H "Content-Type: application/json" \
  -d '{
        "to": ["someone@example.com"],
        "subject": "Monthly report",
        "body": "<p>Report attached.</p>",
        "attachments": [
          {"name": "report.txt", "content_type": "text/plain", "content_base64": "aGVsbG8="}
        ]
      }'
```

Windows PowerShell (`curl` there is `Invoke-WebRequest`, so use `Invoke-RestMethod` or `curl.exe`):

```powershell
$body = @{
  to = @("someone@example.com"); subject = "Monthly report"; body = "<p>Report attached.</p>"
  attachments = @(@{ name = "report.txt"; content_type = "text/plain"; content_base64 = "aGVsbG8=" })
} | ConvertTo-Json -Depth 4
Invoke-RestMethod -Method Post -Uri http://localhost:8000/emails `
  -Headers @{ "X-API-Key" = "replace-with-long-random-key" } -ContentType "application/json" -Body $body
```

Fields: `to` (required), `cc`, `bcc`, `reply_to`, `subject`, `body`, `body_type` (`html` or `text`), `attachments`, `send_at`.
Attachments total up to 3 MB by default (`MAX_ATTACHMENT_BYTES`).

The call returns `202` straight away with an `id`; a background worker does the actual send:

```json
{"id": "3f2c...", "status": "queued", "send_at": "2026-11-25T17:25:57Z"}
```

Other responses: `401` bad API key, `413` attachments too large, `422` invalid request.

### Scheduling

Pass `send_at` (ISO 8601, e.g. `"2026-12-01T08:00:00-05:00"`; no zone means UTC) to send later. If many emails are due at once, the worker sends them in order with a short pause between each (`SEND_INTERVAL_SECONDS`).

### Retries and failures

If Graph throttles (429), times out, has a 5xx or can't be reached, the email is retried with exponential backoff (30s, 60s, 120s... capped at 30 min, or longer if Graph sends `Retry-After`), up to `MAX_ATTEMPTS` (5). Errors that won't fix themselves (bad recipient, access denied, bad credentials) fail straight away. In delegated mode, a missing or expired sign-in never fails an email: it waits in the queue.

Every failure is logged to stdout with the email id, app, recipients and error, and kept in the database.

| Endpoint | What it does |
| --- | --- |
| `GET /emails/{id}` | Status of one email: `queued`, `sending`, `sent` or `failed`, with `attempts` and `last_error` |
| `GET /emails?status=failed` | Failure log for your app (newest first; `limit`, `offset`) |
| `POST /emails/{id}/retry` | Put a failed email back in the queue |
| `GET /health` | Liveness, `signed_in`, and queue counts |
| `GET /auth/status` | Auth mode and the account emails are sent as |

Each app only sees its own emails.

The queue lives in a SQLite file (`DATABASE_PATH`), so it survives restarts; anything mid-send during a crash is retried on startup. Each server keeps its own queue.

## Tests

```bash
pip install -r requirements-dev.txt
pytest
```

Tests use a fake Graph, so nothing is really sent.
