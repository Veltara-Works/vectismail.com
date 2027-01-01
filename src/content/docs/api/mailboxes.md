---
title: "Mailboxes API"
description: "Create, list, update, and delete mailboxes via the Vectis Mail REST API — manage quotas, passwords, and display names with full request/response examples."
---

Mailboxes represent individual email accounts within a domain. Each mailbox has a local part (the part before `@`), a password hashed with Argon2id, a quota, and a Maildir on disk. Postfix and Dovecot pick up new mailboxes immediately via SQL lookups -- no service reload is needed.

All endpoints require authentication. `domain_admin` users are scoped to their assigned domains.

## List mailboxes

```
GET /api/v1/mailboxes
```

Returns a paginated list of mailboxes.

**Query parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `domain_id` | string (UUID) | Yes | The domain whose mailboxes to list. |
| `cursor` | string | No | Pagination cursor. |
| `limit` | integer | No | Items per page (default 50, max 200). |

**Example:**

```bash
curl "https://mail.example.com/api/v1/mailboxes?domain_id=0192abc0-..." \
  -H "Authorization: Bearer vectis_abc123..."
```

**Response:**

```json
{
  "data": [
    {
      "id": "0192abc0-def1-7000-8000-000000000011",
      "domain_id": "0192abc0-def1-7000-8000-000000000001",
      "local_part": "bob",
      "display_name": "Bob Smith",
      "quota_mb": 1024,
      "active": true,
      "created_at": "2026-03-21T09:15:00Z",
      "updated_at": "2026-03-21T09:15:00Z",
      "send_suspended": true,
      "send_suspended_reason": "mailbox sending suspended: 501 recipients this hour (limit: 500)"
    },
    {
      "id": "0192abc0-def1-7000-8000-000000000010",
      "domain_id": "0192abc0-def1-7000-8000-000000000001",
      "local_part": "alice",
      "display_name": "Alice Johnson",
      "quota_mb": 2048,
      "active": true,
      "created_at": "2026-03-20T14:30:00Z",
      "updated_at": "2026-03-20T14:30:00Z",
      "send_suspended": false
    }
  ],
  "meta": {
    "request_id": "...",
    "timestamp": "...",
    "pagination": { "has_more": false }
  }
}
```

A mailbox with `send_suspended` can't send, but still receives mail. See [Sending limits](/api/sending/#sending-limits).

## Create mailbox

```
POST /api/v1/mailboxes
```

Creates a new mailbox. The password is hashed with Argon2id before storage. A Maildir directory structure is created on disk at `/var/vectis/mail/<domain>/<local_part>/Maildir/{cur,new,tmp}`.

**Request body:**

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `domain_id` | string (UUID) | Yes | -- | ID of the parent domain. |
| `local_part` | string | Yes | -- | Local part of the email address (before `@`). |
| `password` | string | Yes | -- | Plaintext password, 8 to 128 characters (hashed server-side with Argon2id). |
| `display_name` | string | No | _(none)_ | Full name of the mailbox owner. |
| `quota_mb` | integer | No | `1024` | Mailbox quota in megabytes. |
| `existing_mail` | string | No | _(none)_ | What to do with mail and filter rules that an earlier mailbox with this address left on the server: `delete` them, or `keep` them for the new mailbox. Use `delete` if the address goes to somebody else. From v0.1.75. |

A new mailbox is always active. To deactivate it, [update it](#update-mailbox).

**Example:**

```bash
curl -X POST https://mail.example.com/api/v1/mailboxes \
  -H "Authorization: Bearer vectis_abc123..." \
  -H "Content-Type: application/json" \
  -d '{
    "domain_id": "0192abc0-def1-7000-8000-000000000001",
    "local_part": "alice",
    "password": "a-strong-passphrase",
    "display_name": "Alice Johnson",
    "quota_mb": 2048
  }'
```

**Response (201 Created):**

```json
{
  "data": {
    "id": "0192abc0-def1-7000-8000-000000000010",
    "domain_id": "0192abc0-def1-7000-8000-000000000001",
    "local_part": "alice",
    "display_name": "Alice Johnson",
    "quota_mb": 2048,
    "active": true,
    "created_at": "2026-04-04T12:00:00Z",
    "updated_at": "2026-04-04T12:00:00Z",
    "send_suspended": false
  },
  "meta": { "request_id": "...", "timestamp": "..." }
}
```

**Validation rules:**

- The domain must exist and be active.
- `local_part` must be unique within the domain and at most 64 characters long. It can contain the letters `a`&ndash;`z` and `A`&ndash;`Z`, digits, and the characters ``. ! # $ % & ' * + = ? ^ _ ` { | } ~ -``. Everything else is refused, including spaces, `/`, `@`, and accented letters.
- From v0.1.74, `local_part` is stored in lower case: `Alice` becomes `alice`. Mail to `Alice@example.com` arrives in the same mailbox.
- From v0.1.74, no active alias may take all the mail of the new address. Delete such an alias first, or add the mailbox's address to its destinations.
- If the domain has `max_mailboxes` set, creation fails once that limit is reached. Starter includes up to 25 mailboxes per domain.

**Errors:**

| Code | Status | Description |
|------|--------|-------------|
| `MISSING_FIELDS` | 400 | Required fields missing. |
| `INVALID_LOCAL_PART` | 400 | `local_part` is too long or contains characters that aren't allowed. |
| `WEAK_PASSWORD` | 400 | The password is shorter than 8 or longer than 128 characters. |
| `DOMAIN_NOT_FOUND` | 400 | Domain ID does not exist. |
| `DOMAIN_INACTIVE` | 400 | Domain is deactivated. |
| `FORBIDDEN` | 403 | You don't have access to this domain. |
| `MAILBOX_LIMIT_REACHED` | 403 | The domain's `max_mailboxes` is reached (Pro and Enterprise). |
| `LIMIT_EXCEEDED` | 403 | The mailbox limit is reached on Starter: 25, or the domain's `max_mailboxes` if that is lower. |
| `MAILBOX_EXISTS` | 409 | Mailbox already exists for this local_part and domain. |
| `ALIAS_EXISTS` | 409 | An alias with this address would take all the mail of the mailbox (from v0.1.74). |
| `OLD_MAIL_EXISTS` | 409 | An earlier mailbox with this address left mail or filter rules. Send the request again with `existing_mail` (from v0.1.75). |
| `INVALID_EXISTING_MAIL` | 400 | `existing_mail` is neither `delete` nor `keep`. |

## Get mailbox

```
GET /api/v1/mailboxes/{id}
```

Returns a single mailbox, with the same fields as in the list.

```bash
curl https://mail.example.com/api/v1/mailboxes/0192abc0-def1-7000-8000-000000000010 \
  -H "Authorization: Bearer vectis_abc123..."
```

## Update mailbox

```
PATCH /api/v1/mailboxes/{id}
```

Updates mailbox settings. Only include the fields you want to change.

**Request body (all fields optional):**

| Field | Type | Description |
|-------|------|-------------|
| `password` | string | New password, 8 to 128 characters (hashed server-side with Argon2id). A shorter or longer one is refused with `WEAK_PASSWORD` (400). |
| `display_name` | string | Updated display name. |
| `quota_mb` | integer | New quota in megabytes. |
| `active` | boolean | Enable or disable the mailbox. From v0.1.74, enabling is refused with `ALIAS_EXISTS` (409) while an alias would take all its mail. |

**Example -- update quota and display name:**

```bash
curl -X PATCH https://mail.example.com/api/v1/mailboxes/0192abc0-... \
  -H "Authorization: Bearer vectis_abc123..." \
  -H "Content-Type: application/json" \
  -d '{"quota_mb": 4096, "display_name": "Alice M. Johnson"}'
```

**Example -- change password:**

```bash
curl -X PATCH https://mail.example.com/api/v1/mailboxes/0192abc0-... \
  -H "Authorization: Bearer vectis_abc123..." \
  -H "Content-Type: application/json" \
  -d '{"password": "new-strong-passphrase"}'
```

## Delete mailbox

```
DELETE /api/v1/mailboxes/{id}
```

Deletes a mailbox **with all its mail and filter rules**. This can't be undone. Requires the `X-Confirm-Delete: true` header to prevent accidental deletion.

There is no `archive` option, although an earlier version of this page described one. Up to v0.1.69, the server ignores it and deletes the mail. Newer versions refuse such a request (`ARCHIVE_NOT_SUPPORTED`) and delete nothing. To keep the mail, save a copy first: download it with an IMAP client, or run [`vectis backup create`](/cli/commands/#vectis-backup-create) on the server.

**Example:**

```bash
curl -X DELETE https://mail.example.com/api/v1/mailboxes/0192abc0-... \
  -H "Authorization: Bearer vectis_abc123..." \
  -H "X-Confirm-Delete: true"
```

**Response:**

```json
{
  "data": {
    "message": "Mailbox deleted"
  }
}
```

Without the confirmation header, the API returns:

```json
{
  "error": {
    "code": "CONFIRMATION_REQUIRED",
    "message": "Set X-Confirm-Delete: true header to confirm deletion"
  }
}
```

## Password hashing

Passwords are hashed server-side using Argon2id with the following parameters:

| Parameter | Value |
|-----------|-------|
| Memory | 65,536 KB (64 MB) |
| Iterations | 3 |
| Parallelism | 4 |
| Format | PHC string (`$argon2id$v=19$m=65536,t=3,p=4$salt$hash`) |

Passwords are never stored in plaintext or returned in API responses.

## Related

- [Domains API](/api/domains/) -- manage the parent domains
- [Aliases API](/api/aliases/) -- forward mail to or from mailboxes
- [Sending Email](/api/sending/) -- send mail from a mailbox via the API
- [CLI mailbox commands](/cli/commands/#mailbox-management) -- manage mailboxes from the command line
