---
title: "Troubleshooting"
description: "Troubleshoot Vectis Mail: diagnose delivery failures, spam classification, TLS and auth errors, DNS issues, Postfix queue problems, and Dovecot failures."
---

This guide covers the most common issues you will encounter running a Vectis Mail server, with concrete diagnostic steps and solutions. Start with [checking service health](#checking-service-health), then find your specific issue below.

## Checking service health

Before diving into specific issues, check the overall state of your server:

```bash
# Quick status of all services
sudo vectis status

# Detailed health checks
sudo vectis health

# Docker-level container status
docker compose ps
```

A healthy server shows all services as `healthy` with reasonable uptime. If a service is `unhealthy` or `restarting`, start with its logs:

```bash
# Vectis CLI (recommended)
sudo vectis logs postfix --tail 100
sudo vectis logs dovecot --tail 100

# Docker logs (alternative)
docker logs vectis-postfix --tail 100
docker logs vectis-dovecot --tail 100
```

## Mail not delivering to external recipients

**Symptom**: Messages sent from your server are not arriving at Gmail, Outlook, Yahoo, or other providers.

### Step 1: Check the Postfix queue

```bash
# Show the mail queue
docker exec vectis-postfix mailq

# Or via the Vectis CLI
sudo vectis logs postfix --tail 200
```

If the queue contains messages, look at the reason for each deferred message. Common reasons:

| Queue message | Cause | Solution |
|---------------|-------|----------|
| `Connection timed out` | Port 25 outbound is blocked | Contact your VPS provider to unblock outbound SMTP |
| `421 Try again later` | Recipient server rate limiting | Normal during IP warmup; wait and retry |
| `550 5.7.1 Rejected` | SPF/DKIM failure or IP blocklisted | Check authentication records and RBL status |
| `Host or domain name not found` | DNS resolution failure | Check `/etc/resolv.conf` inside the container |

### Step 2: Verify port 25 is open outbound

Many VPS providers block outbound port 25 by default to prevent spam. Test from your server:

```bash
# Test outbound connectivity
telnet gmail-smtp-in.l.google.com 25

# If telnet is not available
nc -zv gmail-smtp-in.l.google.com 25
```

If the connection times out, outbound port 25 is blocked: this is the single most common issue with new mail servers. [Port 25 blocked? How to get it unblocked](/guides/port-25-blocked/) covers each major provider's process and what to put in the request.

### Step 3: Check DNS authentication

```bash
sudo vectis domain check example.com
```

If SPF, DKIM, or DMARC are failing, see the [DKIM, SPF & DMARC guide](/guides/dkim-spf-dmarc/).

### Step 4: Check IP reputation

```bash
# Check RBL status via API
curl https://mail.example.com/api/v1/deliverability/rbl \
  -H "Authorization: Bearer YOUR_TOKEN"
```

If your IP is listed on any RBL, follow the delisting process for that specific list. See [deliverability best practices](/guides/deliverability/) for details.

## Mail not delivering to your server

**Symptom**: External senders report that their messages bounce when sending to your domain.

### Step 1: Check MX records

```bash
dig MX example.com +short
```

The MX record must point to your mail hostname (e.g., `mail.example.com`), and the hostname must resolve to your server's IP.

### Step 2: Check port 25 is open inbound

```bash
# From another machine, test connectivity
nc -zv mail.example.com 25

# Or use telnet
telnet mail.example.com 25
```

If the connection is refused, check:
- Firewall rules on your server (`ufw status` or `iptables -L`)
- VPS provider firewall/security group settings
- That the Postfix container is running (`docker compose ps`)

### Step 3: Check Postfix is accepting mail for the domain

```bash
sudo vectis logs postfix --tail 200
```

Look for `NOQUEUE: reject` lines. Common causes:

| Log message | Cause | Solution |
|-------------|-------|----------|
| `Recipient address rejected: User unknown` | Mailbox does not exist | Create the mailbox or check the address |
| `Relay access denied` | Domain not in virtual_mailbox_domains | Verify the domain is added and active in Vectis |
| `Client host rejected` | IP blocked by Postfix restrictions | Check `smtpd_recipient_restrictions` |

### Step 4: Check Cloudflare proxy status

If you use Cloudflare, make sure the mail hostname A record is DNS-only (grey cloud, not orange). See the [Cloudflare guide](/guides/cloudflare/).

```bash
# Verify the A record returns your IP, not Cloudflare's
dig A mail.example.com +short
```

### Step 5: Check whether DMARC enforcement refused it

If the sender's domain publishes a DMARC `p=reject` policy and their message fails SPF and DKIM alignment, Vectis refuses it at SMTP, as it does forged mail. When a genuine sender is affected, it is usually because their own SPF or DKIM is misconfigured. Open **Domains**, then **Spam lists** and the **DMARC exceptions** tab with Pro, or **DMARC rejections** without it: the **Rejected by DMARC** card shows what was refused and where it came from. See [when DMARC rejects a sender you want](/guides/dkim-spf-dmarc/#when-dmarc-rejects-a-sender-you-want-receiving) for the fix.

## Messages going to spam

**Symptom**: Your email arrives but lands in the recipient's spam folder.

### Check authentication headers

Send a test email to a Gmail address. Open it (check the spam folder), click the three dots, and select "Show original". Look for:

```
Authentication-Results:
  spf=pass
  dkim=pass
  dmarc=pass
```

If any of these show `fail`, fix the corresponding DNS record.

### Check your spam score

Send a test to [mail-tester.com](https://www.mail-tester.com). A score below 7/10 indicates problems. The report will tell you exactly what is wrong.

### Common spam triggers

- No PTR record or PTR mismatch
- IP on an RBL
- SPF using `~all` instead of `-all`
- DMARC policy set to `p=none`
- HTML-only email with no plain text alternative
- Spammy content (excessive capitalisation, multiple exclamation marks)
- New IP without warmup (see [IP warmup guide](/guides/ip-warmup/))

## TLS certificate issues

### Certificate not found on startup

**Symptom**: Postfix or Dovecot fail to start. Logs show `cannot load certificate` or `SSL certificate not found`.

```bash
# Check the cert-extractor and Traefik (the cert pipeline)
docker logs vectis-cert-extractor --tail 50
docker logs vectis-traefik --tail 50 | grep -iE 'acme|error|ratelimit'

# Verify certificate files exist
docker exec vectis-postfix ls -la /etc/ssl/mail/
```

**Common causes**:
- Traefik has not completed initial certificate issuance (HTTP-01)
- Port 80 is not reachable (required for the HTTP-01 challenge)
- The hostname's A record is wrong, or Let's Encrypt rate-limited the account

**Solution**: Confirm port 80 is open and your hostname resolves to this server, then check the Traefik logs for the specific ACME error. The extractor writes a short-lived self-signed placeholder so mail services still start while issuance is pending. (On a custom certificate, supply valid PEM files and run `vectis config apply`.)

### Certificate expired

**Symptom**: Email clients show certificate warnings. TLS connections fail with `certificate has expired`.

```bash
# Check certificate expiry
docker exec vectis-postfix openssl x509 -in /etc/ssl/mail/fullchain.pem -noout -dates

# Traefik renews automatically; inspect its ACME activity if a renewal is overdue
docker logs vectis-traefik --tail 100 | grep -iE 'acme|renew|error'
docker logs vectis-cert-extractor --tail 50
```

### Certificate hostname mismatch

**Symptom**: Email clients show "certificate does not match hostname" warnings.

```bash
# Check the certificate's CN and SAN
docker exec vectis-postfix openssl x509 -in /etc/ssl/mail/fullchain.pem -noout -text | grep -A1 "Subject:"
```

The certificate's Common Name (CN) or Subject Alternative Name (SAN) must match the hostname your clients connect to. If you changed your mail hostname after installation, you need to reissue the certificate.

## Authentication failures

### IMAP/SMTP login fails

**Symptom**: Email client shows "authentication failed" when trying to log in.

```bash
# Check Dovecot auth logs
sudo vectis logs dovecot --tail 100
```

**Common causes**:

| Log message | Cause | Solution |
|-------------|-------|----------|
| `auth failed` with no password hash | Mailbox does not exist | Verify the mailbox exists: `vectis mailbox list` |
| `password mismatch` | Wrong password | Reset the password via dashboard or API |
| `plaintext auth disabled` | Client connecting without TLS | Configure the client to use SSL/TLS (port 993 for IMAP, 587 for SMTP) |

### Admin dashboard login fails

**Symptom**: Cannot log into the Vectis admin dashboard.

```bash
# Check API logs for auth errors
sudo vectis logs api --tail 100
```

If you have forgotten the admin password, reset it on the server:

```bash
sudo vectis admin reset-password admin@example.com
```

The output prints the new password once. Copy it before closing the terminal. From v0.1.71, the admin is also signed out everywhere. API keys keep working.

Before v0.1.62, this command can't reach the database from the server itself. Run it in the API container instead:

```bash
sudo docker exec vectis-api vectis admin reset-password admin@example.com
```

### TOTP issues

If TOTP (two-factor authentication) is enabled and your authenticator app is out of sync:

- Verify your device clock is accurate (TOTP is time-based)
- Use each code only once: if you have just signed in with it, wait for the next one

If you no longer have the authenticator app, reset the password on the server and add `--disable-totp` (v0.1.71 or newer):

```bash
sudo vectis admin reset-password admin@example.com --disable-totp
```

This turns TOTP off and prints a new password, which is then enough to sign in. Set TOTP up again on the Admins page.

If the answer is `unknown flag: --disable-totp`, the `vectis` command on the server is older than the rest, for example after an update from the dashboard. Run it in the API container instead:

```bash
sudo docker exec vectis-api vectis admin reset-password admin@example.com --disable-totp
```

## DNS problems

### DNS propagation delays

After changing DNS records, allow time for propagation:

- Cloudflare: typically 1-5 minutes
- Other providers: up to 24-48 hours

Check current DNS state with:

```bash
# Query a specific DNS server (bypasses local cache)
dig @8.8.8.8 MX example.com +short
dig @1.1.1.1 TXT example.com +short
```

### Split DNS / internal resolution

If your server cannot resolve its own hostname, check the DNS resolver configuration inside the container:

```bash
docker exec vectis-postfix cat /etc/resolv.conf
```

Docker containers typically use the host's DNS configuration. If your host is configured with an internal DNS server that does not have your public records, outbound mail may fail to resolve recipient domains.

## Postfix queue stuck

**Symptom**: Messages are stuck in the queue and not being delivered.

```bash
# View the queue
docker exec vectis-postfix mailq

# Force queue flush (attempt immediate delivery)
docker exec vectis-postfix postqueue -f

# View a specific queued message
docker exec vectis-postfix postcat -q MESSAGE_ID
```

### Clearing the queue

If the queue contains messages that will never be delivered (e.g., invalid recipients from a misconfiguration):

```bash
# Delete all deferred messages
docker exec vectis-postfix postsuper -d ALL deferred

# Delete a specific message
docker exec vectis-postfix postsuper -d MESSAGE_ID
```

Use this carefully -- deleting queued messages means those emails will never be delivered.

## Dovecot connection refused

**Symptom**: IMAP clients cannot connect. Connection is refused on port 993.

```bash
# Check if Dovecot is running
docker compose ps | grep dovecot

# Check Dovecot logs
sudo vectis logs dovecot --tail 100

# Test the port locally
docker exec vectis-dovecot ss -tlnp | grep 993
```

**Common causes**:

- Dovecot container has crashed (check logs for the reason)
- Port 993 is blocked by a firewall
- TLS certificate is missing or invalid (Dovecot requires a valid cert to start with `ssl = required`)

## High memory usage

**Symptom**: Server running slowly or services being OOM-killed.

```bash
# Check per-container memory usage
docker stats --no-stream

# Check system memory
free -h
```

**Typical memory usage:**

| Service | Normal range | Notes |
|---------|-------------|-------|
| Postfix | 30-80 MB | Increases with queue size |
| Dovecot | 50-200 MB | Scales with concurrent IMAP connections |
| Rspamd | 200-500 MB | Rules, maps and per-message scoring (Bayes statistics live in Valkey) |
| ClamAV | 800 MB - 1.5 GB | Virus signature database |
| Postgres | 100-300 MB | Depends on shared_buffers config |
| Valkey | 30-100 MB | Depends on cached data |
| Traefik | 30-60 MB | Minimal |
| Go API | 20-60 MB | Minimal |

**If ClamAV is consuming too much memory**, consider switching to a lighter profile or disabling it:

```yaml
# In config.yaml
clamav:
  profile: none  # Disables ClamAV entirely
```

Then apply:

```bash
sudo vectis config apply
```

## Docker container crashes

**Symptom**: A container is restarting in a loop.

```bash
# Check container state
docker compose ps

# Check the exit code and restart count
docker inspect vectis-postfix --format='{{.State.ExitCode}} {{.RestartCount}}'

# Check logs for the crash reason
docker logs vectis-postfix --tail 200
```

**Common crash causes:**

| Container | Typical crash reason | Solution |
|-----------|---------------------|----------|
| Postfix | Invalid `main.cf` configuration | Run `vectis config validate` and fix errors |
| Dovecot | Missing TLS certificate | Ensure Traefik has issued the cert and the cert-extractor has mirrored it |
| Rspamd | Invalid custom Lua or `local.d` config | Check `docker logs vectis-rspamd`, then `docker exec vectis-rspamd rspamadm configtest` |
| ClamAV | Out of memory during signature update | Increase memory limits or disable ClamAV |
| Postgres | Corrupted data files | Restore from backup: `vectis backup restore` |

### Restarting a single service

```bash
# Restart a specific container
docker compose restart postfix

# Or stop and start
docker compose stop dovecot
docker compose start dovecot
```

### Restarting all services

```bash
# Restart everything
docker compose restart

# Nuclear option: stop all, remove containers, start fresh
docker compose down
docker compose up -d
```

## Collecting diagnostic information

If you need to file a support request or investigate a complex issue, collect this information:

```bash
# System info
sudo vectis status --json > /tmp/vectis-status.json

# All service logs (last 500 lines each)
sudo vectis logs postfix --tail 500 > /tmp/postfix.log 2>&1
sudo vectis logs dovecot --tail 500 > /tmp/dovecot.log 2>&1
sudo vectis logs rspamd --tail 500 > /tmp/rspamd.log 2>&1
sudo vectis logs api --tail 500 > /tmp/api.log 2>&1

# DNS check
sudo vectis domain check example.com --json > /tmp/dns-check.json 2>&1

# Docker stats snapshot
docker stats --no-stream > /tmp/docker-stats.txt
```

## Next steps

- [Installation guide](/getting-started/installation/) for initial server setup
- [DNS setup](/getting-started/dns-setup/) for record configuration
- [TLS certificates](/guides/tls-certificates/) for certificate management
- [Deliverability best practices](/guides/deliverability/) for inbox placement
