---
title: "CLI Commands"
description: "Complete reference for all Vectis CLI commands: preflight, install, status, health, config, domain, mailbox, logs, update, and backup."
---

This page documents every `vectis` CLI command, its flags, input/output, and usage examples.

## Installation commands

### vectis preflight

Runs pre-flight checks without making any changes to the system. Validates OS, hardware, network, DNS, ports, and Docker availability.

On a server that already has an `/etc/vectis/secrets.yaml` (a reinstall, or a box set up by hand), it also checks that file for development and example credentials, the `vectis_dev_*` and `CHANGE_ME*` values that are public in the repository. A match fails the check and lists the field names to replace; values are never printed. There is one exception: `api.admin_password` set to exactly `CHANGE_ME_admin_password` is allowed, because the installer leaves that marker in place so `vectis admin init` can generate the admin password. A fresh server has no `secrets.yaml` yet and passes. Run it as root so the file can be read.

```bash
vectis preflight
```

**Flags:**

| Flag | Description |
|------|-------------|
| `--config PATH` | Validate a pre-written `config.yaml` alongside system checks. |

**Example output (success):**

```
Vectis Pre-Flight Check
=======================
OS:          Ubuntu 24.04 LTS          PASS
CPU:         4 vCPU                    PASS
RAM:         8 GB                      PASS
Disk:        80 GB (72 GB free)        PASS
IPv4:        203.0.113.10              PASS
IPv6:        2001:db8::1               PASS
Hostname:    mail.example.com          PASS
DNS A:       203.0.113.10 -> matches   PASS
DNS AAAA:    2001:db8::1 -> matches    PASS
Port 25:     available                 PASS
Port 80:     available                 PASS
Port 443:    available                 PASS
Port 587:    available                 PASS
Port 993:    available                 PASS
SMTP out:    port 25 reachable         PASS
Docker:      not installed (will install) PASS
Secrets:     none yet (fresh install)  PASS

Ready to install Vectis.
Run: vectis install
```

**Example output (failure):**

```
Vectis Pre-Flight Check
=======================
OS:          Ubuntu 24.04 LTS          PASS
CPU:         1 vCPU                    FAIL  Minimum 2 vCPU required
RAM:         2 GB                      FAIL  Minimum 4 GB recommended (2 GB without ClamAV)
Port 80:     in use by apache2         FAIL  Stop apache2: sudo systemctl stop apache2 && sudo systemctl disable apache2
SMTP out:    port 25 blocked           FAIL  Connection timed out. Usually the provider blocks it (or check this server's firewall): https://vectismail.com/guides/port-25-blocked/

2 checks failed, 2 warnings. Fix the above issues before installing.
```

**Exit codes:** `0` = all checks pass, `1` = one or more checks failed.

---

### vectis install

Performs full installation on a fresh server.

```bash
# Interactive (prompts for hostname, admin email, initial domain)
vectis install

# Unattended
vectis install --config /path/to/config.yaml --secrets /path/to/secrets.yaml
```

**Flags:**

| Flag | Description |
|------|-------------|
| `--config PATH` | Path to pre-written config.yaml. |
| `--secrets PATH` | Path to pre-written secrets.yaml. |

**Example output:**

```
Installing Vectis...

[1/8] Installing Docker Engine + Compose... done
[2/8] Configuring Docker (log rotation, IPv6)... done
[3/8] Generating config.yaml... done
[4/8] Generating secrets.yaml... done
[5/8] Generating initial docker-compose.yml... done
[6/8] Pulling container images... done (4m 12s)
[7/8] Starting services... done
[8/8] Running health checks... all services healthy

============================================
  Vectis is ready!

  Admin URL:   https://mail.example.com/admin
  Admin email: admin@example.com
  Password:    Kj7#mP9$xR2q

  IMPORTANT: Change this password immediately.

  Next steps:
  1. Log in to the admin panel
  2. Add your DNS records (shown in Deliverability section)
  3. Create your first mailbox
============================================
```

**Exit codes:** `0` = install complete, `1` = install failed (includes cleanup instructions).

## Status and health commands

### vectis status

Shows the status of all Vectis services.

```bash
vectis status
```

**Example output:**

```
Vectis Status
=============
Service        Status     Uptime      CPU     Memory
-----------------------------------------------------
postfix        healthy    14d 3h      0.2%    48 MB
dovecot        healthy    14d 3h      0.1%    92 MB
rspamd         healthy    14d 3h      1.4%    312 MB
clamav         healthy    14d 3h      0.0%    1.2 GB
postgres       healthy    14d 3h      0.3%    156 MB
valkey         healthy    14d 3h      0.1%    42 MB
api            healthy    14d 3h      0.2%    38 MB
traefik        healthy    14d 3h      0.1%    45 MB
orchestrator   healthy    14d 3h      0.0%    28 MB
```

**Exit codes:** `0` = all services healthy, `1` = one or more unhealthy.

---

### vectis health

Shows detailed health checks with response times.

```bash
# All services
vectis health

# Single service
vectis health --service postfix
```

**Flags:**

| Flag | Description |
|------|-------------|
| `--service NAME` | Show detailed health for a single service. |

**Exit codes:** `0` = all healthy, `1` = one or more unhealthy.

## Configuration commands

### vectis config validate

Validates `config.yaml` and `secrets.yaml` without making any changes.

```bash
vectis config validate
vectis config validate --json
```

**Example output, valid with a warning:**

```
Configuration is valid, with 1 warning(s):
  - rspamd.spamhaus_dqs_key: no Spamhaus DQS key: spam filtering queries Spamhaus's public mirrors, ...
```

**Example output, with errors:**

```
Configuration has 2 validation error(s):
  - api.secret: must be at least 32 characters long
  - rspamd.spamhaus_dqs_key: must be the key from your Spamhaus DQS account (16-63 letters and digits); it is ignored until fixed
```

Warnings never change the exit code. With `--json`, the result is `{"valid": …, "errors": […], "warnings": […]}`, each entry with a `field` and a `message`.

**Exit codes:** `0` = valid (warnings allowed), `1` = a file is missing, unreadable or not valid YAML, `2` = validation errors.

---

### vectis config diff

Shows pending configuration changes as a diff.

```bash
vectis config diff
```

**Example output:**

```
Configuration changes detected:

  postfix/main.cf:
    - smtpd_tls_security_level = may
    + smtpd_tls_security_level = encrypt

  rspamd/local.d/actions.conf:
    - reject = 15;
    + reject = 12;

Service actions required:
  postfix:   reload
  rspamd:    reload
  dovecot:   no change
  clamav:    no change
  traefik:   no change

Run 'vectis config apply' to apply these changes.
```

**Exit codes:** `0` = no changes, `1` = changes pending, `2` = validation error.

---

### vectis config apply

Applies configuration changes: regenerates config files and triggers the appropriate service reloads or restarts.

```bash
vectis config apply
```

**Flags:**

| Flag | Description |
|------|-------------|
| `--dry-run` | Equivalent to `vectis config diff`. |

The API reads `config.yaml` only when it starts, and this command doesn't restart it. So after every change in `config.yaml`, once this command has succeeded, also run:

```bash
sudo docker restart vectis-api
```

Until then, the dashboard and the API work with the old settings.

**Exit codes:** `0` = applied successfully, `1` = partial failure, `2` = validation failed (no changes made).

## Domain management

### vectis domain add

Adds a new domain.

```bash
vectis domain add --name example.com
```

**Flags:**

| Flag | Description |
|------|-------------|
| `--name DOMAIN` | Domain name (required). |
| `--max-mailboxes N` | Maximum number of mailboxes. |
| `--no-dkim` | Skip DKIM key generation. |

**Example output:**

```
Domain example.com created.

Add this DNS TXT record for DKIM:
  Name:  202604._domainkey.example.com
  Value: v=DKIM1; k=rsa; p=MIIBIjANBgkqh...

Also ensure these DNS records exist:
  SPF:   v=spf1 mx a ip4:203.0.113.10 -all
  DMARC: v=DMARC1; p=quarantine; rua=mailto:dmarc@example.com

Check deliverability: vectis domain check example.com
```

---

### vectis domain remove

Removes a domain. Fails if mailboxes or aliases still exist (remove those first). Destructive, so it requires `--confirm`.

```bash
vectis domain remove --name example.com --confirm
```

**Flags:**

| Flag | Description |
|------|-------------|
| `--name NAME` | Domain to remove (required). |
| `--confirm` | Required to proceed with the destructive removal. |

After removal, run `vectis config apply` so DKIM and spam config no longer reference the domain.

---

### vectis domain list

Lists all domains.

```bash
vectis domain list
vectis domain list --active-only
vectis domain list --json
```

**Flags:**

| Flag | Description |
|------|-------------|
| `--active-only` | Show only active domains. |
| `--json` | Output as JSON instead of a table. |

---

### vectis domain check

Runs deliverability checks (SPF, DKIM, DMARC, PTR, TLS) for a domain.

```bash
vectis domain check example.com
```

## Mailbox management

### vectis mailbox add

Creates a new mailbox.

```bash
vectis mailbox add --email alice@example.com --password 'a-long-passphrase' --display-name "Alice Johnson" --quota 2048
```

**Flags:**

| Flag | Description |
|------|-------------|
| `--email ADDRESS` | Full email address (required). |
| `--password PASS` | Password, 8 to 128 characters (required). A shorter or longer one is refused with exit code `2`. |
| `--display-name NAME` | Full name of the mailbox owner. |
| `--quota MB` | Quota in megabytes (default 1024). |

---

### vectis mailbox remove

Deletes a mailbox by email address. Destructive, so it requires `--confirm`. Only the mailbox metadata is removed; the on-disk maildir is owned by Dovecot and left untouched.

```bash
vectis mailbox remove --email alice@example.com --confirm
```

**Flags:**

| Flag | Description |
|------|-------------|
| `--email ADDRESS` | Mailbox to remove (required). |
| `--confirm` | Required to proceed with the destructive removal. |

---

### vectis mailbox list

Lists mailboxes. Without a flag it lists every mailbox across all domains; pass `--domain` to scope to one domain.

```bash
vectis mailbox list
vectis mailbox list --domain example.com
vectis mailbox list --domain example.com --json
```

**Flags:**

| Flag | Description |
|------|-------------|
| `--domain NAME` | Only list mailboxes for this domain (default: all domains). |
| `--json` | Output as JSON instead of a table. |

---

### vectis mailbox suspend-send

Stops a mailbox from sending, over SMTP and through the API. It still receives mail.

```bash
vectis mailbox suspend-send --email alice@example.com --reason "password leaked"
```

**Flags:**

| Flag | Description |
|------|-------------|
| `--email ADDRESS` | Mailbox to suspend (required). |
| `--reason TEXT` | Reason for the abuse log. |

---

### vectis mailbox resume-send

Lets a suspended mailbox send again. From v0.1.71, this also starts its count for the [hourly sending limit](/api/sending/#sending-limits) again.

```bash
vectis mailbox resume-send --email alice@example.com
```

**Flags:**

| Flag | Description |
|------|-------------|
| `--email ADDRESS` | Mailbox that may send again (required). |

## Admin commands

### vectis admin reset-password

Sets a new random password for an admin and prints it once. From v0.1.71, the admin is also signed out everywhere. API keys keep working.

```bash
sudo vectis admin reset-password admin@example.com

# Lost the authenticator app too
sudo vectis admin reset-password admin@example.com --disable-totp
```

Without an email address, the command uses `admin_email` from `secrets.yaml`.

**Flags:**

| Flag | Description |
|------|-------------|
| `--disable-totp` | Also turn two-factor sign-in (TOTP) off, so the new password is enough. Needs v0.1.71 or newer. |

**Exit codes:** `0` = new password set, `1` = error.

## Log viewing

### vectis logs

Streams logs from a specific service.

```bash
vectis logs postfix
vectis logs dovecot --tail 100
vectis logs rspamd --since "2026-04-04T00:00:00Z" --follow
```

**Arguments:** Service name (required). Valid services: `postfix`, `dovecot`, `rspamd`, `clamav`, `postgres`, `valkey`, `api`, `traefik`, `orchestrator`.

**Flags:**

| Flag | Description |
|------|-------------|
| `--tail N` | Show last N lines. |
| `--since TIMESTAMP` | Show logs since this time. |
| `--until TIMESTAMP` | Show logs until this time. |
| `--follow` | Stream new log lines (like `tail -f`). |

## Update commands

### vectis update plan

Checks for available updates and generates an update plan.

```bash
sudo vectis update plan
```

**Example output:**

```
Update plan generated:

  Container changes:
    postfix:   1.2.0 -> 1.3.0
    rspamd:    3.8.0 -> 3.9.0
    api:       0.4.0 -> 0.5.0

  Database migrations:
    042_add_quota_tracking (non-destructive)
    043_add_audit_log_indexes (non-destructive)

  Config changes:
    postfix/main.cf will be regenerated

  No destructive operations.

  Run 'vectis update apply' to execute this plan.
  Plan expires if system state changes before apply.
```

---

### vectis update apply

Executes the stored update plan. Takes a database snapshot before applying.

```bash
sudo vectis update plan
sudo vectis update apply
```

Without a plan, `vectis update apply` stops with an error and changes nothing.

**Exit codes:** `0` = success, `1` = failed but rollback succeeded, `2` = failed and rollback also failed (manual intervention required).

---

### vectis update rollback

Rolls back the last update to the previous snapshot.

```bash
vectis update rollback
```

**Exit codes:** `0` = rollback successful, `1` = rollback failed (critical).

---

### vectis update self

Updates the `vectis` command on the server to the latest release, and restarts the orchestrator and API containers in the version they have.

```bash
sudo vectis update self
```

Run it after an update from the dashboard, because that updates the containers but not the `vectis` command. Until then, [`vectis verify`](#vectis-verify) reports a mismatch, although nothing is wrong. `vectis update apply` updates both.

## Verification commands

### vectis verify

Proves this server runs exactly what was published for its version. It fetches the signed release manifest for the running version, checks its Ed25519 signature, then compares every deployed container image (by registry digest) and the installed `vectis` binary (by SHA-256) against it.

```bash
sudo vectis verify
```

**Example output:**

```
  [PASS] manifest               signed manifest for v0.1.50 verified (Ed25519) from https://dl.vectismail.com/v0.1.50/release.json
  [PASS] image api              sha256:2e50e2e0e10f...
  [PASS] image postfix          sha256:053bd473ac48...
  ...
  [PASS] binary                 /usr/local/bin/vectis sha256 18f4fdceebf1...
vectis verify: PASS: this box runs exactly what was published for v0.1.50
```

Optional services you haven't enabled (webmail, ClamAV, the certificate extractor) are skipped. A missing core service is a failure.

The result of the most recent run is also shown to super admins on the admin dashboard, in the **Release integrity** card. The card never runs the check itself: the API reads the last result file through a read-only mount and the card displays it.

| Card state | Meaning |
|------------|---------|
| verified | The last check passed: the server matches what was published for its version. |
| stale | The last check passed, but it is old enough that the timer may have stopped. |
| FAILED | The server does not match what was published. Investigate now. |
| unverifiable | The check could not establish what this version should run (for example, no network). Not a sign of tampering. |
| not yet | No result has been recorded. Install the timer with `sudo vectis verify install-timer`. |
| unknown | The last result file could not be read. |
| unavailable | The dashboard could not load the result (a network or server error). Run `vectis verify` on the host. |

**Flags:**

| Flag | Description |
|------|-------------|
| `--json` | Print the report as JSON. |
| `--alert-to ADDRESS` | Email this address on a failure, and once when the server matches again. |
| `--alert-from ADDRESS` | Sender for alert emails. Required with `--alert-to`; use an address your mail domain is allowed to send as. |

**Exit codes:** `0` = everything matches, `1` = something does **not** match what was published (treat it as a security alert), `2` = unverifiable, e.g. no network or a development build. An exit code of `2` is never a sign of tampering.

---

### vectis verify install-timer

Installs and enables a systemd timer that runs `vectis verify` every 6 hours for the 48 hours after an update, then daily. Each run is logged to the journal, and failures are emailed if you pass `--alert-to`.

```bash
sudo vectis verify install-timer --alert-to you@example.com --alert-from vectis-verify@example.com
```

## Login protection commands

### vectis fail2ban setup

Blocks addresses that keep guessing passwords, with [Fail2ban](https://github.com/fail2ban/fail2ban) on the host. Servers installed with v0.1.70 or later have it from the start. Run it once on a server that was installed with an older version, and again after you change the SSH port.

If you updated the server from the dashboard, run [`sudo vectis update self`](#vectis-update-self) first: an update from the dashboard doesn't include the `vectis` command itself.

```bash
sudo vectis fail2ban setup
```

| Logins | Blocked after | Blocked ports | Blocked for |
|--------|---------------|---------------|-------------|
| Mailboxes | 10 refused SMTP logins within a day | The mail app ports 465, 587, 993, 995, and 4190 | 1 hour, then twice as long each time it goes on, up to a week |
| SSH | 5 refused logins within 10 minutes | The ports your SSH server uses | 1 hour |

Incoming mail (port 25) is never blocked. For mailboxes, only refused SMTP logins from IPv4 addresses count.

To see which addresses are blocked, or to unblock one:

```bash
sudo fail2ban-client status vectis-mail
sudo fail2ban-client set vectis-mail unbanip 203.0.113.10
```

To never block an address, such as your office, add it to `ignoreip` in `/etc/fail2ban/jail.local` (create the file if it doesn't exist), then run `sudo systemctl restart fail2ban`:

```ini
[DEFAULT]
ignoreip = 127.0.0.1/8 ::1 203.0.113.10
```

To change other settings, such as `maxretry`, put them in `jail.local` under `[vectis-mail]` or `[sshd]`. Under `[DEFAULT]`, they don't change these two. The command replaces `/etc/fail2ban/jail.d/vectis.conf`, but never changes `jail.local`.

**Exit codes:** `0` = mailbox and SSH logins are protected, `1` = something isn't protected. The message says what, and why.

## Backup commands

### vectis backup create

Creates a full backup archive containing the database dump, mail data, configuration, and DKIM keys.

```bash
vectis backup create
vectis backup create --output /path/to/backup.tar.gz
```

**Flags:**

| Flag | Description |
|------|-------------|
| `--output PATH` | Custom backup path. Default: `/var/vectis/backups/vectis-YYYYMMDD-HHMMSS.tar.gz`. |

**Example output:**

```
Creating backup...
  [1/4] Database dump... done (12 MB)
  [2/4] Mail data... done (2.3 GB, 4,812 files)
  [3/4] Configuration... done
  [4/4] DKIM keys... done

Backup saved: /var/vectis/backups/vectis-20260404-120000.tar.gz (2.4 GB)
```

---

### vectis backup list

Lists available backup archives.

```bash
vectis backup list
```

---

### vectis backup restore

Restores from a backup archive. This is a destructive operation that stops all services, replaces all data, and restarts.

```bash
vectis backup restore /var/vectis/backups/vectis-20260404-120000.tar.gz --confirm
```

**Flags:**

| Flag | Description |
|------|-------------|
| `--confirm` | Required to proceed. Prevents accidental restores. |

**Exit codes:** `0` = restore complete, `1` = restore failed.

## Command summary

| Command | Description |
|---------|-------------|
| `vectis preflight` | Run pre-flight system checks. |
| `vectis install` | Install Vectis on a fresh server. |
| `vectis serve` | Start the API server. |
| `vectis status` | Show service status. |
| `vectis health` | Show detailed health checks. |
| `vectis config validate` | Validate configuration files. |
| `vectis config diff` | Show pending config changes. |
| `vectis config apply` | Apply config changes. |
| `vectis domain add` | Add a domain. |
| `vectis domain remove` | Remove a domain. |
| `vectis domain list` | List domains. |
| `vectis domain check` | Run deliverability checks. |
| `vectis mailbox add` | Create a mailbox. |
| `vectis mailbox remove` | Delete a mailbox. |
| `vectis mailbox list` | List mailboxes. |
| `vectis mailbox suspend-send` | Stop a mailbox from sending. |
| `vectis mailbox resume-send` | Let a suspended mailbox send again. |
| `vectis admin reset-password` | Set a new admin password; `--disable-totp` also turns TOTP off. |
| `vectis logs SERVICE` | View service logs. |
| `vectis update plan` | Check for updates and make a plan. |
| `vectis update apply` | Apply the plan. |
| `vectis update rollback` | Roll back the last update. |
| `vectis update self` | Update the `vectis` command itself. |
| `vectis verify` | Prove the server runs exactly what was published. |
| `vectis verify install-timer` | Schedule `vectis verify` with email alerts. |
| `vectis fail2ban setup` | Block addresses that keep guessing passwords. |
| `vectis backup create` | Create a backup. |
| `vectis backup list` | List backups. |
| `vectis backup restore` | Restore from a backup. |

## Related

- [CLI Overview](/cli/) -- installation and global flags
- [API Overview](/api/) -- the REST API served by `vectis serve`
- [Architecture Overview](/architecture/overview/) -- system design
