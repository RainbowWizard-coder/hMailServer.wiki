# Version History to 6.2.10

> This page began as a chapter of the 6.2.10 manual and has been corrected for 6.2.24. The Control Panel's pages are grouped differently now, so the paths below use today's groups; the TLS ports 465, 993 and 995 exist only after you create them on the TCP/IP ports page (a fresh install seeds 25, 587, 110 and 143); and everything added since 6.2.10 is in [[Changes Since 6.2.10]]. Where a value here disagrees with the [[Settings Reference]], which is generated from the code, the reference is right.


### 6.2.10 — security and housekeeping

- **Fifteen COM methods reported success on calls they had refused.** They returned
  `false` from `HRESULT` functions, and `false` is `S_OK`. Five `InterfaceCache` getters
  returned before writing `*pVal`, handing an unauthorized caller success plus
  uninitialized memory; `SetAdministratorPassword` and five siblings reported a password
  change that never happened. Found by running CodeQL's C++ suite by hand — the workflow
  had only ever analysed C#, leaving the entire protocol surface unscanned.
- **The PHP WebAdmin is removed.** It stored the administrator password in plaintext in a
  PHP session and required DCOM to be opened up for the web server account.
- **The retired Administrator is removed** from the repository. `Interop.hMailServer.dll`
  now comes from `Shared`, so the packaged output is unchanged.
- Code-quality findings on shipped, hand-written code taken to **zero**.

### 6.2.9

- LiveCharts upgraded; dashboard charts no longer render as a white block on the dark
  theme.
- First automated tests for the Control Panel.

### 6.2.8

- Fixed list editors rendering every row blank.
- Fixed the Control Panel becoming unusable after an hMailServer service restart.

### 6.2.7

- Control Panel usability: DKIM key generation with the DNS record shown and copyable,
  password reveal toggles and a strong-password generator, date pickers, Enter/Esc in
  dialogs, window state remembered.

### 6.2.6

- **IMAP4rev2 (RFC 9051)** as an opt-in session mode.
- Control Panel visual redesign; complete settings coverage; real QR code for 2FA.

### 6.2.5

- Fixed two defects that broke default fresh installs: DPAPI database-password
  truncation, and the create-table scripts stamping the wrong schema version.

### 6.2.0 – 6.2.4

- The **Control Panel** replaces the classic Administrator.
- SCRAM-SHA-256 and SCRAM-SHA-256-PLUS, Argon2id, OAuth2 bearer authentication.
- **Sieve (RFC 5228)** and **ManageSieve (RFC 5804)**.
- SMTPUTF8/EAI, PIPELINING, ENHANCEDSTATUSCODES, DSN, SRS, CHUNKING/BDAT, BATV.
- Prometheus metrics and health probes; JSON logging; slow-query log.
- Active Directory account pickers.

### 6.0.0

- Visual Studio 2026 toolchain, OpenSSL 4.0, Boost 1.91, PostgreSQL 18, 64-bit only.
- PBKDF2-HMAC-SHA256 password hashing; TLS 1.2/1.3 defaults.
- MTA-STS, DANE with in-process DNSSEC validation, TLS-RPT.
- DMARC evaluation, ARC sealing, Ed25519 DKIM.
- ACME v2 (Let's Encrypt) built in; REST API; Prometheus metrics; web services server.
- IMAP MOVE, ID and SPECIAL-USE; SMTP 8BITMIME.

---
