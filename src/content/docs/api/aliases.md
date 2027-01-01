---
title: "Aliases API"
description: "Create, list, update, and delete email aliases and catch-all addresses via the Vectis Mail REST API — full request, response, and error reference."
---

Aliases forward incoming mail to one or more destination addresses. They take effect immediately via Postfix SQL lookups -- no service reload is needed.

All endpoints require authentication. `domain_admin` users are scoped to their assigned domains.

## List aliases

```
GET /api/v1/aliases
```

Returns a paginated list of aliases.

**Query parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `domain_id` | string (UUID) | Yes | The domain whose aliases to list. |
| `cursor` | string | No | Pagination cursor. |
| `limit` | integer | No | Items per page (default 50, max 200). |

**Example:**

```bash
curl "https://mail.example.com/api/v1/aliases?domain_id=0192abc0-..." \
  -H "Authorization: Bearer vectis_abc123..."
```

**Response:**

```json
{
  "data": [
    {
      "id": "0192abc0-def1-7000-8000-000000000021",
      "domain_id": "0192abc0-def1-7000-8000-000000000001",
      "source_local_part": "",
      "destination": "catchall@example.com",
      "active": true,
      "created_at": "2026-03-22T11:05:00Z",
      "updated_at": "2026-03-22T11:05:00Z"
    },
    {
      "id": "0192abc0-def1-7000-8000-000000000020",
      "domain_id": "0192abc0-def1-7000-8000-000000000001",
      "source_local_part": "info",
      "destination": "alice@example.com",
      "active": true,
      "created_at": "2026-03-22T11:00:00Z",
      "updated_at": "2026-03-22T11:00:00Z"
    }
  ],
  "meta": {
    "request_id": "...",
    "timestamp": "...",
    "pagination": { "has_more": false }
  }
}
```

## Create alias

```
POST /api/v1/aliases
```

Creates a new alias.

**Request body:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `domain_id` | string (UUID) | Yes | ID of the domain this alias belongs to. |
| `source_local_part` | string | Yes | Local part to match. Use empty string `""` for catch-all. Always send this field: the server doesn't refuse a request without it, but creates a catch-all. |
| `destination` | string | Yes | Destination email address(es). Comma-separated for multiple, up to 100. |

A new alias is always active. To deactivate it, [update it](#update-alias).

**Example -- standard alias:**

```bash
curl -X POST https://mail.example.com/api/v1/aliases \
  -H "Authorization: Bearer vectis_abc123..." \
  -H "Content-Type: application/json" \
  -d '{
    "domain_id": "0192abc0-def1-7000-8000-000000000001",
    "source_local_part": "info",
    "destination": "alice@example.com"
  }'
```

This creates `info@example.com` which forwards to `alice@example.com`.

**Example -- multiple destinations:**

```bash
curl -X POST https://mail.example.com/api/v1/aliases \
  -H "Authorization: Bearer vectis_abc123..." \
  -H "Content-Type: application/json" \
  -d '{
    "domain_id": "0192abc0-def1-7000-8000-000000000001",
    "source_local_part": "support",
    "destination": "alice@example.com,bob@example.com"
  }'
```

**Example -- catch-all alias:**

```bash
curl -X POST https://mail.example.com/api/v1/aliases \
  -H "Authorization: Bearer vectis_abc123..." \
  -H "Content-Type: application/json" \
  -d '{
    "domain_id": "0192abc0-def1-7000-8000-000000000001",
    "source_local_part": "",
    "destination": "catchall@example.com"
  }'
```

Set `source_local_part` to an empty string `""` to create a catch-all alias.

**Response (201 Created):**

```json
{
  "data": {
    "id": "0192abc0-def1-7000-8000-000000000020",
    "domain_id": "0192abc0-def1-7000-8000-000000000001",
    "source_local_part": "info",
    "destination": "alice@example.com",
    "active": true,
    "created_at": "2026-04-04T12:00:00Z",
    "updated_at": "2026-04-04T12:00:00Z"
  },
  "meta": { "request_id": "...", "timestamp": "..." }
}
```

**Validation rules:**

- The domain must exist.
- `source_local_part` must be unique within the domain (only one alias per source address). From v0.1.74, it is stored in lower case.
- From v0.1.74, an alias can't take all the mail of an active mailbox with the same address. To forward a copy and keep the mail, add the mailbox's own address to `destination`. To forward without a copy, use a filter rule of the mailbox, or switch the mailbox off.
- Aliases cannot chain -- a destination can't itself be an alias on this server. This is checked when you create an alias, not when you update it.
- `destination` can be a local mailbox address or an external address (or a mix).

**Errors:**

| Code | Status | Description |
|------|--------|-------------|
| `MISSING_FIELDS` | 400 | `domain_id` or `destination` is missing. |
| `DOMAIN_NOT_FOUND` | 400 | Domain ID does not exist. |
| `ALIAS_CHAINING` | 400 | A destination is itself an alias. |
| `TOO_MANY_DESTINATIONS` | 400 | More than 100 destinations. |
| `DESTINATION_TOO_LONG` | 400 | `destination` is longer than 4,000 characters. |
| `FORBIDDEN` | 403 | You don't have access to this domain. |
| `ALIAS_EXISTS` | 409 | An alias with this source_local_part already exists on the domain. |
| `MAILBOX_EXISTS` | 409 | An active mailbox has this address, and the alias would take all its mail (from v0.1.74). |

## Get alias

```
GET /api/v1/aliases/{id}
```

Returns details for a single alias.

```bash
curl https://mail.example.com/api/v1/aliases/0192abc0-def1-7000-8000-000000000020 \
  -H "Authorization: Bearer vectis_abc123..."
```

## Update alias

```
PATCH /api/v1/aliases/{id}
```

Updates an alias. Only include the fields you want to change.

**Request body (all fields optional):**

| Field | Type | Description |
|-------|------|-------------|
| `destination` | string | New destination address(es). They replace the whole list, so include the ones you want to keep. |
| `active` | boolean | Enable or disable the alias. |

**Example:**

```bash
curl -X PATCH https://mail.example.com/api/v1/aliases/0192abc0-... \
  -H "Authorization: Bearer vectis_abc123..." \
  -H "Content-Type: application/json" \
  -d '{"destination": "alice@example.com,carol@example.com", "active": true}'
```

From v0.1.74, a change after which the alias would take all the mail of an active mailbox with the same address is refused with `MAILBOX_EXISTS` (409). An alias that already does so keeps working and can still be edited.

## Delete alias

```
DELETE /api/v1/aliases/{id}
```

Deletes an alias. The change takes effect immediately.

```bash
curl -X DELETE https://mail.example.com/api/v1/aliases/0192abc0-... \
  -H "Authorization: Bearer vectis_abc123..."
```

**Response:**

```json
{
  "data": { "message": "Alias deleted" },
  "meta": { "request_id": "...", "timestamp": "..." }
}
```

## Catch-all behaviour

When `source_local_part` is an empty string, the alias acts as a catch-all for the domain: it receives mail for addresses that don't exist. Without a catch-all, that mail is rejected (no such user).

Mail for active mailboxes and aliases isn't affected. Up to v0.1.69, a catch-all also receives the mail for the domain's existing mailboxes, so on those versions, only use one on a domain without other mailboxes.

Only one catch-all alias can exist per domain (enforced by the unique constraint on `domain_id` + `source_local_part`).

## Destination formats

The `destination` field accepts several formats:

| Format | Example | Description |
|--------|---------|-------------|
| Local address | `alice@example.com` | Deliver to a local mailbox. |
| External address | `forward@gmail.com` | Forward to an external address. |
| Multiple addresses | `alice@example.com,bob@other.com` | Comma-separated list, up to 100 addresses. |

## Related

- [Domains API](/api/domains/) -- manage the parent domains
- [Mailboxes API](/api/mailboxes/) -- manage the destination mailboxes
