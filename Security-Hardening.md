# Security Hardening

> This page began as a chapter of the 6.2.10 manual and has been corrected for 6.2.24. The Control Panel's pages are grouped differently now, so the paths below use today's groups; the TLS ports 465, 993 and 995 exist only after you create them on the TCP/IP ports page (a fresh install seeds 25, 587, 110 and 143); and everything added since 6.2.10 is in [[Changes Since 6.2.10]]. Where a value here disagrees with the [[Settings Reference]], which is generated from the code, the reference is right.


### 17.1 The essentials

- **Never become an open relay.** hMailServer's defaults are safe; the danger is a
  careless IP range. Check **Access & abuse protection → IP ranges** and make sure no external
  range is allowed to relay.

  ![IP ranges](images/cp-ip-ranges.png)

- **Auto-ban** blocks an IP after repeated failed logins. On by default — leave it on.
  Tune it under **Access & abuse protection → Auto-ban (TLS settings: TLS & certificates → SSL/TLS)**.

  ![Auto-ban and TLS](images/cp-autoban-tls.png)

- **Require TLS.** Disable plaintext logins on ports reachable from the internet.
- **Strong passwords everywhere.** Use the generator in the account dialog.

### 17.2 Modern authentication

hMailServer supports **SCRAM-SHA-256** and **SCRAM-SHA-256-PLUS** (with channel binding)
across IMAP, POP3 and SMTP submission — the password never crosses the wire, even inside
TLS. Also supported: **OAuth2 bearer tokens** (XOAUTH2 and OAUTHBEARER, RFC 7628) for
integration with an identity provider.

Password storage defaults to **PBKDF2-HMAC-SHA256**, with **Argon2id** available.
Existing weaker hashes upgrade transparently the next time the user logs in. You can
enforce a floor:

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

The Control Panel supports **TOTP** two-factor authentication. **Settings → ... → Two-factor
authentication** shows a scannable QR code plus a manual key; scan it with Microsoft
Authenticator, Google Authenticator, Authy or 1Password, confirm with a code, and every
subsequent administrator logon requires one.

> Writing the secret requires the Control Panel to run **as administrator** — it is
> stored under `HKLM`.

### 17.5 Rate limiting

```ini
MaxSubmissionsPerIPPerMinute=30        ; cap MAIL FROM per source IP per minute
MaxOutboundPerDestinationPerMinute=60  ; cap outbound per destination domain per minute
```

The first refuses excess submissions with `421` — it contains a compromised account. The
second *defers* rather than bounces, which keeps you the right side of large providers'
rate limits.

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
