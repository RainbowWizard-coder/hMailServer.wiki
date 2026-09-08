# Routes and Relays

> This page began as a chapter of the 6.2.10 manual and has been corrected for 6.2.24. The Control Panel's pages are grouped differently now, so the paths below use today's groups; the TLS ports 465, 993 and 995 exist only after you create them on the TCP/IP ports page (a fresh install seeds 25, 587, 110 and 143); and everything added since 6.2.10 is in [[Changes Since 6.2.10]]. Where a value here disagrees with the [[Settings Reference]], which is generated from the code, the reference is right.


### 14.1 Sending through a smart host

If your ISP blocks outbound port 25, or your IP has poor reputation, relay outbound mail
through a smart host — your ISP's server, or a service such as SendGrid, Mailgun or
Amazon SES.

Configure it in **Mail flow & delivery → Delivery of e-mail** — the SMTP relayer host, port and
credentials.

![Delivery of e-mail](images/cp-delivery-of-email.png)

> This is the standard fix for a home or small-office installation that can receive mail
> but cannot send it.

**Several smart hosts (failover).** Separate the host names with a vertical bar to list
more than one relay:

```
smtp1.example.net|smtp2.example.net
```

hMailServer resolves each host in turn and tries the next one when a host cannot be
reached or answers with a temporary error, so a single unavailable relay does not hold
up delivery. Every address a host resolves to is tried before moving on, which means a
single name with several A records already gives you the same failover. All the hosts in
the list share the port, connection security and credentials configured alongside them,
so they must accept the same authentication. A permanent rejection (a 5xx reply) is
treated as a real delivery failure and is *not* retried against the next host — that
would just deliver the message twice if the first server had in fact accepted it.

### 14.2 Routes

A **route** overrides delivery for a specific domain — "mail for `partner.example.com`
goes to this specific server, not wherever DNS says."

![Routes](images/cp-routes.png)

Used for internal domains, split delivery during a migration, or a partner with a private
link.

### 14.3 Incoming relays

**Mail flow & delivery → Incoming relays** lists servers that legitimately forward mail to
you — a front-end spam filter, for instance. hMailServer then reads the *original* sender
IP from the `Received` headers instead of blaming your own filter for everything.

![Incoming relays](images/cp-incoming-relays.png)

If the front end can pass the real client address itself, hMailServer also accepts the
**PROXY protocol** (`SMTPProxyProtocolEnabled=1`, senders listed in
`SMTPProxyProtocolTrustedIPs`) and Postfix-style **XCLIENT** (`SMTPXClientEnabled=1`,
`SMTPXClientTrustedIPs`). Both are off by default and honoured only from the addresses
you list.

---
