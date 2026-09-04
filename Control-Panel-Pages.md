# Control Panel Pages

> This page began as a chapter of the 6.2.10 manual and has been corrected for 6.2.24. The Control Panel's pages are grouped differently now, so the paths below use today's groups; the TLS ports 465, 993 and 995 exist only after you create them on the TCP/IP ports page (a fresh install seeds 25, 587, 110 and 143); and everything added since 6.2.10 is in [[Changes Since 6.2.10]]. Where a value here disagrees with the [[Settings Reference]], which is generated from the code, the reference is right.


| Page | What it is for |
|---|---|
| **Welcome** | Quick-action tiles for the common jobs |
| **Dashboard** | Live graphs — throughput, sessions, service state |
| **Monitoring & troubleshooting → Server status** | Which services are up; current connections |
| **Monitoring & troubleshooting → Delivery queue** | Outbound mail waiting; retry or delete individual messages |
| **Monitoring & troubleshooting → Live logs** | Real-time colour-coded log tail |
| **Domains** | Domains, accounts, aliases, distribution lists, domain aliases, DKIM |
| **Rules** | Server-wide mail rules |
| **Connections & protocols → Protocols** | Enable/disable SMTP, IMAP, POP3 and their behaviour |
| **Mail flow & delivery → Delivery of e-mail** | Host name, smart host relay, retry schedule, bounce handling |
| **Mail flow & delivery → Routes** | Per-domain delivery overrides |
| **Accounts & domains → Public folders** | Shared IMAP folders and their permissions |
| **Spam & virus filtering settings** | Thresholds, SPF, DMARC, greylisting, SpamAssassin |
| **Spam & virus filtering → SURBL servers** | URL blocklists checked against message bodies |
| **Spam & virus filtering → DNS blacklists** | IP blocklists checked against connecting servers |
| **Spam & virus filtering → White list** | Senders exempt from spam checking |
| **Spam & virus filtering → Greylisting white list** | Senders exempt from greylisting only |
| **Spam & virus filtering → Anti-virus settings settings** | ClamAV connection and action on detection |
| **Spam & virus filtering → Blocked attachments** | Refuse attachments by file extension |
| **Monitoring & troubleshooting → Logging** | Log level, format, retention, JSON output |
| **Access & abuse protection → Auto-ban, TLS & certificates → SSL/TLS** | Failed-login banning; TLS versions and ciphers |
| **Access & abuse protection → IP ranges** | Who may connect, authenticate and relay |
| **TLS & certificates → SSL certificates** | Certificates available to TLS ports |
| **TLS & certificates → Transport security** | MTA-STS, DANE, DNSSEC, ARC, TLS-RPT |
| **TLS & certificates → Certificates (ACME)** | Automatic Let's Encrypt issuance and renewal |
| **Maintenance → Server limits & expert settings** | DPAPI secrets, fsync, consistency checking, limits |
| **Connections & protocols → TCP/IP ports** | Listening ports and their SSL bindings |
| **Mail flow & delivery → Incoming relays** | Trusted forwarders whose Received headers are believed |
| **Monitoring & troubleshooting → API & monitoring** | REST API, Prometheus metrics, health probes, web services |
| **Maintenance → Performance** | Caching, connection and thread tuning |
| **Maintenance → Advanced & scripting & scripting** | Miscellaneous INI-level settings |
| **Maintenance → Event scripts** | VBScript/JScript event handlers |
| **Mail flow & delivery → Server messages** | The text of bounces and system messages |
| **Accounts & domains → Groups** | Account groups, used for public-folder permissions |
| **Maintenance → Backup & restore** | Backup configuration and scheduling |
| **Monitoring & troubleshooting → MX query** | Look up any domain's MX records from this server |
| **Mail flow & delivery → Server sendout** | Send a message to every account (maintenance notices) |
| **Monitoring & troubleshooting → Diagnostics** | Built-in self-test |
| **About** | Version, licence, build information |

### Pages not pictured above

The remaining pages are shown here for completeness.

**Connections & protocols → Protocols** — enable or disable SMTP, IMAP and POP3 and tune their behaviour:

![Protocols](images/cp-protocols.png)

**Maintenance → Performance** — caching, connection and thread tuning:

![Performance](images/cp-performance.png)

**Maintenance → Advanced & scripting** — the remaining INI-level settings:

![Advanced and scripting](images/cp-advanced-scripting.png)

**Mail flow & delivery → Server messages** — the text of bounces and system messages:

![Server messages](images/cp-server-messages.png)

**Accounts & domains → Groups** — account groups, used for public-folder permissions:

![Groups](images/cp-groups.png)

**Mail flow & delivery → Server sendout** — send a message to every account, for maintenance notices:

![Server sendout](images/cp-server-sendout.png)

**About** — version, licence and build information:

![About](images/cp-about.png)

---
