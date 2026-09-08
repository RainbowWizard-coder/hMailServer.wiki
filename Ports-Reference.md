# Ports Reference

> This page began as a chapter of the 6.2.10 manual and has been corrected for 6.2.24. The Control Panel's pages are grouped differently now, so the paths below use today's groups; the TLS ports 465, 993 and 995 exist only after you create them on the TCP/IP ports page (a fresh install seeds 25, 587, 110 and 143); and everything added since 6.2.10 is in [[Changes Since 6.2.10]]. Where a value here disagrees with the [[Settings Reference]], which is generated from the code, the reference is right.


| Port | Protocol | Encryption | Who uses it | Open to the internet? |
|---|---|---|---|---|
| **25** | SMTP | STARTTLS | Other mail servers delivering to you | **Yes** — required |
| **587** | SMTP submission | STARTTLS | Your users sending mail | Yes |
| **465** | SMTPS | Implicit TLS | Your users sending mail (legacy-modern) | Optional |
| **143** | IMAP | STARTTLS | Your users reading mail | Optional — prefer 993 |
| **993** | IMAPS | Implicit TLS | Your users reading mail | Yes |
| **110** | POP3 | STARTTLS | Your users reading mail | Optional — prefer 995 |
| **995** | POP3S | Implicit TLS | Your users reading mail | Optional |
| **80** | HTTP | None | ACME challenges, autoconfig | Only if using ACME/web services |
| **443** | HTTPS | TLS | MTA-STS policy, autoconfig | Only if using MTA-STS hosting |
| **4190** | ManageSieve | STARTTLS when the server has a certificate to offer | Users managing Sieve scripts | **No** — off by default (`ManageSieveServerPort=0`), localhost only when on |
| *(your choice)* | REST API, and the self-service portal at `/portal` *(in the tree after 6.2.27, not yet in a published release)* | TLS (required unless bound to 127.0.0.1/::1) | Administration scripts; users signing in to the portal | **No** for administration alone — localhost, or TLS + firewall. If users are to reach the portal, a certificate and a reachable bind address |
| *(your choice)* | Metrics | None by default; TLS with `MetricsServerCertificateFile` + `MetricsServerPrivateKeyFile` | Prometheus, health probes | **No** — localhost only |

Ports are configured under **Connections & protocols → TCP/IP ports**.

![TCP/IP ports](images/cp-tcpip-ports.png)

---
