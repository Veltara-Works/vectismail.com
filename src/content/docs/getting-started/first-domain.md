---
title: Your First Domain
description: "Walk through the Vectis Mail Setup Wizard to add your first domain: publish DNS records, verify ownership, and create a working mailbox in minutes."
howToName: Add your first domain in Vectis Mail
howToSteps:
  - name: Log in to the admin UI
    url: "#log-in"
    text: Open https://your-hostname/admin and sign in with the admin email and password printed at the end of vectis install.
  - name: Add your domain
    url: "#step-1--add-your-domain"
    text: Open the Setup Wizard and add the mail domain (e.g. example.com) you want to send and receive for.
  - name: Publish DNS records
    url: "#step-2--publish-dns-records"
    text: Copy the MX, SPF, DKIM, and DMARC records the wizard generates and publish them at your domain registrar.
  - name: Verify domain ownership
    url: "#step-3--verify-domain-ownership"
    text: Publish the verification TXT record the wizard shows, then click Verify Now. Mail works without this step, so it can wait.
  - name: Create your first mailbox
    url: "#step-4--create-your-first-mailbox"
    text: Create a mailbox on the new domain (for example, you@example.com) so you have something to send from and receive into.
  - name: Deliverability review
    url: "#step-5--deliverability-review"
    text: Run the built-in deliverability check (or a free GlockApps test) to confirm authentication is passing and the IP is in good standing.
  - name: Connect your mail app
    url: "#connect-your-mail-app"
    text: Configure your IMAP / SMTP client with the settings the wizard prints to start using the mailbox.
---

After [installing Vectis Mail](/getting-started/installation/), open the admin URL in your browser. The **Setup Wizard** will walk you through five steps: add domain → DNS records → verify → create mailbox → deliverability review.

## Setup at a glance

1. **[Log in](#log-in)** to the admin UI with the credentials from the install banner.
2. **[Add your domain](#step-1--add-your-domain)** in the Setup Wizard.
3. **[Publish DNS records](#step-2--publish-dns-records)** (MX, SPF, DKIM, DMARC).
4. **[Verify domain ownership](#step-3--verify-domain-ownership)** with the verification TXT record. This step can wait.
5. **[Create your first mailbox](#step-4--create-your-first-mailbox)** for the new domain.
6. **[Deliverability review](#step-5--deliverability-review)** with a free GlockApps test.
7. **[Connect your mail app](#connect-your-mail-app)** with the IMAP / SMTP settings the wizard prints.

## Log in

Navigate to `https://your-hostname/admin` and sign in with the admin email and password printed at the end of `vectis install`.

![Vectis Mail admin login screen](/screenshots/installation/01-login.png)

If you lost the admin password, see [Lost the admin password?](/getting-started/installation/#lost-the-admin-password) on the install page.

## Setup Wizard

On first login the wizard opens automatically. Each step lights up as you complete it, with a ✓ once done.

### Step 1 — Add your domain

Enter the mail domain you want to use (e.g. `example.com` if you want addresses like `you@example.com`). This is the domain that appears to the right of the `@` in your email addresses, not the hostname of the server itself.

![Step 1: Add Your Domain form with a blank domain field](/screenshots/installation/02-wizard-step1-add-domain.png)

Click **Create Domain**. Vectis generates a fresh DKIM key pair for the domain and advances you to step 2.

### Step 2 — Publish DNS records

The wizard shows every record you need to add at your domain's DNS provider (registrar or Cloudflare, depending on where your nameservers point). Copy each record from there.

Most DNS providers add your domain to the name of a record themselves. There, enter only the part in front of the domain, such as `_dmarc`, and `@` for the domain itself. From v0.1.75, the wizard shows this short name where it can tell it, with the full name below it, and has a **Copy** button for each name and value. If your provider shows the domain twice after saving, as in `_dmarc.example.com.example.com`, shorten the name.

![Step 2: DNS records — MX, SPF, DKIM, DMARC, and Verification TXT — with Copy Value buttons](/screenshots/installation/03-wizard-step2-dns-records.png)

| Record | Purpose | Required? |
|---|---|---|
| **MX** | Where to deliver mail for this domain | required |
| **SPF** | Which servers are allowed to send as this domain | required |
| **DKIM** | Public half of the signing key (validates message integrity) | required |
| **DMARC** | Policy for receivers when SPF/DKIM fail | recommended |
| **Verification TXT** | Marks the domain as verified in Vectis. Mail works without it | can wait |

DNS changes typically propagate in under a minute at Cloudflare, but up to 24 hours at slower providers. You don't have to wait for that: click **Continue to Verification**.

### Step 3 — Verify domain ownership

Vectis queries your DNS for the `vectis-verify=…` TXT record. If it finds a match, verification passes and the wizard jumps to step 4.

![Step 3: Verify Domain Ownership screen with Verify Now button](/screenshots/installation/04-wizard-step3-verify.png)

If the TXT record hasn't propagated yet, you'll see an error — wait 30 seconds and click **Verify Now** again. You can also step back to review the record value.

Sending and receiving mail doesn't depend on this step. From v0.1.75, **Continue without verifying** takes you to the next step, and you can verify the domain later on the **Domains** page.

### Step 4 — Create your first mailbox

Fill in a username (the local part of the address), a password (minimum 12 chars with letters + numbers — use the **Generate** button for a strong random one), and an optional display name. Default quota is 1024 MB.

![Step 4: Create Your First Mailbox form](/screenshots/installation/05-wizard-step4-create-mailbox.png)

A welcome email with the connection details gets delivered to the new mailbox on creation. Click **Create Mailbox** to continue.

### Step 5 — Deliverability review

The wizard runs six live checks against your domain: MX, SPF, DKIM, DMARC, Verification, and PTR. Every one should show **pass** for reliable delivery to Gmail, Outlook, and friends.

![Step 5: Deliverability Review with 6/6 checks passing plus Connect Your Mail App and Setup Complete panels](/screenshots/installation/06-wizard-step5-deliverability.png)

If any check shows **fail**, click into it for the specific record Vectis expected versus what it found. The most common cause is DNS propagation lag — click **Refresh** after a minute.

## Connect your mail app

On the same page, the **Connect Your Mail App** panel shows the exact settings for Outlook, Apple Mail, Thunderbird, or any IMAP/SMTP client.

![Connect Your Mail App panel with IMAP/POP3/SMTP settings](/screenshots/installation/07-connect-mail-app.png)

| Setting | Value |
|---|---|
| Username | `you@your-domain.com` (the full mailbox address) |
| Password | Whatever you set in step 4 |
| Incoming | Your Vectis host, port **993** (IMAP) or **995** (POP3) |
| Outgoing | Your Vectis host, port **465** (SSL) or **587** (STARTTLS) |
| Authentication | Required, same username/password for all three |

**Use IMAP unless you have a specific reason not to.** IMAP keeps mail in sync across devices; POP3 downloads to one device only.

Click **Copy All Settings** to grab everything as plain text to share with users.

## Setup complete

Once the banner turns green, your server is ready.

![Setup Complete! Your mail server is fully configured and ready to send and receive email.](/screenshots/installation/08-setup-complete.png)

You can send a test email from any IMAP client configured with the settings above, or use the API (see below).

### Turn on automatic backups

Automatic backups are off after an installation. From v0.1.74, the last step of the wizard and the dashboard offer **Turn on daily backups**: every day at 2 am, kept on the server for 7 days. You can change this on the **Backups** page, which is also where you turn them on in earlier versions.

Keep a copy of `/etc/vectis/secrets.yaml` outside of the server too. Without it, no backup can be restored on a new one.

## The admin panel

After the wizard, the left-hand nav gives you access to every aspect of the server.

### Dashboard

Live system health — container status, domain counts, pending config reloads.

![Dashboard showing system status healthy, 1 domain, postgres and valkey services healthy](/screenshots/installation/09-dashboard.png)

### Domains

Every mail domain you've added, with verification state, DKIM selector, and creation date. Delete from here (mailboxes must be removed first). From v0.1.75, you can also see a domain's DKIM record here and [replace its key](/guides/dkim-spf-dmarc/#dkim-key-rotation).

![Domains page listing sysadmin1001.com as verified with DKIM configured](/screenshots/installation/10-domains.png)

### Mailboxes

All mailboxes, filtered by domain. From here you can view each user's mailbox (as an admin), reset their password, or delete the account with all its mail.

![Mailboxes page listing john.doe@sysadmin1001.com with View as User, Reset Password, and Delete actions](/screenshots/installation/11-mailboxes.png)

## Alternative methods

If you'd rather script it or integrate with your own tooling, use the CLI or the API.

### Via the CLI

```bash
# Add a domain (before v0.1.72, also run: sudo vectis config apply)
sudo vectis domain add --name example.com

# Create a mailbox (password: 8 to 128 characters)
sudo vectis mailbox add --email hello@example.com --password 'a-long-passphrase'

# Check the DNS records
sudo vectis domain check example.com
```

### Via the API

```bash
# Add a domain
curl -X POST https://your-hostname/api/v1/domains \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "example.com"}'

# Create a mailbox
curl -X POST https://your-hostname/api/v1/mailboxes \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "domain_id": "DOMAIN_UUID",
    "local_part": "hello",
    "password": "a-strong-password",
    "display_name": "Hello World"
  }'

# Send a test email
curl -X POST https://your-hostname/api/v1/send \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "from": {"email": "hello@example.com", "name": "Test"},
    "to": [{"email": "you@gmail.com"}],
    "subject": "Hello from Vectis Mail",
    "text_body": "If you receive this, your mail server is working!"
  }'
```

## Next steps

- [Configure DNS records](/getting-started/dns-setup/) for full deliverability
- [Set up DKIM, SPF, and DMARC](/guides/dkim-spf-dmarc/)
