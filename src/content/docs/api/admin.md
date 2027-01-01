---
title: "Admin & RBAC API"
description: "Authentication endpoints, TOTP multi-factor authentication, OIDC SSO, admin management, role-based access control, session management, and API key management."
---

The Admin API covers authentication, multi-factor authentication, admin user management, role-based access control, session management, and API key lifecycle.

## Authentication

### Login

```
POST /api/v1/auth/login
```

Authenticates an admin and creates a session. No authentication required.

**Request body (step 1 -- password):**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `email` | string | Yes | Admin email address. |
| `password` | string | Yes | Admin password. |

```bash
curl -X POST https://mail.example.com/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email": "admin@example.com", "password": "your-password"}' \
  -c cookies.txt
```

**Response (no TOTP):**

```json
{
  "data": {
    "admin": {
      "id": "0192abc0-def1-7000-8000-000000000050",
      "email": "admin@example.com",
      "role": "super_admin",
      "totp_enabled": false,
      "last_login_at": "2026-04-03T18:30:00Z"
    },
    "session_id": "0192abc0-def1-7000-8000-000000000060",
    "expires_at": "2026-04-05T12:00:00Z"
  }
}
```

A `vectis_session` cookie is set automatically (`HttpOnly`, `Secure`, `SameSite=Strict`). The profile also has the fields `tier` and `features`, but only [Get current admin](#get-current-admin) fills them in.

**Response (TOTP required):**

If the admin has TOTP enabled, the first call returns a temporary session:

```json
{
  "data": {
    "requires_totp": true,
    "totp_session": "a1b2c3d4e5f6..."
  }
}
```

**Request body (step 2 -- TOTP code):**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `totp_session` | string | Yes | Temporary token from step 1. |
| `totp_code` | string | Yes | 6-digit TOTP code from authenticator app. |

```bash
curl -X POST https://mail.example.com/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"totp_session": "a1b2c3d4e5f6...", "totp_code": "482910"}' \
  -c cookies.txt
```

The TOTP session expires after 5 minutes and works only once. After a wrong code, or when the session has expired, start again from step 1. A TOTP code works only once, too.

**Errors:**

| Code | Status | Description |
|------|--------|-------------|
| `INVALID_CREDENTIALS` | 401 | Wrong email or password. |
| `TOTP_INVALID` | 401 | Wrong TOTP code, or a code that was already used. |
| `TOTP_SESSION_INVALID` | 401 | The TOTP session has expired or was already used, or the password was changed after step 1. |
| `RATE_LIMITED` | 429 | Too many attempts. See [Rate limiting](/api/#rate-limiting). |

### Get current admin

```
GET /api/v1/auth/me
```

Returns the authenticated admin's profile.

```bash
curl https://mail.example.com/api/v1/auth/me \
  -H "Authorization: Bearer vectis_abc123..."
```

**Response:**

```json
{
  "data": {
    "id": "0192abc0-def1-7000-8000-000000000050",
    "email": "admin@example.com",
    "role": "super_admin",
    "totp_enabled": true,
    "last_login_at": "2026-04-04T12:00:00Z",
    "tier": "pro",
    "features": ["basic_mail", "analytics", "oidc_sso", "custom_branding", "advanced_spam", "priority_support"]
  }
}
```

`tier` is `free` (Starter), `pro`, or `enterprise`. `oidc_provider` or `saml_provider` is present when the account is linked to single sign-on.

### Logout

```
POST /api/v1/auth/logout
```

Ends the session of the cookie you send and clears the cookie. An API key has no session: [revoke the key](#revoke-api-key) instead.

```bash
curl -X POST https://mail.example.com/api/v1/auth/logout \
  -b cookies.txt
```

### Logout all sessions

```
POST /api/v1/auth/logout-all
```

Invalidates all sessions for the current admin across all devices.

```bash
curl -X POST https://mail.example.com/api/v1/auth/logout-all \
  -H "Authorization: Bearer vectis_abc123..."
```

## TOTP multi-factor authentication

### Setup TOTP

```
POST /api/v1/auth/totp/setup
```

Generates a TOTP secret and returns a provisioning URI for scanning with an authenticator app. The secret is stored encrypted but TOTP is not yet active -- you must verify a code to complete enrollment.

```bash
curl -X POST https://mail.example.com/api/v1/auth/totp/setup \
  -H "Authorization: Bearer vectis_abc123..."
```

**Response:**

```json
{
  "data": {
    "provisioning_uri": "otpauth://totp/mail.example.com:admin@example.com?algorithm=SHA1&digits=6&issuer=mail.example.com&period=30&secret=JBSWY3DPEHPK3PXP"
  }
}
```

Encode the `provisioning_uri` as a QR code for scanning, or manually enter the secret into an authenticator app. If TOTP is already enabled, the answer is `TOTP_ALREADY_ENABLED` (409).

### Verify TOTP

```
POST /api/v1/auth/totp/verify
```

Completes TOTP enrollment by verifying the first code from the authenticator app. After this, TOTP will be required at login.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `code` | string | Yes | 6-digit TOTP code from authenticator app. |

```bash
curl -X POST https://mail.example.com/api/v1/auth/totp/verify \
  -H "Authorization: Bearer vectis_abc123..." \
  -H "Content-Type: application/json" \
  -d '{"code": "482910"}'
```

Possible errors are `TOTP_INVALID` (401) for a wrong code, `TOTP_NOT_CONFIGURED` (400) without a setup first, and `TOTP_ALREADY_ENABLED` (409).

### Disable TOTP

```
DELETE /api/v1/auth/totp
```

Disables TOTP for the current admin. Requires the current TOTP code for verification to prevent unauthorized disabling.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `code` | string | Yes | Current valid TOTP code. |

```bash
curl -X DELETE https://mail.example.com/api/v1/auth/totp \
  -H "Authorization: Bearer vectis_abc123..." \
  -H "Content-Type: application/json" \
  -d '{"code": "159263"}'
```

Possible errors are `TOTP_INVALID` (401) for a wrong or already used code, `RATE_LIMITED` (429) after 10 wrong codes, and `TOTP_NOT_ENABLED` (400).

If you no longer have your authenticator app, [turn TOTP off on the server](/guides/troubleshooting/#totp-issues).

### TOTP codes for account changes

If your account has TOTP enabled, a request that changes who has access needs your current code in the field `totp_code`:

- [Create](#create-admin), [update](#update-admin), or [delete](#delete-admin) an admin
- [Create an API key](#create-api-key)
- Create a SCIM token (Enterprise): `POST /api/v1/scim-tokens`

This also applies to requests with an API key. They need a code of the admin who owns the key. Revoking a key or a SCIM token doesn't need a code.

Each code works only once. If you have just signed in with a code, or need a second one, wait for the app to show the next.

| Code | Status | Description |
|------|--------|-------------|
| `TOTP_REQUIRED` | 400 | `totp_code` is missing. |
| `TOTP_INVALID` | 401 | Wrong TOTP code, or a code that was already used. |
| `RATE_LIMITED` | 429 | 10 wrong codes. Wait for the number of seconds in the `Retry-After` header, at most 15 minutes. |

## OIDC single sign-on

Vectis supports OpenID Connect (OIDC) SSO for admin authentication. It needs a Pro license. Providers are configured in `secrets.yaml`.

### List providers

```
GET /api/v1/auth/oidc/providers
```

Returns the configured OIDC providers as `{ "providers": [...] }`. The list is empty without a Pro license. No authentication required.

### Initiate SSO login

```
GET /api/v1/auth/oidc/login/{provider}
```

Redirects the browser to the OIDC provider's authorization endpoint.

### SSO callback

```
GET /api/v1/auth/oidc/callback/{provider}
```

Handles the OIDC provider's callback, creates a session, and redirects to the admin dashboard.

### Disconnect OIDC

```
DELETE /api/v1/auth/oidc/disconnect
```

Removes the OIDC link from the current admin account. Requires authentication.

## Admin management

### List admins

```
GET /api/v1/admins
```

Returns the admin accounts, sorted by email address. A `super_admin` sees all of them, an `admin` sees all except the super admins, and a `domain_admin` sees only their own account.

```bash
curl https://mail.example.com/api/v1/admins \
  -H "Authorization: Bearer vectis_abc123..."
```

**Response:**

```json
{
  "data": [
    {
      "id": "0192abc0-def1-7000-8000-000000000050",
      "email": "admin@example.com",
      "role": "super_admin",
      "totp_enabled": true,
      "created_at": "2026-03-01T08:00:00Z",
      "last_login_at": "2026-04-04T12:00:00Z"
    },
    {
      "id": "0192abc0-def1-7000-8000-000000000051",
      "email": "ops@example.com",
      "role": "admin",
      "totp_enabled": false,
      "created_at": "2026-03-10T08:00:00Z",
      "last_login_at": "2026-04-03T09:00:00Z"
    }
  ]
}
```

### Create admin

```
POST /api/v1/admins
```

Creates a new admin account. Requires `super_admin` role.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `email` | string | Yes | Admin email address. |
| `password` | string | Yes | Initial password, 8 to 128 characters. |
| `role` | string | No | `super_admin`, `admin` (default), or `domain_admin`. |
| `domain_ids` | array | For `domain_admin` | IDs of the domains this admin manages. |
| `totp_code` | string | With TOTP | Your own current TOTP code. Required if your account has TOTP enabled. See [TOTP codes for account changes](#totp-codes-for-account-changes). |

```bash
curl -X POST https://mail.example.com/api/v1/admins \
  -H "Authorization: Bearer vectis_abc123..." \
  -H "Content-Type: application/json" \
  -d '{
    "email": "newadmin@example.com",
    "password": "a-strong-passphrase",
    "role": "domain_admin",
    "domain_ids": ["0192abc0-def1-7000-8000-000000000001"]
  }'
```

The response (201 Created) is the new admin, with the same fields as in the list.

**Errors:**

| Code | Status | Description |
|------|--------|-------------|
| `MISSING_FIELDS` | 400 | `email` or `password` is missing. |
| `INVALID_EMAIL` | 400 | Not a valid email address. |
| `WEAK_PASSWORD` | 400 | The password is shorter than 8 or longer than 128 characters. |
| `INVALID_ROLE` | 400 | Unknown role. |
| `MISSING_DOMAINS` | 400 | A `domain_admin` needs at least one domain in `domain_ids`. |
| `ADMIN_EXISTS` | 409 | There already is an admin with this email address. |

### Update admin

```
PATCH /api/v1/admins/{id}
```

Changes an admin account. Requires `super_admin` role. Only include the fields you want to change.

A new password signs the admin out everywhere and cancels unused password reset links. If it is your own, the session you change it with is replaced by a new one, so you stay signed in there. API keys keep working unless you set `revoke_api_keys`. A new email address cancels unused password reset links too.

| Field | Type | Description |
|-------|------|-------------|
| `email` | string | New email address. |
| `password` | string | New password, 8 to 128 characters. |
| `current_password` | string | Your current password. Required from v0.1.75 when you change your own `password` or `email`, also with an API key. Not needed to change another admin. |
| `role` | string | New role. When changing to `domain_admin`, also send `domain_ids`. |
| `domain_ids` | array | Replaces the domains of a `domain_admin`. |
| `revoke_api_keys` | boolean | `true` also revokes all API keys of the admin. The response then has the number of revoked keys as `revoked_api_keys`. |
| `totp_code` | string | Your own current TOTP code. Required if your account has TOTP enabled. See [TOTP codes for account changes](#totp-codes-for-account-changes). |

```bash
curl -X PATCH https://mail.example.com/api/v1/admins/0192abc0-... \
  -H "Authorization: Bearer vectis_abc123..." \
  -H "Content-Type: application/json" \
  -d '{"role": "admin", "totp_code": "482910"}'
```

**Errors**, in addition to those for creating an admin:

| Code | Status | Description |
|------|--------|-------------|
| `NO_FIELDS` | 400 | Nothing to change was sent. |
| `LAST_SUPER_ADMIN` | 400 | The last super admin can't get another role. |
| `CURRENT_PASSWORD_REQUIRED` | 400 | You are changing your own password or email address, and `current_password` is missing. |
| `CURRENT_PASSWORD_INVALID` | 400 | `current_password` is wrong. |
| `RATE_LIMITED` | 429 | 10 wrong current passwords within 15 minutes. Try again later. |

### Delete admin

```
DELETE /api/v1/admins/{id}
```

Deletes an admin account. Requires `super_admin` role and the header `X-Confirm-Delete: true`. The admin's sessions and API keys stop working, and the [webhooks](/api/webhooks/) this admin created are deleted. If you still need those, create them again from another account first. Audit log entries are kept, without the admin ID.

```bash
curl -X DELETE https://mail.example.com/api/v1/admins/0192abc0-... \
  -H "Authorization: Bearer vectis_abc123..." \
  -H "X-Confirm-Delete: true" \
  -H "Content-Type: application/json" \
  -d '{"totp_code": "482910"}'
```

The request body is only needed if your account has TOTP enabled. See [TOTP codes for account changes](#totp-codes-for-account-changes).

**Errors:** `CONFIRMATION_REQUIRED` (400) without the header, `CANNOT_DELETE_SELF` (400) for your own account, and `LAST_SUPER_ADMIN` (400) for the last super admin.

## Roles

Vectis uses three roles with escalating privileges:

| Role | Permissions |
|------|------------|
| `domain_admin` | For assigned domains only: manage mailboxes, aliases, and Sieve filters, view messages and analytics, and send email. |
| `admin` | Everything `domain_admin` can do, for all domains, plus: manage domains, manage webhooks, view the abuse dashboard. |
| `super_admin` | Everything `admin` can do, plus: manage other admins, manage configuration, orchestrator control, backup/restore, view audit logs, system health, cluster management. |

Domain admins are assigned to specific domains with `domain_ids`. They can only see and manage resources within those domains.

## Session management

### List sessions

```
GET /api/v1/auth/sessions
```

Returns all active sessions for the current admin.

```bash
curl https://mail.example.com/api/v1/auth/sessions \
  -H "Authorization: Bearer vectis_abc123..."
```

**Response:**

```json
{
  "data": [
    {
      "id": "0192abc0-def1-7000-8000-000000000060",
      "admin_id": "0192abc0-def1-7000-8000-000000000050",
      "ip_address": "203.0.113.10",
      "user_agent": "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7)...",
      "created_at": "2026-04-04T12:00:00Z",
      "expires_at": "2026-04-05T12:00:00Z"
    }
  ]
}
```

### Revoke a session

```
DELETE /api/v1/auth/sessions/{id}
```

Invalidates one of your own sessions. Use this to sign out a particular device.

```bash
curl -X DELETE https://mail.example.com/api/v1/auth/sessions/0192abc0-... \
  -H "Authorization: Bearer vectis_abc123..."
```

## API key management

API keys provide programmatic access to the Vectis API. They use the `vectis_` prefix and authenticate via the `Authorization: Bearer` header. Keys inherit the role of the admin who created them and can be further scoped to specific domains.

### List API keys

```
GET /api/v1/api-keys
```

Returns API keys. `super_admin` sees all keys; other roles see only their own.

```bash
curl https://mail.example.com/api/v1/api-keys \
  -H "Authorization: Bearer vectis_abc123..."
```

**Response:**

```json
{
  "data": [
    {
      "id": "0192abc0-def1-7000-8000-000000000070",
      "admin_id": "0192abc0-def1-7000-8000-000000000050",
      "name": "Production sending key",
      "key_prefix": "vectis_a1b2c3d4",
      "scoped_domain_ids": ["0192abc0-def1-7000-8000-000000000001"],
      "rate_limit": 60,
      "active": true,
      "last_used_at": "2026-04-04T11:55:00Z",
      "created_at": "2026-03-15T10:00:00Z"
    }
  ]
}
```

`scoped_domain_ids`, `last_used_at`, and `expires_at` are only present when they have a value.

### Create API key

```
POST /api/v1/api-keys
```

Creates a new API key. The raw key is returned only in this response -- store it securely.

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `name` | string | Yes | -- | Descriptive name for the key. |
| `scoped_domain_ids` | array | For a `domain_admin` | `[]` | Restrict key to specific domains. Empty = all domains. |
| `rate_limit` | integer | No | `60` | Requests per minute. Set to `0` for unlimited. |
| `expires_in_days` | integer | No | _(never)_ | Number of days until the key expires. `0` or omit for no expiry. |
| `totp_code` | string | With TOTP | -- | Your own current TOTP code. Required if your account has TOTP enabled. See [TOTP codes for account changes](#totp-codes-for-account-changes). |

```bash
curl -X POST https://mail.example.com/api/v1/api-keys \
  -H "Authorization: Bearer vectis_abc123..." \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Transactional sending",
    "scoped_domain_ids": ["0192abc0-def1-7000-8000-000000000001"],
    "rate_limit": 120,
    "expires_in_days": 90
  }'
```

**Response (201 Created):**

```json
{
  "data": {
    "key": "vectis_cbad647aac89c104ce5e1d21ba536666dcf1bc1aaeb4056835b384575874eb2b",
    "api_key": {
      "id": "0192abc0-def1-7000-8000-000000000071",
      "admin_id": "0192abc0-def1-7000-8000-000000000050",
      "name": "Transactional sending",
      "key_prefix": "vectis_cbad647a",
      "scoped_domain_ids": ["0192abc0-def1-7000-8000-000000000001"],
      "rate_limit": 120,
      "active": true,
      "expires_at": "2026-07-03T12:00:00Z",
      "created_at": "2026-04-04T12:00:00Z"
    }
  }
}
```

The `key` field contains the full API key. It is only shown at creation time. The server stores only the SHA-256 hash -- the raw key cannot be recovered.

A new key can't reach more domains than its creator. A `domain_admin`, or a request with a restricted key, that asks for more gets `SCOPE_ESCALATION` (403).

### Revoke API key

```
DELETE /api/v1/api-keys/{id}
```

Revokes an API key immediately. Admins can revoke their own keys; `super_admin` can revoke any key.

```bash
curl -X DELETE https://mail.example.com/api/v1/api-keys/0192abc0-... \
  -H "Authorization: Bearer vectis_abc123..."
```

## Audit log

### List audit entries

```
GET /api/v1/audit
```

Returns audit log entries, newest first. Requires `super_admin` role. Entries are kept for 90 days, unless you set another number of days with `retention_days` under `audit` in `/etc/vectis/config.yaml`, then check the file and restart the API: `sudo vectis config validate && sudo docker restart vectis-api`.

**Query parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `action` | string | Only this action, for example `mailbox.create`. |
| `resource_type` | string | Only this type of resource, for example `mailbox`. |
| `admin_id` | string (UUID) | Only actions of this admin. |
| `cursor` | string | Pagination cursor. |
| `limit` | integer | Items per page (default 50, max 200). |

```bash
curl "https://mail.example.com/api/v1/audit?action=mailbox.create&limit=20" \
  -H "Authorization: Bearer vectis_abc123..."
```

**Response:**

```json
{
  "data": [
    {
      "id": "0192abc0-def1-7000-8000-000000000080",
      "admin_id": "0192abc0-def1-7000-8000-000000000050",
      "action": "mailbox.create",
      "resource_type": "mailbox",
      "resource_id": "0192abc0-def1-7000-8000-000000000010",
      "details": { "domain": "example.com", "local_part": "alice" },
      "ip_address": "203.0.113.10",
      "created_at": "2026-04-04T12:00:00Z"
    }
  ],
  "meta": {
    "request_id": "...",
    "timestamp": "...",
    "pagination": { "has_more": false }
  }
}
```

### Export audit log

```
GET /api/v1/audit/export
```

Downloads audit log entries as a file, oldest first. Requires `super_admin` role. One export holds at most 10,000 entries, so split longer periods into several exports.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `format` | string | `json` | `json` or `csv`. |
| `from` | string | 90 days ago | Start of the period, for example `2026-04-01T00:00:00Z`. |
| `to` | string | now | End of the period, in the same format. |

The filters `action`, `resource_type`, and `admin_id` work here too. Check the format of `from` and `to`: if a value can't be read, the default is used without an error.

```bash
curl "https://mail.example.com/api/v1/audit/export?format=csv&from=2026-04-01T00:00:00Z" \
  -H "Authorization: Bearer vectis_abc123..." \
  -o audit.csv
```

The JSON file doesn't have the usual `data` and `meta` fields. In both formats, `details` is JSON as a text:

```json
{
  "exported_at": "2026-04-04T12:00:00Z",
  "from": "2026-04-01T00:00:00Z",
  "to": "2026-04-04T12:00:00Z",
  "count": 1,
  "entries": [
    {
      "id": "0192abc0-def1-7000-8000-000000000080",
      "admin_id": "0192abc0-def1-7000-8000-000000000050",
      "action": "mailbox.create",
      "resource_type": "mailbox",
      "resource_id": "0192abc0-def1-7000-8000-000000000010",
      "details": "{\"domain\": \"example.com\", \"local_part\": \"alice\"}",
      "ip_address": "203.0.113.10",
      "created_at": "2026-04-04T12:00:00Z"
    }
  ]
}
```

## Sender check

Someone who signs in with a mailbox, in a mail app or webmail, should send as that mailbox, or as an active alias or catch-all that delivers to it. Since v0.1.70, the server records it when they use another sender address. The mail is still sent, unless you [refuse it](#refuse-other-sender-addresses).

### List recorded events

```
GET /api/v1/abuse/events
```

Returns the newest 100 events about unusual sending, newest first. There is no paging. Requires `super_admin` or `admin` role. Events from the sender check have the type `sender_mismatch`. Other types are, for example, about mailboxes that were suspended for sending too much.

```bash
curl https://mail.example.com/api/v1/abuse/events \
  -H "Authorization: Bearer vectis_abc123..."
```

**Response:**

```json
{
  "data": [
    {
      "id": "0192abc0-def1-7000-8000-000000000090",
      "domain_id": "0192abc0-def1-7000-8000-000000000001",
      "mailbox_id": "0192abc0-def1-7000-8000-000000000010",
      "event_type": "sender_mismatch",
      "severity": "info",
      "details": {
        "path": "submission",
        "login": "alice@example.com",
        "sender": "sales@example.com",
        "refused": false
      },
      "action": "none",
      "resolved": false,
      "created_at": "2026-12-28T04:12:00Z"
    }
  ],
  "meta": { "request_id": "...", "timestamp": "..." }
}
```

`login` is the mailbox that signed in, and `sender` the sender address its mail app gave the server (the envelope sender). `refused` says whether the mail was refused. The same pair is recorded once a day, not for every message.

### Refuse other sender addresses

1. Look through the recorded events. For each sender address that is really used, check what it is:
   - **No mailbox or alias has it yet:** [create an alias](/api/aliases/#create-alias) that delivers to the mailbox.
   - **An alias:** add the mailbox to its [destinations](/api/aliases/#update-alias). Send the complete list, because the update replaces the old one. The mailbox then also gets the mail for this alias.
   - **Another mailbox:** don't create an alias for it, because the alias would take that mailbox's incoming mail. To send from this address, sign in with that mailbox.
   - **On a domain that isn't on your server:** it can't be allowed.
2. In `/etc/vectis/config.yaml`, add the setting to the existing `postfix:` section. A second `postfix:` section is an error.

   ```yaml
   postfix:
     # ... your other settings
     sender_check: enforce
   ```

3. Check the file. If it has no errors, restart the API:

   ```bash
   sudo vectis config validate && sudo docker restart vectis-api
   ```

   If the check says `field sender_check not found`, the `vectis` command is older than your server. Run `sudo vectis update self`, then repeat this step.

| Value | Mail with another sender address |
|-------|----------------------------------|
| `report` | Recorded and sent. This is the default. |
| `enforce` | Recorded and refused. The mail app gets an error. |
| `off` | Sent without a record. |

Versions before v0.1.70 don't start with this setting. Remove it before you go back to one.

## Related

- [API Overview](/api/) -- authentication methods and response format
- [Domains API](/api/domains/) -- resources managed by RBAC
- [CLI Commands](/cli/commands/) -- manage admins from the command line
