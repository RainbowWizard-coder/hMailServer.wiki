# How Email Works

> This page began as a chapter of the 6.2.10 manual and has been corrected for 6.2.24. The Control Panel's pages are grouped differently now, so the paths below use today's groups; the TLS ports 465, 993 and 995 exist only after you create them on the TCP/IP ports page (a fresh install seeds 25, 587, 110 and 143); and everything added since 6.2.10 is in [[Changes Since 6.2.10]]. Where a value here disagrees with the [[Settings Reference]], which is generated from the code, the reference is right.


Skip this chapter if you already know it. If you do not, the next eight chapters will
make far more sense with it.

### Delivering a message

You send mail to `alice@example.com`. Here is what happens:

```
  Your mail client                 Your server              Example.com's server
  ───────────────                  ───────────               ────────────────────
        │                               │                             │
        │──── SMTP submission ─────────▶│                             │
        │     (port 587, you log in)    │                             │
        │                               │                             │
        │                        DNS: "who receives                   │
        │                         mail for example.com?"              │
        │                        Answer: the MX record                │
        │                               │                             │
        │                               │──── SMTP delivery ─────────▶│
        │                               │     (port 25, no login)     │
        │                               │                             │
        │                               │                    stored in Alice's
        │                               │                        mailbox
        │                               │                             │
        │                               │                             │◀── IMAP ─── Alice
```

Two facts do most of the explaining:

1. **Port 25 has no password.** Any server on the internet may connect to your port 25
   and offer you mail for your own domains. That is how email works — it has to be open,
   or nobody could write to you. This is also why spam exists, and why chapters 8, 10 and
   17 matter.
2. **Your users use a different door.** Port 587 (submission) *requires* a login. Never
   let an unauthenticated stranger send mail *through* you to the outside world — that is
   an **open relay**, and it will get your server blacklisted within hours. hMailServer
   refuses this by default.

### The three things that make mail arrive

A message you send is judged before it is delivered. Three DNS records decide whether it
lands in the inbox or the spam folder — or is rejected outright:

- **SPF** — a list of the servers allowed to send mail for your domain.
- **DKIM** — a cryptographic signature proving the message really came from you and was
  not altered.
- **DMARC** — a policy saying what to do when SPF and DKIM disagree, and where to send
  reports.

Chapter 8 sets all three up. **Without them your mail will go to spam.** This is the
single most common reason a new mail server "doesn't work".

---
