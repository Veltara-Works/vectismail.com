---
title: "Webhooks"
description: "Register webhook endpoints to receive real-time notifications for mail events: sent, delivered, bounced, spam complaints, and received email with full message content."
---

Webhooks deliver real-time HTTP POST notifications to your application when mail events occur. You register a URL, choose which events to subscribe to, and Vectis signs each delivery so you can verify authenticity.

Webhook management endpoints require the `admin` or `super_admin` role.

## Create webhook

```
POST /api/v1/webhooks
```

Registers a new webhook endpoint.

**Request body:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `url` | string | Yes | HTTPS URL to receive webhook payloads. Must use `https://` and a publicly reachable host. |
| `events` | array | Yes | [Event types](#event-types) to subscribe to. At least one required. |
| `domain_id` | string (UUID) | No | Scope to a specific domain. Omit for all domains (global). A restricted API key must set it, to one of its own domains. |

**Example:**

```bash
curl -X POST https://mail.example.com/api/v1/webhooks \
  -H "Authorization: Bearer vectis_abc123..." \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://app.example.com/hooks/vectis",
    "events": ["mail.sent", "mail.bounced", "mail.received.full"]
  }'
```

**Response (201 Created):**

```json
{
  "data": {
    "secret": "a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2",
    "webhook": {
      "id": "0192abc0-def1-7000-8000-000000000030",
      "url": "https://app.example.com/hooks/vectis",
      "events": ["mail.sent", "mail.bounced", "mail.received.full"],
      "active": true,
      "created_by": "0192abc0-def1-7000-8000-000000000050",
      "created_at": "2026-04-04T12:00:00Z"
    }
  },
  "meta": { "request_id": "...", "timestamp": "..." }
}
```

The `secret` is only returned at creation time. Store it securely -- you will need it to verify webhook signatures. `domain_id` is only present when the webhook is scoped to a domain.

**Errors:**

| Code | Status | Description |
|------|--------|-------------|
| `MISSING_FIELDS` | 400 | `url` or `events` is missing. |
| `INVALID_URL` | 400 | The URL doesn't use `https://`, or its host isn't publicly reachable. |
| `INVALID_EVENT` | 400 | Unknown event type. |
| `FORBIDDEN` | 403 | You don't have access to this domain. |
| `API_KEY_DOMAIN_SCOPE` | 403 | A restricted API key must set `domain_id` when it creates a webhook. |

## List webhooks

```
GET /api/v1/webhooks
```

Returns the registered webhooks.

```bash
curl https://mail.example.com/api/v1/webhooks \
  -H "Authorization: Bearer vectis_abc123..."
```

**Response:**

```json
{
  "data": [
    {
      "id": "0192abc0-def1-7000-8000-000000000030",
      "url": "https://app.example.com/hooks/vectis",
      "events": ["mail.sent", "mail.bounced", "mail.received.full"],
      "active": true,
      "created_by": "0192abc0-def1-7000-8000-000000000050",
      "created_at": "2026-04-04T12:00:00Z"
    }
  ],
  "meta": { "request_id": "...", "timestamp": "..." }
}
```

The `secret` is never returned in list responses.

## Delete webhook

```
DELETE /api/v1/webhooks/{id}
```

Removes a webhook registration.

```bash
curl -X DELETE https://mail.example.com/api/v1/webhooks/0192abc0-... \
  -H "Authorization: Bearer vectis_abc123..."
```

## Event types

| Event | Description |
|-------|-------------|
| `mail.sent` | Your server accepted a message for delivery (outbound). |
| `mail.delivered` | The receiving server accepted the message, for one recipient. |
| `mail.bounced` | The message was permanently refused, for one recipient. Temporary failures don't send an event: the server keeps trying for 5 days. |
| `mail.failed` | The server gave up on the message after 5 days, for one recipient (since v0.1.70). |
| `mail.complained` | A recipient's mail provider sent a complaint report (feedback loop) about one of your messages. |
| `mail.received` | An inbound message arrived for one of your addresses (metadata only). |
| `mail.received.full` | The same, with the full parsed body and attachments. |
| `*` | Subscribe to all event types (wildcard). |

The first five events are for messages sent with the [Sending API](/api/sending/). Mail sent from webmail or a mail app doesn't send events.

An inbound message to several of your addresses sends one event for each of them. A message that the spam filter marks as spam goes to the Junk folder and sends no event. To get `mail.received` and `mail.received.full` for those messages too, set `inbound_notify_skip_spam: false` under `postfix` in `config.yaml` and run `vectis config apply`.

You can also subscribe to `mail.spam`, but the server doesn't send it at the moment.

## Webhook payload format

Each webhook delivery is an HTTP POST with a JSON body:

```json
{
  "id": "...",
  "event": "mail.sent",
  "timestamp": "2026-04-04T12:00:00Z",
  "data": { ... }
}
```

`id` is the message ID of the email the event is about, so several events can have the same `id`.

### mail.sent payload

```json
{
  "id": "5f2c8a1be04d4c7f9a36d1e07b52c493.1775304000123456789@mail.example.com",
  "event": "mail.sent",
  "timestamp": "2026-04-04T12:00:00Z",
  "data": {
    "message_id": "5f2c8a1be04d4c7f9a36d1e07b52c493.1775304000123456789@mail.example.com",
    "from": "alice@example.com",
    "to": ["bob@recipient.com"],
    "subject": "Project update",
    "domain": "example.com"
  }
}
```

Messages sent as part of a batch also have `"batch": true`.

### mail.delivered, mail.bounced, and mail.failed payload

```json
{
  "id": "5f2c8a1be04d4c7f9a36d1e07b52c493.1775304000123456789@mail.example.com",
  "event": "mail.delivered",
  "timestamp": "2026-04-04T12:00:02Z",
  "data": {
    "message_id": "5f2c8a1be04d4c7f9a36d1e07b52c493.1775304000123456789@mail.example.com",
    "queue_id": "4XyZ1a2B3cz9rN",
    "recipient": "bob@recipient.com",
    "relay": "mx.recipient.com[198.51.100.20]:25",
    "dsn": "2.0.0",
    "delay": 1.8,
    "response": "250 2.0.0 OK",
    "status": "sent"
  }
}
```

`delay` is the time in seconds since your server accepted the message, and `response` is the answer of the receiving server. In a `mail.bounced` event, `status` is `bounced`, and `dsn` and `response` give the reason, for example `5.1.1`. In a `mail.failed` event, `status` is `expired`, and `dsn` and `response` are from the last attempt.

`recipient` is the address you sent the message to. If that address is an alias on your server, the event doesn't show where it leads: `relay` is empty, and so is `response` for `mail.delivered`. An alias that leads to several addresses sends each kind of event once, not once for each address.

### mail.complained payload

```json
{
  "id": "20260405081500.fbl123@recipient.com",
  "event": "mail.complained",
  "timestamp": "2026-04-05T08:15:00Z",
  "data": {
    "feedback_type": "abuse",
    "complaint_type": "abuse",
    "original_mail_from": "alice@example.com",
    "original_rcpt_to": "bob@recipient.com",
    "original_message_id": "5f2c8a1be04d4c7f9a36d1e07b52c493.1775304000123456789@mail.example.com",
    "reported_domain": "example.com",
    "source_ip": "203.0.113.10",
    "reporting_mta": "mx.recipient.com",
    "user_agent": "ExampleFeedback/1.0",
    "arrival_date": "Sat, 04 Apr 2026 12:00:02 +0000"
  }
}
```

Here, `id` is the message ID of the complaint report; your message is in `original_message_id`. `complaint_type` is `abuse`, `fraud`, `virus`, or `other`. Fields that the report doesn't contain are empty.

### mail.received payload

```json
{
  "id": "20260404120500.xyz789@sender.com",
  "event": "mail.received",
  "timestamp": "2026-04-04T12:05:00Z",
  "data": {
    "message_id": "20260404120500.xyz789@sender.com",
    "from": "External User <external@sender.com>",
    "to": "alice@example.com",
    "domain": "example.com",
    "subject": "Re: Project update",
    "size": 4521,
    "queue_id": "ABC123DEF"
  }
}
```

`from` and `subject` are the headers as received, which can include encoded text such as `=?UTF-8?B?...?=`. The `mail.received.full` event has them decoded.

### mail.received.full payload

This event includes the full parsed email body, headers, attachments, and SMTP envelope. It is designed for inbound routing integrations (e.g. support ticket creation, CRM ingestion).

```json
{
  "id": "20260404120500.xyz789@sender.com",
  "event": "mail.received.full",
  "timestamp": "2026-04-04T12:05:00Z",
  "data": {
    "message_id": "20260404120500.xyz789@sender.com",
    "from": { "name": "External User", "email": "external@sender.com" },
    "to": [
      { "name": "Alice Johnson", "email": "alice@example.com" }
    ],
    "cc": [],
    "reply_to": { "name": "", "email": "external@sender.com" },
    "subject": "Re: Project update",
    "body_text": "Hi Alice,\n\nThanks for the update. Here are my notes...\n\nBest,\nExternal User",
    "body_html": "<p>Hi Alice,</p><p>Thanks for the update. Here are my notes...</p>",
    "attachments": [
      {
        "filename": "notes.pdf",
        "content_type": "application/pdf",
        "size": 28450,
        "content_base64": "JVBERi0xLjQK..."
      }
    ],
    "headers": {
      "Date": "Sat, 04 Apr 2026 12:05:00 +0000",
      "MIME-Version": "1.0",
      "Content-Type": "multipart/mixed; boundary=\"---abc123\"",
      "X-Spamd-Result": "default: False [1.20 / 15.00]; ..."
    },
    "envelope": {
      "mail_from": "external@sender.com",
      "rcpt_to": ["alice@example.com"]
    },
    "domain": "example.com",
    "size": 40210,
    "spam_score": 0,
    "spam_action": "no action",
    "queue_id": "ABC123DEF",
    "raw_mime_b64": "UmVjZWl2ZWQ6IGZyb20g..."
  }
}
```

- `reply_to` is only present when the message has a `Reply-To` header.
- `headers` contains a selection: `Date`, `Reply-To`, `In-Reply-To`, `References`, `X-Mailer`, `User-Agent`, `List-Unsubscribe`, `X-Spamd-Result`, `DKIM-Signature`, `Authentication-Results`, `Content-Type`, and `MIME-Version`, as far as the message has them. For any other header, read the original message.
- `raw_mime_b64` is the complete original message, base64-encoded.
- `spam_score` and `spam_action` aren't filled in with the spam filter's result at the moment. The real spam score is in the `X-Spamd-Result` header.

The `envelope` field contains the SMTP-level sender and recipient addresses, which may differ from the `from` and `to` header addresses (e.g. when mail is forwarded or sent via a mailing list).

## Signature verification

Every webhook delivery includes an `X-Vectis-Signature` header containing an HMAC-SHA256 signature of the request body, signed with the webhook's `secret`. The `X-Vectis-Delivery` header is the ID of the delivery. It stays the same when a delivery is retried, so you can use it to ignore duplicates.

To verify a delivery:

1. Read the raw request body.
2. Compute `HMAC-SHA256(secret, raw_body)`.
3. Compare the hex-encoded result to the `X-Vectis-Signature` header value.

**Verification example (Node.js):**

```javascript
const crypto = require('crypto');

function verifyWebhook(secret, body, signature) {
  const expected = crypto
    .createHmac('sha256', secret)
    .update(body, 'utf8')
    .digest();
  const received = Buffer.from(signature || '', 'hex');
  // timingSafeEqual throws an error if the lengths differ
  return received.length === expected.length &&
    crypto.timingSafeEqual(received, expected);
}

// In your handler:
app.post('/hooks/vectis', (req, res) => {
  const signature = req.headers['x-vectis-signature'];
  const rawBody = req.rawBody; // ensure raw body is available

  if (!verifyWebhook(WEBHOOK_SECRET, rawBody, signature)) {
    return res.status(401).send('Invalid signature');
  }

  const event = req.body;
  console.log(`Received ${event.event} for message ${event.id}`);
  res.status(200).send('OK');
});
```

**Verification example (Python):**

```python
import hmac
import hashlib

def verify_webhook(secret: str, body: bytes, signature: str) -> bool:
    expected = hmac.new(
        secret.encode(), body, hashlib.sha256
    ).hexdigest()
    return hmac.compare_digest(expected, signature)
```

**Verification example (Go):**

```go
func verifyWebhook(secret string, body []byte, signature string) bool {
    mac := hmac.New(sha256.New, []byte(secret))
    mac.Write(body)
    expected := hex.EncodeToString(mac.Sum(nil))
    return hmac.Equal([]byte(expected), []byte(signature))
}
```

Always use constant-time comparison to prevent timing attacks.

## Retry policy

If your endpoint returns a non-2xx status code or doesn't answer within 10 seconds, Vectis tries again:

| Attempt | When |
|---------|------|
| 1st | Immediately |
| 2nd | About 1 minute after the first failure |
| 3rd | About 2 minutes after the second failure |
| 4th | About 4 minutes after the third failure |
| 5th | About 8 minutes after the fourth failure |

After 5 failed attempts, the delivery is abandoned. If your endpoint was down for longer, use the [Messages API](/api/messages/) to look up what you missed.

Your endpoint should return a 2xx status as quickly as possible. Process webhook payloads asynchronously if your handling logic is slow.

## Domain scoping

Webhooks can be scoped to a specific domain by setting `domain_id` in the creation request. A scoped webhook only receives events for that domain. A global webhook (no `domain_id`) receives events for all domains.

## Related

- [Sending Email](/api/sending/) -- triggers `mail.sent` events
- [Messages & Storage API](/api/messages/) -- query message history
- [Analytics API](/api/analytics/) -- aggregate event statistics
