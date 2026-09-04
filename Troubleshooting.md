# Troubleshooting

> This page began as a chapter of the 6.2.10 manual and has been corrected for 6.2.24. The Control Panel's pages are grouped differently now, so the paths below use today's groups; the TLS ports 465, 993 and 995 exist only after you create them on the TCP/IP ports page (a fresh install seeds 25, 587, 110 and 143); and everything added since 6.2.10 is in [[Changes Since 6.2.10]]. Where a value here disagrees with the [[Settings Reference]], which is generated from the code, the reference is right.


### 19.1 Start here, always

1. **Monitoring & troubleshooting → Diagnostics** — the built-in self-test.
2. **Monitoring & troubleshooting → Live logs** — watch what happens as you reproduce the problem.
3. **Monitoring & troubleshooting → Delivery queue** — is mail stuck, and what is the error?

### 19.2 "I can't receive mail from outside"

Work through in order:

| Check | How |
|---|---|
| Is the service running? | `Get-Service hMailServer` |
| Is port 25 open on Windows Firewall? | §4.4 |
| Is port 25 forwarded by your router/cloud firewall? | Your firewall's own configuration |
| Does your ISP block port 25? | Ask them. Very common on consumer lines |
| Is your MX record right? | **Monitoring & troubleshooting → MX query**, or mxtoolbox |
| Can the world reach you? | From *outside* your network: `Test-NetConnection mail.yourcompany.com -Port 25` |
| Is the domain in hMailServer and **Active**? | **Domains** |

### 19.3 "I can't send mail"

| Symptom | Likely cause |
|---|---|
| Client says "relay denied" | Client is not authenticating, or is using port 25 instead of 587 |
| Mail sits in the queue | Outbound port 25 blocked, or DNS resolution failing. Use a smart host (§14.1) |
| Remote server rejects you | Missing PTR, missing SPF, or your IP is blacklisted |

### 19.4 "My mail goes to spam"

Almost always DNS. In order of impact:

1. **PTR record** — ask your ISP. Missing PTR is the single biggest cause.
2. **SPF** — publish it, and make sure it lists your actual sending server.
3. **DKIM** — generate the key in the Control Panel and publish the TXT record.
4. **DMARC** — publish it, even as `p=none`.
5. **Blacklists** — check your IP at mxtoolbox. New IPs sometimes arrive pre-tainted;
   most lists have a delisting form.
6. **Test it** — <https://www.mail-tester.com>. Fix everything it flags.

### 19.5 "The Control Panel won't connect"

| Check | Notes |
|---|---|
| Is the service running? | The Control Panel talks to the running service |
| Right password? | The administration password, not a mailbox password |
| Connecting remotely? | The COM API must be reachable and DCOM permitted |
| Just restarted the service? | The Control Panel reconnects itself; give it a few seconds |

### 19.6 "Database too old" / "Authentication failed" after install

Both were real defects in 6.2.4 and are fixed in **6.2.5 and later**. If you see either
on a fresh install, you are running an old build — upgrade to the current release.

### 19.7 Where the files are

| What | Default location |
|---|---|
| Program | `C:\Program Files\hMailServer\Bin` |
| Configuration | `C:\Program Files\hMailServer\Bin\hMailServer.INI` |
| Messages | `C:\Program Files\hMailServer\Data` |
| Logs | `C:\Program Files\hMailServer\Logs` |
| Built-in database | `C:\Program Files\hMailServer\Database` |
| ACME certificates | `C:\Program Files\hMailServer\Data\ACME` |

### 19.8 Getting help

- **Issues:** <https://github.com/Progressiverobot/hmailserver/issues>
- **Discussions:** <https://github.com/Progressiverobot/hmailserver/discussions>

When reporting a problem, include your version, the relevant log extract (with passwords
removed), and what you have already checked.

---
