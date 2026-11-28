# Sending email from this project

<!--
Drop-in guide for coding assistants (Claude Code, Copilot, Cursor, Codex...).
Copy this file into any project that should send email through the central
graphapiserver (https://github.com/AlexF401/GraphApiServer), then either:
  - paste it into the project's CLAUDE.md / AGENTS.md, or
  - add a line there such as: "For sending email, follow EMAIL_SERVICE.md."
Then set the two environment variables below for the app.
-->

This project sends email through a **central email service** (graphapiserver), a small HTTP API that sends mail through Microsoft Graph on our behalf. Whenever code in this project needs to send an email, use this service.

**Rules for the coding assistant:**

- Send every email through this service's HTTP API. Do **not** add SMTP, the Microsoft Graph SDK, MSAL, SendGrid or any other mail library to this project.
- Read the URL and key from environment variables (below). Never hard-code the API key, log it, or commit it. Add both variables to `.env.example` (with a placeholder key) and to any config/README docs when you first add email sending.
- Put the calls behind one small helper (e.g. `send_email(...)`) instead of scattering HTTP calls around the code.
- A `202` response means the email is **queued**, not delivered. The service sends it in the background and retries on its own. Don't build your own retry loop around sending.
- There is no "from" field. Mail always comes from the mailbox the service is signed in as.

## Configuration

| Variable | Example | Meaning |
| --- | --- | --- |
| `EMAIL_SERVICE_URL` | `http://email-server:8000` | Base URL of the service, no trailing slash |
| `EMAIL_SERVICE_API_KEY` | `a-long-random-key` | This app's API key. The service admin creates one per app (the `API_KEYS` setting on the server) |

Every request except `GET /health` needs the header `X-API-Key: <EMAIL_SERVICE_API_KEY>`. Each key belongs to one app, and an app can only see and retry its own emails.

## Endpoints

| Method and path | Purpose | Success |
| --- | --- | --- |
| `POST /emails` | Queue an email (optionally scheduled) | `202` |
| `GET /emails/{id}` | Status of one email | `200` |
| `GET /emails?status=failed&limit=50&offset=0` | List this app's emails, newest first. `status` is optional: `queued`, `sending`, `sent`, `failed`. `limit` 1 to 500 | `200` |
| `POST /emails/{id}/retry` | Put a **failed** email back in the queue | `200` |
| `GET /auth/status` | Which mailbox mail is sent as, and whether it's signed in | `200` |
| `GET /health` | Liveness and queue counts (no API key needed) | `200` |

### `POST /emails` request body (JSON)

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `to` | array of email strings | yes | At least one |
| `cc` | array of email strings | no | |
| `bcc` | array of email strings | no | |
| `reply_to` | array of email strings | no | |
| `subject` | string | yes | 1 to 998 characters |
| `body` | string | yes | HTML by default. May be an empty string |
| `body_type` | `"html"` or `"text"` | no | Default `"html"` |
| `attachments` | array of attachment objects | no | See below |
| `send_at` | ISO 8601 date-time string | no | Send later, e.g. `"2026-12-01T08:00:00-05:00"`. No time zone means UTC. Omit to send now |

`to` + `cc` + `bcc` together can have at most 500 addresses. Addresses must always be arrays, even for one recipient.

Attachment object:

```json
{ "name": "report.pdf", "content_type": "application/pdf", "content_base64": "JVBERi0xLjQK..." }
```

- `name` (required, 1 to 255 chars), `content_type` (optional, default `application/octet-stream`), `content_base64` (required, standard base64 of the raw file bytes, no `data:` prefix and no line breaks).
- **Size limit:** all attachments of one email together may be at most **3 MB of raw (decoded) bytes** by default. Larger requests get `413`. For bigger files, upload them somewhere and email a link instead.

### Responses

`202` from `POST /emails`:

```json
{ "id": "3f2c9a0e-...", "status": "queued", "send_at": "2026-11-28T22:15:00Z" }
```

Keep the `id` if you may want to check the email later.

`GET /emails/{id}` (and each item of `GET /emails`):

```json
{
  "id": "3f2c9a0e-...",
  "app": "billing",
  "status": "sent",
  "subject": "Monthly report",
  "recipients": ["someone@example.com"],
  "attempts": 1,
  "last_error": null,
  "send_at": "2026-11-28T22:15:00Z",
  "next_attempt_at": "2026-11-28T22:15:00Z",
  "created_at": "2026-11-28T22:15:00Z",
  "updated_at": "2026-11-28T22:15:02Z",
  "sent_at": "2026-11-28T22:15:02Z"
}
```

`status` is one of `queued` (waiting, or waiting to retry), `sending`, `sent`, `failed` (gave up; see `last_error`).

`GET /auth/status`: `{ "mode": "delegated", "signed_in": true, "account": "noreply@example.com" }`

`GET /health`: `{ "status": "ok", "signed_in": true, "queue": { "queued": 0, "sending": 0, "sent": 12, "failed": 1 } }`

### Errors

Errors come back as JSON with a `detail` field.

| Code | Meaning | What the code should do |
| --- | --- | --- |
| `401` | Missing or wrong `X-API-Key` | Configuration problem. Log it clearly; don't retry |
| `404` | Email id not found (or belongs to another app) | |
| `409` | Retry asked for an email that isn't `failed` | Nothing to do |
| `413` | Attachments over the size limit | Don't retry; send a link or smaller file |
| `422` | Invalid request (bad address, missing field, bad base64). `detail` is a list of `{loc, msg, type}` | Fix the request; don't retry |
| `5xx` / connection error | Service down or unreachable | Safe to retry a few times with backoff, **but** see the note on duplicates below |

**Duplicates:** there is no idempotency key. If a `POST /emails` times out after the server received it, sending it again can produce a second email. Retry only on connection errors or `502/503/504`, and use a sensible timeout (10 to 30 seconds).

### How sending behaves (so you don't re-implement it)

- The service retries throttling (429), timeouts and Graph 5xx errors itself with exponential backoff, up to 5 attempts. Permanent errors (bad recipient, access denied) go straight to `failed`.
- If the service's mailbox sign-in has lapsed, emails simply stay `queued` and go out once someone signs in again. `GET /health` shows `"signed_in": false` in that case.
- Bursts are fine: many emails queued at once (or scheduled for the same time) are sent in order at a steady pace.
- Failed emails can be retried with `POST /emails/{id}/retry`. Use `GET /emails?status=failed` to find them.

## Examples

### Python (requests)

```python
import base64
import os
from pathlib import Path

import requests

EMAIL_URL = os.environ["EMAIL_SERVICE_URL"].rstrip("/")
EMAIL_KEY = os.environ["EMAIL_SERVICE_API_KEY"]
HEADERS = {"X-API-Key": EMAIL_KEY}


def attachment(path: str, content_type: str = "application/octet-stream") -> dict:
    data = Path(path).read_bytes()
    return {"name": Path(path).name, "content_type": content_type,
            "content_base64": base64.b64encode(data).decode("ascii")}


def send_email(to, subject, body, *, body_type="html", cc=None, bcc=None,
               reply_to=None, attachments=None, send_at=None) -> str:
    """Queue an email with the central email service. Returns the email id."""
    payload = {"to": list(to), "subject": subject, "body": body, "body_type": body_type}
    for key, value in (("cc", cc), ("bcc", bcc), ("reply_to", reply_to), ("attachments", attachments)):
        if value:
            payload[key] = list(value)
    if send_at is not None:
        payload["send_at"] = send_at if isinstance(send_at, str) else send_at.isoformat()
    resp = requests.post(f"{EMAIL_URL}/emails", json=payload, headers=HEADERS, timeout=30)
    if resp.status_code != 202:
        raise RuntimeError(f"email service returned {resp.status_code}: {resp.text}")
    return resp.json()["id"]


def email_status(email_id: str) -> dict:
    resp = requests.get(f"{EMAIL_URL}/emails/{email_id}", headers=HEADERS, timeout=30)
    resp.raise_for_status()
    return resp.json()


# Usage
email_id = send_email(["someone@example.com"], "Monthly report", "<p>Report attached.</p>",
                      attachments=[attachment("report.pdf", "application/pdf")])
```

### JavaScript / TypeScript (Node 18+, built-in fetch)

```ts
import { readFile } from "node:fs/promises";
import { basename } from "node:path";

const EMAIL_URL = process.env.EMAIL_SERVICE_URL!.replace(/\/$/, "");
const EMAIL_KEY = process.env.EMAIL_SERVICE_API_KEY!;

export async function attachment(path: string, contentType = "application/octet-stream") {
  const data = await readFile(path);
  return { name: basename(path), content_type: contentType, content_base64: data.toString("base64") };
}

export async function sendEmail(email: {
  to: string[]; subject: string; body: string; body_type?: "html" | "text";
  cc?: string[]; bcc?: string[]; reply_to?: string[];
  attachments?: { name: string; content_type?: string; content_base64: string }[];
  send_at?: string; // ISO 8601
}): Promise<string> {
  const resp = await fetch(`${EMAIL_URL}/emails`, {
    method: "POST",
    headers: { "X-API-Key": EMAIL_KEY, "Content-Type": "application/json" },
    body: JSON.stringify(email),
    signal: AbortSignal.timeout(30_000),
  });
  if (resp.status !== 202) throw new Error(`email service returned ${resp.status}: ${await resp.text()}`);
  return (await resp.json()).id;
}
```

### C# (.NET 6+)

```csharp
using System.Net.Http.Json;

var http = new HttpClient { BaseAddress = new Uri(Environment.GetEnvironmentVariable("EMAIL_SERVICE_URL")!) };
http.DefaultRequestHeaders.Add("X-API-Key", Environment.GetEnvironmentVariable("EMAIL_SERVICE_API_KEY"));

var resp = await http.PostAsJsonAsync("/emails", new {
    to = new[] { "someone@example.com" },
    subject = "Monthly report",
    body = "<p>Report attached.</p>",
    attachments = new[] { new {
        name = "report.pdf", content_type = "application/pdf",
        content_base64 = Convert.ToBase64String(File.ReadAllBytes("report.pdf")) } }
});
if ((int)resp.StatusCode != 202) throw new Exception($"email service: {(int)resp.StatusCode} {await resp.Content.ReadAsStringAsync()}");
```

### Windows PowerShell

In Windows PowerShell, `curl` is an alias for `Invoke-WebRequest`. Use `Invoke-RestMethod` (shown here) or `curl.exe`.

```powershell
$EmailUrl = $env:EMAIL_SERVICE_URL.TrimEnd('/')
$Headers  = @{ "X-API-Key" = $env:EMAIL_SERVICE_API_KEY }

# Send (with an optional attachment)
$file = "C:\reports\report.pdf"
$body = @{
  to          = @("someone@example.com")
  subject     = "Monthly report"
  body        = "<p>Report attached.</p>"
  attachments = @(@{
    name           = [IO.Path]::GetFileName($file)
    content_type   = "application/pdf"
    content_base64 = [Convert]::ToBase64String([IO.File]::ReadAllBytes($file))
  })
  # send_at   = "2026-12-01T08:00:00-05:00"   # optional: schedule it
} | ConvertTo-Json -Depth 5

$queued = Invoke-RestMethod -Method Post -Uri "$EmailUrl/emails" -Headers $Headers `
  -ContentType "application/json" -Body $body
$queued.id

# Check one email
Invoke-RestMethod -Uri "$EmailUrl/emails/$($queued.id)" -Headers $Headers

# Failure log, and retry a failed email
Invoke-RestMethod -Uri "$EmailUrl/emails?status=failed" -Headers $Headers
Invoke-RestMethod -Method Post -Uri "$EmailUrl/emails/<id>/retry" -Headers $Headers

# Is the service up and signed in?
Invoke-RestMethod -Uri "$EmailUrl/health"
Invoke-RestMethod -Uri "$EmailUrl/auth/status" -Headers $Headers
```

Notes for PowerShell: always pass `-Depth 5` (or more) to `ConvertTo-Json`, or nested attachment objects get flattened. A single-item array must stay wrapped in `@(...)` so it's sent as a JSON array. Non-2xx responses throw; read the error body with `$_.ErrorDetails.Message` in a `catch` block.

### curl (bash, macOS, Linux, or `curl.exe` on Windows)

```bash
curl -sS -X POST "$EMAIL_SERVICE_URL/emails" \
  -H "X-API-Key: $EMAIL_SERVICE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"to": ["someone@example.com"], "subject": "Hello", "body": "Plain text body", "body_type": "text"}'

curl -sS "$EMAIL_SERVICE_URL/emails?status=failed" -H "X-API-Key: $EMAIL_SERVICE_API_KEY"
```

## Testing without sending real mail

In unit tests, mock the helper (`send_email` / `sendEmail`) or the HTTP call rather than hitting the real service. For a manual end-to-end check, send one email to yourself and confirm `GET /emails/{id}` reaches `"status": "sent"`.
