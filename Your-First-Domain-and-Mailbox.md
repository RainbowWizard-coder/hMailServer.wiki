# Your First Domain and Mailbox

> This page began as a chapter of the 6.2.10 manual and has been corrected for 6.2.24. The Control Panel's pages are grouped differently now, so the paths below use today's groups; the TLS ports 465, 993 and 995 exist only after you create them on the TCP/IP ports page (a fresh install seeds 25, 587, 110 and 143); and everything added since 6.2.10 is in [[Changes Since 6.2.10]]. Where a value here disagrees with the [[Settings Reference]], which is generated from the code, the reference is right.


This is the chapter where you get working email.

### 6.1 Add your domain

Go to **Domains** and click **Add**.

![The Domains page](images/cp-domains.png)

In the domain dialog:

| Field | Value |
|---|---|
| **Domain name** | `yourcompany.com` — the part after the `@`, with no `www` and no `mail.` |
| **Active** | Ticked |
| **Maximum size** | `0` for unlimited, or a size in MB to cap the whole domain |
| **Postmaster** | `postmaster@yourcompany.com` (create this account — RFC 5321 requires it) |

Click **Save**.

> **A common mistake:** the domain is `yourcompany.com`, *not* `mail.yourcompany.com`.
> `mail.yourcompany.com` is the name of the *machine*; `yourcompany.com` is the domain
> whose email you are hosting. Addresses look like `you@yourcompany.com`.

### 6.2 Add a mailbox

Select your domain, open **Accounts**, and click **Add**.

| Field | Value |
|---|---|
| **Address** | `you@yourcompany.com` |
| **Password** | Click **Generate strong password** — it uses a cryptographic RNG and copies to your clipboard |
| **Maximum size** | Mailbox quota in MB. `0` = unlimited |
| **Active** | Ticked |
| **Administration level** | **User** for a normal mailbox. Only give **Server administrator** to yourself |

The account dialog also has tabs for **Forwarding**, **Auto-reply** (out-of-office),
**Spam** (per-account threshold overrides), **Signature**, **Sieve**, **External** (fetch
mail from a POP3 or IMAP account elsewhere), **App passwords**, **Two-factor**, **Rules**,
**Folders** (the mailbox's IMAP folders) and **Directory** (Active Directory linking).

Create at least these two:

- `postmaster@yourcompany.com` — required by the email standards
- `you@yourcompany.com` — your actual mailbox

### 6.3 Test it locally, before touching DNS

Prove the server works before you involve the internet. From PowerShell on the server:

```powershell
Send-MailMessage -SmtpServer localhost -Port 25 `
   -From "you@yourcompany.com" -To "you@yourcompany.com" `
   -Subject "First test" -Body "If you can read this, hMailServer is working."
```

> `Send-MailMessage` is deprecated but perfectly good for a one-off test.

Then check **Monitoring & troubleshooting → Delivery queue** (should be empty — the message was delivered
instantly) and **Monitoring & troubleshooting → Live logs**.

![The live log](images/cp-live-logs.png)

Now connect a mail client (chapter 7) and read the message. If it is there, your server
works. Everything from here is about the outside world being able to reach it.

---
