Diagnosing slow or stalled mail
===============================

> Source of truth: [hmailserver/docs/DiagnosingStalledMail.md](https://gitlab.com/hmailserver/hmailserver/-/blob/master/hmailserver/docs/DiagnosingStalledMail.md), kept in the repository and copied here. Re-copied from master 92b8f9f63 on 26 September 2026, and the same at the tag v6.3.4 (51e2dbda0) and at the tag v6.3.6 (e3c448aa6), the release, read again on 5 October 2026 ([DiagnosingStalledMail.md at v6.3.6](https://gitlab.com/hmailserver/hmailserver/-/blob/v6.3.6/hmailserver/docs/DiagnosingStalledMail.md)); the additions this copy makes are listed at the end.

This guide covers the case where mail is not moving and the server appears
healthy: no crash, no error, the service is running, and the logs seem to stop
mid-transaction. It exists because that exact shape of problem took three
releases to track down
(GitHub discussion 18, on the project's former home),
almost entirely because the server used to be silent about it.

It is no longer silent. Read this before opening an issue — the answer is
usually in one line of the log.

First: which half is stuck?
---------------------------

The two halves fail differently and have different causes. Work out which one
you have before anything else.

**Accepting** — the sending server connects, sends the message, and then waits.
From its side you will see a timeout *after* the message body was transmitted.
Postfix reports this as `timed out while sending end of data`. The message never
appears in your queue.

**Delivering** — the message is accepted (the sender got a `250`), is visible in
the delivery queue, and never leaves.

Everything below is split along that line.

The whole of a message's journey, with the two halves marked, so you can see
where the answer will be:

```mermaid
flowchart TD
    subgraph ACC["ACCEPTING - between 354 and 250"]
        A1["DATA received"] --> A2["Spam protection"]
        A2 --> A3["Message modifications"]
        A3 --> A4["OnAcceptMessage script and database save"]
        A4 --> A5["250 OK, and a row in hm_messages"]
    end
    subgraph DEL["DELIVERING - the queue"]
        A5 --> D1["Row waits: messagetype 1, unlocked, next-try time reached"]
        D1 --> D2["Delivery manager locks it and queues a delivery task"]
        D2 --> D3["Virus scan, global rules, mirroring"]
        D3 --> D4["Local delivery"]
        D4 --> D5["External delivery"]
        D5 --> D6{"Outcome"}
        D6 -->|"all recipients done"| D7["Row deleted"]
        D6 -->|"temporary failure"| D8["Rescheduled and unlocked, try count up"]
        D6 -->|"out of retries"| D9["Bounce queued to the sender, row deleted"]
        D8 --> D1
    end
```

If your message never reaches `A5`, you are in the accepting half. If it reaches
`D1` and stays there, you are in the delivering half. **Monitoring &
troubleshooting → Delivery queue** answers that question in one look, and so does
`hmailserver_delivery_queue_messages` on the metrics endpoint (see
[[Monitoring and Health]]).

Turn on debug logging first
---------------------------

Control Panel → **Logging** → tick **Debug messages**, and make sure logging is
enabled. Reproduce the problem once. The lines this guide refers to are written
at debug level; the *slow* ones are also written at application level, so if you
only have application logging you will still see the important ones.

Remember to turn debug logging off afterwards on a busy server.

Accepting: the sender times out after sending the message
---------------------------------------------------------

Between the `354` and the `250` the server runs the accept pipeline: spam tests,
message modifications, archiving, the `OnAcceptMessage` script, and the database
save. All of it happens on a bounded pool of threads, and the reply is only sent
when it finishes.

Drawn as the conversation the sender sees, with the three stages the log names
and the dependencies each one can hang on:

```mermaid
sequenceDiagram
    participant P as Sending server
    participant S as SMTP session
    participant Q as Asynchronous task queue
    participant X as Scanners, scripts, database
    P->>S: DATA
    S-->>P: 354 start mail input
    P->>S: the message, then a lone dot
    S->>Q: hand the message to a worker
    Note over Q: the line about waiting N seconds for a thread appears here if none is free
    Q->>X: spam-protection - DNSBL, SURBL, SPF, SpamAssassin
    X-->>Q: scores, each with its own Time value in ms
    Q->>X: message-modifications - headers, signature, rewrite on disk
    X-->>Q: done
    Q->>X: script/save - OnAcceptMessage, then the insert
    X-->>Q: done
    Q-->>S: finished
    S-->>P: 250 OK
```

The sender is waiting for that last arrow for the whole of the pipeline. If the
pipeline exceeds `FinalizationTimeout` the server answers `451` instead, so the
sender retries rather than sitting on a socket for ever.

The log times each stage:

```
SMTPConnection - accept: start spam-protection.
Spam test: SpamTestDNSBlackLists, Score: 0, Time: 12 ms
Spam test: SpamTestSpamAssassin, Score: 0, Time: 120000 ms
SMTPConnection - accept: done spam-protection in 120047 ms (session 5).
SMTPConnection - accept: done message-modifications in 0 ms (session 5).
SMTPConnection - accept: start script/save.
SMTPConnection - accept: done script/save in 3 ms (session 5).
```

**How to read it.** Read it as a sequence and look for the last line written —
the stage that is stuck is the one after it. Two stages announce themselves with
a `start` line (`spam-protection` and `script/save`), so for those a `start` with
no matching `done` is the whole diagnosis. The middle stage does **not** have a
`start` line: message modifications run between `done spam-protection` and
`start script/save`, so a stall there shows up as `done spam-protection` followed
by silence. If every stage completes but one took a long time, the `Time:` or
`done ... in` value names the culprit directly. A stage taking ten seconds or
more is logged at application level even without debug logging, and so is any
individual spam test that takes ten seconds or more.

Common causes, in the order they actually occur:

| What the log shows | Cause |
|---|---|
| `SpamTestSpamAssassin` with a large `Time:` | spamd is unreachable, overloaded, or accepting connections without answering |
| `SpamTestDNSBlackLists`, `SpamTestSURBL` or `SpamTestSPF` slow | the resolver is not answering. Look in the TCP/IP log for `DNS - Query timed out` and `DNS - Query failure`. **Do not reach for `DNSServer` as the fix** — see the warning below |
| `done spam-protection`, then silence | message modifications: the spam headers, the signature, the List-\* headers, or the write of the modified message back to disk |
| `script/save` slow | an `OnAcceptMessage` event script, or the database |
| Nothing between `354` and silence | you are on a version older than 6.2.17; upgrade, because that is the version that added these lines |

> **`DNSServer` was broken in 6.2.17 and 6.2.18. It was fixed in 6.2.19 (GitHub
> issue 25).** On those two versions every lookup through a configured custom server
> failed: AAAA and CNAME queries returned `ERROR_TIMEOUT` in the same millisecond
> they were issued, and the A query returned a status the resolver treated as "no
> records". SpamAssassin was the visible symptom because it reports a failed
> lookup, but DNSBL, SURBL, SPF, DKIM and MX lookups failed the same way in
> silence — a server in that state had quietly stopped most of its spam filtering
> and was still accepting mail. **If you are on 6.2.17 or 6.2.18, upgrade, or
> leave `DNSServer` empty so the system resolvers are used.**
>
> The cause is worth knowing, because the fix looks like a bug. Moving to the
> asynchronous `DnsQueryEx` replaced a `PIP4_ARRAY`, which has no port field,
> with a `DNS_ADDR`, which carries a full `SOCKADDR` — and a destination port of
> **zero** is what that structure wants, because the DNS client supplies the port
> itself. Filling in 53 looks like the obvious correction and breaks every
> lookup: measured against a real server, port 53 returns status 87 and no
> records for all three record types, while port 0 returns the A record and a
> correct `DNS_INFO_NO_RECORDS` for a host with no AAAA. `DNSResolverWinApi.cpp`
> says *do not "fix" this line* directly above it, for this reason.
>
> One caveat survives the fix: a custom server list is only honoured together
> with `DNS_QUERY_BYPASS_CACHE`, so setting `DNSServer` still means every lookup
> pays full price. Leave it empty unless you need a specific resolver.

> **SPF did not honour `DNSServer` at all until 15 September 2026, and could not
> be evaluated on Linux.** The SPF evaluator was a vendored library that resolved
> names itself, through the Windows DNS client, rather than through this server's
> resolver. So on Windows an SPF check went to the system resolvers whatever
> `DNSServer` said — a server pointed at an internal resolver was asking the
> outside world about its senders — and on Linux there was no Windows DNS client
> to ask, so every SPF check returned a temporary error and said so in the error
> log once per process (`HM6406`). Because `SpamTestDMARC` evaluates SPF, DMARC on
> that platform lost its SPF half with it: a domain that authenticates by SPF
> alone could not align. The RFC 7208 evaluator that replaced the library resolves
> through the same `DNSResolver` as every other lookup, so `DNSServer`, the DNS
> cache setting, the query timeout and DNSSEC validation all apply to SPF now as
> they always did to everything else. If you run 6.3.3 or earlier on Linux, an SPF
> or DMARC verdict from it is not a verdict.

Since 6.2.17 acceptance is also bounded: if it exceeds `FinalizationTimeout`
(240 seconds by default) the server answers `451` and the sender retries, rather
than leaving it waiting for a reply that never comes. If you see `451 4.3.1`
responses, the accompanying error entry names the deadline that was hit, and the
stage timings above it name what consumed the time.

### If every message stalls, not just one

Look for this:

```
Task SMTP-accept session=42 ip=203.0.113.9 waited 8 seconds for a thread in
work queue Asynchronous task queue. 14 task(s) are still queued.
```

and, when it is severe:

```
All 15 threads in work queue Asynchronous task queue have been busy for at
least 120 seconds, so no further task on this queue can start. 14 task(s) are
queued. Running: SMTP-accept session=42 ip=203.0.113.9 (thread 4120, 168s), ...
```

That means every worker is occupied and messages are queuing behind them. One
slow dependency does this to the whole server, which is why a single wedged
scanner used to look like "the server stopped responding". The task names tell
you which sessions are stuck; the stage timings tell you what they are stuck on.

Delivering: the message is accepted but never leaves
----------------------------------------------------

### How the queue actually works

There is no in-memory queue to inspect. The delivery queue **is** the set of rows
in `hm_messages` whose type is *delivering*, and the delivery manager is a loop
that polls for them:

```mermaid
stateDiagram-v2
    [*] --> Queued: accepted, or created by a rule or a forward
    Queued --> Locked: manager selects it and locks it
    Locked --> Delivering: a delivery thread picks up the task
    Delivering --> Deleted: every recipient succeeded
    Delivering --> Queued: temporary failure - unlocked, try count up, next-try time set
    Delivering --> Bounced: retry budget spent - an NDR is queued to the sender
    Delivering --> Held: the only route matched is an ETRN route
    Held --> Queued: ETRN received, or Deliver now in the Control Panel
    Bounced --> Deleted
    Deleted --> [*]
    Queued --> Queued: startup unlocks everything
```

Three properties of that loop explain most of what a stuck queue looks like:

* **The selection is `where messagetype = 1 and messagelocked = 0 and
  messagenexttrytime <= now`, ordered by size, then try count, then id.** Small
  and new goes first, deliberately: large messages tie up a delivery thread, and a
  message with many failed tries is unlikely to go anywhere, so neither is allowed
  to stand in front of the mail that will move.
* **The pool is separate and smaller than the accept pool** — `maxdelivertythreads`,
  10 by default, on the work queue named `SMTP delivery queue`. It is not the
  `Asynchronous task queue` that finalises inbound mail, so a saturated delivery
  pool does not stop mail being *accepted*; it just stops it leaving.
* **The manager wakes on demand, or once a minute otherwise.** A message whose
  next-try time has just passed is picked up within a minute, not instantly.

**At startup every message in the queue is unlocked** — `update hm_messages set
messagelocked = 0` — because locks held by a server that crashed would otherwise
strand those messages for ever. That is also the reason exactly one hMailServer
service may run against one database; see [[Warm Standby]].

### The retry schedule, and when a message gives up

| Setting | Where | Default | Effect |
|---|---|---|---|
| Number of retries | **Mail flow & delivery → Delivery of e-mail** (`smtpnoofretries`) | `4` | How many *further* attempts after the first |
| Minutes between every retry | same page (`smtpminutesbetweenretries`) | `60` | The gap between them |
| `QuickRetries` | `hMailServer.INI` | `0` (off) | The first N retries use the short gap below instead — for greylisting |
| `QuickRetriesMinutes` | `hMailServer.INI` | `6` | That short gap |
| `QueueRandomnessMinutes` | `hMailServer.INI` | `0` (off) | Adds a random 1..N minutes to every gap, so a burst does not retry in lockstep |
| Route *number of tries* / *minutes between tries* | **Mail flow & delivery → Routes** | — | Overrides both, per matching route. Where several routes match, the **largest** of each wins |

With the shipped defaults that is five attempts an hour apart: a destination that
is refusing temporarily holds a message for roughly **four hours** and then bounces
it. The try count in the Control Panel's queue is the same
`messagecurnooftries` the arithmetic uses, so a message showing `3` has one attempt
left.

Two things do **not** advance that counter, and both are deliberate: *Deliver now*
in the Control Panel resets the next-try time without touching the count, and a
message held because the virus scanner could not examine it is held on its own
budget (below).

### Reading a stuck queue

Work down this list; each row is a different failure and looks different in the
queue.

| What the queue looks like | What it means | Where to look next |
|---|---|---|
| Depth climbing, oldest message seconds old | A busy server draining normally. Not a fault | — |
| Depth flat, **oldest message hours old**, try counts climbing | The far end is deferring you | SMTP log for that destination; check your IP's reputation and PTR |
| Every stuck message shares one recipient domain | That destination, not your server | Route settings for it, and its MX |
| Try counts stuck at **0**, next-try times in the past, nothing moving | Delivery threads are not running the tasks | `hmailserver_workqueue_depth{queue="SMTP delivery queue"}`, and the saturation report above |
| Messages appear and vanish without arriving | They are being delivered — to the wrong place, or discarded by a rule | **Mail flow & delivery → Rules**; enable `MessageTraceEnabled` and read the trace |
| Try count `1` and a next-try time of `1901-01-01` | An **ETRN hold**: the one route these recipients match is an ETRN route, so the mail waits for the far end to ask for it | **Mail flow & delivery → Routes**; the log line is `SMTPDeliverer - Route Message: HOLD for later delivery..` |
| Queue empty, but the sender got a `250` and nobody received it | Delivered locally into a folder you are not looking at, or the row was removed | The account's folders; the message trace |
| `Message N could not be delivered since the data file does not exist` | The row and the store disagree — a restore that missed files, or a store on a share that vanished | Turn on `MessageStoreConsistencyCheck` and read the report ([[Monitoring and Health]] §16.2) |

### When the virus scanner cannot examine a message

With `AVFailAction=1` a message the scanner could not examine is **not** delivered.
It is held on its own schedule rather than on the SMTP retry budget:
`AVFailRetryMinutes` apart (15 by default), at most `AVFailMaxHolds` times (16), and
then returned to the sender. The log says exactly where in that budget each hold is:

```
SMTPDeliverer - Message 4711: The virus scanner could not examine this message, and
AVFailAction is 1, so it has NOT been delivered. Holding it for another attempt in
15 minute(s); this was hold 3 of 16 before it is returned to the sender.
```

Each hold counts as a deferral in `hmailserver_messages_deferred_total`, so a
scanner that has stopped answering shows up as a deferral rate with no matching
delivery rate. The hold count is kept in memory, not on the message, because
advancing the message's own try counter would make the pass that finally scanned it
skip DKIM signing.

### The usual causes of a genuinely stuck delivery

When the queue is not simply waiting out a retry, these are what hold a delivery
thread:

* **A virus scanner that stops responding.** ClamAV is contacted after the
  message is accepted, so a wedged clamd shows up as "accepted but never
  delivered". Each socket operation is bounded by `ClamMinTimeout` /
  `ClamMaxTimeout` and a clamd that never answers is reported rather than held.
  Be precise about what that bound is, though: it is a deadline on *one* read or
  write, armed fresh each time, and the message is streamed to clamd in chunks —
  so a clamd that answers each chunk just before the deadline can make a single
  large message take considerably longer than `ClamMaxTimeout` in total. It cannot
  hold the thread forever; it can hold it for a while.
* **A remote server that answers extremely slowly.** The idle timeout is re-armed
  on every byte received, so a host that sends one byte occasionally used to hold
  a delivery thread indefinitely. Since 6.2.18 there is an absolute ceiling
  (`ClientSessionCeiling`, 30 minutes by default), armed once and never re-armed.
* **A custom virus scanner or external tool that hangs** — bounded by
  `ExternalProcessTimeout`.
* **A message held for a sandbox's verdict** *(since 6.3.4)*. With `SandboxEnabled` on, a message
  none of your own signed-in users submitted, whose attachment is of a submitted
  type, waits for the sandbox you named to open the file — up to
  `SandboxTimeoutMinutes`, 15 by default — and while it waits it is in no
  mailbox, not in the quarantine and not the delivery queue's to retry: its
  Retry and Delete answer 409, naming the sandbox's routes. It is listed by
  `GET /api/v1/sandbox/held`, by `GET /api/v1/queue` marked `held: sandbox` (the
  `held` column of `hmctl queue list`), and in the Deck's queue page under
  *Held for a sandbox*, where it can be delivered without the verdict or
  discarded. The application log says when it was submitted and what the sandbox
  answered. See [Sandbox.md](https://gitlab.com/hmailserver/hmailserver/-/blob/v6.3.6/hmailserver/docs/Sandbox.md).
* **The database.** Check for errors mentioning the connection pool.

Check the delivery queue in the Control Panel, and the SMTP log for the
destination in question.

Commands
--------

**Is it accepting, or is it delivering?** Ask the metrics endpoint, which needs no
credential on a loopback bind (see [[Monitoring and Health]]):

```powershell
(Invoke-RestMethod http://127.0.0.1:9100/metrics) -split "`n" |
  Select-String '^hmailserver_delivery_queue_(messages|oldest_message_age_seconds) |^hmailserver_workqueue_depth|^hmailserver_messages_(delivered|deferred|bounced)_total '
```

A rising `oldest_message_age_seconds` with a flat `delivered_total` is the
delivering half. A rising `hmailserver_workqueue_depth{queue="Asynchronous task
queue"}` is the accepting half.

**Read the queue itself**, which is what the Control Panel's page shows:

```powershell
$app = New-Object -ComObject hMailServer.Application
$app.Authenticate("Administrator", "<password>") | Out-Null

# One line per message, tab-separated:
# id, created, from, recipients, next try, file, locked, tries
$app.Status.UndeliveredMessages -split "`r`n" | Where-Object { $_ } | ForEach-Object {
    $f = $_ -split "`t"
    [pscustomobject]@{
        Id = $f[0]; Created = $f[1]; From = $f[2]; To = $f[3]
        NextTry = $f[4]; Locked = $f[6]; Tries = $f[7]
    }
} | Sort-Object Created | Format-Table -AutoSize
```

That listing includes ETRN holds as well as ordinary queued mail — they are the rows
whose next-try time is `1901-01-01`.

**Push one message to the front of the queue** (resets its next-try time, leaves the
try count alone, and releases an ETRN hold):

```powershell
$q = $app.GlobalObjects.DeliveryQueue
$q.ResetDeliveryTime(4711)
$q.StartDelivery()
```

**Wake the delivery manager without touching any message:**

```powershell
$app.GlobalObjects.DeliveryQueue.StartDelivery()
```

**Remove one message from the queue** — it is locked first, so a message a thread
already has is not pulled from under it:

```powershell
$app.GlobalObjects.DeliveryQueue.Remove(4711)
```

**Follow the log while you reproduce it.** The stage lines are debug lines; the
ten-second escalations are not:

```powershell
$log = "C:\Program Files\hMailServer\Logs\hmailserver_" + (Get-Date -Format "yyyy-MM-dd") + ".log"
Get-Content $log -Tail 0 -Wait |
  Select-String "accept: |Spam test:|waited .* for a thread|have been busy|SMTPDeliverer"
```

**Test the far end yourself**, from the mail server, with the same TLS the server
would use:

```powershell
Test-NetConnection mx.example.net -Port 25
```

**Turn the message trace on** (`MessageTraceEnabled=1`, then restart the service) and
read one message's whole story, which is the fastest way to answer "did we ever have
it, and what did we do with it":

```powershell
$t = $app.GlobalObjects.MessageTrace
$t.Search("user@example.com")
for ($i = 0; $i -lt $t.Count; $i++) {
    $e = $t.Item($i)
    "{0}  {1,-12} {2} -> {3}  {4} {5}" -f $e.OccurredTime, $e.EventName, $e.Sender, $e.Recipient, $e.StatusCode, $e.Detail
}
```

Settings that bound each stage
------------------------------

On 6.3.3 and earlier all are in `hMailServer.ini` under `[Settings]`, and all are in seconds.
Since 6.3.4 all are stored in the database: change one in the Control
Panel, over the REST API at `/api/v1/settings/ini/<name>`, or with `hmctl`; the
save applies it, because each is read where it is used ([SettingsApply.md](https://gitlab.com/hmailserver/hmailserver/-/blob/v6.3.6/hmailserver/docs/SettingsApply.md)).
They also appear in the `[Settings]`
section of `hMailServer.ini`, which since schema 6042 is a copy the server keeps
current rather than the place they are set — editing one there is named in
`hMailServer_ERROR.log` and put back at the next start. Defaults are chosen to be
well inside a typical sending server's timeout.

| Setting | Default | Bounds | `0` means |
|---|---|---|---|
| `FinalizationTimeout` | 240 | The whole accept pipeline, after which the sender gets a `451` | no bound |
| `SAMaxTimeout` | 90 | SpamAssassin: idle timeout, and a session ceiling of this plus 30s | **not** "no bound" — see below |
| `ClamMaxTimeout` | 90 | ClamAV: idle timeout per socket operation | **not** "no bound" — see below |
| `DNSQueryTimeout` | 10 | A single DNS query | no bound |
| `ScriptTimeout` | 60 | One event script invocation | no bound |
| `ExternalProcessTimeout` | 300 | An external scanner process | no bound |
| `ClientSessionCeiling` | 1800 | An entire outbound delivery session | no bound |
| `AsyncQueueStallThreshold` | 120 | How long every worker may be busy before the saturation report | reporting off |
| `DBConnectionAcquireTimeout` | 60 | Waiting for a pooled database connection | no bound |

**The two exceptions matter, because `0` tightens them instead of removing them.**
`SAMaxTimeout` and `ClamMaxTimeout` are not passed straight through: they go to
`TimeoutCalculator::Calculate(min, max)`, which returns the *minimum* whenever the
maximum is lower than it. So `SAMaxTimeout=0` gives a 30-second idle timeout
(`SAMinTimeout`) and a 30-second session ceiling — a *shorter* bound than the
default, not an absent one — and `ClamMaxTimeout=0` gives 15 seconds
(`ClamMinTimeout`). To lengthen either, raise the value; to lengthen it a long way,
raise the matching `...MinTimeout` too, or the calculator will pull it back under
load. There is no way to make either unbounded.

When the pool deadline expires, a recipient lookup answers `451 4.3.2` rather than
`550`: the server can tell "the database did not answer" from "no such address",
so a database locked by a backup defers the mail instead of bouncing it.

What to include in a report
---------------------------

If the above does not identify it, open an issue with:

1. The log from the `354` (or from the delivery attempt) onwards, including the
   stage timing lines.
2. The `ERROR_hmailserver_<date>.log` for the same window.
3. Which scanners and event scripts are enabled.
4. Whether the message eventually arrives, arrives twice, or never arrives.

See [SUPPORT.md](https://gitlab.com/hmailserver/hmailserver/-/blob/v6.3.6/SUPPORT.md).

Verified against the code
-------------------------

Every log line quoted here was copied from the source rather than from a running
server, and every default was read from the code that reads the ini file. Checked
13 August 2026 against: `SMTPConnection::LogFinalizationStage_` and
`FinalizationDeadlineExceeded_` (the stage lines, the ten-second escalation, the
`451 4.3.1` and error 5525); `SpamTestRunner::RunSpamTest` (the `Spam test:` line
and its own ten-second escalation); `WorkQueue::ExecuteTask` and
`WorkQueue::ReportStalledTasks`, plus `Application`'s `"Asynchronous task queue"`
(the two saturation lines, the second of which is error 5526);
`IniFileSettings::LoadSettings` (every default in the table);
`TimeoutCalculator::Calculate` (the `0` exceptions); `SpamAssassinClient`'s
`SetSessionCeiling(GetSAMaxTimeout() + 30)`; `SMTPConnection::ProtocolRCPT_`'s two
`DatabaseUnavailableMarker::Scope` blocks (`451 4.3.2` rather than `550`);
`DNSResolverWinApi::Query` (the `DNSServer` regression and the cache bypass);
`SPFDnsResolver` and `DNSResolver::GetRecordsOfType` (SPF reaching the configured
resolver at all); and `Logger`'s `ERROR_hmailserver_%s.log`. If you change one of
those, this page is the second place to look.

The queue mechanics, the diagrams and the commands were added to this wiki copy on
8 September 2026 against 6.2.28, and come from: `SMTPDeliveryManager::DoWork`,
`LoadPendingMessageList_` and `GetNextMessage_` (the poll, the selection and its
ordering, the one-minute wake, the startup `PersistentMessage::UnlockAll`);
`SMTPDeliverer::DeliverMessage` (the outcome branches, and the two errors 5006 and
5007 for a missing data file and no remaining recipients);
`ExternalDelivery::RescheduleDelivery_` and `GetRetryOptions_` (the retry
arithmetic, the quick-retry and randomness settings, the per-route override taking
the largest of each, and the ETRN hold that writes `messagetype = 3`,
`messagecurnooftries = 1` and `messagenexttrytime = '1901-01-01 00:00:01'`);
`PersistentMessage::SetNextTryTime` (the counter increment, and the reset back to
`messagetype = 1` that releases a hold); `DeliveryQueue::ResetDeliveryTime`,
`StartDelivery` and `Remove`; `SMTPDeliverer::HandleUnscannableMessage_` (the AV
hold budget and its log line); `Configuration::GetMaxNoOfDeliveryThreads` with the
`maxdelivertythreads` default of 10 and `MaxNumberOfAsynchronousTasks` of 15 in the
create scripts; the `smtpnoofretries` (4) and `smtpminutesbetweenretries` (60)
defaults from the same scripts; and `ServerStatus::GetUnsortedMessageStatus` for the
field order of `Status.UndeliveredMessages`. The wiki copy of this page differs from
[hmailserver/docs/DiagnosingStalledMail.md](https://gitlab.com/hmailserver/hmailserver/-/blob/master/hmailserver/docs/DiagnosingStalledMail.md)
only in these additions, in its links, which point at GitLab, and in the labels that say
what is new in 6.3.4. The repository text was re-copied from master 92b8f9f63 on 26 September 2026,
and is the same at the tag v6.3.4 (51e2dbda0), the release.
