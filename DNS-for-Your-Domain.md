# DNS for Your Domain

> This page began as a chapter of the 6.2.10 manual and has been corrected for 6.2.24. The Control Panel's pages are grouped differently now, so the paths below use today's groups; the TLS ports 465, 993 and 995 exist only after you create them on the TCP/IP ports page (a fresh install seeds 25, 587, 110 and 143); and everything added since 6.2.10 is in [[Changes Since 6.2.10]]. Where a value here disagrees with the [[Settings Reference]], which is generated from the code, the reference is right.


**This is the most important chapter in this document.** A perfectly configured mail
server with wrong DNS delivers nothing but spam-foldered mail.

Add these records at your DNS provider. Replace `yourcompany.com` and `203.0.113.10`
with your own.

### 8.1 A record — where the server is

```
mail.yourcompany.com.    IN  A       203.0.113.10
```

### 8.2 MX record — where mail goes

```
yourcompany.com.         IN  MX  10  mail.yourcompany.com.
```

The `10` is a priority; with one server the number is arbitrary. **An MX record must
point at a host name, never at an IP address.**

### 8.3 PTR record — proving the IP is yours

```
10.113.0.203.in-addr.arpa.  IN  PTR  mail.yourcompany.com.
```

**You cannot set this yourself** — ask your ISP or hosting provider. Without it, Google
and Microsoft will reject or spam-folder your mail.

### 8.4 SPF — who may send as you

```
yourcompany.com.         IN  TXT     "v=spf1 mx -all"
```

This says: "the servers in my MX records may send my mail; reject everything else."

- `-all` — hard fail, reject anything else. Correct once you are sure.
- `~all` — soft fail, mark as suspicious. Safer while you are still testing.

If you also send through another service (a newsletter platform, say), include it:

```
"v=spf1 mx include:sendgrid.net -all"
```

### 8.5 DKIM — signing your mail

DKIM adds a cryptographic signature proving the message came from you unaltered.

hMailServer generates the key for you. In the Control Panel, open your domain's **DKIM**
tab and click **Generate key pair…**. It creates an RSA-2048 key, saves the private key,
fills in the path, and shows you the exact DNS record to publish — with a **Copy DNS
value** button.

You will get something like:

```
selector1._domainkey.yourcompany.com.  IN  TXT  "v=DKIM1; k=rsa; p=MIIBIjANBgkq..."
```

Publish that TXT record. hMailServer signs every outgoing message from that domain.

> hMailServer also supports **Ed25519** DKIM (RFC 8463) — shorter keys, modern crypto —
> alongside RSA.

### 8.6 DMARC — the policy

```
_dmarc.yourcompany.com.  IN  TXT  "v=DMARC1; p=none; rua=mailto:dmarc@yourcompany.com"
```

Start with `p=none`: "don't change how you treat my mail, but send me reports." Read the
reports for a few weeks, confirm all your legitimate mail passes SPF and DKIM, then
tighten:

```
p=quarantine     ← failures go to spam
p=reject         ← failures are refused outright
```

> **Do not start at `p=reject`.** If something you had forgotten about sends mail as your
> domain, you will silently lose it.

### 8.7 MTA-STS — enforcing encryption inbound

MTA-STS tells other servers that mail to you **must** be encrypted, preventing an
attacker from stripping TLS. hMailServer can host the policy itself:

```ini
WebServicesHttpsPort=443
MtaStsHostingEnabled=1
MtaStsPolicyMode=enforce
```

Point `mta-sts.yourcompany.com` at your server and publish:

```
_mta-sts.yourcompany.com.  IN  TXT  "v=STSv1; id=20260101000000Z"
```

### 8.8 Checking your work

Give DNS an hour to propagate, then verify. hMailServer has an **MX query** tool built
in (**Monitoring & troubleshooting → MX query**):

![The MX query tool](images/cp-mx-query.png)

The Control Panel also builds the records for you: **Monitoring & troubleshooting → DNS
records** lists, per domain, the exact SPF, DKIM, DMARC, MTA-STS and TLS-RPT records to
publish — type, host and value in separate boxes with their own copy buttons — and a
**Check** button per record that says whether what is actually published matches.

Also use these external checkers — they will tell you what the rest of the internet sees:

- <https://mxtoolbox.com/SuperTool.aspx> — MX, SPF, DKIM, DMARC, blacklists
- <https://www.mail-tester.com> — send it a message; it scores your setup out of 10
- <https://dmarcian.com/dmarc-inspector/> — DMARC specifically

**Aim for 10/10 on mail-tester before you consider yourself live.**

### DNS summary

| Record | Name | Value | Set by |
|---|---|---|---|
| A | `mail.yourcompany.com` | Your IP | You |
| MX | `yourcompany.com` | `mail.yourcompany.com` | You |
| PTR | Your IP | `mail.yourcompany.com` | **Your ISP** |
| TXT (SPF) | `yourcompany.com` | `v=spf1 mx -all` | You |
| TXT (DKIM) | `sel._domainkey.yourcompany.com` | From the Control Panel | You |
| TXT (DMARC) | `_dmarc.yourcompany.com` | `v=DMARC1; p=none; rua=...` | You |

---
