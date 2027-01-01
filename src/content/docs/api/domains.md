---
title: "Domains API"
description: "Create, list, update, and delete mail domains via the Vectis Mail REST API — manage DKIM keys, verify ownership, and run deliverability checks from code."
---

Domains are the core organisational unit in Vectis. Each domain is stored in Postgres and picked up by Postfix and Dovecot via live SQL lookups -- no service reload is needed when you add or modify a domain.

All endpoints require authentication. Domain mutations (POST, PATCH, DELETE) require the `admin` or `super_admin` role. Read endpoints are accessible to all roles, with `domain_admin` users scoped to their assigned domains.

## List domains

```
GET /api/v1/domains
```

Returns a paginated list of domains.

**Query parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `active` | boolean | Filter by active status. |
| `cursor` | string | Pagination cursor. |
| `limit` | integer | Items per page (default 50, max 200). |

A `domain_admin`, or an API key restricted to specific domains, always gets all of its domains at once; the parameters have no effect.

**Example:**

```bash
curl "https://mail.example.com/api/v1/domains?active=true&limit=10" \
  -H "Authorization: Bearer vectis_abc123..."
```

**Response:**

```json
{
  "data": [
    {
      "id": "0192abc0-def1-7000-8000-000000000001",
      "name": "example.com",
      "active": true,
      "dkim_enabled": true,
      "dkim_selector": "202603",
      "dkim_key_path": "/var/vectis/dkim/example.com/202603.key",
      "max_mailboxes": 50,
      "verification_status": "verified",
      "verification_token": "vectis-verify=3f9a...",
      "created_at": "2026-03-15T10:00:00Z",
      "updated_at": "2026-03-15T10:00:00Z"
    }
  ],
  "meta": {
    "request_id": "...",
    "timestamp": "2026-04-04T12:00:00Z",
    "pagination": {
      "has_more": false
    }
  }
}
```

`max_mailboxes`, the [spam overrides](#create-domain), and `strip_submission_headers` are only present when they are set.

## Create domain

```
POST /api/v1/domains
```

Creates a new domain. Automatically generates a DKIM key pair and configures Rspamd for DKIM signing.

**Request body:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | string | Yes | Fully qualified domain name (e.g. `example.com`). |
| `max_mailboxes` | integer | No | Maximum mailboxes for this domain. Omit for no limit. On Starter, the limit is never higher than 25 per domain. |
| `spam_threshold` | number | No | **Pro.** Per-domain spam score: mail at or above it is marked as spam and filed to Junk. 0.1&ndash;999.9, one decimal place. Omit to use the system default (`rspamd.spam_threshold` in `config.yaml`). |
| `reject_threshold` | number | No | **Pro.** Per-domain reject score: mail at or above it is rejected at SMTP. 0.1&ndash;999.9. Omit to use the system default. |
| `greylist_enabled` | boolean | No | **Pro.** Turn greylisting on or off for this domain. Omit to follow the system setting. |

Up to v0.1.69, a domain created on Starter is saved with `max_mailboxes: 25`, and keeps that limit after an upgrade until you raise it with [`PATCH`](#update-domain).

The three per-domain spam overrides need a Pro license (the `advanced_spam` feature). When a domain has no override, the field is omitted from responses and the system-wide value applies.

**Example:**

```bash
curl -X POST https://mail.example.com/api/v1/domains \
  -H "Authorization: Bearer vectis_abc123..." \
  -H "Content-Type: application/json" \
  -d '{"name": "example.com"}'
```

**Response (201 Created):**

```json
{
  "data": {
    "domain": {
      "id": "0192abc0-def1-7000-8000-000000000001",
      "name": "example.com",
      "active": true,
      "dkim_enabled": true,
      "dkim_selector": "202604",
      "dkim_key_path": "/var/vectis/dkim/example.com/202604.key",
      "verification_status": "pending",
      "verification_token": "vectis-verify=3f9a...",
      "created_at": "2026-04-04T12:00:00Z",
      "updated_at": "2026-04-04T12:00:00Z"
    },
    "dkim": {
      "dns_name": "202604._domainkey.example.com",
      "dns_value": "v=DKIM1; k=rsa; p=MIIBIjANBgkqh...",
      "selector": "202604",
      "key_path": "/var/vectis/dkim/example.com/202604.key"
    },
    "dns": {
      "spf": "v=spf1 mx a -all",
      "dmarc": "v=DMARC1; p=quarantine; rua=mailto:dmarc@example.com; fo=1"
    }
  },
  "meta": { "request_id": "...", "timestamp": "..." }
}
```

`dkim` and `dns` contain the TXT records to publish: the DKIM record under `dns_name`, SPF on the domain itself, and DMARC on `_dmarc.<domain>`. From v0.1.74, [Get DNS records](#get-dns-records) returns the complete list, including MX.

**What happens on creation:**

1. Domain name is validated and inserted into Postgres.
2. An RSA-2048 DKIM key pair is generated with a date-based selector.
3. The private key is stored at `/var/vectis/dkim/<domain>/`.
4. Rspamd is reloaded to pick up the DKIM signing configuration.
5. Postfix and Dovecot pick up the new domain immediately via SQL lookups.

**Errors:**

| Code | Status | Description |
|------|--------|-------------|
| `MISSING_FIELDS` | 400 | `name` is required. |
| `INVALID_DOMAIN` | 400 | `name` isn't a valid domain name. |
| `DOMAIN_EXISTS` | 409 | Domain already registered. |
| `LIMIT_EXCEEDED` | 403 | Starter includes 3 domains. |
| `INVALID_THRESHOLD` | 400 | A threshold is outside 0.1&ndash;999.9. |
| `FEATURE_NOT_AVAILABLE` | 403 | A per-domain spam override was set without a Pro license. |

## Get domain

```
GET /api/v1/domains/{id}
```

Returns a single domain, with the same fields as in the list.

```bash
curl https://mail.example.com/api/v1/domains/0192abc0-def1-7000-8000-000000000001 \
  -H "Authorization: Bearer vectis_abc123..."
```

## Update domain

```
PATCH /api/v1/domains/{id}
```

Updates domain settings. Only the fields you include in the request body are changed.

**Request body (all fields optional):**

| Field | Type | Description |
|-------|------|-------------|
| `active` | boolean | Enable or disable the domain. |
| `max_mailboxes` | integer | Maximum mailboxes for this domain. An existing limit can be changed but not removed: `null` has no effect. |
| `spam_threshold` | number/null | **Pro.** Per-domain spam (Junk) score. `null` clears the override. |
| `reject_threshold` | number/null | **Pro.** Per-domain SMTP reject score. `null` clears the override. |
| `greylist_enabled` | boolean/null | **Pro.** Per-domain greylisting. `null` returns the domain to the system setting. |
| `strip_submission_headers` | array/null | **Pro.** Names of extra headers to remove from mail this domain sends (up to 20). `null` or `[]` clears the list. |
| `dkim_enabled` | boolean | Sign this domain's mail with DKIM. |
| `dkim_selector` | string | Another name for the current key. Publish the DNS record under the new name first. To replace the key, [rotate it](#rotate-dkim-key) instead. |

From v0.1.75, DKIM signing follows a change of `active`, `dkim_enabled`, or `dkim_selector` at once. In earlier versions, run `vectis config apply` on the server afterwards.

For the Pro fields, a field you leave out is unchanged, and an explicit `null` clears it so the domain follows the system-wide setting again. Setting a value needs a Pro license; clearing one works on any plan.

```bash
# Pro: file mail to this domain as spam from a score of 5.0, and keep the system reject score
curl -X PATCH https://mail.example.com/api/v1/domains/0192abc0-... \
  -H "Authorization: Bearer vectis_abc123..." \
  -H "Content-Type: application/json" \
  -d '{"spam_threshold": 5.0, "reject_threshold": null}'
```

**Errors:**

| Code | Status | Description |
|------|--------|-------------|
| `INVALID_THRESHOLD` | 400 | A threshold is outside 0.1&ndash;999.9. |
| `INVALID_DKIM_SELECTOR` | 400 | The selector is empty, longer than 63 characters, or not a valid DNS name: letters, digits, and hyphens, with dots between the parts. A part can't start or end with a hyphen. |
| `DKIM_KEY_WAITING` | 409 | The selector can't change while a [new key](#rotate-dkim-key) is waiting. Activate or cancel it first. |
| `DKIM_SELECTOR_IN_USE` | 409 | The selector belongs to another DKIM key of this domain. |
| `DKIM_RECORD_NOT_FOUND` | 409 | The current DNS record is published, but the one with the new selector isn't, or the DNS gave no answer. The selector stays as it is. |
| `DKIM_NOT_APPLIED` | 500 | The change is saved, but the mail filter couldn't load it. Mail is signed as before until **Reload Config** in the dashboard works. |
| `INVALID_STRIP_HEADERS` | 400 | More than 20 headers, an invalid header name, or a header that can't be removed. |
| `FEATURE_NOT_AVAILABLE` | 403 | A Pro field was set without a Pro license. |
| `NOT_FOUND` | 404 | Domain does not exist. |

## Delete domain

```
DELETE /api/v1/domains/{id}
```

Deletes a domain. This fails with HTTP 409 while the domain still has mailboxes (`DOMAIN_HAS_MAILBOXES`) or aliases (`DOMAIN_HAS_ALIASES`): delete those first.

```bash
curl -X DELETE https://mail.example.com/api/v1/domains/0192abc0-... \
  -H "Authorization: Bearer vectis_abc123..."
```

**Error (409):**

```json
{
  "error": {
    "code": "DOMAIN_HAS_MAILBOXES",
    "message": "Cannot delete domain with existing mailboxes",
    "details": { "mailbox_count": 5 }
  }
}
```

## Verify domain ownership

```
POST /api/v1/domains/{id}/verify
```

Looks for the domain's verification token in its DNS and marks the domain as verified when it's there. First add the domain's `verification_token` as a TXT record on the domain itself. Mail works without this step. To check MX, SPF, DKIM, and DMARC, use the [deliverability check](#deliverability-check).

```bash
curl -X POST https://mail.example.com/api/v1/domains/0192abc0-.../verify \
  -H "Authorization: Bearer vectis_abc123..."
```

**Response:**

```json
{
  "data": {
    "domain": "example.com",
    "verification_status": "pending",
    "verification_token": "vectis-verify=3f9a...",
    "txt_record_name": "example.com",
    "txt_record_value": "vectis-verify=3f9a...",
    "found": false
  }
}
```

When the record is found, `verification_status` is `verified` and `found` is `true`. An unknown domain ID gets `DOMAIN_NOT_FOUND` (404).

## Get DNS records

```
GET /api/v1/domains/{id}/dns
```

Returns every DNS record to publish for the domain, as the Setup Wizard shows them. Needs v0.1.74 or newer.

```bash
curl https://mail.example.com/api/v1/domains/0192abc0-.../dns \
  -H "Authorization: Bearer vectis_abc123..."
```

**Response:**

```json
{
  "data": {
    "domain": "example.com",
    "server": "mail.example.com",
    "records": [
      { "id": "mx", "type": "MX", "name": "example.com", "value": "mail.example.com", "priority": 10, "required": true, "host": "@", "zone": "example.com" },
      { "id": "spf", "type": "TXT", "name": "example.com", "value": "v=spf1 mx a -all", "required": true, "host": "@", "zone": "example.com" },
      { "id": "dkim", "type": "TXT", "name": "202604._domainkey.example.com", "value": "v=DKIM1; k=rsa; p=MIIBIjANBgkqh...", "required": true, "host": "202604._domainkey", "zone": "example.com" },
      { "id": "dmarc", "type": "TXT", "name": "_dmarc.example.com", "value": "v=DMARC1; p=quarantine; rua=mailto:dmarc@example.com; fo=1", "required": false, "host": "_dmarc", "zone": "example.com" },
      { "id": "verification", "type": "TXT", "name": "example.com", "value": "vectis-verify=3f9a...", "required": true, "host": "@", "zone": "example.com" },
      { "id": "server_spf", "type": "TXT", "name": "mail.example.com", "value": "v=spf1 a -all", "required": false, "host": "mail", "zone": "example.com" }
    ]
  }
}
```

- `host` is the short name most DNS providers ask for, because they add the domain in `zone` themselves. `@` stands for that domain itself. Both are left out if the server can't tell which domain your provider manages. From v0.1.75.
- `dkim` is missing while the domain has no key.
- `dkim_next` is the record of a [new DKIM key](#rotate-dkim-key) that waits to replace the current one. From v0.1.75.
- `verification` is there until the domain is [verified](#verify-domain-ownership).
- `server_spf` is for the server's own hostname, which sends [system emails such as password resets](/guides/deliverability/#spf-for-the-servers-own-hostname). It is missing if the domain is the hostname itself.

An unknown domain ID gets `NOT_FOUND` (404).

## Get DKIM record

```
GET /api/v1/domains/{id}/dkim
```

Returns the DKIM public key as a DNS TXT record value, ready to copy into your DNS provider.

```bash
curl https://mail.example.com/api/v1/domains/0192abc0-.../dkim \
  -H "Authorization: Bearer vectis_abc123..."
```

**Response:**

```json
{
  "data": {
    "dns_name": "202604._domainkey.example.com",
    "dns_value": "v=DKIM1; k=rsa; p=MIIBIjANBgkqh...",
    "selector": "202604",
    "key_path": "/var/vectis/dkim/example.com/202604.key"
  }
}
```

A domain without a key gets HTTP 404 with the code `DKIM_NOT_CONFIGURED`.

## Generate DKIM key

```
POST /api/v1/domains/{id}/dkim/generate
```

Creates the DKIM key for a domain that doesn't have one, for example after `vectis domain add --no-dkim`. The selector is the current year and month. Mail is signed with the key at once, so publish the DNS record from the response right away. It has the same fields as [Get DKIM record](#get-dkim-record).

If the domain already has a key, the answer is `DKIM_KEY_EXISTS` (409), and nothing changes. [Rotate the key](#rotate-dkim-key) instead.

Up to v0.1.74, this endpoint also replaces an existing key, and a new key is used only after `vectis config apply`.

```bash
curl -X POST https://mail.example.com/api/v1/domains/0192abc0-.../dkim/generate \
  -H "Authorization: Bearer vectis_abc123..."
```

## Rotate DKIM key

Replacing a DKIM key takes two requests, so that no mail is signed with a key whose DNS record isn't published yet. This needs v0.1.75 or newer. You can do the same on the **Domains** page of the [dashboard](/guides/dkim-spf-dmarc/#dkim-key-rotation).

1. [Create the new key](#create-the-new-key) and publish its DNS record. Keep the old record.
2. [Activate the new key](#activate-the-new-key) once its record is in the DNS.
3. Remove the old record after about a week, when mail signed with the old key has been delivered.

Up to v0.1.74, there is no second request: the server switches to the new key the next time it writes its mail configuration. [Update](/cli/commands/#update-commands) before you rotate a key.

### Create the new key

```
POST /api/v1/domains/{id}/dkim/rotate
```

Creates the new key under a new selector and returns its DNS record. Mail stays signed with the current key. While a new key is waiting, the same one is returned again.

```bash
curl -X POST https://mail.example.com/api/v1/domains/0192abc0-.../dkim/rotate \
  -H "Authorization: Bearer vectis_abc123..."
```

**Response:**

```json
{
  "data": {
    "dns_name": "202604r._domainkey.example.com",
    "dns_value": "v=DKIM1; k=rsa; p=MIIBIjANBgkqh...",
    "selector": "202604r",
    "key_path": "/var/vectis/dkim/example.com/202604r.key"
  }
}
```

A domain without a key gets `DKIM_NOT_CONFIGURED` (404). [Generate one](#generate-dkim-key) instead.

### Activate the new key

```
POST /api/v1/domains/{id}/dkim/activate
```

Looks for the new record in the public DNS and then signs with the new key at once.

```bash
curl -X POST https://mail.example.com/api/v1/domains/0192abc0-.../dkim/activate \
  -H "Authorization: Bearer vectis_abc123..."
```

**Response:**

```json
{
  "data": {
    "selector": "202604r",
    "old_selector": "202604",
    "old_dns_name": "202604._domainkey.example.com"
  }
}
```

`old_dns_name` is the record to remove after about a week.

To switch without looking for the record, send `{"force": true}`. Receivers can't check the signatures until the record is published, so mail may go to spam or be rejected.

**Errors:**

| Code | Status | Description |
|------|--------|-------------|
| `DKIM_RECORD_NOT_FOUND` | 409 | The record isn't in the DNS yet, has another value, or couldn't be looked up. Mail is still signed with the current key. |
| `NO_NEXT_DKIM_KEY` | 409 | No new key is waiting. |
| `DKIM_NOT_APPLIED` | 500 | The change is saved, but the mail filter couldn't load it. Mail is signed as before until **Reload Config** in the dashboard works. Keep the old DNS record. |

### Cancel the new key

```
DELETE /api/v1/domains/{id}/dkim/next
```

Drops the new key. Mail stays signed with the current one. Without a waiting key, the answer is `NO_NEXT_DKIM_KEY` (409).

```bash
curl -X DELETE https://mail.example.com/api/v1/domains/0192abc0-.../dkim/next \
  -H "Authorization: Bearer vectis_abc123..."
```

## Deliverability check

```
GET /api/v1/domains/{id}/deliverability
```

Checks the domain's MX, SPF, DKIM, and DMARC records, its [verification](#verify-domain-ownership), and the server's PTR record.

```bash
curl https://mail.example.com/api/v1/domains/0192abc0-.../deliverability \
  -H "Authorization: Bearer vectis_abc123..."
```

**Response:**

```json
{
  "data": {
    "domain": "example.com",
    "checks": [
      { "name": "MX", "status": "pass", "value": "mail.example.com" },
      { "name": "SPF", "status": "pass", "value": "v=spf1 mx a -all" },
      { "name": "DKIM", "status": "pass", "value": "202604._domainkey.example.com (selector: 202604)" },
      {
        "name": "DMARC",
        "status": "fail",
        "hint": "No DMARC record. Add TXT at _dmarc.example.com: v=DMARC1; p=quarantine; rua=mailto:dmarc@example.com; fo=1"
      },
      { "name": "Verification", "status": "pass", "value": "Domain ownership verified" },
      { "name": "PTR", "status": "pass", "value": "203.0.113.10 → mail.example.com" }
    ]
  }
}
```

`status` is `pass`, `warn`, or `fail`. `value` is what was found, and `hint` says what to do about a problem. From v0.1.75, `DKIM` passes only if the key in the DNS is the one the server signs with.

## Related

- [Mailboxes API](/api/mailboxes/) -- create mailboxes under a domain
- [Aliases API](/api/aliases/) -- create aliases under a domain
- [CLI domain commands](/cli/commands/#domain-management) -- manage domains from the command line
