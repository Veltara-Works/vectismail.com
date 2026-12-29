---
title: "API Overview & Authentication"
description: "Base URL, authentication, response format, error codes, pagination, and rate limiting for the Vectis Mail REST API — start here to make your first call."
---

The Vectis Mail API is a RESTful JSON API for managing domains, mailboxes, aliases, sending email, and administering your mail server. All endpoints are versioned under a single base path.

## Base URL

```
https://mail.example.com/api/v1
```

Replace `mail.example.com` with your Vectis hostname. Requests and responses are JSON, except where an endpoint says otherwise.

## Authentication

Every endpoint requires authentication, except:

- `GET /health` and `GET /version`
- signing in: `POST /auth/login`, the password reset (`POST /auth/reset-request` and `POST /auth/reset-password`), and the single sign-on routes
- the [open and click tracking](/api/analytics/#engagement-tracking) links that the recipients of tracked emails use

Vectis supports two authentication methods.

### Session cookie (admin dashboard)

The admin dashboard authenticates via `POST /auth/login`, which sets a signed `HttpOnly` session cookie named `vectis_session`. The cookie is `Secure`, `SameSite=Strict`, and expires after the configured session TTL (default 24 hours).

```bash
curl -X POST https://mail.example.com/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email": "admin@example.com", "password": "your-password"}' \
  -c cookies.txt
```

If the admin has TOTP enabled, the first call returns a temporary `totp_session` token. Complete login by sending the TOTP code:

```bash
curl -X POST https://mail.example.com/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"totp_session": "abc123...", "totp_code": "482910"}' \
  -c cookies.txt
```

Send the cookie with your later requests (`-b cookies.txt` in curl). A browser request from another website that uses the cookie to change something is refused with `CSRF_FAILED`. API keys aren't affected by this.

### Bearer token (API key)

An API key is `vectis_` followed by 64 hexadecimal characters, sent in the `Authorization` header. The examples in this guide shorten it to `vectis_abc123...`. Keys can be scoped to specific domains and have configurable rate limits.

```bash
curl https://mail.example.com/api/v1/domains \
  -H "Authorization: Bearer vectis_abc123..."
```

API keys inherit the role of the admin who created them. They can be further restricted to specific domains via `scoped_domain_ids` at creation time. Endpoints that don't belong to one domain, such as admins, sessions, two-factor setup, creating a domain, the audit log, and the configuration, refuse a restricted key with `API_KEY_DOMAIN_SCOPE`. If a request has both a session cookie and an API key, the cookie is used. See the [Admin & RBAC API](/api/admin/) for key management endpoints.

## Response format

Responses use a consistent JSON envelope. Only the [audit log export](/api/admin/#export-audit-log) has its own format.

```json
{
  "data": { ... },
  "meta": {
    "request_id": "0192abc0-def1-7000-8000-000000000001",
    "timestamp": "2026-04-04T12:00:00Z"
  }
}
```

| Field | Type | Description |
|-------|------|-------------|
| `data` | object/array | The response payload. Not present on errors. An empty list can be `null` instead of `[]`. |
| `error` | object | Error details. Only present on errors. |
| `error.code` | string | Machine-readable error code (e.g. `DOMAIN_EXISTS`). |
| `error.message` | string | Human-readable error message. |
| `error.details` | object | Additional context for the error, when available. |
| `meta.request_id` | string | UUIDv7 identifying this request. Include in support tickets. |
| `meta.timestamp` | string | ISO 8601 UTC timestamp of the response. |
| `meta.pagination` | object | Only present on paginated endpoints. See [Pagination](#pagination). |

Optional fields without a value are usually left out of a response instead of being sent as `null`.

## Error codes

Errors return the appropriate HTTP status code along with a structured error object. These codes are used by many endpoints; codes that belong to a single endpoint are listed on its page.

| HTTP Status | Code | Description |
|-------------|------|-------------|
| 400 | `INVALID_JSON` | The request body isn't valid JSON, or is larger than 1 MB. |
| 400 | `MISSING_FIELDS` | Required fields are absent. |
| 400 | `INVALID_PAGINATION` | Malformed cursor or limit value. |
| 400 | `CONFIRMATION_REQUIRED` | Deleting a mailbox or an admin needs the header `X-Confirm-Delete: true`. |
| 401 | `AUTH_REQUIRED` | No session cookie or Bearer token provided. |
| 401 | `SESSION_INVALID` | Session expired or token invalid. |
| 401 | `API_KEY_INVALID` | API key not found or expired. |
| 401 | `INVALID_CREDENTIALS` | Wrong email or password. |
| 400 | `TOTP_REQUIRED` | Your account has TOTP enabled, and the request needs a [TOTP code](/api/admin/#totp-codes-for-account-changes). |
| 401 | `TOTP_INVALID` | Wrong TOTP code, or a code that was already used. |
| 401 | `TOTP_SESSION_INVALID` | The TOTP session has expired or was already used, or the password was changed. Start the login again. |
| 403 | `FORBIDDEN` | Insufficient role or domain access. |
| 403 | `API_KEY_DOMAIN_SCOPE` | The API key is restricted to specific domains and can't be used for this. |
| 403 | `CSRF_FAILED` | A browser request from another website tried to change something with the session cookie. |
| 403 | `FEATURE_NOT_AVAILABLE` | The feature needs a higher plan. |
| 403 | `LICENSE_EXPIRED` | The license has ended. |
| 403 | `LIMIT_EXCEEDED` | A Starter limit is reached (3 domains, 25 mailboxes per domain). |
| 404 | `NOT_FOUND` | Resource does not exist. |
| 409 | `DOMAIN_EXISTS`, `MAILBOX_EXISTS`, `ALIAS_EXISTS`, `ADMIN_EXISTS` | There already is one with this name or address. |
| 409 | `DOMAIN_HAS_MAILBOXES`, `DOMAIN_HAS_ALIASES` | The domain can't be deleted while it still has mailboxes or aliases. |
| 429 | `API_KEY_RATE_LIMITED` | The API key has used up its requests for this minute. |
| 429 | `RATE_LIMITED` | Too many login or password reset attempts, or too many wrong TOTP codes. |
| 429 | `RATE_LIMIT_EXCEEDED` | The hourly [sending limit](/api/sending/#sending-limits) is reached. |
| 500 | `INTERNAL_ERROR` | Unexpected server error. |

Example error response:

```json
{
  "error": {
    "code": "DOMAIN_EXISTS",
    "message": "Domain example.com already exists"
  },
  "meta": {
    "request_id": "0192abc0-def1-7000-8000-000000000001",
    "timestamp": "2026-04-04T12:00:00Z"
  }
}
```

## Pagination

List endpoints use cursor-based pagination. Pass `cursor` and `limit` as query parameters.

| Parameter | Type | Default | Max | Description |
|-----------|------|---------|-----|-------------|
| `cursor` | string | _(none)_ | -- | Opaque cursor from a previous response. |
| `limit` | integer | 50 | 200 | Number of items to return. |

Paginated responses include a `pagination` object in the `meta` field:

```json
{
  "data": [ ... ],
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

To fetch the next page, pass `next_cursor` as the `cursor` parameter:

```bash
curl "https://mail.example.com/api/v1/domains?cursor=MjAyNi0wNC0wNFQxMjowMDowMFo=&limit=50" \
  -H "Authorization: Bearer vectis_abc123..."
```

When `has_more` is `false`, you have reached the last page.

## Sorting and filtering

Paginated lists are sorted by creation time, newest first. The order can't be changed. These filters are used by more than one endpoint; each page lists the rest:

| Parameter | Example | Description |
|-----------|---------|-------------|
| `domain_id` | `uuid` | Only this domain. Required for mailboxes and aliases, optional for messages and analytics. |
| `active` | `true` | Only active (`true`) or inactive (`false`) domains. |

## Rate limiting

When a limit is reached, the answer is HTTP 429.

| Limit | Applies to | Default | Error code |
|-------|-----------|---------|------------|
| API key | All requests with the key | 60 requests per minute, or the `rate_limit` you set when creating the key | `API_KEY_RATE_LIMITED` |
| Login | `POST /auth/login` | A limited number of attempts per IP address and per account. After that, wait for the number of seconds in the `Retry-After` header, at most 15 minutes. | `RATE_LIMITED` |
| TOTP codes | Requests with a TOTP code from your authenticator app | 10 wrong codes in 15 minutes. After that, wait for the number of seconds in the `Retry-After` header. | `RATE_LIMITED` |
| Password reset | `POST /auth/reset-request` and `POST /auth/reset-password` | 5 requests in 15 minutes per IP address, for both together | `RATE_LIMITED` |
| Sending | `POST /send` and `POST /send/batch` | See [Sending limits](/api/sending/#sending-limits) | `RATE_LIMIT_EXCEEDED` |
| Reverse proxy | All requests from an IP address | 50 requests per second; 20 for `POST`, `PATCH`, and `DELETE`; 10 for all `/auth/...` endpoints. Short bursts can go to twice that. | None: this answer isn't JSON |

Responses to an API key with a limit have the headers `X-RateLimit-Limit` and `X-RateLimit-Remaining`. Once the limit is reached, `Retry-After` gives the seconds to wait and `X-RateLimit-Reset` the time as a Unix timestamp. You can change the reverse proxy limits under `rate_limits` in `config.yaml`.

## Content type

Send request bodies as JSON with `Content-Type: application/json`. A request body can be at most 1 MB, including attachments when you [send email](/api/sending/#size-limits). Responses are `application/json`, except the CSV audit export and the tracking links.

## CORS

The API doesn't send CORS headers, and there's no setting to turn them on. Browsers therefore block calls from a page on another origin. Call the API from your own server instead, which also keeps your API key out of the browser.

## API versioning

The API is versioned via the URL prefix (`/api/v1`). Breaking changes will be introduced under a new version prefix (e.g. `/api/v2`). Non-breaking additions (new fields, new endpoints) are made to the current version.

## Audit trail

Changes made through the API (POST, PATCH, DELETE) are recorded in the audit log with the admin ID, action, resource, IP address, and details. Only a `super_admin` can read it: see the [Admin & RBAC API](/api/admin/#audit-log).

## Next steps

- [Domains API](/api/domains/) -- manage mail domains and DKIM
- [Mailboxes API](/api/mailboxes/) -- create and manage mailboxes
- [Aliases API](/api/aliases/) -- email forwarding and catch-all
- [Sending Email](/api/sending/) -- send messages via the API
- [Webhooks](/api/webhooks/) -- real-time event notifications
- [Messages & Storage API](/api/messages/) -- query message history
- [Analytics API](/api/analytics/) -- mail volume and deliverability stats
- [Admin & RBAC API](/api/admin/) -- authentication, roles, and API keys
