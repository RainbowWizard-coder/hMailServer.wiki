# Stopping Spam

> This page began as a chapter of the 6.2.10 manual and has been corrected for 6.2.24. The Control Panel's pages are grouped differently now, so the paths below use today's groups; the TLS ports 465, 993 and 995 exist only after you create them on the TCP/IP ports page (a fresh install seeds 25, 587, 110 and 143); and everything added since 6.2.10 is in [[Changes Since 6.2.10]]. Where a value here disagrees with the [[Settings Reference]], which is generated from the code, the reference is right.


hMailServer filters in layers. Each one is cheap and catches a different kind of junk.

Open **Spam & virus filtering → Anti-spam settings**:

![Anti-spam settings](images/cp-antispam-settings.png)

**SURBL servers** checks the links inside a message body against URL blocklists:

![SURBL servers](images/cp-surbl.png)

### 10.1 How scoring works

Each test that matches adds a **score**. Two thresholds decide the outcome:

- **Spam mark threshold** — at or above this, the message is delivered but tagged
  (subject prefixed, `X-hMailServer-Spam` headers added) so client-side rules can file it.
- **Spam delete threshold** — at or above this, the message is deleted outright.

Sensible starting values: mark at **5**, delete at **20**. Set delete to `0` to disable
deletion entirely while you are learning what your mail looks like.

> **Start by tagging, not deleting.** Run for a fortnight with deletion off and read what
> got tagged. Only then turn on deletion, and set the threshold well above anything
> legitimate has scored.

Each account can override the thresholds for its own copy: the account dialog's **Spam**
tab has a mark-threshold and a delete-threshold override (`-1` = use the global setting)
and an option to deliver spam unmarked, for an address that must never lose a mail. These
apply at delivery to that account's copy only, and read the score the server recorded in
the message (so **Add reason to header** must be on); a message the global settings
refuse, quarantine or greylist is stopped for every recipient before any per-account
setting can run.

### 10.2 The layers

| Test | What it does | Cost |
|---|---|---|
| **SPF** | Checks the sender's SPF record | One DNS lookup |
| **DNS blacklists (DNSBL)** | Is the sending IP a known spam source? | One DNS lookup per list |
| **SURBL** | Are the *links in the body* on a blocklist? | One DNS lookup per URL |
| **Greylisting** | Temporarily reject unknown senders; real servers retry, spambots do not | Free, but delays first mail |
| **DMARC** | Evaluates the sender's DMARC policy | One DNS lookup |
| **SpamAssassin** | Full content analysis, hundreds of rules | External service |

**DNS blacklists** (**Spam & virus filtering → DNS blacklists**) are the best
effort-to-reward ratio. `zen.spamhaus.org` alone removes most spam.

![DNS blacklists](images/cp-dnsbl.png)

**Greylisting** is remarkably effective and costs nothing, but delays the first message
from every new sender by a few minutes. Warn your users, or leave it off for a
customer-facing domain.

### 10.3 SpamAssassin

For serious content filtering, connect SpamAssassin. hMailServer talks to `spamd` over
TCP.

Set the host and port in the anti-spam settings (`localhost`, port `783`), and set the
score SpamAssassin contributes.

hMailServer speaks the spamd protocol to any SpamAssassin daemon, on this machine or on a
Linux host, so install it wherever is easiest and point the host and port at it. Three
settings shape the conversation (`SpamAssassinUser`, `SpamAssassinUserFromRecipient`,
`SpamAssassinLearnOnMove` — the last teaches spamd from messages a user moves into Junk);
the [[Settings Reference]] has them.

### 10.4 White lists

Two separate lists, for two different jobs:

- **Spam & virus filtering → White list** — senders and IPs exempt from spam checks
  entirely.
- **Spam & virus filtering → Greylisting white list** — senders exempt from greylisting
  only, still spam-checked. Use this for services whose mail you need immediately.

![The spam white list](images/cp-spam-whitelist.png)

![The greylisting white list](images/cp-greylisting-whitelist.png)

---
