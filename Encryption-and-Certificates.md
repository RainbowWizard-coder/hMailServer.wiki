# Encryption and Certificates

> This page began as a chapter of the 6.2.10 manual and has been corrected for 6.2.24. The Control Panel's pages are grouped differently now, so the paths below use today's groups; the TLS ports 465, 993 and 995 exist only after you create them on the TCP/IP ports page (a fresh install seeds 25, 587, 110 and 143); and everything added since 6.2.10 is in [[Changes Since 6.2.10]]. Where a value here disagrees with the [[Settings Reference]], which is generated from the code, the reference is right.


Mail must be encrypted in transit. You need a TLS certificate for
`mail.yourcompany.com`.

### 9.1 The easy way: automatic Let's Encrypt certificates

hMailServer has an **ACME v2** client built in. It obtains a free certificate, installs
it, assigns it to your TLS ports, renews it before expiry and reloads it — with no
restart and no scheduled task.

Open **TLS & certificates → Certificates (ACME)**:

![Automatic certificates](images/cp-acme.png)

Or in `hMailServer.INI`:

```ini
AcmeEnabled=1
AcmeContactEmail=you@yourcompany.com
AcmeDomains=mail.yourcompany.com,mta-sts.yourcompany.com,autoconfig.yourcompany.com
AcmeHttpPort=80
AcmeReuseKey=1
```

**Requirements:** port **80** must be reachable from the internet (that is how Let's
Encrypt verifies you own the name), and each name in `AcmeDomains` must already resolve
to this server.

> **`AcmeReuseKey=1` matters if you use DANE.** Keeping the same private key across
> renewals keeps your published TLSA records valid. Leave it on.

Certificates are stored in `Data\ACME`.

### 9.2 The manual way

If you have a certificate from another CA, go to **TLS & certificates → SSL
certificates**, add it (PEM certificate and private key), then assign it to your TLS
ports under **Connections & protocols → TCP/IP ports**.

![SSL certificates](images/cp-ssl-certificates.png)

### 9.3 TLS settings

**Access & abuse protection → Auto-ban (TLS settings: TLS & certificates → SSL/TLS)** controls protocol versions and cipher
suites. The defaults — TLS 1.2 and 1.3 only — are correct. Do not re-enable TLS 1.0 or
1.1 unless a specific ancient client forces you to, and then plan to replace that client.

### 9.4 Outbound transport security

These protect mail you *send*:

```ini
MtaStsEnabled=1            ; honour recipients' MTA-STS policies
DaneEnforcementEnabled=1   ; honour recipients' DANE/TLSA records
DnssecValidationEnabled=1  ; validate DNSSEC for DANE and SPF/DKIM/DMARC lookups
```

All three are **on by default**. With DANE enforcement, a recipient whose DNSSEC chain
is bogus will not receive your mail rather than receive it unencrypted — which is the
point.

Configure them under **TLS & certificates → Transport security**.

![Transport security](images/cp-transport-security.png)

You can also publish daily **TLS-RPT** reports to recipient domains:

```ini
TlsRptFromAddress=tlsrpt@yourcompany.com
```

---
