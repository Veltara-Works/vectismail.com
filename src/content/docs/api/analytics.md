---
title: "Analytics API"
description: "Query mail volume statistics, bounce rates, and per-domain breakdowns. Track email opens and clicks via engagement tracking."
---

The Analytics API provides aggregate mail statistics across your domains. Query totals for sent, received, and bounced messages over configurable time periods with per-domain breakdowns.

Analytics needs a Pro license. All endpoints require authentication, except the open and click links themselves. `domain_admin` users can only query analytics for their assigned domains.

## Get analytics

```
GET /api/v1/analytics
```

Returns mail volume statistics for a given time period.

**Query parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `period` | string | `24h` | Time window: `1h`, `24h`, `7d`, `30d`. |
| `granularity` | string | `hourly` | Data point resolution: `hourly` or `daily`. Only used when `domain_id` is set. |
| `domain_id` | string (UUID) | _(none)_ | Filter to a single domain. Omit for all-domain aggregate. |

Messages are counted per clock hour (UTC), and a period includes the hours that start within it. So `1h` returns the current hour up to now, not the last 60 minutes.

### All-domain aggregate

When no `domain_id` is specified, the response includes totals across all accessible domains and a per-domain breakdown.

```bash
curl "https://mail.example.com/api/v1/analytics?period=7d" \
  -H "Authorization: Bearer vectis_abc123..."
```

**Response:**

```json
{
  "data": {
    "period": "7d",
    "totals": {
      "sent": 1542,
      "received": 3891,
      "bounced": 23,
      "spam": 0,
      "failed": 0,
      "size_bytes": 2147483648,
      "bounce_rate": 1.4915693904020753,
      "spam_rate": 0
    },
    "domains": [
      {
        "domain_id": "0192abc0-def1-7000-8000-000000000001",
        "domain_name": "example.com",
        "sent": 1200,
        "received": 3100,
        "bounced": 18,
        "spam": 0,
        "failed": 0,
        "size_bytes_total": 1610612736
      },
      {
        "domain_id": "0192abc0-def1-7000-8000-000000000002",
        "domain_name": "company.org",
        "sent": 342,
        "received": 791,
        "bounced": 5,
        "spam": 0,
        "failed": 0,
        "size_bytes_total": 536870912
      }
    ]
  },
  "meta": { "request_id": "...", "timestamp": "..." }
}
```

**Totals fields:**

| Field | Type | Description |
|-------|------|-------------|
| `sent` | integer | Messages sent with the [Sending API](/api/sending/). |
| `received` | integer | Inbound messages received, without those marked as spam. |
| `bounced` | integer | Bounces of messages sent with the Sending API, one per recipient. |
| `spam` | integer | Always `0` at the moment. |
| `failed` | integer | Messages sent with the Sending API that the server gave up on after 5 days, one per recipient (since v0.1.70). |
| `size_bytes` | integer | Total inbound message size in bytes. |
| `bounce_rate` | number | Bounced / sent * 100 (percentage, not rounded). |
| `spam_rate` | number | Always `0` at the moment. |

Mail sent from webmail or a mail app isn't counted. In the entries per domain, the size is called `size_bytes_total`.

### Single-domain time series

When `domain_id` is specified, the response includes granular time-series data. Each entry covers one hour, whose start is in `hour`. Hours without mail have no entry.

```bash
curl "https://mail.example.com/api/v1/analytics?domain_id=0192abc0-...&period=24h&granularity=hourly" \
  -H "Authorization: Bearer vectis_abc123..."
```

**Response (hourly granularity):**

```json
{
  "data": {
    "domain_id": "0192abc0-def1-7000-8000-000000000001",
    "period": "24h",
    "granularity": "hourly",
    "stats": [
      {
        "id": "0192abc0-def1-7000-8000-000000000070",
        "domain_id": "0192abc0-def1-7000-8000-000000000001",
        "hour": "2026-04-03T12:00:00Z",
        "sent": 45,
        "received": 120,
        "bounced": 1,
        "spam": 0,
        "failed": 0,
        "size_bytes_total": 15728640
      },
      {
        "id": "0192abc0-def1-7000-8000-000000000071",
        "domain_id": "0192abc0-def1-7000-8000-000000000001",
        "hour": "2026-04-03T13:00:00Z",
        "sent": 52,
        "received": 98,
        "bounced": 0,
        "spam": 0,
        "failed": 0,
        "size_bytes_total": 12582912
      }
    ]
  },
  "meta": { "request_id": "...", "timestamp": "..." }
}
```

```bash
curl "https://mail.example.com/api/v1/analytics?domain_id=0192abc0-...&period=30d&granularity=daily" \
  -H "Authorization: Bearer vectis_abc123..."
```

**Response (daily granularity):** `hour` is the start of the day, in UTC.

```json
{
  "data": {
    "domain_id": "0192abc0-def1-7000-8000-000000000001",
    "period": "30d",
    "granularity": "daily",
    "stats": [
      {
        "id": "",
        "domain_id": "0192abc0-def1-7000-8000-000000000001",
        "hour": "2026-03-06T00:00:00Z",
        "sent": 180,
        "received": 450,
        "bounced": 3,
        "spam": 0,
        "failed": 0,
        "size_bytes_total": 94371840
      }
    ]
  },
  "meta": { "request_id": "...", "timestamp": "..." }
}
```

## Engagement tracking

Vectis supports opt-in open and click tracking for messages sent with the [Sending API](/api/sending/). Two things are needed:

- Set `enabled: true` under `tracking` in `/etc/vectis/config.yaml`, then check the file and restart the API: `sudo vectis config validate && sudo docker restart vectis-api`. It's off by default, because an open or click is recorded with the recipient's IP address and user agent, which is personal data.
- Send the message with `track_opens` or `track_clicks` set to `true`. The API then inserts a transparent 1x1 tracking pixel for opens, or rewrites the links for clicks. Only the HTML body can be tracked.

Recorded events are kept without a time limit by default. To delete them automatically after a number of days, set `tracking_event_days` under `retention` in `config.yaml` and restart the API in the same way.

### Open tracking

```
GET /api/v1/track/open/{token}
```

This is a public endpoint (no authentication) that returns a 1x1 transparent GIF. When an email client loads the pixel, Vectis records the open event.

The tracking URL is embedded in HTML emails as an `<img>` tag:

```html
<img src="https://mail.example.com/api/v1/track/open/{token}" width="1" height="1" />
```

The `{token}` is an HMAC-signed token encoding the message ID. It cannot be forged or tampered with. The endpoint returns the GIF even when the token isn't valid.

### Click tracking

```
GET /api/v1/track/click/{token}?url={target}
```

This is a public endpoint that records the click and redirects (HTTP 302) to the target URL. The token is only valid for exactly this URL, so the link can't be changed to lead somewhere else.

Links in HTML emails are rewritten to pass through the tracking endpoint:

```html
<!-- Original -->
<a href="https://example.com/page">Click here</a>

<!-- Rewritten -->
<a href="https://mail.example.com/api/v1/track/click/{token}?url=https%3A%2F%2Fexample.com%2Fpage">Click here</a>
```

### Tracking statistics

```
GET /api/v1/tracking/stats
```

Returns the opens and clicks for one domain. Requires `admin` or `super_admin` role.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `domain_id` | string (UUID) | Yes | The domain to query. |
| `period` | string | No | Time window: `1h`, `24h` (default), `7d`, `30d`. |

```bash
curl "https://mail.example.com/api/v1/tracking/stats?domain_id=0192abc0-...&period=7d" \
  -H "Authorization: Bearer vectis_abc123..."
```

**Response:**

```json
{
  "data": {
    "domain_id": "0192abc0-def1-7000-8000-000000000001",
    "period": "7d",
    "from": "2026-03-28T12:00:00Z",
    "to": "2026-04-04T12:00:00Z",
    "opens": 318,
    "clicks": 74,
    "messages_opened": 201,
    "messages_clicked": 52
  },
  "meta": { "request_id": "...", "timestamp": "..." }
}
```

`opens` and `clicks` count every event, `messages_opened` and `messages_clicked` count each message once. Some mail apps load images automatically or not at all, so opens are only an estimate.

### Tracking for one message

```
GET /api/v1/tracking/messages/{message_id}
GET /api/v1/tracking/messages/{message_id}/events
```

Both require the `admin` or `super_admin` role. The first returns the totals for a message, the second its latest events (up to 200), newest first. `{message_id}` is the message ID that the Sending API returned.

```bash
curl https://mail.example.com/api/v1/tracking/messages/5f2c8a1be04d4c7f9a36d1e07b52c493.1775304000123456789@mail.example.com \
  -H "Authorization: Bearer vectis_abc123..."
```

**Response:**

```json
{
  "data": {
    "message_id": "5f2c8a1be04d4c7f9a36d1e07b52c493.1775304000123456789@mail.example.com",
    "opens": 3,
    "unique_opens": 1,
    "clicks": 1,
    "unique_clicks": 1,
    "first_open_at": "2026-04-04T12:10:00Z",
    "last_open_at": "2026-04-05T07:30:00Z",
    "first_click_at": "2026-04-04T12:11:00Z",
    "last_click_at": "2026-04-04T12:11:00Z"
  },
  "meta": { "request_id": "...", "timestamp": "..." }
}
```

`unique_opens` and `unique_clicks` count different IP addresses. Each entry in the list of events has `id`, `domain_id`, `message_id`, `event_type` (`open` or `click`), `target_url` (clicks only), `user_agent`, `ip_address`, and `created_at`.

## Errors

| Code | Status | Description |
|------|--------|-------------|
| `INVALID_PERIOD` | 400 | Period must be `1h`, `24h`, `7d`, or `30d`. |
| `INVALID_GRANULARITY` | 400 | Granularity must be `hourly` or `daily`. |
| `MISSING_DOMAIN_ID` | 400 | Tracking statistics need a `domain_id`. |
| `FORBIDDEN` | 403 | No access to the requested domain or message. |
| `FEATURE_NOT_AVAILABLE` | 403 | Analytics needs a Pro license. |
| `LICENSE_EXPIRED` | 403 | The license has ended. |
| `NOT_FOUND` | 404 | No message with this message ID. |

## Related

- [Messages & Storage API](/api/messages/) -- individual message metadata
- [Webhooks](/api/webhooks/) -- real-time event notifications
- [Sending Email](/api/sending/) -- outbound mail that feeds analytics
