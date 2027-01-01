# API — Vectis Mail

Machine-readable REST API summary for AI agents and developers.
Full reference: https://vectismail.com/api/
Last updated: 2027-01-01

---

## Base URL

```
https://<your-vectis-host>/api/v1/
```

Every Vectis Mail install exposes its own API surface — there is no centralised vectismail.com API for end-user installs (that's the point of self-hosting). Replace `<your-vectis-host>` with the hostname of your Vectis Mail install (e.g. `mail.your-domain.com`).

## Authentication

Two ways to sign in. Both work for the same endpoints, except where a key is restricted to specific domains.

### API keys (for programs)

```
Authorization: Bearer vectis_<64 hexadecimal characters>
```

- Created in the admin dashboard or with `POST /api/v1/api-keys`; the full key is shown once
- Has the role of the admin who created it, and can be restricted to specific domains (`scoped_domain_ids`)
- Revocable independently; optional expiry; own rate limit
- A restricted key gets `API_KEY_DOMAIN_SCOPE` (403) from endpoints that don't belong to one domain, such as creating a domain, admins, or the audit log

### Session cookie (admin dashboard)

- Set by `POST /api/v1/auth/login` with `email` and `password`, plus a TOTP code if the admin has turned it on
- Roles: `super_admin`, `admin`, `domain_admin` (assigned domains only)
- Single sign-on with OIDC (Pro) and SAML (Enterprise)

## Endpoints

### Sending

- `POST /api/v1/send`: one message. Fields: `from` (`{"email", "name"}`), `to`, `cc`, `bcc` (lists of `{"email", "name"}`), `reply_to`, `subject`, `text_body`, `html_body`, `attachments`, `headers`, `track_opens`, `track_clicks`
- `POST /api/v1/send/batch`: up to 100 messages in `messages`, each processed independently
- Custom header names must start with `X-`
- A request can be at most 1 MB, including attachments

### Webhooks

- `GET / POST /api/v1/webhooks`, `DELETE /api/v1/webhooks/{id}`. A webhook can't be edited: delete it and create a new one
- Outbound events: `mail.sent`, `mail.delivered`, `mail.bounced`, `mail.failed`, `mail.complained`
- Inbound events: `mail.received` (metadata), `mail.received.full` (parsed body and attachments)
- Up to 5 attempts within about 15 minutes, with growing pauses. The URL must use `https://`

### Domains

- `GET    /api/v1/domains`: list domains
- `POST   /api/v1/domains`: create a domain, with its DKIM key and DNS records in the answer
- `GET    /api/v1/domains/{id}`: one domain
- `PATCH  /api/v1/domains/{id}`: change settings
- `DELETE /api/v1/domains/{id}`: delete a domain. Refused with 409 while it still has mailboxes or aliases
- `GET    /api/v1/domains/{id}/dns`: every DNS record to publish (v0.1.74 or newer)
- `GET    /api/v1/domains/{id}/dkim`: the DKIM record
- `POST   /api/v1/domains/{id}/dkim/generate`: create the DKIM key of a domain that has none
- `POST   /api/v1/domains/{id}/dkim/rotate`: create a new DKIM key and get its DNS record. Mail stays signed with the current key (v0.1.75 or newer)
- `POST   /api/v1/domains/{id}/dkim/activate`: switch to the new key once its record is published. `DELETE /api/v1/domains/{id}/dkim/next` cancels it instead (v0.1.75 or newer)
- `GET    /api/v1/domains/{id}/deliverability`: check MX, SPF, DKIM, DMARC, and PTR
- `POST   /api/v1/domains/{id}/verify`: check the ownership record

### Mailboxes

- `GET    /api/v1/mailboxes?domain_id={id}`: list the mailboxes of a domain
- `POST   /api/v1/mailboxes`: create a mailbox. Refused with 409 if an earlier mailbox with the address left mail, until `existing_mail` is `delete` or `keep` (v0.1.75 or newer)
- `GET / PATCH /api/v1/mailboxes/{id}`: read or change one (password, display name, quota, active)
- `DELETE /api/v1/mailboxes/{id}`: delete the mailbox and its mail. Needs the header `X-Confirm-Delete: true`

### Aliases

- `GET    /api/v1/aliases?domain_id={id}`: list the aliases of a domain
- `POST   /api/v1/aliases`: create an alias. An empty `source_local_part` makes a catch-all
- `GET / PATCH / DELETE /api/v1/aliases/{id}`: read, change, or delete one

### Messages

- `GET /api/v1/messages`, `GET /api/v1/messages/{id}`: sent and received messages (metadata)
- Filters include `domain_id`, `direction`, `sender`, and `search` (words in the subject and sender)

### Analytics (Pro)

- `GET /api/v1/analytics`: mail volume and delivery, with `domain_id`, `period`, and `granularity`
- `GET /api/v1/tracking/stats`, `GET /api/v1/tracking/messages/{message_id}`: opens and clicks

### Admin

- `GET / POST /api/v1/admins`, `PATCH / DELETE /api/v1/admins/{id}`: admins and roles (changes: `super_admin` only)
- `GET / POST /api/v1/api-keys`, `DELETE /api/v1/api-keys/{id}`: API keys
- `GET /api/v1/audit`, `GET /api/v1/audit/export`: audit log (`super_admin` only)
- `GET /api/v1/health`, `GET /api/v1/version`: no sign-in needed

## Limits

- API key: 60 requests per minute, or the `rate_limit` set when creating the key. Then 429 `API_KEY_RATE_LIMITED` with `Retry-After`
- Sending: 100 recipients per message; 500 recipients per hour and mailbox; 1,000 per hour and domain for senders without a mailbox
- Details: https://vectismail.com/api/#rate-limiting and https://vectismail.com/api/sending/#sending-limits

## Response format

Successful answers have the payload in `data`. Errors look like this:

```json
{
  "error": {
    "code": "DOMAIN_EXISTS",
    "message": "Domain example.com already exists"
  },
  "meta": { "request_id": "...", "timestamp": "..." }
}
```

`error.details` can give more context.

## Pagination

Lists use cursors:

```
GET /api/v1/messages?limit=50&cursor=MjAyNi0wNC0wNFQx...
```

`meta.pagination` has `has_more` and, if there is another page, `next_cursor`. `limit` is 50 by default and at most 200.

## Webhook signing

Every webhook delivery has the header `X-Vectis-Signature`: the HMAC-SHA256 of the raw request body, hex-encoded, made with the webhook's `secret`. Compute it over the raw body, compare it in constant time, and refuse the request if it differs. `X-Vectis-Delivery` stays the same when a delivery is repeated, so use it to ignore duplicates.

## Authentication for the licensing channel (vendor side)

Vectis Mail installs communicate with `api.validonx.com` (operated by Veltara Works) for Pro license verification:

- `POST https://api.validonx.com/api/v1/integration/licensing/resolve`
- Auth: `X-API-Key: <service_key>` header
- Body: `{license_key, features?}`
- 5-minute cache TTL on the install side
- Offline grace through the current paid period (the license's paid-through date)
- Carries no end-user data — only the install's license key

End users don't interact with this endpoint; their Vectis Mail install does it on their behalf.

## SDKs

There is no official SDK: use any HTTP client.

## API stability commitment

- **v0.x** — pre-1.0; breaking changes possible between minor versions but documented in release notes
- **v1.0+** (target: Phase 4) — semver-strict; breaking changes only at major versions

Current breaking-change policy + release notes: https://vectismail.com/release-notes/

## Related files

- [llms.txt](https://vectismail.com/llms.txt) — AI-agent overview with API context
- [llms-full.txt](https://vectismail.com/llms-full.txt) — long-form reference including more API examples
- [security.md](https://vectismail.com/security.md) — authentication and authorization model
- Full API reference: https://vectismail.com/api/
