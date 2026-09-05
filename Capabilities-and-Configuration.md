# Capabilities and Configuration

The capability inventory as the server advertises it today (every SMTP, IMAP, POP3 and ManageSieve keyword), transport security, sender authentication, operations, and the configuration reference checked key by key against the code. File and line references point into the repository at the commit this page was written from (6.2.24, master of 4 September 2026). Sections headed Unconfirmed or Contradictions record what could not be verified or where documents disagreed, and are left in on purpose.


Scope: `README.md` (581 lines) at repo root, checked line by line against the server source under `hmailserver/source/Server`, the installer under `hmailserver/installation`, the DB scripts, the Tools solutions and `.github/workflows`. All paths below are relative to `c:/Users/chris/Documents/projects/hmailserver/`; `Server/` means `hmailserver/source/Server/`. "README:N" is a README line number.

Method note for page writers: `[Settings]` keys are read through `IniFileSettings::ReadIniSettingString_/Integer_`, which first consults a database-reconciled overlay and only then `hMailServer.INI`; every OTHER section (`[Database]`, `[Directories]`, `[Security]`, `[LDAP]`, `[GUILanguages]`) is read from the file only (source: Server/Common/Application/IniFileSettings.cpp:803-833). The `[LDAP]` section has its own reader (Server/Common/LDAP/LdapSettings.cpp:17,357,368).

## 1. Identity, version, schema

- Product: hMailServer, SMTP/IMAP/POP3 server for Windows, maintained fork by Christopher Holloway / Progressive Robot Ltd (source: README:7-9)
- Version stamp is 6.2.24 (source: Server/Common/Application/Version.h:5 `HMAILSERVER_VERSION "6.2.24"`; hmailserver/installation/section_setup_64.iss:6-7 `AppVersion=6.2.24`, `VersionInfoVersion=6.2.24.0`)
- Required database schema version is **6025**, not 6010 (source: Server/Common/Application/Constants.h:176 `#define REQUIRED_DB_VERSION 6025`). README:104 says "Database version 6010" — STALE.
- Schema history 6006-6010 documented in the same header: 6006 folderspecialuse; 6007 secondary DKIM selector/key; 6008 per-port client-certificate policy; 6009 encrypted private-key passphrase column; 6010 seeds `ASArcFilteringEnabled` (0) and `ASArcTrustedSealers` ('') (source: Constants.h:157-175). Later bumps (6013 SAVEDATE column, 6014 hm_imap_metadata) are referenced from IMAPCommandCapability.cpp:142-149.
- Installer is a single x64 Inno Setup exe; `ArchitecturesAllowed=x64`, `ArchitecturesInstallIn64BitMode=x64` (source: section_setup_64.iss:4-5)
- License AGPL-3.0-or-later (source: SPDX header on every source file, e.g. Server/IMAP/IMAPCommandCapability.cpp:4; `LICENSE` exists at repo root)

## 2. Mail protocols — what is actually advertised

### SMTP EHLO keywords (source: Server/SMTP/SMTPConnection.cpp:2445-2557 `SendEHLOKeywords_`)

Unconditional, in this order:
- `SIZE <n>` (n = MaxMessageSize KB x 1024; bare `SIZE` when 0) (2453-2461)
- `8BITMIME` (2464)
- `PIPELINING` (2469)
- `CHUNKING` — BDAT, RFC 3030 (2473)
- `BINARYMIME` — RFC 3030; **local delivery only**: a recipient needing onward relay is refused at RCPT TO with 554 5.6.3 (2474-2481, 1322); DATA is refused with BODY=BINARYMIME (3123). README:34 does NOT list BINARYMIME — GAP.
- `SMTPUTF8` (2484)
- `ENHANCEDSTATUSCODES` (2487)
- `DSN` — RET/ENVID on MAIL, NOTIFY/ORCPT on RCPT, NOTIFY=NEVER honoured (2489-2491)
- `HELP` as the terminating line (2555)

Conditional:
- `XCLIENT ADDR NAME PORT PROTO HELO LOGIN` only when `XClientPermitted_()` (real TCP peer is in `SMTPXClientTrustedIPs`); untrusted peers never see it and get 550 if they try (2493-2499)
- `STARTTLS` on a non-TLS connection when the port is STARTTLS-optional or -required (2501-2507)
- `AUTH LOGIN [PLAIN] SCRAM-SHA-256 [SCRAM-SHA-256-PLUS] [XOAUTH2 OAUTHBEARER]` only when AUTH is enabled and (TLS, or cleartext auth is not refused). PLAIN requires the SMTP "allow plain text" setting; SCRAM-SHA-256 is always offered when AUTH is; `-PLUS` only on TLS; XOAUTH2/OAUTHBEARER only when `OAuth2Enabled=1` and (`OAuth2RequireTLS=0` or TLS) (2525-2553); `EXTERNAL` only when the connection's client certificate verified against the port's CA and names an address (added 5 September 2026)
- AUTH is withheld entirely on cleartext when the port is STARTTLS-required OR the IP range has RequireTLSForAuth (2525-2530)
- MaxSubmissionsPerIPPerMinute exceeded -> `421 Too many messages from your IP address...` (source: SMTPConnection.cpp:736)
- Acceptance deadline exceeded after end-of-data -> temporary `451` and the message is not accepted (source: SMTPConnection.cpp:2020); `FinalizationTimeout` default 240 s is the deadline (IniFileSettings.cpp:281)
- Legacy HELO sessions get plain non-enhanced replies (README:495; SMTPConnection.cpp:1227 comment) — consistent
- HAProxy PROXY protocol v1/v2 accepted only when `SMTPProxyProtocolEnabled=1` and the peer is in `SMTPProxyProtocolTrustedIPs` (README:395-404; IniFileSettings.cpp:620-621). PROXY parsing code itself not read for this fact base — the setting names and defaults are confirmed.

### IMAP CAPABILITY (source: Server/IMAP/IMAPCommandCapability.cpp:24-183)

Always: `IMAP4 IMAP4rev1 IMAP4rev2 CHILDREN` (24), `THREAD=ORDEREDSUBJECT THREAD=REFERENCES` (42), `NAMESPACE RIGHTS=texk MOVE ID SPECIAL-USE CREATE-SPECIAL-USE UNSELECT UIDPLUS ENABLE STATUS=SIZE ESEARCH CONDSTORE QRESYNC LIST-EXTENDED SEARCHRES WITHIN UTF8=ACCEPT` (114), `LIST-STATUS` (118), `PREVIEW` (122), `MULTIAPPEND` (126), `REPLACE` (130), `SAVEDATE` (135), `METADATA` (139), `OBJECTID` (144), `BINARY` (148), `LITERAL-` (163), `APPENDLIMIT` (bare before auth, `APPENDLIMIT=<bytes>` after) (170-181)

Gated by database settings (hm_settings rows, all seeded 1 = on): `IDLE` (`enableimapidle`), `QUOTA QUOTA=RES-STORAGE` (`enableimapquota`), `SORT` (`enableimapsort`), `ACL` (`enableimapacl`) (source: IMAPCommandCapability.cpp:28-46; hmailserver/source/DBScripts/CreateTablesMSSQL.sql:910-918)

Connection-dependent: `STARTTLS` (49-51); `LOGINDISABLED` when auth is refused on cleartext (76-77); `AUTH=PLAIN`, `AUTH=SCRAM-SHA-256` when `EnableImapSASLPlain` is on and auth is available (79-91); `AUTH=SCRAM-SHA-256-PLUS` only on TLS (96-97); `AUTH=XOAUTH2 AUTH=OAUTHBEARER` when OAuth2 enabled (101-103); `AUTH=EXTERNAL` when auth is available and the client certificate verified against the port's CA and names an address (added 5 September 2026); `SASL-IR` when `EnableImapSASLInitialResponse` (105-106); `UNAUTHENTICATE` only once authenticated (155-156)

- `EnableImapSASLPlain` and `EnableImapSASLInitialResponse` are hm_settings rows seeded **0** (source: CreateTablesMSSQL.sql:1037-1039). This is the "one setting whose shipped default is off" in README:66 — CONFIRMED. Note it gates SCRAM on IMAP too, not only PLAIN (IMAPCommandCapability.cpp:79-97).
- `ENABLE IMAP4rev2` switches the session to rev2 semantics and implies UTF8=ACCEPT; `ENABLE UTF8=ACCEPT` alone is also honoured (source: Server/IMAP/StaticIMAPCommandHandlers.cpp:203-218)
- rev2 deltas implemented: RECENT/\Recent removed, [UNSEEN] removed on SELECT/EXAMINE, ESEARCH-by-default SEARCH, STATUS RECENT removed (source: IMAPCommandSelect.cpp:134,148; IMAPCommandExamine.cpp:121,135; IMAPCommandSearch.cpp:344; IMAPCommandStatus.cpp:105)
- README:35 says LIST-STATUS, non-synchronising literals and BINARY "are still missing" — **CONTRADICTED**: all three are advertised (LIST-STATUS:118, LITERAL-:163, BINARY:148). LITERAL- rather than LITERAL+ is deliberate (4096-byte non-sync cap) (150-163).
- README:35 also omits the following advertised capabilities: CHILDREN, RIGHTS=texk, UNSELECT, ENABLE, STATUS=SIZE, LIST-EXTENDED, WITHIN, UTF8=ACCEPT, PREVIEW, MULTIAPPEND, REPLACE, SAVEDATE, METADATA, OBJECTID, UNAUTHENTICATE, APPENDLIMIT, QUOTA=RES-STORAGE, LOGINDISABLED, SASL-IR — GAP.
- IMAP SEARCH bounded by `IMAPSearchTimeout=60` s and `IMAPSearchMaxMegabytes=2048` (source: IniFileSettings.cpp:347-349)
- Expunge history for QRESYNC/CONDSTORE pruned to `IMAPExpungeRetentionRecords=5000`, task runs every 12 x 60 minutes (source: IniFileSettings.cpp:646; Server/Common/Application/Application.cpp:679 `SetMinutesBetweenRun(12 * 60)`)

### POP3 CAPA (source: Server/POP3/POP3Connection.cpp:438-536 `ProtocolCAPA_`)

- Always: `UIDL`, `TOP` (440), `RESP-CODES` (485), `AUTH-RESP-CODE` (493), `IMPLEMENTATION hMailServer` (499), `PIPELINING` (508), `UTF8` (511), `EXPIRE NEVER` (520)
- Conditional: `SASL PLAIN SCRAM-SHA-256 SCRAM-SHA-256-PLUS` on TLS, `SASL PLAIN SCRAM-SHA-256` on cleartext when permitted (461-463), plus `EXTERNAL` when the client certificate verified against the port's CA and names an address (added 5 September 2026); `STLS` when applicable (480); `LOGIN-DELAY <n>` when `Pop3LoginDelaySeconds` > 0 (532)
- `Pop3LoginDelaySeconds=0` default (source: IniFileSettings.cpp:619) — not in README (GAP)
- External POP3 account fetching exists (`FetchAccount` COM interface; `MaxNumberOfExternalFetchThreads=15`) (source: Server/COM/InterfaceAccount.cpp; IniFileSettings.cpp:156) — README:36 "retrieval from external POP3 accounts on a schedule" CONFIRMED in outline.

### ManageSieve (source: Server/Common/Sieve/ManageSieveServer.cpp)

- Commands handled: LOGOUT, CAPABILITY, NOOP, STARTTLS, AUTHENTICATE, UNAUTHENTICATE, LISTSCRIPTS, PUTSCRIPT, GETSCRIPT, SETACTIVE, DELETESCRIPT, RENAMESCRIPT, CHECKSCRIPT, HAVESPACE (1164-1489)
- Capability response: `"IMPLEMENTATION" "hMailServer ManageSieve"`, `"SIEVE" "<extensions>"`, `"STARTTLS"` only pre-handshake with a certificate, `"SASL" "PLAIN"` (or `"SASL" ""` when cleartext auth is refused), `"UNAUTHENTICATE"`, `"VERSION" "1.0"` (909-946)
- Only SASL mechanism on ManageSieve is PLAIN (934) — no SCRAM there.
- README:468 lists the commands but omits RENAMESCRIPT, UNAUTHENTICATE, NOOP, LOGOUT — GAP.
- Listener off by default: `ManageSieveServerPort=0`, `ManageSieveServerBindAddress=127.0.0.1` (source: IniFileSettings.cpp:453-454); standard port 4190 is README's statement (README:461), not enforced by code.

## 3. Transport security

- TLS versions are a bitmask `SslVersions` in hm_settings: TLS1.0=2, 1.1=4, 1.2=8, 1.3=16; seeded value 24 = TLS 1.2 + 1.3 (source: Server/Common/TCPIP/SocketConstants.h:69-75; CreateTablesMSSQL.sql:1033) — README:42 "TLS 1.2 and 1.3 by default" CONFIRMED.
- `TlsKeyExchangeGroups` default `X25519MLKEM768:SecP256r1MLKEM768:X25519:secp384r1:secp256r1` (source: IniFileSettings.cpp:572) — hybrid PQ first, CONFIRMED.
- `TlsCipherSuites13` default empty = OpenSSL defaults; TLS<=1.2 list is the DB setting `SslCipherList` (source: IniFileSettings.cpp:578; Constants.h:139; CreateTablesMSSQL.sql:1031 seeds the legacy long list)
- `AEAD-ONLY` preset: setting `SslCipherList` to exactly that name (case-insensitive) expands to 9 ECDHE/DHE GCM and CHACHA20 suites; misspellings are reported as error 5511, not ignored (source: Server/Common/TCPIP/SslContextInitializer.cpp:649-690)
- Session tickets/cache/timeout/rotation: `TlsSessionTicketsEnabled=1`, `TlsSessionCacheSize=0`, `TlsSessionTimeoutSeconds=0`, `TlsTicketKeyRotationSeconds=0` (source: IniFileSettings.cpp:584-588)
- `MtaStsEnabled=1`, `DaneEnforcementEnabled=1`, `DnssecValidationEnabled=1`, `DnssecTrustAnchors=""` (source: IniFileSettings.cpp:402-405)
- DANE validates the MX RRset under DNSSEC before applying TLSA to a host; an MX chain that fails validation skips that host (RFC 7672 s2.2) (source: Server/SMTP/ExternalDelivery.cpp:251-320; resolver in Server/Common/TCPIP/DnssecResolver.cpp) — README:44 CONFIRMED.
- TLS-RPT: `TlsRptFromAddress=""` (off), `TlsRptOrganizationName=hMailServer`; with the address empty the task logs that statistics are collected but never sent (source: IniFileSettings.cpp:483-484; Server/SMTP/TlsRptReporterTask.cpp:52) — README:49 CONFIRMED.
- ACME: `AcmeEnabled=0`, `AcmeDirectoryUrl=https://acme-v02.api.letsencrypt.org/directory`, `AcmeContactEmail=""`, `AcmeDomains=""`, `AcmeHttpPort=80`, `AcmeReuseKey=1`, plus `AcmeCertificateDirectory=""` (not in README) which defaults to `<DataFolder>\ACME` (source: IniFileSettings.cpp:595-601; Server/Common/Util/AcmeClient.cpp:248-256)
- ACME applies the certificate as an SSL certificate record named "ACME (automatic)" (`fullchain.pem`/`privkey.pem`), assigns it to TLS-enabled ports with no certificate, then restarts the TCP servers to load it — the Windows service itself is not restarted (source: AcmeClient.cpp:1524-1592) — README:50,342 CONFIRMED.
- Encrypted private-key passphrase column `hm_sslcertificates.sslprivatekeypassword` (schema 6009) (source: Constants.h:167-169) — README:45 CONFIRMED by schema comment only.
- Per-port inbound client-certificate policy exists (schema 6008; `InterfaceTCPIPPort` ClientCertificatePolicy) (source: Constants.h:163-166; Server/COM/InterfaceTCPIPPort.cpp) — NOT in README (GAP).
- SNI: symbol hits in Server/Common/TCPIP/TCPConnection.cpp and Server/SMTP/SMTPClientConnection.h only; not read in depth — treat README:42 "with SNI" as plausible, unconfirmed here.

## 4. Sender authentication and anti-abuse

- DKIM `a=` tag: `ed25519-sha256`, `rsa-sha256`, or `rsa-sha1` (source: Server/Common/AntiSpam/DKIM/DKIM.cpp:372); `DkimAcceptSha1=0` default refuses SHA-1 on verification (IniFileSettings.cpp:642)
- DKIM `t=` is always emitted and `x=` when `DKIMSignatureValiditySeconds` > 0 (source: DKIM.cpp:1284 `" t=%I64d; x=%I64d;"`); `DKIMSignatureValiditySeconds=0`, `DKIMEnforceSignatureExpiry=1`, `DKIMExpiryClockSkewSeconds=300`, `DkimOversignHeaders=""` (IniFileSettings.cpp:464-474) — README:56 CONFIRMED.
- ARC sealing `ArcSealingEnabled=0` (IniFileSettings.cpp:455); ARC seal algorithms rsa-sha256 / ed25519-sha256 (Server/Common/AntiSpam/DKIM/Arc.cpp:129)
- Inbound ARC filtering is NOT an INI key: `ASArcFilteringEnabled` and `ASArcTrustedSealers` are hm_settings rows seeded 0 / '' and exposed as COM `AntiSpam.ArcTrustedSealers` (source: Constants.h:118-119; CreateTablesMSSQL.sql:995-997; Server/COM/InterfaceAntiSpam.cpp:1237-1261; Server/Common/AntiSpam/DKIM/SpamTestArc.cpp:275). README:57 names the setting without saying where it lives.
- DMARC organisational domain from a compiled-in Public Suffix List (source: Server/Common/AntiSpam/DMARC/PublicSuffixList.cpp, PublicSuffixListData.h) — README:55 CONFIRMED. `DmarcTreeWalkEnabled=1` (IniFileSettings.cpp:639) — not in README.
- DMARC aggregate reports: `DmarcRptFromAddress=""` (off), `DmarcRptOrganizationName=hMailServer`, `DmarcRptSchemaVersion=1` (2 = RFC 9990; other values -> error 6210 and 1) (source: IniFileSettings.cpp:490-527). README config lists only DmarcRptSchemaVersion — the sender address key is not in README (GAP).
- `SpfVoidLookupLimit=2` (IniFileSettings.cpp:640) — not in README.
- SRS: `SRSEnabled=0`, `SRSSecret=""`; addresses valid for `kMaxAgeDays = 21` (source: IniFileSettings.cpp:614-615; Server/Common/Util/SRS.cpp:24) — README:497 CONFIRMED. Legacy `RewriteEnvelopeFromWhenForwarding=0` still exists (IniFileSettings.cpp:613).
- BATV: `BATVEnabled=0`, `BATVSecret=""`; `prvs=` implementation in Server/Common/Util/BATV.cpp (source: IniFileSettings.cpp:616-617). README:58 mentions BATV but the config section omits both keys (GAP).
- SpamAssassin, DNSBL, SURBL, greylisting, HELO host check, PTR check, MX check all present (source: Server/COM/InterfaceAntiSpam.cpp; Server/COM/InterfaceDNSBlackLists.cpp; Server/Common/AntiSpam/SpamTestHeloHost.cpp) — README:59 CONFIRMED in outline.
- Anti-virus: ClamAV (`ClamAVEnabled/Host/Port` DB settings), clamscan and custom scanner via `InterfaceAntiVirus` (source: Constants.h:141-143; Server/COM/InterfaceAntiVirus.cpp); scanner-failure policy `AVFailAction=0` (deliver), `AVFailRetryMinutes=15`, `AVFailMaxHolds=16` (IniFileSettings.cpp:537-551) — the AVFail keys are NOT in README (GAP).
- Attachment blocking (`BlockedAttachment`), auto-ban (`AutoBanOnLogonFailureEnabled` seeded 1) (source: Server/COM/InterfaceAntiVirus.cpp; CreateTablesMSSQL.sql:1001)
- Login tarpit `LogonTarpitSeconds` (SMTP/POP3/IMAP) and recipient tarpit `SmtpTarpitCount`/`SmtpTarpitDelaySeconds` (COM `AntiSpam.TarpitCount`/`TarpitDelay`), both off by default, added 5 Sep 2026; a pause on the connection's own timer (`TCPConnection::EnqueueDelay`, `BCTDelay`), never a worker thread (source: AccountLogon::TarpitDelaySeconds; SMTPConnection::TarpitRecipient_)
- Rate limits: `MaxSubmissionsPerIPPerMinute=0`, `MaxOutboundPerDestinationPerMinute=0` (source: IniFileSettings.cpp:618,673)
- Trace headers off by default: `AuthenticationResultsEnabled=0`, `ReceivedSpfHeaderEnabled=0`, `AuthenticationResultsIdentity=""` (IniFileSettings.cpp:480-482) — not in README (GAP).
- External filter hook: `FilterHookUrl=""`, `FilterHookTimeoutSeconds=10`, `FilterHookFailClosed=0`, `FilterHookRejectScore=100`, `FilterHookMaxMessageSizeKB=10240` (IniFileSettings.cpp:658-662) — not in README (GAP).
- Quarantine: `QuarantineEnabled=0`, `QuarantineRetentionDays=30` (IniFileSettings.cpp:624-625) — not in README (GAP).

## 5. Account security and authentication

- Password hash scheme ids: 0 None, 1 Blowfish, 2 MD5, 3 SHA256, 4 PBKDF2, 5 Argon2id, 6 DPAPI (source: Server/Common/Util/Crypt.h:18-27)
- `PreferredHashAlgorithm=4` (**PBKDF2**) is the shipped default; values outside 3-5 are reported as error 5528 and reset to 4 (source: IniFileSettings.cpp:171-193). README:70 lists "Argon2id and PBKDF2-HMAC-SHA256" without stating the default; a header comment claiming Argon2id is the default (Server/Common/Util/Pop3LoginDelay.h:9) is inconsistent with the INI default.
- `MinimumAcceptedHashAlgorithm=0` (policy off), `PasswordPepper=""` (only affects Argon2id) (source: IniFileSettings.cpp:198-203)
- Password policy keys (all off/0): `PasswordPolicyMinimumLength`, `PasswordPolicyRequireMixedCase`, `PasswordPolicyRequireDigit`, `PasswordPolicyRequireNonAlphanumeric`, `PasswordPolicyRejectCommon`, `PasswordPolicyHistoryCount`, `PasswordPolicyMaximumAgeDays` (IniFileSettings.cpp:666-672) — not in README (GAP).
- Account lockout: `AccountLockoutThreshold=0` (off), `AccountLockoutWindowMinutes=30`, `AccountLockoutMinutes=30` (IniFileSettings.cpp:558-564) — not in README (GAP).
- SCRAM-SHA-256 with deterministic anti-enumeration salts (source: Server/Common/Util/Hashing/ScramSha256.cpp, symbol hit "deterministic"); SASLprep in Server/Common/Util/Parsing/StringParser.cpp — README:66,71 CONFIRMED in outline.
- OAuth2 bearer: `OAuth2Enabled=0`, `OAuth2RequireTLS=1`, `OAuth2AllowedAlgorithms=RS256`, `OAuth2HmacSecret=""`, `OAuth2PublicKeyFile=""`, `OAuth2Issuer=""`, `OAuth2Audience=""`, `OAuth2UsernameClaim=email` (source: IniFileSettings.cpp:208-229) — README:67 names the feature; none of the keys appear in the README config section (GAP).
- Outbound XOAUTH2 to smart hosts: `OutboundOAuth2TokenUrl`, `OutboundOAuth2ClientId`, `OutboundOAuth2ClientSecret`, `OutboundOAuth2Scope=https://outlook.office365.com/.default`, `OutboundOAuth2Hosts=smtp.office365.com`, `OutboundOAuth2FixedToken`, `FetchOAuth2Hosts=outlook.office365.com` (IniFileSettings.cpp:210-217) — not in README at all (GAP).
- `DisableAUTHList=""` (IniFileSettings.cpp:674) — not in README.
- TOTP for administrative logon: Server/COM/COMAuthentication.cpp; Control Panel Tools/ControlPanel/Views/ConnectView (source: grep hits) — README:72,115 CONFIRMED in outline.
- SERVER-enforced administrator second factor (added 5 Sep 2026): `[Security] AdministratorTotpSecret` (DPAPI-protected). COMAuthentication refuses password-only once enrolled, `AuthenticateWithCode` is the way in; REST API needs `X-hMailServer-OTP` header and 401s with `X-hMailServer-OTP: required`. Enrol/remove via `Settings.EnrolAdministratorTOTP`/`DisableAdministratorTOTP`; state via `Application.AdministratorTOTPEnabled`. CP connect flow prompts and retries; `AdministratorTwoFactorDialog` enrols. Distinct from and stronger than the older HKLM Control-Panel-only TOTP (source: COMAuthentication.cpp; RestApiServer.cpp AuthenticateBasic_/BuildUnauthorizedResponse_; InterfaceSettings.cpp; ServerSession.cs).
- Control Panel AD pickers: Tools/ControlPanel/Services/ActiveDirectoryService.cs (System.DirectoryServices) — README:114 CONFIRMED in outline.

### `[LDAP]` section (source: Server/Common/LDAP/LdapSettings.cpp)

- Section absent by default; `Enabled=0` (229)
- `Server=""` (230, required when enabled: 119), `Port=0` -> 636 for LDAPS else 389 (231, 68-71)
- `Security=2` — 0 plain, 1 StartTLS, 2 LDAPS (235; LdapSettings.h:20-22)
- `VerifyCertificate=1` (252), `AllowUnprotectedPassword=0` (253)
- `BindMethod=0` — 0 Simple, 1 Negotiate (SSPI Kerberos/NTLM) (255; LdapSettings.h:40-41)
- `SearchBase=""` (258), `UserSearchFilter=(&(objectCategory=person)(objectClass=user)(sAMAccountName=%u))` (259, 18-19), `UserDnTemplate=""` (260)
- `ServiceUsername`, `ServiceDomain`, `ServicePassword` all "" (261-263)
- `TimeoutSeconds=10`, clamped 1-90 (270, 25-27)
- `FallbackToWindowsLogon=0` (276)
- Provisioning: `SyncFilter=(&(objectClass=user)(objectCategory=person)(mail=*)(!(userAccountControl:1.2.840.113556.1.4.803:=2)))` (278, 40-42), `SyncMailAttribute=mail`, `SyncUsernameAttribute=sAMAccountName`, `SyncDisplayNameAttribute=displayName` (279-281, 44-46), `SyncMaxUsers=5000` max 100000 (299, 48-54)
- `SyncScheduleMinutes=0` (off), clamped 15-10080 when set; the task is registered only when set (322-334, 62-63; Server/Common/LDAP/DirectorySyncTask.h:33) — README:69 CONFIRMED.
- README:68-69 claim "verified against a live Windows Server 2025 DC" is not verifiable from code — UNCONFIRMED.

## 6. Mail filtering and routing

### Sieve (source: Server/Common/Sieve/SieveParser.cpp:138-213, SieveEvaluator.cpp)

- Actions: keep, fileinto, discard, redirect, stop, setflag/addflag/removeflag, vacation, reject/ereject, include/return/global, addheader/deleteheader (editheader), notify (SieveEvaluator.cpp:329-553; SieveParser.cpp:536-542)
- Tests: header, address, envelope, exists, size, allof/anyof/not/true, hasflag, body, mailboxexists, ihave, environment, date, currentdate, string, duplicate, spamtest (SieveParser.cpp:561-562)
- Supported extensions (complete): fileinto, envelope, imap4flags, body, mailbox, vacation, vacation-seconds, copy, relational, subaddress, regex, ihave, environment, date, index, spamtest, spamtestplus, duplicate, editheader, variables, reject, ereject, include, enotify, comparator-i;ascii-casemap, comparator-i;octet, comparator-i;ascii-numeric (SieveParser.cpp:144-213)
- ManageSieve advertises: `fileinto copy relational subaddress vacation vacation-seconds imap4flags body mailbox regex ihave environment date index spamtest spamtestplus duplicate editheader variables reject ereject include enotify` (ManageSieveServer.cpp:332)
- README:77,468 lists only copy, relational, subaddress, imap4flags, vacation (+ :seconds) — the other 19 extensions are UNDERCLAIMED (GAP).
- virustest deliberately absent (SieveParser.cpp:176-181)
- Script storage: `<DataFolder>\Sieve\<account>\active.sieve`; global include scripts in `<DataFolder>\Sieve\_global\<name>.sieve` (source: Server/Common/Sieve/SieveStorage.cpp:58-112) — README:468 "stored as files under the data directory" CONFIRMED.
- Only the five system flags can be stored (README:468) — not separately verified here.

### Rules, scripts, routing

- Event scripts implemented: OnAcceptMessage, OnBackupCompleted, OnBackupFailed, OnClientConnect, OnClientLogon, OnClientValidatePassword, OnDeliverMessage, OnDeliveryFailed, OnDeliveryStart, OnError, OnExternalAccountDownload, OnHELO, OnRecipientUnknown, OnSMTPData, OnTooManyInvalidCommands (source: Server/Common/Scripting/*.cpp string literals). README:79 lists only five categories — GAP.
- Script engine timeout `ScriptTimeout=60` s; `ExternalProcessTimeout=300` s (IniFileSettings.cpp:307-308)
- Smart-host failover: a relayer host string containing `|` is split and each host tried in order (source: Server/SMTP/ExternalDelivery.cpp:444-449) — README:81 CONFIRMED.
- Plus-addressing (`InterfaceDomain`), catch-all, distribution lists, routes, aliases: present in COM layer (source: Server/COM/InterfaceDomain.cpp, InterfaceCache.cpp) — README:80 CONFIRMED in outline.
- `RejectFullMailboxAtRcpt=1`, `QuotaWarningPercent=90` (IniFileSettings.cpp:641,643) — not in README.

## 7. Operations and observability

### Metrics listener (source: Server/Common/Util/MetricsServer.cpp)

- Paths: `/livez`, `/readyz`, `/healthz`, `/metrics` (930-951); readiness staleness ceiling `DatabaseProbeStalenessMilliseconds = 20000` (108) — README:470 "within the last 20 seconds" CONFIRMED.
- `/metrics` answers 503 on a non-loopback bind with no credential, and 503 when TLS was requested but could not be prepared; probes never authenticate (391-397, 1417-1458) — README:369-375 CONFIRMED.
- Metric names exported: hmailserver_auth_failures_total, hmailserver_auth_success_total, hmailserver_build_info, hmailserver_command_processing_seconds, hmailserver_database_connected, hmailserver_database_probe_age_seconds, hmailserver_database_probe_success_timestamp_seconds, hmailserver_database_up, hmailserver_db_connections, hmailserver_db_query_seconds, hmailserver_db_slow_queries_total, hmailserver_delivery_queue_messages, hmailserver_delivery_queue_oldest_message_age_seconds, hmailserver_domain_messages_received_total, hmailserver_domain_messages_sent_total, hmailserver_messages_bounced_total, hmailserver_messages_deferred_total, hmailserver_messages_delivered_total, hmailserver_messagestore_missing_files, hmailserver_metrics_unauthorized_requests_total, hmailserver_processed_messages_total, hmailserver_sessions, hmailserver_spam_messages_total, hmailserver_start_time_seconds, hmailserver_state, hmailserver_tls_certificate_expiry_seconds, hmailserver_tls_handshake_failures_total, hmailserver_tls_handshakes_total, hmailserver_viruses_removed_total, hmailserver_workqueue_blocking_tasks_waiting, hmailserver_workqueue_depth (grep of MetricsServer.cpp)
- Per-domain counters need `MetricsPerDomainEnabled=1` (default 0) (IniFileSettings.cpp:656) — not in README (GAP).
- Settings: `MetricsServerPort=0`, `MetricsServerBindAddress=127.0.0.1`, `MetricsServerAuthToken/Username/Password=""`, `MetricsServerCertificateFile/PrivateKeyFile=""` (IniFileSettings.cpp:426-437)

### OpenTelemetry (source: Server/Common/Util/Otel*.cpp)

- `OtelEndpoint=""` traces `/v1/traces` (OtelTracer.cpp:72); `OtelMetricsEndpoint=""` `/v1/metrics` (OtelMetricsExporter.cpp:64); `OtelLogsEndpoint=""` `/v1/logs` (OtelLogExporter.cpp:51); default port 4318 (OtelExportChannel.cpp:21,60,67); `OtelServiceName=hmailserver`; `OtelMetricsInterval=60` clamped 5-3600 (IniFileSettings.cpp:448-452; OtelMetricsExporter.cpp:30-31,79-80) — README:376-386 CONFIRMED.
- `traceparent` read from message headers on delivery and emitted onward (source: Server/Common/Util/OtelTraceContext.cpp:188,210,266; Server/SMTP/SMTPDeliverer.cpp; Server/SMTP/SMTPMessageHeaderCreator.cpp; also HTTP in RestApiServer.cpp, WebServicesServer.cpp, HTTPClient.cpp) — README:87 CONFIRMED.

### Windows Event Log, logs, disk, backup

- `WindowsEventLogEnabled=1`, `WindowsEventLogLevel=2` clamped 1-4 (IniFileSettings.cpp:628-636); throttle 5 events per id per 10-minute window, hard-coded (Server/Common/Application/WindowsEventLog.cpp:95-96) — README:387-394 CONFIRMED.
- `JsonLogging=0`, `LogDeleteDays=0`, `SepSvcLogs=0` (per-service log files), `LogLevel=9`, `MaxLogLineLen=500`, `SlowQueryLogMilliseconds=0` (IniFileSettings.cpp:406-409,251-253). Slow-query log and SepSvcLogs keys are not in README (GAP; README:88 describes the features).
- `MessageStoreFsync=0`; `MessageStoreConsistencyCheck=0` writes `<LogFolder>\hMailServer_messagestore_consistency.report` (IniFileSettings.cpp:410,425; Server/Common/Application/MessageStoreConsistencyTask.cpp:74) — CONFIRMED.
- `MinimumFreeDiskSpaceMB=100`, `DiskSpaceWarningThresholdMB=1024`, negatives clamped to 0 (IniFileSettings.cpp:411-420)
- `ShutdownDrainSeconds=0` (408); `ScheduledBackupTime=""`, `ScheduledBackupIntervalMinutes=0`, `ScheduledBackupKeepCount=0`, `ScheduledBackupMaxAgeDays=0` (444-447)
- `DatabaseStatementTimeout=30`, negative -> 0; script runner asks for 1800 s (IniFileSettings.cpp:645-650; Server/Common/SQL/PGConnection.cpp:304; MySQLConnection.cpp:657) — README:429-433 CONFIRMED.
- Bounded waits: `DNSQueryTimeout=10`, `ClientSessionCeiling=1800`, `DBConnectionAcquireTimeout=60`, `ScriptTimeout=60`, `ExternalProcessTimeout=300`, `AsyncQueueStallThreshold=120`, `AsyncQueueReservedThreads=2`, `FinalizationTimeout=240` (IniFileSettings.cpp:281-315) — README:89 describes these ceilings but names none of the keys (GAP).
- Message trace: `MessageTraceEnabled=0`, `MessageTraceRetentionDays=30` (626-627); archive: `ArchiveDir`, `ArchiveHardLinks=0`, `ArchiveRetentionDays=0`, retention task every 12 h (IniFileSettings.cpp:262-265,644; Application.cpp:661) — not in README (GAP).
- Full-text index: `IndexerFullText=0`, `IndexerFullTextBatchSize=250` (1-100000), `IndexerFullTextMinTokenLength=3` (3-64), `IndexerFullTextMaxTokensPerMessage=2048` (64-1000000); also requires DB `MessageIndexing` (seeded 0) (IniFileSettings.cpp:365-392; CreateTablesMSSQL.sql:1013) — README:444-456 CONFIRMED.

## 8. Technology

- C++ server, `<PlatformToolset>v145` (source: Server/hMailServer/hMailServer.vcxproj) — README:97 CONFIRMED.
- OpenSSL 4.0.1, Boost 1.91.0, PostgreSQL 18.3 libpq referenced from the project/build files (source: grep of hMailServer.vcxproj, *.props, build/*.ps1: `openssl-4.0.1` x4, `boost_1_91_0` x5, `postgresql-18.3` x6) — README:98-100 CONFIRMED (README says "4.0.x").
- Database types accepted in `[Database] Type`: MSSQL, MYSQL, PostgreSQL, MSSQLCE (source: IniFileSettings.cpp:114-120); SQL CE forced to one connection (147-153)
- `libmysql.dll` shipped from `Extras\` into `Bin` as the MySQL/MariaDB client, loaded at runtime (source: hmailserver/installation/section_files_common.iss:31-33; Server/Common/SQL/MySQLInterface.cpp:75). That it is MariaDB Connector/C is stated by the .iss comment and hmailserver/docs/ThirdPartyBinaries.md; the shipped auth plugin DLLs were NOT verified here — UNCONFIRMED.
- Tools and Control Panel target `net10.0-windows` (9 csproj files) (source: grep of hmailserver/source/Tools/**/*.csproj) — README:102 CONFIRMED.
- Quality gates: workflows present — ci.yml, codeql.yml (languages csharp AND c-cpp, weekly cron), dco.yml, dependency-review.yml, installer-smoke.yml, sbom.yml (Syft), scorecard.yml, server-build.yml, sign-release.yml, style.yml, upstream-watch.yml (monthly cron `0 6 1 * *`), verify-binary-provenance.yml; `.github/dependabot.yml` exists (source: `.github/workflows/` listing; codeql.yml:88,229; upstream-watch.yml:17) — README:106 CONFIRMED.

## 9. Administration surfaces

- Control Panel `hMailCP` is WPF, talks over COM; Ctrl+K search button exists ("Search pages, settings and tasks (Ctrl+K)") (source: hmailserver/source/Tools/ControlPanel/MainWindow.xaml:80) — README:111-113 CONFIRMED in outline.
- REST API settings: `RestApiPort=0`, `RestApiBindAddress=127.0.0.1`, `RestApiCertificateFile=""`, `RestApiPrivateKeyFile=""`; falls back to the ACME certificate (IniFileSettings.cpp:591-594; Application.cpp:516-526)
- REST routes actually served (source: Server/Common/Util/RestApiServer.cpp:1592-1774): `/api/v1/apikeys` (GET, POST), `/api/v1/apikeys/<id>` (DELETE), `/api/v1/status`, `/api/v1/domains`, `/api/v1/domains/<name>/accounts`, `/api/v1/domains/<name>/aliases`, `/api/v1/accounts/<address>`, `/api/v1/queue`, `/api/v1/queue/<id>` and `/retry`, `/api/v1/tlsa`, `/api/v1/srv`, `/api/v1/quarantine`, `/api/v1/quarantine/<id>` and `/release`, `/api/v1/openapi.json`
- README:472 omits `/srv`, `/quarantine*`, `/domains/<name>/aliases`, `/openapi.json` — GAP.
- Internal inconsistency: the router matches `/api/v1/apikeys` (1592) but the served OpenAPI document spells the path `/api/v1/api-keys` (3125-3128) — a client following the OpenAPI doc will 404.
- REST auth: Bearer (scoped API key, SHA-256 hex digest stored, 32-byte secret, 8-byte id) preferred, Basic still accepted (1003-1044, 96-99, 298); key scope default "readonly" (111-117); request cap `MaxRequestSize = 64 KB`, socket timeout 10 s, read deadline 30 s, 200 requests per 10 s per credential (64-68, 158-159) — README:118 CONFIRMED; README:363 comment "HTTP Basic auth, administrator password" understates (Bearer keys also work).
- Web services: `WebServicesHttpPort=0`, `WebServicesHttpsPort=0`, `WebServicesBindAddress=0.0.0.0`, plus `WebServicesCertificateFile/PrivateKeyFile=""` (not in README) (IniFileSettings.cpp:602-606); paths served: `/.well-known/mta-sts.txt`, `/mail/config-v1.1.xml`, `/.well-known/autoconfig/mail/config-v1.1.xml`, `/autodiscover/autodiscover.xml`, and `/email.mobileconfig` (Apple profile — not in README) (source: Server/Common/Util/WebServicesServer.cpp:463-470,887-923)
- `MtaStsHostingEnabled=1`, `MtaStsPolicyMode=enforce`, `MtaStsPolicyMaxAge=604800`, `MtaStsPolicyMx=""`, `AutoconfigEnabled=1`, `AutoconfigClientHost=""` (IniFileSettings.cpp:607-612) — README:350-355 CONFIRMED. Note these are inert until a WebServices port is non-zero.
- Secrets: `ProtectStoredSecretsWithDPAPI=1`; Blowfish values always still readable; DPAPI failure falls back to Blowfish "so a secret is never lost" (IniFileSettings.cpp:236; Server/Common/Util/Crypt.cpp:198-206) — README:482 CONFIRMED.
- `ServiceAccountName=""`, `ServiceAccountPassword=""`; `NT SERVICE\hMailServer` is the recommended value per code comment (IniFileSettings.cpp:241-247) — README:484 CONFIRMED.
- Other INI sections read by the server: `[Security] AdministratorPassword`; `[Database] Server, Database, Username, Password, Internal, ServerFailoverPartner, Provider, Type, Passwordencryption, Port, NumberOfConnections=5, ConnectionAttempts=6, ConnectionAttemptsDelay=5`; `[Directories] ProgramFolder, DataFolder, TempFolder, EventFolder, DatabaseFolder, LogFolder`; `[GUILanguages] ValidLanguages`; `[Settings] UseLanguage=English` (IniFileSettings.cpp:97-168,886,939)

## 10. Installing

- `MinVersion=10.0.14393` (Windows 10 1607 / Server 2016), error text confirms 64-bit (source: section_setup.iss:24-28; section_messages.iss:3) — README:130 CONFIRMED.
- Components: `server`, `admintools` ("registers the COM API for scripts"), `controlpanel` ("requires .NET 10 Desktop Runtime") (source: section_components.iss) — README:146 CONFIRMED.
- Custom switch `/useinternaldbms` read as `{param:useinternaldbms|true}` (source: hMailServerInnoExtension.iss:616) — README:147 CONFIRMED.
- .NET Desktop Runtime bundled as `windowsdesktop-runtime-10.0-win-x64.exe`, run `/install /quiet /norestart`, failure surfaced by exit code (hMailServer64.iss:17-18; hMailServerInnoExtension.iss:432-446) — README:116,125 CONFIRMED.
- Registers COM via `hMailServer.exe /RegisterTypeLib` and the service via `/Register`, checking exit codes; sets service recovery via sc.exe; runs DBSetupQuick.exe and checks ResultCode (hMailServerInnoExtension.iss:735-805, 959-961) — README:161 CONFIRMED in outline.
- Reads 32-bit `InstallLocation` under `hMailServer_is1` (hMailServerInnoExtension.iss:242,605) — README:163 CONFIRMED.
- README:158-159 (admin password not settable on the command line; silent upgrade needs it) — not verified against the Pascal; UNCONFIRMED.

## 11. Building (as README states; file existence only)

- All referenced files exist: hMailServer.sln, `hMailServer Tools.sln`, ControlPanel.sln, `hMailServer Tests.sln`, build/build.ps1, post-build.ps1, build-tests.ps1, run-tests.ps1, build-tools.ps1, hMailServer64.iss (checked with `[ -e ]`).
- Build steps, OpenSSL/Boost/libpq recipes (README:207-295) are procedural and were not executed — treat as README's claims.
- `AddXOriginalRcptTo=0` default; README:547 says set to 1 for the X-Original-Rcpt-To tests (IniFileSettings.cpp:399) — CONFIRMED.

## 12. Configuration reference — README keys vs code (all `[Settings]` unless noted)

Every key README names was found; defaults match README in every case. Line numbers are IniFileSettings.cpp.

| Key | Code default | Line |
|---|---|---|
| MtaStsEnabled | 1 | 402 |
| DaneEnforcementEnabled | 1 | 403 |
| DnssecValidationEnabled | 1 | 404 |
| DnssecTrustAnchors | "" | 405 |
| TlsKeyExchangeGroups | X25519MLKEM768:SecP256r1MLKEM768:X25519:secp384r1:secp256r1 | 572 |
| TlsCipherSuites13 | "" | 578 |
| TlsSessionTicketsEnabled | 1 | 584 |
| TlsSessionCacheSize | 0 | 585 |
| TlsSessionTimeoutSeconds | 0 | 586 |
| TlsTicketKeyRotationSeconds | 0 | 588 |
| DkimOversignHeaders | "" | 474 |
| DKIMSignatureValiditySeconds | 0 (neg->0) | 464 |
| DKIMEnforceSignatureExpiry | 1 | 468 |
| DKIMExpiryClockSkewSeconds | 300 (neg->0) | 470 |
| ArcSealingEnabled | 0 | 455 |
| TlsRptFromAddress | "" | 483 |
| TlsRptOrganizationName | hMailServer | 484 |
| AcmeEnabled | 0 | 595 |
| AcmeContactEmail | "" | 597 |
| AcmeDomains | "" | 598 |
| AcmeDirectoryUrl | https://acme-v02.api.letsencrypt.org/directory | 596 |
| AcmeHttpPort | 80 | 600 |
| AcmeReuseKey | 1 | 601 |
| WebServicesHttpPort | 0 | 602 |
| WebServicesHttpsPort | 0 | 603 |
| WebServicesBindAddress | 0.0.0.0 | 604 |
| MtaStsHostingEnabled | 1 | 607 |
| MtaStsPolicyMode | enforce | 608 |
| MtaStsPolicyMaxAge | 604800 | 609 |
| MtaStsPolicyMx | "" | 610 |
| AutoconfigEnabled | 1 | 611 |
| AutoconfigClientHost | "" | 612 |
| RestApiPort | 0 | 591 |
| RestApiBindAddress | 127.0.0.1 | 592 |
| RestApiCertificateFile | "" | 593 |
| RestApiPrivateKeyFile | "" | 594 |
| MetricsServerPort | 0 | 426 |
| MetricsServerBindAddress | 127.0.0.1 | 427 |
| MetricsServerAuthToken | "" | 433 |
| MetricsServerAuthUsername | "" | 434 |
| MetricsServerAuthPassword | "" | 435 |
| MetricsServerCertificateFile | "" | 436 |
| MetricsServerPrivateKeyFile | "" | 437 |
| OtelEndpoint | "" | 448 |
| OtelServiceName | hmailserver | 449 |
| OtelMetricsEndpoint | "" | 450 |
| OtelLogsEndpoint | "" | 451 |
| OtelMetricsInterval | 60 (clamp 5-3600) | 452 |
| WindowsEventLogEnabled | 1 | 628 |
| WindowsEventLogLevel | 2 (clamp 1-4) | 629 |
| SMTPProxyProtocolEnabled | 0 | 620 |
| SMTPProxyProtocolTrustedIPs | "" | 621 |
| SMTPXClientEnabled | 0 | 622 |
| SMTPXClientTrustedIPs | "" | 623 |
| ScheduledBackupTime | "" | 444 |
| ScheduledBackupIntervalMinutes | 0 | 445 |
| ScheduledBackupKeepCount | 0 | 446 |
| ScheduledBackupMaxAgeDays | 0 | 447 |
| LogDeleteDays | 0 | 407 |
| ShutdownDrainSeconds | 0 | 408 |
| MessageStoreFsync | 0 | 410 |
| MessageStoreConsistencyCheck | 0 | 425 |
| MinimumFreeDiskSpaceMB | 100 (neg->0) | 417 |
| DiskSpaceWarningThresholdMB | 1024 (neg->0) | 419 |
| DatabaseStatementTimeout | 30 (neg->0) | 645 |
| IMAPExpungeRetentionRecords | 5000 (neg->0) | 646 |
| DmarcRptSchemaVersion | 1 (else->1, error 6210) | 506 |
| IndexerFullText | 0 | 365 |
| IndexerFullTextBatchSize | 250 (1-100000) | 372 |
| IndexerFullTextMinTokenLength | 3 (3-64) | 382 |
| IndexerFullTextMaxTokensPerMessage | 2048 (64-1000000) | 390 |
| IMAPSearchTimeout | 60 | 347 |
| IMAPSearchMaxMegabytes | 2048 | 349 |
| ManageSieveServerPort | 0 | 453 |
| ManageSieveServerBindAddress | 127.0.0.1 | 454 |
| JsonLogging | 0 | 406 |
| ProtectStoredSecretsWithDPAPI | 1 | 236 |
| ServiceAccountName | "" | 246 |
| ServiceAccountPassword | "" | 247 |
| SRSEnabled | 0 | 614 |
| SRSSecret | "" | 615 |
| MaxSubmissionsPerIPPerMinute | 0 | 618 |
| MaxOutboundPerDestinationPerMinute | 0 | 673 |
| AddXOriginalRcptTo | 0 | 399 |
| [LDAP] SyncScheduleMinutes | 0 (15-10080 when set) | LdapSettings.cpp:322 |

README names these, which are NOT INI keys: `ASArcFilteringEnabled`, `ASArcTrustedSealers` (hm_settings rows; Constants.h:118-119), `SslCipherList` (hm_settings; Constants.h:139), "Enable message indexing" = `MessageIndexing` (hm_settings; Constants.h:126), the IMAP SASL gate = `EnableImapSASLPlain` (hm_settings; Constants.h:146).

### INI keys present in code but absent from README's configuration reference

`AcmeCertificateDirectory` (599), `WebServicesCertificateFile`/`WebServicesPrivateKeyFile` (605-606), `BATVEnabled`/`BATVSecret` (616-617), `RewriteEnvelopeFromWhenForwarding` (613), `Pop3LoginDelaySeconds` (619), `QuarantineEnabled`/`QuarantineRetentionDays` (624-625), `MessageTraceEnabled`/`MessageTraceRetentionDays` (626-627), `DmarcTreeWalkEnabled` (639), `SpfVoidLookupLimit` (640), `RejectFullMailboxAtRcpt` (641), `DkimAcceptSha1` (642), `QuotaWarningPercent` (643), `ArchiveRetentionDays` (644), `MetricsPerDomainEnabled` (656), `FilterHook*` x5 (658-662), `PasswordPolicy*` x7 (666-672), `DisableAUTHList` (674), `AuthenticationResultsEnabled`/`ReceivedSpfHeaderEnabled`/`AuthenticationResultsIdentity` (480-482), `DmarcRptFromAddress`/`DmarcRptOrganizationName` (490-491), `AVFailAction`/`AVFailRetryMinutes`/`AVFailMaxHolds` (537-551), `AccountLockout*` x3 (558-560), `SlowQueryLogMilliseconds` (409), `PreferredHashAlgorithm`/`MinimumAcceptedHashAlgorithm`/`PasswordPepper` (171-203), `OAuth2*` x8 (208-229), `OutboundOAuth2*` x6 and `FetchOAuth2Hosts` (210-217), the timeout family (`DNSQueryTimeout`, `ClientSessionCeiling`, `DBConnectionAcquireTimeout`, `ScriptTimeout`, `ExternalProcessTimeout`, `AsyncQueueStallThreshold`, `AsyncQueueReservedThreads`, `FinalizationTimeout`, POP3/SMTP/SA/Clam min/max timeouts, 266-315), and the classic keys (`MaxNumberOfExternalFetchThreads`, `AddXAuthUserHeader`, `AddXAuthUserIP`, `DaemonAddressDomain`, `Greylisting*`, `DNSBLChecksAfterMailFrom`, `SepSvcLogs`, `LogLevel`, `MaxLogLineLen`, `QuickRetries*`, `QueueRandomnessMinutes`, `MXTriesFactor`, `ArchiveDir`, `ArchiveHardLinks`, `SAMoveVsCopy`, `AuthUserReplacementIP`, `IndexerFullMinutes`, `IndexerFullLimit`, `IndexerQuickLimit`, `LoadHeaderReadSize`, `LoadBodyReadSize`, `BlockedIPHoldSeconds`, `SMTPDMaxSizeDrop`, `BackupMessagesDBOnly`, `UseDNSCache`, `DNSServer`, `UseLanguage`). Test hooks `SimulateSpoolWriteFailure`, `SimulateDatabaseFailureFor` (422-423) should not be documented for operators.

## 13. Contradictions between README and code

1. Schema version: README:104 "6010"; code `REQUIRED_DB_VERSION 6025` (Constants.h:176).
2. IMAP: README:35 says LIST-STATUS, non-synchronising literals, BINARY are "still missing"; all three are advertised (IMAPCommandCapability.cpp:118,148,163).
3. REST OpenAPI document spells `/api/v1/api-keys` while the router serves `/api/v1/apikeys` (RestApiServer.cpp:1592 vs 3125-3128) — README:472 matches the router.
4. README:363 comment says the REST API uses "HTTP Basic auth, administrator password"; code prefers Bearer API keys and still accepts Basic (RestApiServer.cpp:1012-1044).
5. Password hashing default is PBKDF2 (`PreferredHashAlgorithm=4`), while Pop3LoginDelay.h:9 says Argon2id is the default — code-internal; README:70 is silent on the default.

## 14. Underclaims / gaps (feature exists, README does not say so)

SMTP BINARYMIME; 19 additional Sieve extensions; ManageSieve RENAMESCRIPT/UNAUTHENTICATE; 19 additional IMAP capabilities; REST `/srv`, `/quarantine`, `/aliases`, `/openapi.json`; `/email.mobileconfig`; per-port client-certificate policy; quarantine; message trace; external filter hook; password policy; account lockout; POP3 login delay; per-domain metrics; outbound XOAUTH2; AV-failure policy; Authentication-Results/Received-SPF headers; DMARC aggregate reporting sender; 15 named event scripts (README lists five categories); the bounded-wait timeout keys.

## 15. Unconfirmed (not verifiable from code, or not read in depth here)

- MariaDB Connector/C auth plugin DLLs shipped alongside libmysql.dll (README:101).
- SNI on inbound/outbound (README:42) — symbol hits only.
- DNSSEC applied to SPF/DKIM/DMARC lookups (README:48) — only the DANE/MX path was read.
- Argon2id "transparent upgrade on login" (README:70).
- "Only the five system flags can be stored" via Sieve imap4flags (README:468).
- Installer: admin password not settable from the command line; silent upgrade needs it (README:158-159).
- LDAP "verified end to end against Windows Server 2025 DC" (README:69).
- ".NET 10 still supports Server 2012" and the 12 January 2027 floor plan (README:130-132) — external/policy statements.
- The IMAP4rev2 per-command deltas beyond RECENT/UNSEEN/ESEARCH were not enumerated.
