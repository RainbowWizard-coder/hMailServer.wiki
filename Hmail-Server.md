# Hmail Server

hMailServer is a free, open-source mail server for Windows: SMTP, IMAP and POP3, with the transport security, sender authentication and anti-abuse machinery a mail server needs in 2026. This wiki documents **hMailServer 6.2.24**, the modernised fork maintained by Christopher Holloway / [Progressive Robot Ltd](https://www.progressiverobot.com), licensed AGPL-3.0-or-later.

**Download:** the [latest release](https://github.com/Progressiverobot/hmailserver/releases/latest) is a single x64 installer that upgrades any earlier hMailServer in place. **Source and issues:** the [repository](https://github.com/Progressiverobot/hmailserver). **What is planned:** [Roadmap.md](https://github.com/Progressiverobot/hmailserver/blob/master/Roadmap.md).

## Start here

New to hMailServer? Read in this order: [[What hMailServer Is and Is Not]] → [[How Email Works]] → [[Before You Install]] → [[Installing hMailServer]] → [[The Control Panel]] → [[Your First Domain and Mailbox]] → [[Connecting a Mail Client]] → [[DNS for Your Domain]] → [[Encryption and Certificates]] → [[Stopping Spam]].

Running a server already? [[Upgrading hMailServer]] and [[Changes Since 6.2.10]] say what moves between versions; the [[Settings Reference]] is the complete hMailServer.INI reference, generated from the code.

## Getting started

- [[What hMailServer Is and Is Not]] - what the product does, what it does not, licence and support
- [[How Email Works]] - a primer on SMTP, IMAP, POP3, DNS and where the filters sit
- [[Before You Install]] - the checklist: hardware, addresses, DNS, database, certificates
- [[Installing hMailServer]] - the installer, silent install, first start
- [[The Control Panel]] - hMailCP, connecting, the layout
- [[Your First Domain and Mailbox]] - adding a domain and an account, step by step
- [[Connecting a Mail Client]] - client settings, ports, autoconfig and autodiscover
- [[DNS for Your Domain]] - MX, SPF, DKIM, DMARC, MTA-STS, TLSA, TLS-RPT records

## Running it properly

- [[Encryption and Certificates]] - certificates, ACME, TLS settings, DANE, MTA-STS
- [[Stopping Spam]] - the anti-spam pipeline, SpamAssassin, greylisting, quarantine
- [[Stopping Viruses]] - ClamAV and other scanners, blocked attachments
- [[Rules and Sieve]] - rules and Sieve scripts, ManageSieve
- [[Aliases Lists and Public Folders]] - aliases, distribution lists, public folders
- [[Routes and Relays]] - routes, smart hosts, incoming relays
- [[Backup and Restore]] - what a backup holds, scheduled backups, restore
- [[Monitoring and Health]] - status pages, logs, metrics, health probes, OpenTelemetry
- [[Security Hardening]] - the hardening checklist

## Maintenance

- [[Upgrading hMailServer]] - upgrading in place from any earlier version
- [[Troubleshooting]] - symptom-driven troubleshooting
- [[Upgrading Guide]] - the repository's upgrade guide
- [[Diagnosing Stalled Mail]] - why mail sits in the queue and how to find out
- [[High Availability Runbook]] - what can be made highly available and how
- [[Warm Standby]] - a second server ready to take over
- [[Migrating the Database Backend]] - moving between SQL CE, MSSQL, MySQL/MariaDB and PostgreSQL

## Reference

- [[Settings Reference]] - every hMailServer.INI key, from the code
- [[Capabilities and Configuration]] - what the server advertises today, checked against the code
- [[Control Panel Reference]] - every page and dialog and the setting behind it
- [[APIs Reference]] - REST, web services, metrics, COM
- [[Changes Since 6.2.10]] - every change from 6.2.11 to 6.2.24
- [[Control Panel Pages]] - every Control Panel page as the manual described it
- [[Settings Overview]] - the INI settings the manual explains, with examples
- [[Ports Reference]] - every listener and port
- [[The COM API and Scripting]] - the COM object model and event scripts
- [[The REST API]] - the REST API as the manual described it
- [[Version History to 6.2.10]] - release history up to 6.2.10
- [[Glossary]] - terms defined

## Project

- [[Project Handbook]] - building, testing, contributing, releasing
- [[Architecture]] - the codebase map
- [[Contributing]] - how to contribute, DCO sign-off, required checks
- [[Release Process]] - how a release is cut, signed and verified
- [[Security Policy]] - reporting vulnerabilities, supported versions
- [[Governance]] - who decides what
- [[Assurance Case]] - what is claimed and what backs it
- [[Regression Test Environment]] - what the 1,838-test suite needs
- [[Fuzzing]] - the fuzzing harness
- [[Regulatory Scope]] - which regulations touch a mail server
- [[Third-Party Binaries]] - the committed binaries and their provenance
- [[Runbooks Digest]] - the runbooks summarised and checked

## About this wiki

The Getting started, Running it properly and Maintenance pages began as the chapters of the 6.2.10 manual and were corrected for 6.2.24; the Reference pages headed Settings Reference, Capabilities and Configuration, Control Panel Reference, APIs Reference and Changes Since 6.2.10 were produced by reading the code and every release note, and carry file and line references so a claim can be checked. The Project pages are copies of the documents kept in the repository. Found an error? Open an [issue](https://github.com/Progressiverobot/hmailserver/issues) naming the page.
