# Routes and Relays

> This page began as a chapter of the 6.2.10 manual and has been corrected against the
> 6.2.28 source tree. The Control Panel's pages are grouped differently now, so the paths
> below use today's groups; the TLS ports 465, 993 and 995 exist only after you create them
> on the TCP/IP ports page (a fresh install seeds 25, 587, 110 and 143); and everything added
> since 6.2.10 is in [[Changes-Since-6210|Changes-Since-6210]]. Where a value here disagrees with the
> [[Settings Reference]], which is generated from the code, the reference is right.


There are four ways this server can decide where an outbound message goes, and they are tried
in a fixed order. Almost every "it went to the wrong server" question is answered by knowing
that order, so it comes first.

```mermaid
flowchart TD
    M(["A message is ready to leave. Recipients are grouped by domain"]) --> RULE{"Did a global RULE apply the Send using route action?"}
    RULE -->|yes| FIXED(["Every recipient goes to that route's target host. Nothing else is consulted"])
    RULE -->|no| R{"Is there a ROUTE whose domain matches the RECIPIENT domain? Wildcards allowed"}
    R -->|yes| RT(["The route's host, port, connection security and credentials"])
    R -->|no| D{"Does the SENDER's local domain have a relay host of its own?"}
    D -->|yes| DR(["That domain's relay host, port, security and credentials. Port 0 means 25"])
    D -->|no| G{"Is a server-wide SMTP relayer configured?"}
    G -->|yes| GR(["The relayer host, port, security and credentials. Port 0 means 25"])
    G -->|no| MX(["Ordinary MX lookup for the recipient domain, then A or AAAA for each MX host"])
    RT --> MERGE
    DR --> MERGE
    GR --> MERGE
    MX --> MERGE["Targets that turn out to be identical are merged, so one relay gets ONE connection carrying every recipient"]
```

Read from the code in `SMTP/ServerTargetResolver.cpp`. Three things in that picture are worth
saying in words:

- **A route is a statement about the destination and beats everything.** A per-domain relay
  is a statement about the sender. The server-wide relayer is the fallback for mail nothing
  else has an opinion about.
- **A bounce never picks up a per-domain relay.** A bounce has no envelope sender, so there
  is no sending domain to consult, and it belongs to the server rather than to the domain
  whose message failed (`GetSenderDomain_`).
- **Recipients are merged by target.** A message for four domains that all relay through one
  smart host opens one connection, not four.

### 14.1 Sending through a smart host

If your ISP blocks outbound port 25, or your IP has poor reputation, relay outbound mail
through a smart host — your ISP's server, or a service such as SendGrid, Mailgun or Amazon
SES.

Configure it in **Mail flow & delivery → Delivery of e-mail → Relayer**.

![The "Delivery of e-mail" page on its Delivery tab, showing Number of delivery retries, Minutes between retries 60, "Max MX hosts to try (0 = all)" 15, a bind-to-IP box, "Outbound delivery security (after MX lookup)" set to "STARTTLS (optional)", and an "Add Delivered-To header" checkbox](images/cp-delivery-of-email.png)

*This 6.2.10-era shot shows three tabs. Current builds add cards for OAuth2 against Microsoft
365, and editors for outbound `PIPELINING`, `CHUNKING` and hard-linked local copies. The
Relayer tab holds the smart-host settings described here.*

| Setting | COM name | Default | What it does | What happens when it is wrong |
|---|---|---|---|---|
| SMTP relayer | `SMTPRelayer` | empty | The smart host. Empty means "use MX lookup" | A host that does not resolve produces the bounce text *"The host specified as SMTP relay server could not be found"* with enhanced code `4.3.5` — a **temporary** failure, so the message is retried rather than destroyed |
| Port | `SMTPRelayerPort` | `25` | `0` is treated as 25 | A wrong port looks like a connection timeout in the SMTP log |
| Connection security | `SMTPRelayerConnectionSecurity` | None | None, SSL/TLS, STARTTLS optional, STARTTLS required | *Required* against a host that does not offer STARTTLS defers every message |
| Relayer requires authentication | `SMTPRelayerRequiresAuthentication` | off | | Off against a host that requires it produces `530`/`535` in the SMTP log and the mail stays queued |
| User name / password | `SMTPRelayerUsername`, `SetSMTPRelayerPassword` | empty | | |
| Number of delivery retries | `SMTPNoOfTries` | `4` | How many times a temporarily failed message is retried | `0` means one attempt and then a bounce |
| Minutes between retries | `SMTPMinutesBetweenTry` | `60` | | |
| Max MX hosts to try | `MaxNumberOfMXHosts` | `15` | Truncates a long MX list. `0` = all | Set too low against a domain with many MX hosts and delivery gives up early |
| Outbound delivery security | `SMTPConnectionSecurity` | **STARTTLS (optional)** | Applies to MX-resolved delivery, not to the relayer | *Required* makes every receiver that lacks STARTTLS undeliverable |

The first five rows live on the **Relayer** tab; the last four are on **Delivery**, because
they govern *all* outbound mail rather than the smart host alone.

#### Several smart hosts (failover)

Separate the host names with a vertical bar to list more than one relay:

```
smtp1.example.net|smtp2.example.net
```

`ExternalDelivery::ResolveRecipientServers_` splits on `|`, resolves each name in turn, and
appends **every** address each name resolves to. The result is one flat, ordered list of
candidate hosts, tried top to bottom.

```mermaid
flowchart LR
    A["SMTPRelayer holds two host names separated by a vertical bar"] --> B["Split on the bar"]
    B --> C["Resolve smtp1.example.net to 198.51.100.7 and 198.51.100.8"]
    B --> D["Resolve smtp2.example.net to 203.0.113.9"]
    C --> E["One ordered candidate list: 198.51.100.7, then 198.51.100.8, then 203.0.113.9"]
    D --> E
    E --> F{"Try the next candidate"}
    F -->|connected and accepted| G(["Delivered"])
    F -->|unreachable or a 4xx| F
    F -->|a 5xx permanent rejection| H(["Delivery FAILED. The next host is NOT tried"])
    F -->|list exhausted| I(["Queued for retry"])
```

| Detail | Behaviour |
|---|---|
| A single name with several A records | Already gives you failover — every address is tried before moving on. You do not need the bar for that |
| Shared settings | All hosts in the list share the port, connection security and credentials configured alongside them, so they must accept the same authentication |
| A permanent rejection (`5xx`) | Treated as a real delivery failure and **not** retried against the next host. Trying the next one would deliver the message twice if the first server had in fact accepted it |
| `MXTriesFactor` | INI, default `0` = off. When set, the number of hosts tried in one pass is capped at `(retries so far + 1) × MXTriesFactor`, so a message with a long candidate list does not hold a delivery thread. The log says *"Limiting to MXTriesFactored value of N"* |

#### Worked example: relaying everything through an ISP

Goal: this server receives its own mail directly, but all outbound mail leaves through
`smtp.isp.example` on port 587 with STARTTLS and a user name.

1. **Mail flow & delivery → Delivery of e-mail → Relayer**
2. SMTP relayer: `smtp.isp.example`
3. Port: `587`
4. Connection security: **STARTTLS (required)** — required, not optional, so a downgrade
   cannot silently send your credentials in clear
5. Tick **Relayer requires authentication**, fill in the user name and password
6. **Save changes**

Send one message and read **Monitoring & troubleshooting → Live logs**. The line that proves
the relayer was used is:

```
"SMTPDeliverer - Message 41: Relaying to host smtp.isp.example."
```

If you instead see the message go to an MX host, the relayer field is empty, or a route or a
per-domain relay took precedence — check them in the order at the top of this page.

#### Per-domain relay: when each domain has its own provider

**Accounts & domains → Domains → Properties → Relay** sets where mail **from** that domain
leaves through. It sits between a route and the server-wide relayer in specificity, and it is
for one shape of installation: a server hosting several independent domains where each one has
bought its own delivery provider.

Leave the host empty and the domain has no opinion, which is byte-for-byte the behaviour
before the setting existed. Verified by
`test/RegressionTests/SMTP/PerDomainRelay.cs` — `ADomainRelayIsUsedInsteadOfTheServerWideRelayer`,
`ADomainWithoutARelayStillUsesTheServerWideRelayer` and `ARouteOutranksTheSendingDomainsRelay`.

### 14.2 Routes

A **route** overrides delivery for a specific recipient domain — "mail for
`partner.example.com` goes to this specific server, not wherever DNS says."

**Mail flow & delivery → Routes**: type the domain and target host, press **Add**, then
**Properties** for everything else.

![The Routes page: a table with Domain, Target host, Port, Retries and Auth columns reading "No routes defined yet.", and an "Add route" panel with Domain, Target SMTP host and port 25](images/cp-routes.png)

*The left rail in this 6.2.10-era shot predates the current grouped navigation.*

Used for internal domains, split delivery during a migration, or a partner with a private
link.

#### The route editor, tab by tab

| Tab | Field | Default | What it does | What happens when it is wrong |
|---|---|---|---|---|
| **General** | Domain name | — | The recipient domain this route covers. **Wildcards are matched**, so `*.partner.example` works (`Routes::GetItemByNameWithWildcardMatch`). Unique per route | A wildcard broader than you meant silently captures other domains. The **first** matching route in name order wins |
| | Target SMTP host | — | Where the mail is sent. A name or a literal IP address. The `host1\|host2` failover of §14.1 applies here too | A host that does not resolve gives the same `4.3.5` deferral as a bad relayer |
| | Target SMTP port | `25` when added from the Routes page | | |
| | Description | empty | Free text | |
| **Delivery** | Number of delivery retries | `3` when added from the Routes page | Replaces the server-wide `SMTPNoOfTries` for recipients on this route | Note the arithmetic: the delivery path applies the route's value as *tries − 1* (`ExternalDelivery.cpp:1038`), so a route set to 3 schedules 2 further attempts |
| | Minutes between retries | `10` when added from the Routes page | Replaces `SMTPMinutesBetweenTry` for those recipients | Where one message has recipients on several routes, the **largest** retry count and the **largest** interval win |
| **Addresses** | Deliver to all addresses | **on** | On: every address at the domain is routed. Off: only the addresses listed here | Off with an incomplete list is the single most common route mistake — see the table below |
| | The address list | empty | Used only when *Deliver to all addresses* is off | |
| **Security** | Connection security | None | None, SSL/TLS, STARTTLS optional, STARTTLS required | |
| **Authentication** | Target server requires authentication, user name, password | off | Credentials for the route's target | |
| | Treat sender domain as local | off | A sender at this domain counts as *local* for the relay and authentication matrix in [[Your First Domain and Mailbox]] §6.4 | On, this lets a machine send **as** that domain under the local-sender rules. Turn it on only for a domain you actually control |
| | Treat recipient domain as local | off | A recipient at this domain counts as *local* for the same matrix | On, unauthenticated senders may send to it from the Internet range without authenticating, because external → local needs no auth by default |

#### What a route does to an unknown recipient

This is the behaviour that surprises people, and the regression suite pins both halves of it
(`test/RegressionTests/SMTP/Routes.cs`):

| Route setting | Domain has a postmaster (catch-all)? | Address is in the route's list? | Result | Test |
|---|---|---|---|---|
| Deliver to all addresses | — | — | Routed | `RoutesShouldSupportWildcardDomain` |
| Specific addresses only | no | no | `550 Recipient not in route list.` | `RecipientNotInListShouldReturnError` |
| Specific addresses only | **yes** | no | Delivered to the **catch-all**, not routed | `RecipientNotInListButDomainHasCatchAll_EmailShouldEndUpInCatchAll` |
| Specific addresses only | yes | **yes** | Routed. The catch-all does **not** intercept it | `RecipientInRouteAndDomainHasCatchAll_EmailShouldNotGoToCatchAll` |

Other behaviour the suite fixes in place: a route beats the SMTP relayer
(`RoutesShouldHaveHigherPrioThanSMTPRelay`), several recipients on one route share one
connection (`RoutesShouldConsolidateRecipients`), an alias may forward into a route
(`SendMessageToAliasForwardToRoute`), and a route target may be a literal IP address
(`ShouldBePossibleToSendToRouteWithTargetIPAddress`).

> **Routes also make `ETRN` work.** When a remote site issues `ETRN <domain>` and a route
> matches that domain, the messages held for it are released for immediate delivery
> (`SMTPConnection.cpp:3990-4020`). That is the classic dial-up/on-demand arrangement, and it
> is the reason a route can be a *holding* destination rather than only a redirect.

### 14.3 Incoming relays

**Mail flow & delivery → Incoming relays** lists servers that legitimately forward mail to
you — a front-end spam filter, a load balancer, a hosted gateway.

![The Incoming relays page, subtitled "Upstream gateways (spam filters, load balancers) whose IP addresses should not count as the connecting client in anti-spam host checks", with an "Add relay" panel taking Name, Lower IP and Upper IP](images/cp-incoming-relays.png)

*The left rail in this 6.2.10-era shot predates the current grouped navigation.*

Each entry is a **name and an IP range** (lower and upper address). Listing a relay changes
exactly two things, and knowing which two is the whole point of the feature:

| What changes | Where | Effect |
|---|---|---|
| **When spam protection runs** | `SMTPConnection::InitializeSpamProtectionType_` | A connection from a listed relay is switched from *pre-transmission* to *post-transmission* testing. Checks that judge the connecting IP — DNSBL, PTR, HELO — cannot usefully run against your own front end, so they are deferred until the message body has arrived and the real origin can be read from it |
| **Which IP counts as the origin** | `MessageUtilities::RetrieveOriginatingAddress` | The `Received` chain is walked from the top, and the **first address that is not a listed relay** becomes the originating IP. That address is what SPF, DMARC and ARC are then evaluated against |

```mermaid
flowchart TD
    A["Received chain, newest first"] --> B["Received: from gw2.example.net [198.51.100.8]"]
    B --> C{"Is 198.51.100.8 a listed incoming relay?"}
    C -->|yes| D["Received: from gw1.example.net [198.51.100.7]"]
    D --> E{"Is 198.51.100.7 a listed incoming relay?"}
    E -->|yes| F["Received: from mail.sender.example [203.0.113.44]"]
    F --> G{"Is 203.0.113.44 a listed incoming relay?"}
    G -->|no| H(["203.0.113.44 is the originating IP. SPF, DMARC and ARC are evaluated against it"])
    C -->|no| I(["198.51.100.8 is the originating IP"])
    E -->|no| J(["198.51.100.7 is the originating IP"])
```

| Symptom | Cause |
|---|---|
| Every message is scored as though it came from your own filter; SPF always fails | The front end is not listed as an incoming relay |
| A DNSBL hit on your gateway's address blocks all mail | The same |
| Adding a relay stopped spam being rejected during the SMTP conversation | Expected. Testing moved to post-transmission, which is what lets the real origin be evaluated. Quarantine and scoring still apply |
| Listing a range too wide | An attacker inside it can insert a forged `Received` header and choose which IP you evaluate. Keep the range to the exact gateway addresses |

#### PROXY protocol and XCLIENT

If the front end can pass the real client address itself, that is better than reconstructing it
from headers. hMailServer accepts two mechanisms, **both off by default** and both honoured
only from the addresses you list:

| Setting | Type | Default | What it does |
|---|---|---|---|
| `SMTPProxyProtocolEnabled` | bool | `0` | HAProxy `PROXY` v1/v2 on the SMTP listener, read before TLS and before the banner |
| `SMTPProxyProtocolTrustedIPs` | comma-separated IP or CIDR list | empty | The **real TCP peers** allowed to send a `PROXY` header. Empty means nobody |
| `SMTPXClientEnabled` | bool | `0` | The Postfix `XCLIENT` verb |
| `SMTPXClientTrustedIPs` | comma-separated IP or CIDR list | empty | Peers allowed to use it |

Both are edited in `Bin\hMailServer.INI` and are listed in the [[Settings Reference]].
`XCLIENT` is advertised in the `EHLO` response **only** to a trusted peer — an untrusted one
never learns the verb exists, and gets `550` if it tries anyway. The trust decision is always
made against the real TCP peer address, never against anything the peer claims.

### 14.4 Working out which one applied

When mail goes somewhere unexpected, answer these in order:

| Question | Where to look |
|---|---|
| Did a **rule** force a route? | **Mail flow & delivery → Rules** — an action of *Send using route* overrides every other decision for the whole message |
| Is there a **route** matching the recipient domain, including by wildcard? | **Mail flow & delivery → Routes** |
| Does the **sending** domain have a relay host? | **Accounts & domains → Domains → Properties → Relay** |
| Is a **server-wide relayer** set? | **Mail flow & delivery → Delivery of e-mail → Relayer** |
| What does DNS actually say? | **Monitoring & troubleshooting → MX query** — check DNS before blaming the server |
| What did the server do? | **Monitoring & troubleshooting → Live logs**. `Relaying to host X.` means a fixed target was used; its absence means MX lookup |

The bounce text names which of the two it was:

| Bounce text | Enhanced code | Meaning |
|---|---|---|
| *"The host specified as SMTP relay server could not be found."* | `4.3.5` | A fixed target — relayer, per-domain relay or route — does not resolve. This is your configuration |
| *"No mail servers appear to exists for the recipient's address."* | `4.1.2` | DNS answered, and the recipient's domain publishes nowhere to deliver mail |
| *"Unable to find the recipient's email server. The DNS query has failed."* | `4.4.4` | The lookup itself failed. Check the resolver — **Connections & protocols → DNS resolver** |

All three are class 4, deliberately, even where the condition looks permanent: the message is
retried, and a 5.x.x code paired with a retry would tell the sending software the address is
dead while this server is still trying it.

See also [[Diagnosing Stalled Mail]] for the case where nothing bounces and nothing moves.

---
