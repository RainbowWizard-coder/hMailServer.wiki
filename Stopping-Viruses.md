# Stopping Viruses

> This page began as a chapter of the 6.2.10 manual and has been corrected for 6.2.24. The Control Panel's pages are grouped differently now, so the paths below use today's groups; the TLS ports 465, 993 and 995 exist only after you create them on the TCP/IP ports page (a fresh install seeds 25, 587, 110 and 143); and everything added since 6.2.10 is in [[Changes Since 6.2.10]]. Where a value here disagrees with the [[Settings Reference]], which is generated from the code, the reference is right.


Open **Spam & virus filtering → Anti-virus settings**:

![Anti-virus settings](images/cp-antivirus-settings.png)

### 11.1 ClamAV

ClamAV is free, open source, and the usual choice. Install it, run `freshclam` to
download signatures, and run `clamd` listening on TCP **3310**.

In hMailServer, enable ClamAV and point it at `localhost:3310`.

**Action on virus found:**

- **Delete entire e-mail** — the message is destroyed. Recommended.
- **Delete infected attachments only** — the message is delivered with the infected part removed.

> Do not configure a bounce for virus mail. The sender address on a virus is virtually
> always forged, so a bounce just sends junk to an innocent third party — "backscatter",
> and a good way to get blacklisted.

### 11.2 Blocked attachments

Separate from virus scanning, and worth using regardless: **Spam & virus filtering →
Blocked attachments** refuses files by extension.

![Blocked attachments](images/cp-blocked-attachments.png)

A sound starting list: `*.exe`, `*.scr`, `*.pif`, `*.bat`, `*.cmd`, `*.com`, `*.vbs`,
`*.js`, `*.jar`, `*.msi`, `*.hta`. No legitimate correspondent emails you an `.exe`.

---
