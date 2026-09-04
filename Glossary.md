# Glossary

> This page began as a chapter of the 6.2.10 manual and has been corrected for 6.2.24. The Control Panel's pages are grouped differently now, so the paths below use today's groups; the TLS ports 465, 993 and 995 exist only after you create them on the TCP/IP ports page (a fresh install seeds 25, 587, 110 and 143); and everything added since 6.2.10 is in [[Changes Since 6.2.10]]. Where a value here disagrees with the [[Settings Reference]], which is generated from the code, the reference is right.


| Term | Meaning |
|---|---|
| **ACME** | The protocol Let's Encrypt uses to issue certificates automatically |
| **ARC** | Authenticated Received Chain — preserves authentication results across forwarding |
| **BATV** | Bounce Address Tag Validation — signs your envelope sender to detect backscatter |
| **Backscatter** | Bounces sent to a forged sender address; you are the innocent third party |
| **DANE** | Publishing your TLS certificate in DNS (TLSA records), secured by DNSSEC |
| **DKIM** | A cryptographic signature proving a message came from your domain unaltered |
| **DMARC** | A policy saying what to do when SPF and DKIM fail, and where to send reports |
| **DNSBL** | DNS blacklist — a list of IPs known to send spam |
| **DNSSEC** | Cryptographic signing of DNS, so answers cannot be forged |
| **Greylisting** | Temporarily rejecting unknown senders; real servers retry, spambots do not |
| **IMAP** | Protocol for reading mail that stays on the server |
| **MTA** | Mail Transfer Agent — a mail server |
| **MTA-STS** | A policy telling other servers that mail to you must be encrypted |
| **MX record** | The DNS record saying which server receives a domain's mail |
| **Open relay** | A server that forwards mail for anyone. Never be one |
| **POP3** | Protocol for downloading mail to one device |
| **PTR record** | Reverse DNS — maps an IP back to a host name |
| **SASL** | The framework mail protocols use to authenticate |
| **SCRAM** | A SASL mechanism where the password never crosses the wire |
| **Sieve** | The standard language for filtering mail during delivery |
| **Smart host** | Another server you relay your outbound mail through |
| **SMTP** | The protocol for transferring mail between servers |
| **SPF** | A DNS record listing which servers may send mail for your domain |
| **SRS** | Sender Rewriting Scheme — keeps forwarded mail SPF-aligned |
| **STARTTLS** | Upgrading a plaintext connection to an encrypted one |
| **SURBL** | A blocklist of domains appearing in spam message bodies |
| **TLS-RPT** | Reports to sending domains about TLS failures talking to you |

---

*hMailServer 6.2.24 — maintained by Christopher Holloway / Progressive Robot Ltd.
Licensed under AGPL-3.0. Source and issue tracker:
<https://github.com/Progressiverobot/hmailserver>*
