# Security Hardening

> This page began as a chapter of the 6.2.10 manual and has been corrected for 6.2.24. The Control Panel's pages are grouped differently now, so the paths below use today's groups; the TLS ports 465, 993 and 995 exist only after you create them on the TCP/IP ports page (a fresh install seeds 25, 587, 110 and 143); and everything added since 6.2.10 is in [[Changes Since 6.2.10]]. Where a value here disagrees with the [[Settings Reference]], which is generated from the code, the reference is right.


### 17.1 The essentials

- **Never become an open relay.** hMailServer's defaults are safe; the danger is a
  careless IP range. Check **Access & abuse protection → IP ranges** and make sure no external
  range is allowed to relay.

  ![IP ranges](images/cp-ip-ranges.png)

- **Auto-ban** blocks an IP after repeated failed logins. On by default — leave it on.
  Tune it under **Access & abuse protection → Auto-ban**.

  ![Auto-ban and TLS](images/cp-autoban-tls.png)

- **Require TLS.** Disable plaintext logins on ports reachable from the internet.
- **Strong passwords everywhere.** Use the generator in the account dialog.

### 17.2 Modern authentication

hMailServer supports **SCRAM-SHA-256** and **SCRAM-SHA-256-PLUS** (with channel binding)
across IMAP, POP3 and SMTP submission — the password never crosses the wire, even inside
TLS. Also supported: **OAuth2 bearer tokens** (XOAUTH2 and OAUTHBEARER, RFC 7628) for
integration with an identity provider.

Password storage defaults to **PBKDF2-HMAC-SHA256**, with **Argon2id** and **scrypt**
available (`PreferredHashAlgorithm` 4, 5 or 7). Existing weaker hashes upgrade
transparently the next time the user logs in. You can enforce a floor:

```ini
MinimumAcceptedHashAlgorithm=4   ; the value is numeric: 4 = PBKDF2
```

### 17.3 Run as a least-privilege account

By default the service runs as `LocalSystem`, which is more privilege than it needs:

```ini
ServiceAccountName=NT SERVICE\hMailServer
ServiceAccountPassword=
```

The virtual account `NT SERVICE\hMailServer` needs no password. Grant it *Log on as a
service* and access to the program, data and database directories. Applied when the
service is next registered.

### 17.4 Two-factor authentication for administrators

There are two, and the Control Panel's **Access & abuse protection → Administrative
access** page, **Two-factor** tab, carries both:

- **Server-enforced (use this one).** Enrolling a second factor on the administrator
  credential itself (`Settings.EnrolAdministratorTOTP`, or the button on that tab) shows a
  scannable QR code; from then on the password alone is refused everywhere — the Control
  Panel, the REST API and COM scripts alike — and a code must be presented
  (`Application.AuthenticateWithCode`; the REST API reads it from an `X-hMailServer-OTP`
  header). The secret lives in `hMailServer.INI` (`[Security] AdministratorTotpSecret`,
  DPAPI-protected); `Settings.DisableAdministratorTOTP` removes it.
- **Control-Panel-only (older, weaker).** A code the Control Panel itself asks for after
  the server has already accepted the password. It does nothing for the REST API or for
  scripts. Its secret is stored under `HKLM`, so turning it on or off needs the Control
  Panel run **as administrator**; the link **Set up two-factor authentication…** on the
  Connect screen sets this one up.

Scan the QR code with Microsoft Authenticator, Google Authenticator, Authy or 1Password
and confirm with a code before you leave the dialog.

### 17.5 Rate limiting

```ini
MaxSubmissionsPerIPPerMinute=30        ; cap MAIL FROM per source IP per minute
MaxOutboundPerDestinationPerMinute=60  ; cap outbound per destination domain per minute
```

The first refuses excess submissions with `421` — it contains a compromised account. The
second *defers* rather than bounces, which keeps you the right side of large providers'
rate limits.

Against password guessing and address harvesting, three more, all off until set:

```ini
AccountLockoutThreshold=10      ; failed logons per username (counted within AccountLockoutWindowMinutes, default 30) before a lockout; 0 = off
AccountLockoutMinutes=30        ; how long the lock lasts
LogonTarpitSeconds=2            ; each failed logon's refusal waits this × the failures so far on that connection, capped at 30 s
SmtpTarpitCount=10              ; recipients an unauthenticated session may name before...
SmtpTarpitDelaySeconds=5        ; ...each further RCPT TO waits this long for its reply
```

A correct password never waits, authenticated sessions are exempt from the recipient
tarpit, and the delays are timers on the connection, not threads asleep.

### 17.6 SRS and BATV

If you forward mail, enable **SRS** so forwarded mail stays SPF-aligned:

```ini
SRSEnabled=1
SRSSecret=<a long random string you never change>
```

> `SRSSecret` must be stable. Changing it invalidates outstanding SRS addresses, which
> remain valid for 21 days — so bounces for recently forwarded mail will be lost.

**BATV** (`prvs`) signs your envelope sender so you can recognise and drop backscatter.

### 17.7 Advanced hardening

**Maintenance → Server limits & expert settings** collects the remaining controls — DPAPI
secret protection, connection limits, message-store fsync, and consistency checking.

![Advanced hardening](images/cp-hardening.png)

---
