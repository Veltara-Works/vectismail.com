# Install — Vectis Mail

Machine-readable installation summary for AI agents and operators.
Full installation guide: https://vectismail.com/getting-started/installation/
Last updated: 2026-12-27

---

## System requirements

| Profile | Minimum | Recommended | Notes |
|---|---|---|---|
| **Dev / test** | 2 vCPU · 4 GB RAM · 40 GB SSD | — | Works for low-volume personal use; observability stack may strain memory |
| **Production small** | 2 vCPU · 4 GB RAM · 40 GB SSD | 4 vCPU · 8 GB RAM · 80 GB SSD | Up to a few thousand emails/day |
| **Production standard** | 4 vCPU · 8 GB RAM · 80 GB SSD | 4 vCPU · 8 GB RAM · 100 GB SSD | The published baseline. Comfort zone for Rspamd, ClamAV, full observability |
| **Production heavy** | 8 vCPU · 16 GB RAM · 200 GB SSD | 8 vCPU · 16 GB RAM · 500 GB SSD | High-volume sending, hundreds of mailboxes |

- **OS:** Ubuntu 22.04 LTS or 24.04 LTS (other Linux distros with Docker may work — not officially supported yet)
- **Docker:** version 24+ with Docker Compose v2
- **Network:** ports 25, 80, 443, 465, 587, 993, 995 open inbound; outbound 25, 53, 80, 443
- **DNS control** required (for MX, SPF, DKIM, DMARC, ACME challenge)

## Install on a fresh Ubuntu VPS

```bash
# 1. Download Vectis and install Docker. Asks for the mail hostname and admin email,
#    detected from reverse DNS where possible, and generates every secret.
curl -fsSL https://get.vectismail.com | sudo bash

# 2. Check the OS, memory, ports and outbound port 25
sudo vectis preflight

# 3. Start the mail server (12 steps, usually 1-3 minutes)
sudo vectis install

# 4. Open the admin URL it prints, log in and follow the Setup Wizard
```

`vectis install`:

1. Generates Postfix, Dovecot, Rspamd and Traefik configs
2. Pulls signed images from `ghcr.io/veltara-works/vectis-*`
3. Starts Postgres and runs database migrations
4. Creates the admin account and prints its password once
5. Starts the rest of the stack (10 containers by default)
6. Obtains a Let's Encrypt certificate once DNS resolves

The Setup Wizard then adds your first domain, generates its DKIM key, shows the DNS records, verifies them, creates a mailbox and checks deliverability.

## DNS records you'll need to add

For each domain you add, the Setup Wizard shows the DNS records to publish. Typical:

| Record type | Host | Value | Required for |
|---|---|---|---|
| **MX**     | `yourdomain.com`           | `10 mail.yourdomain.com`            | Receiving mail |
| **A**      | `mail.yourdomain.com`      | `<your VPS IP>`                     | Server reachable |
| **TXT (SPF)** | `yourdomain.com`        | `v=spf1 ip4:<your VPS IP> mx ~all`  | Outbound authentication |
| **TXT (DKIM)** | `<selector>._domainkey.yourdomain.com` | Vectis-generated public key | Outbound authentication |
| **TXT (DMARC)** | `_dmarc.yourdomain.com`| `v=DMARC1; p=quarantine; rua=mailto:dmarc@yourdomain.com` | Authentication policy |
| **PTR (reverse)** | `<your VPS IP>` (set with your VPS provider) | `mail.yourdomain.com` | Inbox delivery rates |

Vectis verifies all of the above from the admin UI's Deliverability section after publication.

## Upgrade path

```bash
# Preview the update to the latest stable release (images, config changes)
sudo vectis update plan

# Apply it
sudo vectis update apply
```

`vectis update apply` runs the 6-phase atomic orchestrator: snapshot → migrate → pull → deploy → health-check → complete. If any phase fails, it goes back to the previous version automatically.

## Pro license activation

1. Buy a Pro subscription at https://vectismail.com/upgrade/
2. A welcome email brings three keys: License Key, Service Key and Tenant ID. Keep the email safe: the Service Key is shown only there
3. At `https://mail.yourdomain.com/admin/license`, click "Already purchased? Paste credentials" and paste the three keys
4. Pro features unlock within seconds; the license cache refreshes every 5 minutes

## Backup

Backups run automatically via the orchestrator. To create an ad-hoc backup:

```bash
sudo vectis backup create
```

Output is an AES-256-GCM encrypted tarball in `/var/vectis/backups/`. Restore with:

```bash
sudo vectis backup restore /var/vectis/backups/<file> --confirm
```

Accounts, settings and DKIM keys come from the backup, mail is added to what is there. Versions before v0.1.72 need two more steps for mail and DKIM signing: https://vectismail.com/cli/commands/#vectis-backup-restore

See the disaster-recovery runbook in the operator docs: https://github.com/Veltara-Works/vectis/blob/main/docs/notes/disaster-recovery-runbook.md

## Verification post-install

After install, verify:

- **Health:** `https://mail.yourdomain.com/api/v1/health` returns 200 with `status: healthy`
- **Send a test message:** admin UI → Mailboxes → click any mailbox → "Send test"
- **External delivery:** send to a gmail.com / outlook.com address and check `Authentication-Results: dkim=pass spf=pass dmarc=pass`
- **Container status:** `sudo docker ps` shows all 14 (or 10) `vectis-*` containers as `(healthy)`

## Common install gotchas

- **Outbound port 25 blocked** — many VPS providers (DigitalOcean, GCP, AWS) block port 25 by default. Open a support ticket BEFORE you finish the install.
- **Reverse DNS (PTR)** — most providers require a ticket to set this. Configure it before going live or your outbound mail goes to spam.
- **Cloudflare proxying mail.<domain>** — turn off the proxy (grey-cloud) for the `mail.` subdomain; Cloudflare doesn't proxy SMTP and breaks STARTTLS.
- **First-message greylisting** — Rspamd's default greylisting delays the first message from new senders by 5 minutes. Expected behaviour; adjust per-domain in Pro.

## Uninstall

```bash
sudo vectis uninstall
```

Stops all containers, removes networks, and offers to wipe `/var/lib/vectis/` (data) and `/etc/vectis/` (config). Backups in `/var/lib/vectis/backups/` are retained by default unless you confirm full removal.

## Related files

- Full install guide: https://vectismail.com/getting-started/installation/
- Architecture overview: https://vectismail.com/architecture/overview/
- [llms.txt](https://vectismail.com/llms.txt) — AI-agent overview
- [security.md](https://vectismail.com/security.md) — security posture
- [api.md](https://vectismail.com/api.md) — API summary post-install
