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
| `dkim_enabled` | boolean | Sign this domain's mail with DKIM. Run `vectis config apply` on the server afterwards. |
| `dkim_selector` | string | Selector of the current key. The DNS record has to be published under the new name first. Run `vectis config apply` on the server afterwards. To replace the key, [rotate it](#rotate-dkim-key) instead. |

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
      { "id": "mx", "type": "MX", "name": "example.com", "value": "mail.example.com", "priority": 10, "required": true },
      { "id": "spf", "type": "TXT", "name": "example.com", "value": "v=spf1 mx a -all", "required": true },
      { "id": "dkim", "type": "TXT", "name": "202604._domainkey.example.com", "value": "v=DKIM1; k=rsa; p=MIIBIjANBgkqh...", "required": true },
      { "id": "dmarc", "type": "TXT", "name": "_dmarc.example.com", "value": "v=DMARC1; p=quarantine; rua=mailto:dmarc@example.com; fo=1", "required": false },
      { "id": "verification", "type": "TXT", "name": "example.com", "value": "vectis-verify=3f9a...", "required": true },
      { "id": "server_spf", "type": "TXT", "name": "mail.example.com", "value": "v=spf1 a -all", "required": false }
    ]
  }
}
```

- `dkim` is missing while the domain has no key.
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

Creates the DKIM key for a domain that doesn't have one, for example after `vectis domain add --no-dkim`. The selector is the current year and month. Publish the DNS record from the response, which has the same fields as [Get DKIM record](#get-dkim-record), then run `vectis config apply` on the server to start signing.

Don't use this endpoint for a domain that already has a key. [Rotate the key](#rotate-dkim-key) instead, so that the old and the new DNS record can exist side by side. In the month the key was created, this endpoint overwrites that key, and signatures fail until the DNS record is updated. In a later month, it creates a new key with a new selector, and the steps for a rotation apply.

```bash
curl -X POST https://mail.example.com/api/v1/domains/0192abc0-.../dkim/generate \
  -H "Authorization: Bearer vectis_abc123..."
```

## Rotate DKIM key

```
POST /api/v1/domains/{id}/dkim/rotate
```

Creates a new DKIM key under a new selector: the current year and month followed by `r`. The server keeps signing with the old key until it writes its mail configuration again. That happens when you run `vectis config apply`, when you apply the configuration in the dashboard, when a domain is added or deleted through the API or the dashboard, and when Vectis is updated. To rotate without failed signatures:

1. Call this endpoint and publish the DNS record from the response right away. Keep the old record.
2. Wait until the new record is visible, for example with `dig TXT 202604r._domainkey.example.com +short`. Until then, avoid everything listed above.
3. Run `vectis config apply` on the server. New mail is now signed with the new key.
4. Remove the old record after a week, when mail signed with the old key has been delivered.

Don't rotate the same domain twice in one calendar month (UTC). The second key gets the same selector and overwrites the first one, so signatures fail until you replace the DNS record.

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

`status` is `pass`, `warn`, or `fail`. `value` is what was found, and `hint` says what to do about a problem.

## Related

- [Mailboxes API](/api/mailboxes/) -- create mailboxes under a domain
- [Aliases API](/api/aliases/) -- create aliases under a domain
- [CLI domain commands](/cli/commands/#domain-management) -- manage domains from the command line
