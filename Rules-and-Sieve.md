# Rules and Sieve

> This page began as a chapter of the 6.2.10 manual and has been corrected for 6.2.24. The Control Panel's pages are grouped differently now, so the paths below use today's groups; the TLS ports 465, 993 and 995 exist only after you create them on the TCP/IP ports page (a fresh install seeds 25, 587, 110 and 143); and everything added since 6.2.10 is in [[Changes Since 6.2.10]]. Where a value here disagrees with the [[Settings Reference]], which is generated from the code, the reference is right.


Two independent systems, both running during delivery.

### 12.1 hMailServer rules

**Rules** in the sidebar are server-wide; each account also has its own rules tab.

![Rules](images/cp-rules.png)

A rule is **criteria** plus **actions**. Criteria test headers, sender, recipient,
subject, body or message size. Actions move to a folder, forward, reply, delete, run a
script, or set a flag.

Useful examples:

- Move anything with `[SPAM]` in the subject to a Junk folder.
- Forward everything for `sales@` to a distribution list.
- Delete messages over 50 MB before they fill a mailbox.

### 12.2 Sieve (RFC 5228)

hMailServer also implements **Sieve**, the standard mail filtering language — portable
across mail servers, and what most modern clients expect.

Each account can have an active Sieve script, edited on the account's **Sieve** tab:

```sieve
require ["fileinto"];

if header :contains "subject" "[SPAM]" {
    fileinto "Junk";
} elsif address :domain "from" "newsletters.example.com" {
    fileinto "Newsletters";
} else {
    keep;
}
```

Supported: `keep`, `fileinto`, `discard`, `redirect`, and implicit keep; tests `header`,
`address`, `exists`, `size`, `allof`/`anyof`/`not`; match types `:is`, `:contains`,
`:matches`.

To let users manage their own scripts from their mail client, enable **ManageSieve**
(RFC 5804):

```ini
ManageSieveServerPort=4190
ManageSieveServerBindAddress=127.0.0.1
```

> ManageSieve uses SASL PLAIN over plaintext. Bind it to `127.0.0.1` unless you have put
> TLS in front of it.

---
