# Aliases Lists and Public Folders

> This page began as a chapter of the 6.2.10 manual and has been corrected for 6.2.24. The Control Panel's pages are grouped differently now, so the paths below use today's groups; the TLS ports 465, 993 and 995 exist only after you create them on the TCP/IP ports page (a fresh install seeds 25, 587, 110 and 143); and everything added since 6.2.10 is in [[Changes Since 6.2.10]]. Where a value here disagrees with the [[Settings Reference]], which is generated from the code, the reference is right.


### 13.1 Aliases

An **alias** is a second address that delivers to an existing mailbox. `info@` → `sales@`
costs no extra mailbox and no extra password.

Domain **aliases** work at the domain level: mail to `yourcompany.net` can be delivered
to the accounts of `yourcompany.com`.

### 13.2 Distribution lists

A **distribution list** delivers one message to many recipients — `everyone@yourcompany.com`.

You control who may post: **Public — anyone can send**, **Membership — only list members
can send**, **Announcements only** (a required sender address), or **Anyone in the domain
can send** (tick **Require SMTP authentication** with that one, or an outsider can claim a
local address). A **moderator** address, when set, receives any message the mode refuses
and approves it by resending it to the list from an authenticated session. **Set this
deliberately.** A publicly postable list is a spam relay in waiting.

### 13.3 Public folders

**Accounts & domains → Public folders** creates shared IMAP folders visible to multiple users — a
shared archive, or a team inbox.

![Public folders](images/cp-public-folders.png)

Permissions are per-account or per-group, with the usual IMAP ACL rights (read, insert,
delete, administer).

---
