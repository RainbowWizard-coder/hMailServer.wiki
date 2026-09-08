# Connecting a Mail Client

> This page began as a chapter of the 6.2.10 manual and has been corrected for 6.2.24. The Control Panel's pages are grouped differently now, so the paths below use today's groups; the TLS ports 465, 993 and 995 exist only after you create them on the TCP/IP ports page (a fresh install seeds 25, 587, 110 and 143); and everything added since 6.2.10 is in [[Changes Since 6.2.10]]. Where a value here disagrees with the [[Settings Reference]], which is generated from the code, the reference is right.


### 7.1 The settings your users need

| Setting | Value |
|---|---|
| **Incoming server (IMAP)** | `mail.yourcompany.com`, port **993**, SSL/TLS |
| **Incoming server (POP3)** | `mail.yourcompany.com`, port **995**, SSL/TLS |
| **Outgoing server (SMTP)** | `mail.yourcompany.com`, port **587**, STARTTLS |
| **User name** | The **full email address** — `you@yourcompany.com`, not `you` |
| **Password** | The account's password |
| **Authentication** | Normal password (or SCRAM-SHA-256, see §17.2) |

> Two mistakes cover most failed client setups: entering the user name without the domain
> part, and using port 25 for sending. Users send on **587**.

### IMAP or POP3?

- **IMAP** keeps mail on the server; every device sees the same mailbox, folders and
  read/unread state. **Use IMAP.**
- **POP3** downloads mail to one device and (usually) deletes it from the server. Only
  use it if you have a specific reason.

### 7.2 Automatic client configuration

hMailServer can configure clients for your users automatically, so they type only their
address and password.

Enable it in **Connections & protocols → Web services & autoconfiguration**, or in `hMailServer.INI`
(`AutoconfigEnabled` is already `1` by default; giving the web services listener a port is what turns it on):

```ini
WebServicesHttpPort=80
WebServicesHttpsPort=443
AutoconfigEnabled=1
```

Then add DNS records pointing `autoconfig.yourcompany.com` and
`autodiscover.yourcompany.com` at your server. Thunderbird and Outlook will find their
own settings.

---
