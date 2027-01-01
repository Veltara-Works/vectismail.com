---
title: "CLI Commands"
description: "Vectis CLI command reference: preflight, install, status, config, domain, mailbox, admin, logs, update, verify, and backup, with flags and exit codes."
---

This page explains the `vectis` commands that you need to run a server, with their flags, example output, and exit codes. The [command summary](#command-summary) lists all commands. To see the flags of a command in the version you have, add `--help`.

Run the commands with `sudo`: most of them read `/etc/vectis/secrets.yaml`, which only root can read. For flags that commands share, such as `--json`, see [Global flags](/cli/#global-flags).

## Installation commands

### vectis preflight

Checks the server without changing anything: operating system, CPU, RAM, free disk space, ports, outbound port 25, and Docker.

It also checks `/etc/vectis/secrets.yaml` for development and example credentials, the `vectis_dev_*` and `CHANGE_ME*` values that are public in the repository. A match fails the check and lists the field names to replace; values are never printed. There is one exception: `api.admin_password` set to exactly `CHANGE_ME_admin_password` is allowed, because the installer leaves that marker in place so `vectis admin init` can generate the admin password. If there is no `secrets.yaml` yet, the check passes.

```bash
sudo vectis preflight
```

`✓` means passed, `!` is a warning, and `✗` is a problem to fix before you install.

**Example output (success):**

```
Vectis Pre-Flight Check
=======================
OS:            Ubuntu 24.04.5 LTS           ✓
CPU:           4 vCPU                       ✓
RAM:           7.8 GB                       ✓
Disk:          72 GB free                   ✓
Port 25:       available                    ✓
Port 80:       available                    ✓
Port 443:      available                    ✓
Port 465:      available                    ✓
Port 587:      available                    ✓
Port 993:      available                    ✓
Port 995:      available                    ✓
SMTP out:      port 25 reachable            ✓
Docker:        Docker version 29.9.2, build a82e528 ✓
Secrets:       no known defaults            ✓

Ready to install Vectis.
Run: vectis install
```

**Example output (failure, only the lines with a message):**

```
CPU:           1 vCPU                       ! Minimum 2 vCPU recommended
RAM:           1.9 GB                       ! 4 GB recommended (2 GB minimum without ClamAV)
Port 80:       in use                       ✗ Stop the process using port 80
SMTP out:      port 25 blocked              ! Connection timed out. Usually the provider blocks it (or check this server's firewall): https://vectismail.com/guides/port-25-blocked/

1 check(s) failed. Fix the above issues before installing.
```

**Exit codes:** `0` = no check failed (warnings allowed), `1` = one or more checks failed.

---

### vectis install

Installs Vectis on a server that the [installer script](/getting-started/installation/#download) has prepared: Docker is installed, and `config.yaml` and `secrets.yaml` are in `/etc/vectis/`. The command asks no questions. If the hostname or the email address is still a placeholder, it stops and says what to set.

```bash
sudo vectis install
```

**Flags:**

| Flag | Description |
|------|-------------|
| `--verbose` | Show the output of Docker and apt. Without it, you see that output only if a step fails. |
| `--output DIR`, `-o DIR` | Folder for the generated service configuration (default: `/var/vectis/generated`). |

**Example output:**

```
[1/13] Validating configuration... done
[2/13] Checking secrets... done
[3/13] Generating service configurations... done
[4/13] Creating runtime directories... done
[5/13] Writing docker-compose.yml... done
[6/13] Pulling container images... done
[7/13] Starting Postgres and waiting for it to become healthy... done
[8/13] Running database migrations... done
[9/13] Writing the spam filter's files... done
[10/13] Creating initial admin account... done
[11/13] Starting remaining services... done
[12/13] Configuring Fail2ban... done
[13/13] Waiting for DNS to come up so TLS can issue... DNS resolved — triggered cert issuance
  verifying Let's Encrypt issuance (up to 90s)... issued by R12
Checking the services (up to 90s)...
```

At the end, it shows the admin URL, the admin's email address and password, and the DNS records to publish. Save the password: it is shown only once. The [installation guide](/getting-started/installation/#install) has an example.

**Exit codes:** `0` = every service works, or is still starting: the message names those (ClamAV needs a few minutes). `1` = a step failed, or a service doesn't work. The message says which one, and if the admin account was created, it still shows the password. Remove the cause, for example another web server on port 80, and run the same command again: it goes on from there.

On a server that already has this version, you can run the command again: domains, their DKIM signing, the allow and block lists and the admin account stay as they are. It refuses to install another version over the one that is there. To change the version, use [`vectis update apply`](#vectis-update-apply).

Before v0.1.73, don't run `vectis install` again on a server that is in use.

## Status and health commands

### vectis status

Shows whether the mail services, the database, the cache, and the proxy are running. For the API and other services, use [`vectis health --service`](#vectis-health).

```bash
sudo vectis status
```

**Example output:**

```
Vectis Status
═════════════
Service          Status       Health           Uptime
────────────────────────────────────────────────────────
postfix          running      healthy          14d 3h
dovecot          running      healthy          14d 3h
rspamd           running      healthy          14d 3h
postgres         running      healthy          36d 5h
valkey           running      healthy          36d 5h
traefik          running      healthy          36d 5h
```

**Exit codes:** `0` = all of these services are healthy, `1` = one or more aren't.

---

### vectis health

Shows the same services with their ports, and how often Docker has restarted them.

```bash
# The services from vectis status
sudo vectis health

# Single service
sudo vectis health --service api
```

**Flags:**

| Flag | Description |
|------|-------------|
| `--service NAME` | Show only this service. Also works for `api`, `orchestrator`, `webmail`, and `clamav`. |

**Example output:**

```
✓ postfix      status=running    health=healthy      uptime=14d 3h       restarts=0
  ports: 25, 465, 587
✓ dovecot      status=running    health=healthy      uptime=14d 3h       restarts=0
  ports: 993, 995, 4190
```

**Exit codes:** `0` = all healthy, `1` = one or more aren't.

---

### vectis tls status

Shows the TLS certificate that web (443), SMTP (465) and IMAP (993) present on this server, and how long it is still valid. On versions before v0.1.72 this only works inside a container; use [`vectis domain check`](#vectis-domain-check) there.

```bash
sudo vectis tls status
```

**Example output:**

```
web:       ✓  CN=mail.example.com  issuer=R12  expires=2027-02-28  days_left=62
smtp:      ✓  CN=mail.example.com  issuer=R12  expires=2027-02-28  days_left=62
imap:      ✓  CN=mail.example.com  issuer=R12  expires=2027-02-28  days_left=62
```

A certificate that is about to expire, has expired, is only a temporary one, or isn't trusted is marked with the reason.

**Exit codes:** `0` = status shown, `1` = `config.yaml` can't be read.

## Configuration commands

### vectis config validate

Validates `config.yaml` and `secrets.yaml` without making any changes. If you use [your own TLS certificate](/guides/tls-certificates/#your-own-certificate), it also checks the two files.

```bash
sudo vectis config validate
sudo vectis config validate --json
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

Shows what `vectis config apply` would do, without changing anything: the generated files that differ, and the services to reload, restart, or recreate.

```bash
sudo vectis config diff
```

**Example output, after a domain was added on the command line:**

```
1 file(s) changed:
  [modified] rspamd/dkim_signing.conf

Service actions required:
  rspamd: reload (due to: rspamd/dkim_signing.conf)
```

If nothing would change, the output is `No configuration changes pending.`

**Exit codes:** `0` = no changes, `1` = changes pending, or an error, `2` = validation errors.

---

### vectis config apply

Applies configuration changes: writes the config files that change, and reloads or restarts the services that use them. If the database can't be read, it stops and changes nothing.

```bash
sudo vectis config apply
```

**Flags:**

| Flag | Description |
|------|-------------|
| `--dry-run` | Change nothing, only show what would change, like `vectis config diff`. |

The API reads `config.yaml` only when it starts, and this command doesn't restart it. So after every change in `config.yaml`, once this command has succeeded, also run:

```bash
sudo docker restart vectis-api
```

Until then, the dashboard and the API work with the old settings.

**Exit codes:** `0` = applied successfully, `1` = an error, or not every service could be reloaded, `2` = validation errors (no changes made).

## Domain management

### vectis domain add

Adds a new domain and creates its DKIM key.

```bash
sudo vectis domain add --name example.com
```

Mail from the new domain is signed with DKIM at once. If that can't be set up, the command says so and tells you what to run. Before v0.1.72, run `sudo vectis config apply` afterwards: until then, mail from the new domain isn't signed.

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
  Name:  202612._domainkey.example.com
  Value: v=DKIM1; k=rsa; p=MIIBIjANBgkqh...

Also ensure these DNS records exist:
  SPF:   v=spf1 mx a -all
  DMARC: v=DMARC1; p=quarantine; rua=mailto:dmarc@example.com; fo=1
```

To receive mail, the domain also needs an MX record. See [DNS Setup](/getting-started/dns-setup/). Once the records are published, check them with [`vectis domain check`](#vectis-domain-check).

---

### vectis domain remove

Removes a domain. Fails if mailboxes or aliases still exist (remove those first). Destructive, so it requires `--confirm`.

```bash
sudo vectis domain remove --name example.com --confirm
```

**Flags:**

| Flag | Description |
|------|-------------|
| `--name NAME` | Domain to remove (required). |
| `--confirm` | Required to proceed with the destructive removal. |

The mail filter's settings for the domain are removed as well. Before v0.1.72, run `sudo vectis config apply` afterwards for that.

---

### vectis domain list

Lists all domains.

```bash
sudo vectis domain list
sudo vectis domain list --active-only
sudo vectis domain list --json
```

**Flags:**

| Flag | Description |
|------|-------------|
| `--active-only` | Show only active domains. |

---

### vectis domain check

Runs deliverability checks (SPF, DKIM, DMARC, PTR, TLS) for a domain.

```bash
sudo vectis domain check example.com
```

**Example output:**

```
Deliverability check for example.com

  SPF    PASS  record present, hard fail (-all)
  DKIM   PASS  published key matches local selector 202612
  DMARC  PASS  policy p=quarantine
  PTR    PASS  203.0.113.10 → mail.example.com (FCrDNS confirmed)
  TLS    PASS  STARTTLS OK, cert valid 62d, matches mail.example.com
```

**Exit codes:** `0` = no check failed (warnings allowed), `1` = one or more checks failed, or an error, `2` = no domain given.

## Mailbox management

### vectis mailbox add

Creates a new mailbox.

```bash
sudo vectis mailbox add --email alice@example.com --password 'a-long-passphrase' --display-name "Alice Johnson" --quota 2048
```

**Flags:**

| Flag | Description |
|------|-------------|
| `--email ADDRESS` | Full email address (required). |
| `--password PASS` | Password, 8 to 128 characters (required). A shorter or longer one is refused with exit code `2`. |
| `--display-name NAME` | Full name of the mailbox owner. |
| `--quota MB` | Quota in megabytes (default 1024). |
| `--existing-mail ACTION` | What to do with mail and filter rules that an earlier mailbox with this address left on the server: `delete` them, or `keep` them for the new mailbox. From v0.1.75. |

If there is such mail and `--existing-mail` is missing, the command creates nothing and exits with code `1`. Choose `delete` if the address goes to somebody else.

From v0.1.74, the name is stored in lower case, and the command refuses an address whose mail would all go to an alias.

---

### vectis mailbox remove

Deletes a mailbox **with all its mail and filter rules**. This can't be undone, so it requires `--confirm`. To keep a copy of the mail, run [`vectis backup create`](#vectis-backup-create) first.

```bash
sudo vectis mailbox remove --email alice@example.com --confirm
```

**Flags:**

| Flag | Description |
|------|-------------|
| `--email ADDRESS` | Mailbox to remove (required). |
| `--confirm` | Required to proceed with the destructive removal. |
| `--keep-mail` | Leave the mail and filter rules on the server. A new mailbox with the same address can take them over. |

Up to v0.1.74, this command leaves the mail on the server, and there is no `--keep-mail`.

---

### vectis mailbox list

Lists mailboxes. Without a flag it lists every mailbox across all domains; pass `--domain` to scope to one domain.

```bash
sudo vectis mailbox list
sudo vectis mailbox list --domain example.com
sudo vectis mailbox list --domain example.com --json
```

**Flags:**

| Flag | Description |
|------|-------------|
| `--domain NAME` | Only list mailboxes for this domain (default: all domains). |

---

### vectis mailbox suspend-send

Stops a mailbox from sending, over SMTP and through the API. It still receives mail.

```bash
sudo vectis mailbox suspend-send --email alice@example.com --reason "password leaked"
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
sudo vectis mailbox resume-send --email alice@example.com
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

Shows the logs of one service.

```bash
sudo vectis logs postfix
sudo vectis logs dovecot --tail 500
sudo vectis logs rspamd --since 1h --follow
```

**Arguments:** Service name (required). Valid services: `postfix`, `dovecot`, `rspamd`, `clamav`, `postgres`, `valkey`, `api`, `traefik`. For the others, use Docker, for example `sudo docker logs vectis-orchestrator --tail 100`.

**Flags:**

| Flag | Description |
|------|-------------|
| `--tail N` | Number of lines to show (default: 100). |
| `--since TIME` | Show logs since this time: a date such as `2026-04-04`, or a period such as `1h` or `30m`. |
| `--follow`, `-f` | Stream new log lines (like `tail -f`). |

**Exit codes:** `0` = success, `1` = the logs couldn't be read, `2` = unknown service.

## Update commands

### vectis update plan

Checks for available updates and generates an update plan. It changes nothing.

```bash
sudo vectis update plan
```

**Example output (shortened):**

```
Update plan generated:
  Release channel target: v0.1.70

  Container changes:
    api:         update  ghcr.io/veltara-works/vectis-api:v0.1.69@sha256:460cbd64... -> ghcr.io/veltara-works/vectis-api:v0.1.70@sha256:e68c4dab...
    postfix:     update  ghcr.io/veltara-works/vectis-postfix:v0.1.69@sha256:fdc68343... -> ghcr.io/veltara-works/vectis-postfix:v0.1.70@sha256:5628cf58...
    ...

  Run 'vectis update apply' to execute this plan.
  Plan expires if system state changes before apply.
```

If the update changes the database, the plan also has a line such as `Database migrations: 1 pending`. If there is nothing to update, the output is `No updates available.`

---

### vectis update apply

Executes the stored update plan. Takes a database snapshot before applying. If the update fails, it goes back to the previous version by itself.

```bash
sudo vectis update plan
sudo vectis update apply
```

Without a plan, `vectis update apply` stops with an error and changes nothing.

**Exit codes:** `0` = success, `1` = not updated: an error, or the update failed and was rolled back, `2` = failed and rollback also failed (manual intervention required), `3` = the containers are updated, but the new `vectis` command failed its signature check and wasn't installed (treat it as a security alert).

---

### vectis update rollback

Rolls back the last update and waits for the result: the server runs the previous version again, with the configuration from before the update.

```bash
sudo vectis update rollback
```

The database stays as it is, unless the update changed its structure. Then the previous version needs the database from just before the update, and accounts, passwords, and settings that were changed since then are lost. The command stops and says so. If you want to go ahead:

```bash
sudo vectis update rollback --restore-database
```

The mail stays in any case.

Domains and allow and block lists that you have added since the update stay in use. Only if you roll back v0.1.72 itself, click **Reload Config** on the dashboard afterwards: until then, mail from a domain added since the update is not DKIM-signed.

An update that fails is rolled back by itself, with the database if necessary. If that doesn't work either, remove the cause, for example a full disk, and run `sudo vectis update rollback`.

**Flags:**

| Flag | Description |
|------|-------------|
| `--restore-database` | Go ahead even if the database has to go back to its state before the update. |

**Exit codes:** `0` = rolled back, `1` = not rolled back, or the rollback failed.

**Before v0.1.72:**

- The command prints `CRITICAL: Rollback failed` and ends with exit code `1` even if the rollback works. The history on the Updates page of the dashboard shows how it really went.
- It does nothing if you have made a new plan since the update, on the command line or in the dashboard, or if the update failed and couldn't be rolled back by itself.
- The database isn't put back, also when a failed update is rolled back by itself. That only matters if the update changed the structure of the database: the dashboard and the API then don't start, while mail keeps running. To get out of this, run `sudo vectis update plan` and `sudo vectis update apply`, which brings the new version back.

---

### vectis update self

Updates the `vectis` command on the server to the latest release, and restarts the orchestrator and API containers in the version they have.

```bash
sudo vectis update self
```

Run it after an update from the dashboard, because that updates the containers but not the `vectis` command. Until then, [`vectis verify`](#vectis-verify) reports a mismatch, although nothing is wrong. `vectis update apply` updates both. If it ends with `Refreshing host CLI binary... skipped`, run `sudo vectis update self` afterwards.

**Exit codes:** `0` = the containers are running again, `1` = failed, `3` = the new `vectis` command failed its signature check, and nothing was changed (treat it as a security alert). If the first step says `skipped`, the new command couldn't be downloaded: run `sudo vectis update self` again later.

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
| `--scheduled` | For the timer: check only if a check is due. |
| `--state-file PATH` | File for the last result (default: `/var/lib/vectis/verify/last.json`). |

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

Creates a full backup archive containing the database dump, mail data, configuration, and DKIM keys. It doesn't contain `secrets.yaml`.

> **Keep a copy of `/etc/vectis/secrets.yaml` outside of the server**, for example in your password manager. The archive is encrypted with `api.backup_encryption_key` from that file. If you lose the key, you can't restore any backup.

```bash
sudo vectis backup create
sudo vectis backup create --output /path/to/backup.tar.gz.enc
```

**Flags:**

| Flag | Description |
|------|-------------|
| `--output PATH` | Custom backup path. Default: `/var/vectis/backups/vectis-YYYYMMDD-HHMMSS.tar.gz.enc`. |

**Example output:**

```
Creating full backup (via the vectis-api container)...

Backup saved: /var/vectis/backups/vectis-20261228-120000.tar.gz.enc (2.6 GB)
```

If the API container isn't running, the archive contains no mail. The command then warns you with `PARTIAL backup`.

**Exit codes:** `0` = backup saved, `1` = backup failed.

---

### vectis backup list

Lists available backup archives.

```bash
sudo vectis backup list
```

**Example output:**

```
Name                                          Size         Created
─────────────────────────────────────────────────────────────────────
vectis-20261228-120000.tar.gz.enc             2.6 GB       2026-12-28 12:03:08
vectis-20261227-120000.tar.gz.enc             2.6 GB       2026-12-27 12:03:13
```

---

### vectis backup restore

Restores the server from a backup archive. The services stop while it runs.

- **Accounts, settings, and DKIM keys** are replaced by those from the backup. Whatever was changed there since then is lost.
- **Mail** is only added. Messages and mail filters that are on the server stay as they are. A message that was moved or deleted since the backup appears again in its old folder.
- **Personal data that was erased since the backup** (GDPR requests, Enterprise) is erased again.

```bash
sudo vectis backup restore /var/vectis/backups/vectis-20261228-120000.tar.gz.enc --confirm
```

To restore on a new server, put your copy of the old server's `secrets.yaml` into `/etc/vectis/` before you run `vectis install` there. The archive can only be opened with the key in that file. If the old server used [your own TLS certificate](/guides/tls-certificates/#your-own-certificate), put its two files back in their place as well.

If the backup comes from an older version of Vectis, the server runs that version afterwards, and the command says so. To get the current version, run `sudo vectis update plan` and `sudo vectis update apply`.

If something goes wrong, the database is either completely restored or as it was, and the services start again. The command says what is restored already. Run it again to finish the job, also after a power cut.

**Flags:**

| Flag | Description |
|------|-------------|
| `--confirm` | Required to proceed. Prevents accidental restores. |
| `--skip-mail` | Leave the mail on the server as it is. |

**Exit codes:** `0` = restore complete, `1` = restore failed, `2` = `--confirm` is missing.

#### Before v0.1.72

Two more steps are needed in these versions:

1. Tell the mail filter about the restored domains. Until you do, their mail may go out without a DKIM signature:

   ```bash
   sudo vectis config apply
   ```

   If it answers that it "renders different image tags", the backup comes from another version of Vectis. The server then does this step by itself within a minute.

2. Copy the mail into the mailboxes. The restore only unpacks it to `/var/vectis/mail` on the server:

   ```bash
   sudo docker stop vectis-postfix vectis-dovecot
   sudo sh -c 'cp -an /var/vectis/mail/. "$(docker volume inspect -f "{{.Mountpoint}}" vectis_mail-data)/"'
   sudo docker start vectis-dovecot vectis-postfix
   ```

   This only adds what is missing, and `cp` may warn that `-n` is non-portable, which you can ignore. On the same server, a message that was read, moved or deleted since the backup appears again. Once you have checked the mailboxes, you can delete `/var/vectis/mail`; nothing uses that folder.

> **Don't use the Restore button that the Backups page of the dashboard has in these versions.** It replaces the mail with that of the backup, so messages that arrived since then are lost, and it doesn't restore domains, mailboxes, or settings.

## Command summary

| Command | Description |
|---------|-------------|
| `vectis preflight` | Run pre-flight system checks. |
| `vectis install` | Install Vectis on a fresh server. |
| `vectis serve` | Start the API server. The API container runs it. |
| `vectis status` | Show service status. |
| `vectis health` | Show detailed health checks. |
| `vectis tls status` | Show the TLS certificate of web and mail. |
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
| `vectis version` | Show the installed version. |

These commands aren't explained above. Add `--help` to see their flags:

| Command | Description |
|---------|-------------|
| `vectis mailbox import` | Copy the mail of an account on another IMAP server into a mailbox. |
| `vectis mailbox import-status` | Show the imports of a mailbox. |
| `vectis mailbox import-cancel` | Cancel an import. |
| `vectis dsar export` | Export a person's data for an access request (Enterprise). |
| `vectis dsar erase` | Erase a person's data (Enterprise). |
| `vectis dsar erasures` | List the erasures so far (Enterprise). |
| `vectis saml init-sp` | Create the key pair for SAML sign-in (Enterprise). |
| `vectis license verify` | Check the license token of this server. |
| `vectis migrate status` | Show the version of the database schema. |

The installation, the containers, and development use some more commands, which you don't need to run yourself: `vectis admin init`, `vectis config generate`, `vectis migrate up`, `vectis tls extract-traefik`, `vectis tls generate-internal`, and `vectis tls self-signed`.

## Related

- [CLI Overview](/cli/) -- installation and global flags
- [API Overview](/api/) -- the REST API served by `vectis serve`
- [Architecture Overview](/architecture/overview/) -- system design
