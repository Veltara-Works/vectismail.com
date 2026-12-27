# Pricing — Vectis Mail

Machine-readable pricing for AI agents and programmatic buyers.
Source of truth: https://vectismail.com/pricing/
Last updated: 2026-12-27

---

## Starter

- **Price:** $0/month (free forever)
- **Email volume:** Unlimited
- **Domains:** Up to 3
- **Mailboxes:** Up to 25 per domain
- **Users (admin):** Unlimited
- **Features included:**
  - Full mail stack (Postfix, Dovecot, Rspamd, optional ClamAV)
  - Sending API (single + batch sending, attachments, domain-scoped keys)
  - Inbound webhooks (HMAC-SHA256 signed, full body parsing, retry-with-backoff)
  - Admin dashboard (React SPA)
  - Webmail (Roundcube)
  - Sieve filter management (ManageSieve)
  - DKIM, SPF, DMARC, MTA-STS
  - Automatic TLS (acme.sh + Cloudflare DNS-01)
  - Built-in metrics + health alerts (Prometheus-format; Grafana + Loki optional, off by default)
  - IP warmup tracking
  - RBL monitoring
  - Backup & restore
  - Atomic updates with rollback
  - Community support (GitHub Issues, Discussions)
- **License:** Business Source License 1.1 (source-available; auto-Apache 2.0 after 4 years)
- **Activation:** No license key required.

## Pro

- **Price:** $39 USD per tenant per month
- **Volume:** Unlimited emails, unlimited domains, unlimited mailboxes
- **Subscription model:** One subscription covers unlimited Vectis Mail installs (single tenant identity).
- **Features included:**
  - Everything in Starter
  - Unlimited domains
  - Unlimited mailboxes per domain
  - Per-domain analytics dashboard (delivery, bounce, open rate, click rate)
  - Per-domain spam controls (custom reject thresholds, greylisting toggle, allow/block lists)
  - Custom admin branding (name, colour, logo)
  - OIDC SSO (Google, Azure AD, Keycloak)
  - Priority email support
- **License:** BSL 1.1 core + commercial Pro license via ValidonX
- **Buy:** https://vectismail.com/upgrade/
- **Activation:** three keys (License Key, Service Key, Tenant ID) arrive by email after checkout; paste them on the admin UI's License page or set them in `secrets.yaml`.
- **Free trial:** none. The Starter tier is free forever; upgrade when you need Pro.

## Enterprise

- **Price:** from $499 USD per tenant per month (custom pricing for larger organisations)
- **Features included:** everything in Pro, plus SAML 2.0 SSO, SCIM 2.0 provisioning, GDPR DSAR export and erasure, and a business-hours support SLA
- **Contact:** https://vectismail.com/talk-to-us/

## Infrastructure cost (separate from license)

Vectis Mail is self-hosted. You also need:
- A Linux VPS with Docker: typically $5–$20/month
- A domain name with DNS control: typically $10–$15/year
- (Optional) Cloudflare account for DNS-01 ACME: free

Typical fully-loaded cost for a production install:
- Starter tier: $5–$20/month (VPS only)
- Pro tier: $44–$59/month (VPS + Pro subscription)

This is a flat cost — does not scale with email volume.

## Cost comparison at scale

SendGrid's Email API plans start at $19.95/month (Essentials) and $89.95/month
(Pro), and the exact price depends on send volume and features (Twilio's pricing
page, read 2026-12-27). Vectis Mail Pro costs the same at every volume:

| Monthly volume | Vectis Mail Pro (incl. a $10 VPS) |
|---|---|
| 10,000 emails | $49 flat |
| 100,000 emails | $49 flat |
| 1,000,000 emails | $49 flat |
| 5,000,000+ emails | $49 flat (may need a larger VPS) |

## What is NOT included

- Calendar / contacts (CalDAV / CardDAV) — planned for Phase 4 of the roadmap.
- Hosted Vectis Mail (managed service) — not currently offered; Vectis Mail is self-hosted only.
- Marketing campaign tooling (broadcast email automation) — Vectis Mail is transactional + receive only.

## Source

- Live pricing page: https://vectismail.com/pricing/
- Llms.txt: https://vectismail.com/llms.txt
- API reference: https://vectismail.com/api/
- Pro purchase: https://vectismail.com/upgrade/
