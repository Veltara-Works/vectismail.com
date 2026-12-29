---
title: "Sending Email"
description: "Send individual and batch emails via the Vectis Mail API. Covers request format, attachments, size and sending limits, and domain scoping."
---

The sending API allows you to send email programmatically through your Vectis server. Messages are submitted to Postfix for delivery, with DKIM signing handled automatically by Rspamd.

All sending endpoints require authentication (session cookie or API key). The sender domain must be managed by Vectis, and the authenticated user must have access to that domain.

## Send a single message

```
POST /api/v1/send
```

Sends a single email message.

**Request body:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `from` | object | Yes | Sender address. `{ "email": "...", "name": "..." }` |
| `to` | array | Yes | Recipient addresses. At least one required, and at most 100 in `to`, `cc`, and `bcc` together. |
| `cc` | array | No | CC recipients. |
| `bcc` | array | No | BCC recipients. |
| `reply_to` | object | No | Reply-to address. |
| `subject` | string | Yes | Email subject line. |
| `text_body` | string | Conditional | Plain text body. At least one of `text_body` or `html_body` required. |
| `html_body` | string | Conditional | HTML body. At least one of `text_body` or `html_body` required. |
| `attachments` | array | No | File attachments (see below). |
| `headers` | object | No | Custom headers. Keys must start with `X-`. |
| `track_opens` | boolean | No | Track opens of the HTML body. See [Engagement tracking](/api/analytics/#engagement-tracking). |
| `track_clicks` | boolean | No | Track clicks on links in the HTML body. |

Each address object has the format:

```json
{ "email": "alice@example.com", "name": "Alice Johnson" }
```

The `name` field is optional in all address objects.

**Example:**

```bash
curl -X POST https://mail.example.com/api/v1/send \
  -H "Authorization: Bearer vectis_abc123..." \
  -H "Content-Type: application/json" \
  -d '{
    "from": { "email": "alice@example.com", "name": "Alice Johnson" },
    "to": [
      { "email": "bob@recipient.com", "name": "Bob Smith" }
    ],
    "subject": "Project update",
    "text_body": "Hi Bob,\n\nHere is the latest update.\n\nBest,\nAlice",
    "html_body": "<p>Hi Bob,</p><p>Here is the latest update.</p><p>Best,<br>Alice</p>",
    "headers": {
      "X-Campaign-ID": "update-2026-04"
    }
  }'
```

**Response (200 OK):**

```json
{
  "data": {
    "message_id": "5f2c8a1be04d4c7f9a36d1e07b52c493.1775304000123456789@mail.example.com"
  },
  "meta": { "request_id": "...", "timestamp": "..." }
}
```

The `message_id` is the email's RFC 5322 Message-ID, without the angle brackets. It means that your server has accepted the message, not that it has been delivered. Use it to track the message in [webhooks](/api/webhooks/) and the [Messages API](/api/messages/).

## Send batch messages

```
POST /api/v1/send/batch
```

Sends up to 100 messages in a single request. Each message is processed independently -- failures in one message do not affect others.

**Request body:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `messages` | array | Yes | Array of message objects (same format as single send). Max 100 items. |

**Example:**

```bash
curl -X POST https://mail.example.com/api/v1/send/batch \
  -H "Authorization: Bearer vectis_abc123..." \
  -H "Content-Type: application/json" \
  -d '{
    "messages": [
      {
        "from": { "email": "noreply@example.com" },
        "to": [{ "email": "user1@recipient.com" }],
        "subject": "Your weekly report",
        "html_body": "<h1>Weekly Report</h1><p>Here are your stats...</p>"
      },
      {
        "from": { "email": "noreply@example.com" },
        "to": [{ "email": "user2@recipient.com" }],
        "subject": "Your weekly report",
        "html_body": "<h1>Weekly Report</h1><p>Here are your stats...</p>"
      }
    ]
  }'
```

**Response (200 OK):**

```json
{
  "data": {
    "total": 2,
    "succeeded": 2,
    "failed": 0,
    "results": [
      {
        "index": 0,
        "message_id": "5f2c8a1be04d4c7f9a36d1e07b52c493.1775304000123456789@mail.example.com"
      },
      {
        "index": 1,
        "message_id": "c81e4f0a7d3b49e2b6655f1d90a7e3c2.1775304000234567890@mail.example.com"
      }
    ]
  },
  "meta": { "request_id": "...", "timestamp": "..." }
}
```

**Partial failure example:**

```json
{
  "data": {
    "total": 3,
    "succeeded": 2,
    "failed": 1,
    "results": [
      { "index": 0, "message_id": "..." },
      { "index": 1, "error": "Sender domain 'unknown.com' is not managed by this server", "code": "DOMAIN_NOT_FOUND" },
      { "index": 2, "message_id": "..." }
    ]
  }
}
```

## Attachments

Attachments are included inline as base64-encoded content.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `filename` | string | Yes | File name (e.g. `report.pdf`). |
| `content_type` | string | Yes | MIME type (e.g. `application/pdf`). |
| `content` | string | Yes | Base64-encoded file content. |
| `content_id` | string | No | Shows the file inside the HTML body instead of attaching it. With `"content_id": "logo"`, refer to it as `<img src="cid:logo">`. |

**Example with attachment:**

```bash
curl -X POST https://mail.example.com/api/v1/send \
  -H "Authorization: Bearer vectis_abc123..." \
  -H "Content-Type: application/json" \
  -d '{
    "from": { "email": "alice@example.com" },
    "to": [{ "email": "bob@recipient.com" }],
    "subject": "Invoice attached",
    "text_body": "Please find the invoice attached.",
    "attachments": [
      {
        "filename": "invoice-2026-04.pdf",
        "content_type": "application/pdf",
        "content": "JVBERi0xLjQKJeLjz9MKMSAwIG9iago8PA..."
      }
    ]
  }'
```

### Size limits

A request can be at most **1 MB**: the text, all attachments, and in a batch all
messages together. Base64 makes files about a third larger, so there is room for
roughly **750 KB** of files. A larger request is refused with `INVALID_JSON`.

To send larger attachments, use SMTP (port 465 or 587) with the login of a mailbox.
There the server's `message_size_limit` applies: **50 MB** by default for the whole
message, which is about 37 MB of files. You can set it to at most 100 MB.

> The web client (webmail) applies its own **25 MB** per-message attachment-upload
> limit in the compose UI.

## Custom headers

You can include custom headers on outgoing messages. All custom header keys must start with `X-` to avoid conflicts with standard email headers.

```json
{
  "headers": {
    "X-Campaign-ID": "spring-2026",
    "X-Tracking-ID": "usr-12345"
  }
}
```

Headers that do not start with `X-` are rejected with an `INVALID_HEADER` error.

## Domain ownership and API key scoping

The sending API enforces two layers of access control:

1. **Domain ownership:** The sender's domain (the part after `@` in `from.email`) must be a domain managed by your Vectis instance and must be active.

2. **RBAC and API key scoping:** The authenticated user must have access to the sender domain. For API keys created with `scoped_domain_ids`, only those specific domains are allowed.

```
from.email: alice@example.com
              ^^^^^^^^^^^^^ must be an active, managed domain
                             AND the API key must have access to this domain
```

If either check fails, the API returns a `403 Forbidden` error.

## Sending limits

Vectis limits how much can be sent, to protect your server's reputation. Every recipient counts, including `cc` and `bcc`. The hourly limits are shared: mail sent through the API, over SMTP, and with a mail app counts together.

| Limit | Applies to | What happens |
|-------|-----------|--------------|
| 100 recipients per message | Every message | The message is refused (`TOO_MANY_RECIPIENTS`). |
| 500 recipients per hour | A sender with a mailbox | The mailbox is suspended from sending: this message is refused with `RATE_LIMIT_EXCEEDED`, later ones with `MAILBOX_SUSPENDED`. See [Resume sending](#resume-sending). |
| 1,000 recipients per domain per hour, counting all senders of the domain | A sender without a mailbox, such as `noreply@` | Messages are refused with `RATE_LIMIT_EXCEEDED` until the next full hour. |
| The day's [IP warmup](/guides/ip-warmup/) limit | Recipients outside your server, while warmup is active | Messages are refused with `WARMUP_LIMIT`. The `Retry-After` header gives the seconds until the limit resets. |

Over SMTP, a single message to more than 500 recipients is refused with a permanent error (`554`), without suspending the mailbox. Split it into smaller ones and spread them over several hours.

A sudden increase in sending is recorded for the admins, but doesn't block anything.

```json
{
  "error": {
    "code": "RATE_LIMIT_EXCEEDED",
    "message": "mailbox sending suspended: 501 recipients this hour (limit: 500)"
  }
}
```

### Resume sending

A suspended mailbox stays suspended until an admin lifts the suspension, with **Resume Sending** on the Mailboxes page of the dashboard or through the API:

```
POST /api/v1/abuse/mailboxes/{id}/unsuspend
```

```bash
curl -X POST https://mail.example.com/api/v1/abuse/mailboxes/0192abc0-.../unsuspend \
  -H "Authorization: Bearer vectis_abc123..."
```

**Resume Sending** in the dashboard also starts the hourly count again, and `count_reset` in the response is `true`. So does [`vectis mailbox resume-send`](/cli/commands/#vectis-mailbox-resume-send) on the server. With an API key, the count stays as it is (`false`): a mailbox that is over the limit is suspended again by its next message until the next full hour.

## Webhook events

Each successfully sent message triggers a `mail.sent` [webhook event](/api/webhooks/). Batch messages trigger one `mail.sent` event per message, with `"batch": true`.

## Errors

| Code | Status | Description |
|------|--------|-------------|
| `INVALID_JSON` | 400 | The request isn't valid JSON, or is larger than 1 MB. |
| `MISSING_FIELDS` | 400 | Required fields missing (from, to, subject, body). |
| `TOO_MANY_RECIPIENTS` | 400 | More than 100 recipients in one message. |
| `INVALID_SENDER` | 400 | Malformed sender email address. |
| `INVALID_HEADER` | 400 | A custom header key doesn't start with `X-`, or a header field contains illegal characters. |
| `DOMAIN_NOT_FOUND` | 403 | Sender domain is not managed by this server. |
| `DOMAIN_INACTIVE` | 403 | Sender domain is deactivated. |
| `FORBIDDEN` | 403 | Insufficient access to the sender domain. |
| `API_KEY_DOMAIN_SCOPE` | 403 | API key not scoped to the sender domain. |
| `MAILBOX_SUSPENDED` | 403 | Sending suspended for this mailbox. |
| `RATE_LIMIT_EXCEEDED` | 429 | Hourly sending limit exceeded. |
| `WARMUP_LIMIT` | 429 | Today's IP warmup limit is reached. |
| `SEND_UNAVAILABLE` | 503 | Mail sending is not configured on this server. |
| `SEND_FAILED` | 500 | Failed to submit message to Postfix. |
| `EMPTY_BATCH` | 400 | Batch messages array is empty. |
| `BATCH_TOO_LARGE` | 400 | Batch exceeds 100 messages. |

## Related

- [Webhooks](/api/webhooks/) -- receive `mail.sent` and delivery notifications
- [Messages & Storage API](/api/messages/) -- query sent message history
- [Analytics API](/api/analytics/) -- sending volume statistics
