# What hMailServer Is and Is Not

> This page began as a chapter of the 6.2.10 manual and has been corrected for 6.2.24. The Control Panel's pages are grouped differently now, so the paths below use today's groups; the TLS ports 465, 993 and 995 exist only after you create them on the TCP/IP ports page (a fresh install seeds 25, 587, 110 and 143); and everything added since 6.2.10 is in [[Changes Since 6.2.10]]. Where a value here disagrees with the [[Settings Reference]], which is generated from the code, the reference is right.


hMailServer is a **mail server** — the software that owns an email domain. When someone
sends a message to `you@yourcompany.com`, their mail server looks up where
`yourcompany.com` receives mail and delivers it to whatever is listening there. If you
run hMailServer, that is your machine.

It does three jobs:

| Job | Protocol | What it means |
|---|---|---|
| Accept mail from the world | **SMTP** | Other mail servers connect and hand you messages for your users |
| Let your users read mail | **IMAP** and **POP3** | Outlook, Thunderbird, Apple Mail and phones connect to fetch messages |
| Let your users send mail | **SMTP submission** | Your users hand you messages and you deliver them onward |

**What hMailServer is not:**

- **It is not a webmail client.** Your users read their mail in Outlook, Thunderbird,
  Apple Mail, a phone, or a separate webmail package such as Roundcube pointed at
  hMailServer's IMAP. *(In the tree after 6.2.27, not yet in a published release: a
  self-service portal at `/portal` on the REST listener, where a user signs in with the
  mailbox password to read, file, search and send their own mail and manage their
  quarantine, password, auto-reply and Sieve filters. It is a self-service page, not a
  replacement for a mail client.)*
- **It is not a spam filter you can point at someone else's mail.** It filters mail it
  receives, for domains it hosts.
- **It is not Exchange.** There is no shared calendaring, no Teams integration, no
  ActiveSync. It is email — done properly, and nothing else.

**Who should run it:** a small business that wants its own mail on its own server; a
developer who needs a real SMTP/IMAP endpoint for testing; a hosting provider running
mail for many domains; anyone who would rather not pay per mailbox forever.

**Who should not:** if nobody in your organisation is comfortable editing DNS records
and watching a log file occasionally, a hosted mailbox provider will serve you better.
Running a mail server is not hard, but it is not zero-maintenance either.

### About this fork

The original hMailServer project stopped being maintained. This fork brings it up to
current standards:

- Built with **Visual Studio 2026**, **OpenSSL 4.0**, **Boost 1.92**, 64-bit only
- **TLS 1.2/1.3**, modern password hashing (**PBKDF2-HMAC-SHA256**, optional **Argon2id** or **scrypt**)
- **MTA-STS**, **DANE with DNSSEC validation**, **ARC**, **DMARC**, **Ed25519 DKIM**
- **Automatic Let's Encrypt certificates** built in — no manual renewal
- A **modern .NET 10 administration application** replacing the old WinForms tool
- A **REST API** and **Prometheus metrics** for monitoring
- **2,024 automated regression tests**, all passing, on every release

Almost everything new is **additive and off by default**, so an existing hMailServer
installation upgrades without behaving differently until you turn something on. The
exceptions, on from the first start because they are what a mail server should do in 2026,
are outbound transport security — honouring recipients' MTA-STS policies and DANE records
with DNSSEC validation (`MtaStsEnabled`, `DaneEnforcementEnabled`,
`DnssecValidationEnabled`) — and MTA-STS policy hosting and client autoconfiguration on the
web services listener, which stay inert until that listener is given a port. Each can be
switched off; see the [[Settings Reference]].

---
