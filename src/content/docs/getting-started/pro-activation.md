---
title: Activating Pro
description: "How to activate Vectis Mail Pro after checkout: paste the three keys from your welcome email to unlock unlimited domains and mailboxes, analytics and SSO."
howToName: Activate Vectis Mail Pro
howToSteps:
  - name: Get your subscription details
    url: "#step-1--get-your-subscription-details"
    text: Open the welcome email we sent after checkout. It contains your License Key, Service Key and Tenant ID.
  - name: Open the License page
    url: "#step-2--open-the-license-page"
    text: In the Vectis admin UI, click License in the left-hand sidebar (or go to /admin/license).
  - name: Activate
    url: "#step-3--activate"
    text: Click "Already purchased? Paste credentials", paste the three keys and click Activate Pro. Vectis verifies the license against ValidonX and stores entitlements.
  - name: Verify the gates flipped
    url: "#step-4--verify-the-gates-flipped"
    text: Confirm the tier shows as Pro on /admin and that Pro features (per-domain analytics, OIDC SSO, advanced spam controls) are now accessible.
---

This guide walks through activating Pro on an installed Vectis server. You
need the welcome email we sent after checkout. Not a Pro customer yet?
[Subscribe first](/upgrade/).

## Activation at a glance

1. **[Get your subscription details](#step-1--get-your-subscription-details)** from your welcome email: License Key, Service Key and Tenant ID.
2. **[Open the License page](#step-2--open-the-license-page)** in the Vectis admin UI.
3. **[Activate](#step-3--activate)** by pasting the three keys, then clicking **Activate Pro**.
4. **[Verify the gates flipped](#step-4--verify-the-gates-flipped)** by checking that Pro features (analytics, OIDC SSO, advanced spam) are now accessible.

## What activation does

By default, Vectis runs in **Starter (Free) mode** — up to 3 domains, up to
25 mailboxes per domain, and the full set of mail-platform features
(webmail, sending API, monitoring, backups). Pro features are gated until
the server is registered with ValidonX, our licensing service.

Activating Pro:

- Removes the 3-domain and 25-mailbox-per-domain caps (becomes unlimited).
- Unlocks the per-domain analytics dashboard.
- Unlocks per-domain spam controls: reject thresholds, greylisting, allow and
  block lists.
- Unlocks OIDC SSO and custom branding for the admin UI.
- Enables priority email support tickets.
- No mail downtime — features unlock immediately, no service restart.

## One subscription, many installs

Pro is billed at **$39 USD per tenant per month**, where a tenant is your
organisation. A single subscription authorises **all Vectis installs
operated by your organisation** — production, staging, multi-region,
branch deployments. You activate each Vectis install by pasting the same
three keys on its License page.

If your deployment shape is "one Vectis server", the subscription
covers it as expected. If you run multiple Vectis installs under the
same business, you still only pay one subscription. Per-install
license scoping (so a single compromised install can be revoked
without impacting the rest) is on the v0.1.x roadmap.

## Step 1 — Get your subscription details

Right after checkout we email you the three keys Vectis needs, at the
address you gave at checkout:

- **License Key** — starts with `VLDX-`.
- **Service Key** — starts with `vx_`. Treat it like a password: it
  authenticates all your organisation's Vectis installs. It is shown only
  in this email, so keep the email somewhere safe.
- **Tenant ID** — identifies your organisation. One tenant covers every
  Vectis install you operate.

The email also has your Stripe subscription reference and a link for
managing your subscription.

Can't find the email? Check your spam folder, then
[contact support](/contact/?reason=support) and give the address you used at
checkout. A lost Service Key can't be shown again, only replaced.

## Step 2 — Open the License page

In your Vectis admin UI:

1. Sign in as a **super admin** account (the one created during install).
2. From the left-hand sidebar, click **License**. The page is only visible
   to super admins.
3. The current tier reads **FREE**.

## Step 3 — Activate

1. Click **Already purchased? Paste credentials**.
2. Paste the License Key, Service Key and Tenant ID from the email.
3. Click **Activate Pro**.

Most servers can leave the fields under **Advanced (optional)** blank.
Subscription ID and Server ID are only labels, and Base URL defaults to
`https://api.validonx.com`.

On v0.1.69 and earlier, the form also mentions a ValidonX dashboard. There is no
customer sign-in there: the welcome email is the only place your keys appear.

The server validates the keys against ValidonX in real time. If the
subscription is active and the keys match, the page shows **PRO** and
**active**, the date your cached entitlements expire, and the days of grace
remaining if ValidonX becomes unreachable.

If activation fails, the page explains why. Common causes are a typo in the
Service Key, an expired or cancelled subscription, or ValidonX being briefly
unreachable. Vectis stays in Starter mode until activation succeeds.

## Step 4 — Verify the gates flipped

A quick sanity check after activation:

- The **Domains** page no longer caps creation at 3.
- The **/api/v1/analytics** endpoint returns data instead of `403`.
- The OIDC login redirect flows to your provider rather than returning
  an upgrade-required error.

The cached entitlements refresh automatically as the orchestrator polls
ValidonX. The first refresh after activation is immediate; subsequent
checks happen periodically and on demand via the **Re-validate now**
button on the License page.

## Offline grace period

Vectis caches entitlements in Postgres. If ValidonX becomes unreachable
(network outage, ValidonX maintenance) Vectis keeps Pro features running
**through your current paid period** (the license's paid-through date)
while it retries refreshes in the background. Past that point without a
successful refresh, Pro endpoints return `LICENSE_EXPIRED` until the
server can reach ValidonX again.

This means a Vectis install survives ValidonX outages within the paid
period without disrupting mail delivery (which is never gated) or Pro
features (which keep working until the paid-through date).

## Cancelling or moving to a different subscription

To cancel your subscription, use the link for managing it in your welcome
email. You keep Pro until the end of the billing period, then the server
falls back to Starter mode.

To take Pro off one server, for example before you retire it:

1. Open the **License** page.
2. Click **Remove license**.
3. Confirm in the dialog.

This doesn't cancel the subscription. The server reverts immediately to
Starter mode. **Existing data is
preserved** — domains and mailboxes beyond the Starter limits remain in
place and operational. Only the *creation* of new domains and mailboxes
past those limits is blocked from that point. Aliases have no limit.

Because one tenant subscription covers all your Vectis installs, you
do **not** need to remove the license to bring up a second install —
just paste the same three keys on the new server's License page
and it activates as Pro under the same subscription.

### Coming back to Pro

If your subscription ended and you [subscribe again](/upgrade/), you get
three new keys. The old ones don't start working again. While the old license
is still on the server, the License page has no fields for new keys, so click
**Remove license** first and then follow [Step 3](#step-3--activate).

## Activating via secrets.yaml (advanced / scripted)

For fully automated deploys you can pre-populate ValidonX credentials in
`/etc/vectis/secrets.yaml`:

```yaml
validonx:
  base_url: https://api.validonx.com
  service_key: ""
  tenant_id: ""
  subscription_id: ""
  server_id: ""
  license_key: ""
```

When the API container starts, it reads the validonx_config DB row first
(set by the License page), falling through to `secrets.yaml`. Either
source provides the credentials; the DB takes precedence when both are
populated.

**Remove license** only clears keys that were entered on the License page. To
change keys that are in `secrets.yaml`, edit the file and restart the API
container with `docker restart vectis-api`.

For most deployments the admin UI flow is the recommended path.
