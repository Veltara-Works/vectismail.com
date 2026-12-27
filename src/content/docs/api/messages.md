---
title: "Messages & Storage API"
description: "Query message history via the Vectis Mail REST API: filter, search, and page through email sent with the API and email received by your server."
---

The Messages API provides access to metadata for email sent via the [Sending API](/api/sending/) and email received by your server. Email sent from webmail or a mail app isn't recorded, and neither is received email that the spam filter marks as spam (see [How messages are stored](#how-messages-are-stored)).

All endpoints require authentication. `domain_admin` users can only access domains assigned to them.

## List messages

```
GET /api/v1/messages
```

Returns a paginated, filterable list of message metadata.

**Query parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `domain_id` | string (UUID) | For a `domain_admin` or a restricted API key | Filter by domain. |
| `direction` | string | No | `inbound` or `outbound`. |
| `status` | string | No | Message status (see table below). |
| `search` | string | No | Search for words in the subject and sender. |
| `sender` | string | No | Only messages with exactly this `sender`. |
| `cursor` | string | No | Pagination cursor. |
| `limit` | integer | No | Items per page (default 50, max 200). |

**Status values:**

| Status | Description |
|--------|-------------|
| `sent` | Outbound message accepted by your server, not yet delivered. |
| `queued` | Outbound message that couldn't be delivered yet. The server keeps trying for 5 days. If it gives up after that, the status stays `queued` at the moment. |
| `delivered` | Outbound message accepted by the receiving server, or inbound message delivered to the mailbox. |
| `bounced` | Outbound message permanently refused by the receiving server. |

A message to several recipients has one status: the latest result for any of them. Use [webhooks](/api/webhooks/) for the result per recipient. A message to an address on your own server can stay `sent` at the moment, although it was delivered.

**Example -- list recent outbound messages:**

```bash
curl "https://mail.example.com/api/v1/messages?domain_id=0192abc0-...&direction=outbound&limit=20" \
  -H "Authorization: Bearer vectis_abc123..."
```

**Example -- search by subject:**

```bash
curl "https://mail.example.com/api/v1/messages?domain_id=0192abc0-...&search=invoice" \
  -H "Authorization: Bearer vectis_abc123..."
```

**Response:**

```json
{
  "data": [
    {
      "id": "0192abc0-def1-7000-8000-000000000041",
      "domain_id": "0192abc0-def1-7000-8000-000000000001",
      "message_id": "20260404120500.xyz789@sender.com",
      "direction": "inbound",
      "sender": "External User <external@sender.com>",
      "recipients": ["alice@example.com"],
      "subject": "Re: Invoice #2026-04-001",
      "size_bytes": 4521,
      "status": "delivered",
      "spam_action": "no action",
      "queue_id": "ABC123DEF",
      "created_at": "2026-04-04T12:05:00Z"
    },
    {
      "id": "0192abc0-def1-7000-8000-000000000040",
      "domain_id": "0192abc0-def1-7000-8000-000000000001",
      "message_id": "5f2c8a1be04d4c7f9a36d1e07b52c493.1775304000123456789@mail.example.com",
      "direction": "outbound",
      "sender": "alice@example.com",
      "recipients": ["bob@recipient.com"],
      "subject": "Invoice #2026-04-001",
      "size_bytes": 0,
      "status": "delivered",
      "created_at": "2026-04-04T12:00:00Z"
    }
  ],
  "meta": {
    "request_id": "...",
    "timestamp": "...",
    "pagination": {
      "next_cursor": "MjAyNi0wNC0wNFQxMjowMDowMFo=",
      "has_more": true
    }
  }
}
```

## Get a single message

```
GET /api/v1/messages/{id}
```

Returns the metadata of a single message. `{id}` is the `id` from the list, not the `message_id`.

```bash
curl https://mail.example.com/api/v1/messages/0192abc0-def1-7000-8000-000000000040 \
  -H "Authorization: Bearer vectis_abc123..."
```

**Response:**

```json
{
  "data": {
    "id": "0192abc0-def1-7000-8000-000000000040",
    "domain_id": "0192abc0-def1-7000-8000-000000000001",
    "message_id": "5f2c8a1be04d4c7f9a36d1e07b52c493.1775304000123456789@mail.example.com",
    "direction": "outbound",
    "sender": "alice@example.com",
    "recipients": ["bob@recipient.com"],
    "subject": "Invoice #2026-04-001",
    "size_bytes": 0,
    "status": "delivered",
    "created_at": "2026-04-04T12:00:00Z"
  },
  "meta": { "request_id": "...", "timestamp": "..." }
}
```

**Errors:**

| Code | Status | Description |
|------|--------|-------------|
| `NOT_FOUND` | 404 | Message does not exist. |
| `FORBIDDEN` | 403 | No access to the message's domain. |
| `DOMAIN_REQUIRED` | 400 | When listing messages, a `domain_admin` or a restricted API key must specify `domain_id`. |

## Full-text search

The `search` parameter looks for words in the `subject` and `sender` fields. Upper and lower case don't matter, and English word forms are matched too (`invoice` finds `invoices`). All words have to occur. Parts of words don't match: `invo` finds nothing. An email address counts as one word, so search for `alice@example.com`, not for `alice`.

```bash
# Find messages about invoices
curl "https://mail.example.com/api/v1/messages?search=invoice" \
  -H "Authorization: Bearer vectis_abc123..."

# Find messages you sent from a specific address
curl "https://mail.example.com/api/v1/messages?sender=alice@example.com" \
  -H "Authorization: Bearer vectis_abc123..."

# Combine filters
curl "https://mail.example.com/api/v1/messages?domain_id=0192abc0-...&direction=inbound&search=invoice&limit=10" \
  -H "Authorization: Bearer vectis_abc123..."
```

## Message fields

| Field | Type | Description |
|-------|------|-------------|
| `id` | string (UUID) | Vectis internal ID. |
| `domain_id` | string (UUID) | Domain the message belongs to. |
| `message_id` | string | RFC 5322 Message-ID header value. |
| `direction` | string | `inbound` or `outbound`. |
| `sender` | string | Outbound: the sender's email address. Inbound: the `From` header as received, usually with the name. |
| `recipients` | array of strings | Recipient email addresses. |
| `subject` | string | Email subject line. Inbound: as received, which can include encoded text such as `=?UTF-8?B?...?=`. |
| `status` | string | Current message status. |
| `size_bytes` | integer | Message size in bytes. Always `0` for outbound messages. |
| `spam_action` | string | Inbound only. The result of the spam filter isn't filled in at the moment, so the value is `no action`. |
| `queue_id` | string | Postfix queue ID (inbound only). |
| `created_at` | string | ISO 8601 timestamp when the message was recorded. |

## How messages are stored

- **Outbound:** Metadata is stored when a message is submitted via `POST /send` or `POST /send/batch`.
- **Inbound:** Metadata is stored when Postfix accepts a message for a mailbox or alias on your server and notifies the Vectis API. A message to several of your addresses is stored once for each of them. A message that the spam filter marks as spam goes to the Junk folder without a record. To record those too, set `inbound_notify_skip_spam: false` under `postfix` in `config.yaml` and run `vectis config apply`.

The Messages API stores metadata only, not message body content. The actual email content lives in the Dovecot Maildir storage. For full inbound message content, use the [`mail.received.full` webhook](/api/webhooks/).

## Related

- [Sending Email](/api/sending/) -- creates outbound message records
- [Webhooks](/api/webhooks/) -- real-time notification of message events
- [Analytics API](/api/analytics/) -- aggregate message statistics
