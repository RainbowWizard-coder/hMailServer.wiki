# Before You Install

> This page began as a chapter of the 6.2.10 manual and has been corrected for 6.2.24. The Control Panel's pages are grouped differently now, so the paths below use today's groups; the TLS ports 465, 993 and 995 exist only after you create them on the TCP/IP ports page (a fresh install seeds 25, 587, 110 and 143); and everything added since 6.2.10 is in [[Changes Since 6.2.10]]. Where a value here disagrees with the [[Settings Reference]], which is generated from the code, the reference is right.


Work through this before you download anything. Skipping it is the usual cause of a
painful first day.

### 3.1 A Windows machine

- **Windows 10/11**, or **Windows Server 2016 or newer**. 64-bit only.
- Minimum 2 GB RAM and 20 GB free disk. Mail accumulates; size the disk for how much
  mail you will keep, not how much you have today.
- The machine must be **on all the time**. A mail server that is asleep is a mail server
  that is losing mail.

### 3.2 A domain name

You need a domain you control — `yourcompany.com` — and the ability to **edit its DNS
records**. If your domain is with a registrar like Namecheap, Cloudflare, GoDaddy or
123-Reg, you have this.

### 3.3 A static public IP address — and port 25 open

This is the step that stops most home installations.

- Your server needs a **static public IP**. A dynamic home IP will work badly and be
  widely blacklisted.
- **Port 25 inbound must reach your server.** Most consumer ISPs block it. Business
  connections and cloud/VPS providers usually allow it, sometimes on request.
- **Port 25 outbound must work too.** Many cloud providers (notably Azure and AWS) block
  outbound 25 by default and require you to ask.

> **Check before you commit.** If your ISP blocks port 25, you cannot receive mail
> directly. You can still run hMailServer and relay outbound mail through a smart host
> (chapter 14), but inbound mail will not reach you.

### 3.4 Reverse DNS (PTR)

Your IP address must resolve *backwards* to your mail server's name. If `mail.example.com`
is `203.0.113.10`, then `203.0.113.10` must resolve back to `mail.example.com`.

**Only your ISP or hosting provider can set this** — it is not in your domain's DNS. Ask
them. Many large providers (Google, Microsoft) reject mail from IPs with no matching PTR
record, so this is not optional.

### 3.5 A database

hMailServer stores accounts and message metadata in a database. You have four choices:

| Database | Good for | Notes |
|---|---|---|
| **Built-in (SQL Server Compact)** | Getting started; small installations | Installed automatically, nothing to configure. The default. |
| **MySQL / MariaDB** | Most production use | Client is bundled — works with MySQL 8 and MariaDB out of the box |
| **Microsoft SQL Server** | Windows shops that already run it | Including Express edition |
| **PostgreSQL** | Larger installations | libpq bundled |

**If in doubt, take the built-in database.** You can migrate later, and for anything up
to a few dozen mailboxes it is entirely adequate.

### 3.6 Decide your host name

Pick the name your mail server will be known by — conventionally `mail.yourcompany.com`.
Write it down. It is used in your MX record, your PTR record, your TLS certificate and
your server's SMTP greeting, and they should all agree.

### Pre-flight checklist

- [ ] Windows machine, 64-bit, always on
- [ ] Domain name with DNS access
- [ ] Static public IP
- [ ] Port 25 open inbound **and** outbound
- [ ] PTR record requested from your provider
- [ ] Host name chosen (`mail.yourcompany.com`)
- [ ] Administrator access to the Windows machine

---
