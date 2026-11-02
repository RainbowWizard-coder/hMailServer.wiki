Warm standby
============

How to run a second hMailServer machine that can take over when the first one
fails, what actually has to be replicated, and the three constraints that decide
the shape of the whole thing. Everything here was verified against the code on
21 August 2026 and re-checked against 6.2.28 on 8 September 2026; the *Verified
against the code* section at the end says where. This wiki copy of
[hmailserver/docs/WarmStandby.md](https://gitlab.com/hmailserver/hmailserver/-/blob/master/hmailserver/docs/WarmStandby.md)
adds the diagrams, the worked commands and the recovery-window table; everything
else is the repository document verbatim. Re-copied from master 92b8f9f63 on 26 September 2026, and the same at the tag v6.3.4 (51e2dbda0), the release; re-copied on 18 October 2026 from the document as the tag v6.3.7 (31d656c0c), the release, tagged and published on 17 October 2026, has it, as v6.3.6 left it ([WarmStandby.md at v6.3.7](https://gitlab.com/hmailserver/hmailserver/-/blob/v6.3.7/hmailserver/docs/WarmStandby.md)): from 6.3.6 the live update's trust is each machine's own, in its INI, and what two nodes serving one database at once would need is designed in `ActiveActive.md` and not built. The document is the same at the tag v6.3.8 (3a2fc29b7), the release, tagged and published on 2 November 2026, read again on 2 November 2026 ([WarmStandby.md at v6.3.8](https://gitlab.com/hmailserver/hmailserver/-/blob/v6.3.8/hmailserver/docs/WarmStandby.md)), and its links to the repository's other documents point at them as that tag has them, or at this wiki's copy where there is one. The settings store it
describes is schema 6042, new in 6.3.4, and where 6.3.3 differs the page says so.

The one-sentence version: **share the database, replicate the data directory,
keep the standby's service stopped, and know that DPAPI-protected passwords do
not travel.** Each of those four clauses is a section below.

Warm, not hot — and this is not a preference
--------------------------------------------

Exactly one hMailServer service may run against the database at a time. This is
not a licensing position or an untested caution; the code makes two servers
actively destructive to each other:

* **Startup unlocks the whole queue.** `PersistentMessage::UnlockAll` runs
  `update hm_messages set messagelocked = 0` for every queued message when the
  service starts — it has to, because locks held by a crashed server would
  otherwise stall those messages forever. Start a second server against the
  same database and that statement releases every message the first server is
  *currently delivering*. Both then deliver them. Every recipient gets
  duplicates, and nothing anywhere looks wrong.
* **Delivery selection is not coordinated.** The queue is driven by
  `select ... where messagelocked = 0 and messagenexttrytime <= now`, and the
  lock is taken after selection. Two servers polling the same table race that
  window even after both have started cleanly.
* **External fetch has the identical shape.** `PersistentFetchAccount::UnlockAll`
  runs at fetch-manager start, so a second server releases the fetch accounts
  the first is mid-download on — and a POP3 account fetched twice with
  delete-after-download is mail split arbitrarily between two stores.

So the standby is *warm*: installed, configured, patched along with the
primary — and its hMailServer service set to **Manual** start and left stopped.
Failover is starting a service, not booting a machine, which is minutes; what
warm standby does not give you is seconds, and pretending otherwise is how the
duplicate-delivery scenario above gets built by accident.

Set the service to Manual on the standby rather than Disabled: a disabled
service cannot be started by the failover runbook without an extra step that
will be forgotten at 3 a.m.

The race, drawn, because it is the reason for every rule on this page:

```mermaid
sequenceDiagram
    participant P as Primary
    participant DB as Shared database
    participant S as Standby, started by mistake
    participant R as Recipient
    P->>DB: select the messages that are unlocked and due
    DB-->>P: message 4711
    P->>DB: lock 4711
    P->>R: deliver 4711
    Note over S: service starts
    S->>DB: update hm_messages set messagelocked = 0  (every row)
    Note over DB: 4711 is unlocked while the primary is still delivering it
    S->>DB: select the messages that are unlocked and due
    DB-->>S: message 4711
    S->>DB: lock 4711
    S->>R: deliver 4711 again
    Note over R: the recipient has two copies, and nothing anywhere looks wrong
```

There is no error, no warning and no log line that says this happened. That is
what makes it worth a page of its own: the failure is silent, it is caused by an
action that looks safe ("start the service on the other machine and see"), and the
only defence is the operational rule above.

What two nodes serving one database at once would need - leases on the queue,
locks that hold across nodes, sessions on any node - is designed in
[ActiveActive.md](https://gitlab.com/hmailserver/hmailserver/-/blob/v6.3.8/hmailserver/docs/ActiveActive.md). None of it is built, and until it is, all of
this section stands.

What is where
-------------

| State | Lives in | Reaches the standby by |
|---|---|---|
| Domains, accounts, aliases, lists, rules, routes, IP ranges | the database | sharing the database |
| Message metadata, folders, IMAP state (UIDs, flags, tombstones) | the database | sharing the database |
| The delivery queue | the database (`hm_messages` rows) + spool files on disk | database + data-directory replication |
| Greylisting triplets, auto-ban ranges, login-failure state | the database | sharing the database |
| **Message files (.eml)** | the **data directory** on disk | **replication — see below** |
| `[Settings]` section of hMailServer.INI | both — mirrored into `hm_inisettings` (6.3.3). Since 6.3.4: **the database** (`hm_inisettings`) from schema 6042, and the INI section is a cache | 6.3.3: **copying the section by hand** - the mirror does not do it (see below). Since 6.3.4: sharing the database |
| `[Directories]`, `[Database]` sections of the INI | each machine's own INI | configured per machine, deliberately |
| `[Security]`, `[GUILanguages]` sections of the INI | each machine's own INI | configured per machine, as above |
| `PasswordPepper` in `[Settings]` | 6.3.3: mirrored like the rest. Since 6.3.4: **each machine's own INI only**, never in the database or a backup | 6.3.3: with the `[Settings]` section copy. Since 6.3.4: **copied by hand, the same value on both machines** |
| `[SettingsOverride]` section of the INI *(since 6.3.4)* | each machine's own INI, and nothing else | **not** shared — it is per-machine on purpose |
| The live update's trust (`UpdateSigningIdentity`, `UpdateSigningIssuer`, `UpdateSourceRepository`, `UpdateTrustRootsFile`, `UpdateLogPublicKeyFile`), where a site sets them *(since 6.3.6)* | each machine's own INI, and nothing else - the store never holds them and no backup carries them ([[The Update Feed]], "Where the trust is read from") | **copy them by hand**, with the two files they may name, or the standby checks an update against the project's own signers |
| TLS certificates and private keys | **files on disk** — `hm_sslcertificates` stores *paths* (`sslcertificatefile`, `sslprivatekeyfile`) | replicate the files to the same paths |
| DKIM signing keys | **files on disk** — `hm_domains` stores *paths* (`domaindkimprivatekeyfile`); keys the DKIM key rotation generates are in `<DataDirectory>\DKIM` | replicate the files to the same paths — the `DKIM` folder with the rest of the data directory |
| DKIM key rotation state | the database (`hm_dkimrotations`) | sharing the database |
| Route / external-fetch / per-domain-relay passwords | the database, **DPAPI-protected** | **they do not travel — see below** |
| An account's second factor, and the `[Settings]` secrets (`SRSSecret`, `BATVSecret`, `OAuth2HmacSecret`, the metrics listener's credentials and the rest) | the database, **sealed under the installation's stored-secrets key** from schema 6103 ([[Secrets at Rest]]), a key that is not the machine's | sharing the database - **once the standby holds the key**: `hMailServer.exe --export-stored-secrets-key FILE` on the primary, `--import-stored-secrets-key FILE` on the standby (setup step 5). Without it every second factor refuses every code on the standby, and those settings read as not set |

Two rows in that table do more work than the rest:

**On 6.3.3 the `[Settings]` mirror does not carry the primary's settings to the
standby - copy that section.** *(Corrected 15 September 2026 against the v6.3.3
code; this page used to say the opposite.)* Every `[Settings]` key is mirrored into
`hm_inisettings` and reconciled by a three-way merge at service start, but the
record of what "the file" last said (`inisettingfilevalue`) is one row in the shared
database, not one per machine. A change on the primary - in its file, in its Control
Panel, over COM or REST - writes the primary's file and records that value as the
file's. When the standby starts, its own file still holds the old value, which
differs from that record, so the merge reads it as *the file changed*: the standby's
old value wins, is used, and is written over the primary's row. A standby whose INI
has no `[Settings]` keys at all is worse: every agreeing row is taken for a key
deleted from the file and dropped, and the standby runs on defaults
(`IniSettingStore::Synchronize`, both passes, in v6.3.3). So on 6.3.3, **copy the
`[Settings]` section of the active machine's INI - that section only - into the other
machine's INI after every settings change**, with that machine's service stopped, and
in the other direction before a failback. The mirror deliberately does not carry `[Directories]` and `[Database]` either — the paths and
the database connection are per-machine facts, and they are exactly what you want
to differ or verify on the standby, not inherit.

*Since 6.3.4:* **The settings store is what makes the standby's configuration stay
current.** From schema 6042 those settings live in `hm_inisettings` and the
`[Settings]` section of each machine's INI is a cache the server writes to match
at every start. A standby that shares the database therefore *inherits the
primary's server settings on its next start*, without anything copying INI files
around — and a value edited into the standby's own file is reported by name and
put back, rather than quietly diverging. What the store deliberately does not
carry is `[Directories]`, `[Database]`, `[Security]` and `[GUILanguages]` — the
paths, the database connection, the administrator credential and the language
list are per-machine facts, and they are exactly what you want to differ or
verify on the standby, not inherit — and `PasswordPepper`, which is kept out
of the database on purpose and is yours to copy (the row above).

**What a standby start does with a file older than the store** — which the
standby's file usually is, because a setting is written into the copy of the
machine that stored it and no other. Every stored value is used. Each setting the
primary changed since the standby's file was written is named in the standby's
error log as `HM5804`, as if the file had been edited, and its line is rewritten:
that report is the standby's copy catching up, not a fault, and it appears once.
A setting the primary added in that time has no line to disagree with, and is
written in with a note in the application log instead. Two things a
stale file *can* do are worth knowing before a failover rather than during
one. A setting **deleted** on the primary — returned to its default with
`DeleteIniSetting`, `DELETE /api/v1/settings/ini/{name}` or the Control Panel,
which drops the row — whose line the standby's file still carries is adopted
back into the shared store when the standby starts, because a line with no row
is a new setting; so delete it from the standby's file as well, or expect it
back on both machines. And a `[Settings]` key the standby's file holds that the
primary never had is adopted the same way. Neither is a reason to copy the
primary's INI over the standby's — see the DPAPI section for why that breaks
the standby's database connection outright.

*Wiki addition.* **Moving from 6.3.3 to 6.3.4, check `PasswordPepper` on both
machines first.** On 6.3.3 the pepper is one of the `[Settings]` lines the section copy above
carries, so the line may be there already - but the first start of the new build on *either*
machine writes the stored pepper into that machine's file, if the line there is missing or
holds a different value, and deletes its row from the shared database, after which the other
machine has nowhere to inherit it from. Check both files before that start, not after.

**`[SettingsOverride]` is the per-machine escape hatch, and it is a liability on
a standby.** A key written in that section of a machine's INI is applied over
whatever the database holds and named in that machine's error log at every
start. It exists for a support engineer whose database is unreachable or whose
stored value will not let the server start. Left behind on a standby it is
exactly the silent divergence this table exists to prevent, so treat "no
`[SettingsOverride]` section on either machine" as part of the standby
check-list.

**Certificate and key paths must resolve on both machines.** The database rows
carry file paths, so if the primary says `C:\certs\mail.pem`, the standby needs
that file at that path. Keep certificates and DKIM keys inside a replicated
directory and use the same drive letter and layout on both machines — a
standby whose paths differ from the primary's rows serves no TLS the moment it
matters most.

**A rotated DKIM key is a file the standby must have before the switch.** The
key rotation ([DkimKeyRotation.md](https://gitlab.com/hmailserver/hmailserver/-/blob/v6.3.8/hmailserver/docs/DkimKeyRotation.md)) writes each new key into
`<DataDirectory>\DKIM` and records its path in the shared database. A node whose
copy of that folder has not caught up reports the next key as unreadable and does
not switch to it; a standby promoted with an out-of-date copy signs with a key file
it does not have. Replicate the folder as promptly as the message store.

The DPAPI constraint — the one thing that genuinely does not travel
-------------------------------------------------------------------

Every password this server has to *present* to somebody else — route smart-host
credentials, external POP3 or IMAP fetch accounts, the per-domain relay password, SSL
private-key passphrases — is stored in the database protected by Windows DPAPI
with `CRYPTPROTECT_LOCAL_MACHINE`. That is the right storage for a secret that
cannot be hashed, and it has a consequence that no replication strategy can
work around: **a DPAPI blob written by one machine cannot be decrypted by
another.** The protection is the machine.

On the standby, after failover, every such credential fails to decrypt. The
server keeps running — local delivery, IMAP, POP3 and unauthenticated relaying
are untouched — but a route that authenticates, an external account fetch, or
a per-domain relay with credentials will fail authentication until its password
is re-entered *on the standby*, which re-protects it with the standby's own
machine key.

Plan for it rather than discovering it:

* **Keep the list.** Maintain a short, current list of every credentialed
  route, fetch account and relay-configured domain, with the passwords in your
  password manager. Failover ends with walking that list once in the
  Control Panel. On a typical installation it is between zero and five entries.
* **Failback re-breaks them the other way.** A password re-entered on the
  standby is now the *standby's* blob in the shared database, and the primary
  cannot read it when it comes back. The runbooks below include the walk in
  both directions.
* The `[Database]` password in each machine's own INI is also DPAPI-protected,
  but per machine and never replicated — each machine's INI was written by its
  own installer. This one causes no failover work; it is listed so nobody
  "fixes" it by copying the primary's INI over the standby's, which breaks the
  standby's database connection outright.

The message store — and why not SMB or CSV
------------------------------------------

Message bodies are files under the data directory; the database rows point at
them. The two must move together: a database that is current against a message
store that is stale serves mailboxes with rows whose files are missing.

The tempting design is to avoid replication entirely by putting the data
directory on a share both machines can see — SMB, or a Cluster Shared Volume.
Do not. The reasons are specific, not superstition:

* **Durability is anchored to local semantics.** The accept path flushes the
  spool file to disk before answering 250 — that promise is what lets the
  sending server delete its copy. Over SMB the flush is a round trip whose
  guarantee depends on the file server honouring write-through, and the
  failure this topology exists for — the network between the machines
  breaking — now severs the mail store from the mail server *while sessions
  are mid-write*. Every accepted message becomes hostage to a second machine
  and the path to it.
* **The hot path multiplies the cost.** Local delivery copies the spool file
  once per local recipient, and the delivery loop reads and rewrites message
  files (headers, signatures) as a matter of course. Each of those becomes
  network I/O on every message, in the loop that decides how fast mail moves.
* **A dead primary can hold the store hostage.** SMB handles and oplocks held
  by a machine that has crashed take time to expire at the file server. The
  standby starting up can find the very files it needs still locked by a
  machine that no longer exists — the failover stalls on the storage layer's
  timeout, which is the kind of delay warm standby was supposed to bound.
* **CSV is built for the other workload.** Cluster Shared Volumes optimise
  large, block-oriented, coordinated I/O (VHDs, SQL data files). A mail store
  is millions of small files created and deleted constantly from one owner
  node; on CSV that pattern degrades into redirected I/O through the
  coordinator node, and you inherit a cluster's complexity to get storage
  slower than a local disk.

**Replicate instead**, and let the database be the arbiter of truth:

* A scheduled `robocopy /MIR` of the data directory (certificates and DKIM
  keys included) every few minutes is the honest baseline: simple, observable,
  restartable, and its lag is measurable.
* DFS-R or storage-level replication work too; what matters is that the
  standby has a *local* copy it owns outright the moment it starts.
* **Know what the lag costs.** Messages accepted after the last sync exist as
  database rows whose files are missing on the standby. The server treats a
  missing message file as an error on access, not a crash: those specific
  messages are unreadable until the primary's disk is recovered, and
  everything else serves normally. A five-minute replication interval bounds
  the loss window to five minutes of *bodies* — the metadata, folders and
  flags are all in the database and lose nothing.
* Replicate one way, primary to standby, and stop replication as part of
  failover — the first thing a failed-over standby must not receive is a
  stale mirror pass from a half-dead primary deleting its newly accepted mail.

The database itself
-------------------

* Use a real server backend — SQL Server, MySQL/MariaDB or PostgreSQL — with
  its own availability story (that ecosystem's replication, not this
  document's). **SQL Server Compact is excluded from everything here**: it is
  a single local file, and a standby cannot share it.
* Both machines must run the same hMailServer build. The schema version pin
  (`REQUIRED_DB_VERSION`, checked at every start) refuses a mismatch in both
  directions rather than corrupting anything — so a half-upgraded pair fails
  safe, loudly, at startup. Upgrade the standby's binaries in the same
  maintenance window as the primary's.
* The statement timeout (`DatabaseStatementTimeout`, default 30 s) applies on
  whichever machine is active; nothing about it is topology-specific.

Building the standby
--------------------

1. Install the same hMailServer build as the primary, with the same drive
   letter and directory layout.
2. Point its `[Database]` section at the same database server. Verify with the
   Control Panel that it connects — then **stop the service and set it to
   Manual**.
3. Set up data-directory replication (primary → standby), covering the message
   store, certificates and DKIM keys.
4. Record the DPAPI credential list (routes, fetch accounts, per-domain
   relays) somewhere that survives the primary.
5. Set the administrator password on the standby as well (the Control Panel on
   Windows, `sudo hmailserver --set-admin-password` on Linux). It lives in
   `hMailServer.ini` and not in the database, so it does not travel; without it
   the standby has no REST API and no COM authentication when you most need
   both. Found by the rehearsal below, where the standby came up mute. Copy
   `PasswordPepper` from the primary's `[Settings]` into the standby's file at
   the same time, if the primary has one: it is the one `[Settings]` key that
   lives in the file only, and with a different value - or none - no account
   whose password is an Argon2id or scrypt hash signs in on the standby. And
   carry the **stored-secrets key** across, where the installation has one, which
   is not in the database either: `hMailServer.exe --export-stored-secrets-key
   FILE` on the primary (elevated; `sudo hmailserver ...` on Linux) - or the file
   exported when the key was made - then `--import-stored-secrets-key FILE` on the
   standby, and keep the file with the database backups. The import is checked
   against the key the database records. If the standby's installer made a key of
   its own for an empty database it installed with before it was pointed at the
   shared one, remove the standby's `[Security] StoredSecretsKey` line first, or the
   import is refused. Do not copy the primary's line itself: it is sealed under the
   primary's own DPAPI. Without the key every account's second factor refuses every
   code on the standby, and SRS, BATV, HS256 tokens and `/metrics` stop working
   there; the standby says so as `HM7495` at each start and makes no key of its own
   - no service start ever makes one.
6. Rehearse the failover below at least once before it is real. A standby that
   has never been started is a hope, not a topology. One rehearsal is recorded
   below.
7. *On 6.3.3*, before the standby's first start in step 2, copy the primary's `[Settings]`
   section into the standby's INI (see *What is where*): a standby started with none drops the
   shared settings rows.

The commands for steps 2 to 4, so the build is repeatable:

```powershell
# 2. On the standby, once you have confirmed the Control Panel connects:
Set-Service hMailServer -StartupType Manual
Stop-Service hMailServer

# 3. On the PRIMARY, a scheduled one-way mirror of the data directory.
#    /MIR mirrors (deletes on the standby what has gone on the primary),
#    /R:1 /W:5 keeps a locked message file from stalling the pass,
#    /FFT tolerates file-time granularity differences across the wire,
#    /XO skips files the standby already has a newer copy of.
$src = "C:\Program Files\hMailServer\Data"
$dst = "\\standby\hmailserver-data"
robocopy $src $dst /MIR /R:1 /W:5 /FFT /XO /NP /LOG+:C:\Logs\hm-replicate.log

# Register it to run every five minutes.
$action  = New-ScheduledTaskAction -Execute "robocopy.exe" `
    -Argument "`"$src`" `"$dst`" /MIR /R:1 /W:5 /FFT /XO /NP /LOG+:C:\Logs\hm-replicate.log"
$trigger = New-ScheduledTaskTrigger -Once -At (Get-Date) `
    -RepetitionInterval (New-TimeSpan -Minutes 5)
Register-ScheduledTask -TaskName "hMailServer data replication" `
    -Action $action -Trigger $trigger -User "SYSTEM" -RunLevel Highest

# 4. The DPAPI credential list, produced from the primary rather than remembered.
$app = New-Object -ComObject hMailServer.Application
$app.Authenticate("Administrator", "<password>") | Out-Null
$routes = $app.Settings.Routes
for ($i = 0; $i -lt $routes.Count; $i++) {
    $r = $routes.Item($i)
    if ($r.RelayerRequiresAuth) {
        "ROUTE  $($r.DomainName) -> $($r.TargetSMTPHost):$($r.TargetSMTPPort) as $($r.RelayerAuthUsername)"
    }
}
$domains = $app.Domains
for ($d = 0; $d -lt $domains.Count; $d++) {
    $dom = $domains.Item($d)
    if ($dom.RelayHost -and $dom.RelayRequiresAuthentication) {
        "RELAY  $($dom.Name) -> $($dom.RelayHost):$($dom.RelayPort) as $($dom.RelayUsername)"
    }
    for ($a = 0; $a -lt $dom.Accounts.Count; $a++) {
        $acc = $dom.Accounts.Item($a)
        for ($f = 0; $f -lt $acc.FetchAccounts.Count; $f++) {
            $fa = $acc.FetchAccounts.Item($f)
            "FETCH  $($acc.Address) <- $($fa.ServerAddress):$($fa.Port) as $($fa.Username)"
        }
    }
}
```

None of those getters returns a password — `RelayPassword` is write-only in effect,
and the stored value is machine-protected. That is the point: the list tells you
*which* credentials you will have to retype, and your password manager holds the
values.

Keep that list, and the passwords themselves, in your password manager. It is
between zero and five entries on a typical installation, and walking it is the last
step of every failover.

Failover
--------

1. **Make sure the primary is actually stopped.** Powered off, service
   stopped, or network-isolated — one of these must be true before step 3,
   because of the queue-unlock behaviour described at the top. If the primary
   is unreachable rather than confirmed dead, isolate it (switch port, VM
   network) before proceeding.
2. Stop the replication job, in whichever direction it runs.
3. Start the hMailServer service on the standby. Its startup unlock now works
   *for* you — messages the dead primary held locked mid-delivery are
   released and retried. A message the primary had delivered but not yet
   deleted from the queue may be delivered again; that duplicate is the known,
   bounded cost of failing over mid-flight, and it errs on the side mail
   errs on.
4. Move the public endpoint — DNS, VIP, or port forward — to the standby.
   Keep MX TTLs modest (300–3600 s) as a standing decision, not a failover
   step; sending servers retry for days, so mail queued remotely during the
   DNS window is delayed, not lost.
5. Walk the DPAPI credential list: re-enter route, fetch and relay passwords
   in the Control Panel on the standby.
6. Verify (below).

The same six steps as a timeline. The elapsed times are the shape of a rehearsed
failover, not a promise; the fencing step is the one that varies most:

```mermaid
sequenceDiagram
    autonumber
    participant OP as Operator
    participant P as Primary
    participant REP as Replication job
    participant S as Standby
    participant DB as Shared database
    participant DNS as DNS, VIP or port forward
    Note over P: T+0 - the primary is down, or is being taken down
    OP->>P: confirm stopped: powered off, service stopped, or isolated
    Note over OP,P: T+0 to T+? - fencing. If you cannot prove it is dead, isolate it
    OP->>REP: stop the replication job, in whichever direction it runs
    Note over REP: T+1 min - a stale mirror pass from a half-dead primary must not run now
    OP->>S: Start-Service hMailServer
    S->>DB: connect, check schema version
    S->>DB: unlock every queued message - now this works FOR you
    S->>S: state Running, listeners up, /readyz answers 200
    Note over S: T+2 min - the standby is serving
    OP->>DNS: move the public endpoint to the standby
    Note over DNS: T+2 min plus the TTL - senders start arriving. Queued mail elsewhere is delayed, not lost
    OP->>S: re-enter the route, fetch and relay passwords
    Note over S: T+5 min - the DPAPI walk. Everything else was already working
    OP->>S: verify - readyz, a message in, a message out, the certificate, the error log
```

What each phase costs, and what it costs you if you skip it:

| Phase | Typical | If you get it wrong |
|---|---|---|
| Confirm the primary is stopped | Seconds, if it is off | Two servers against one database: silent duplicate deliveries, and fetch accounts collected twice — the sequence diagram under *Warm, not hot* above |
| Stop replication | Seconds | A mirror pass from the half-dead primary deletes the mail the standby has just accepted |
| Start the standby | Under a minute | A schema mismatch or an unmounted data directory refuses at start-up, loudly — read `ERROR_hmailserver_<date>.log` |
| Move the endpoint | Seconds, plus the MX TTL | Nothing is lost: sending servers retry for days. Keep MX TTLs at 300–3600 s as a standing decision |
| The DPAPI walk | A minute or two | Authenticated routes, external fetch and per-domain relays fail authentication until it is done. Local delivery, IMAP and POP3 are unaffected |

**Recovery window.** Two numbers, and they come from different places:

| | Bounded by | With a 5-minute replication interval |
|---|---|---|
| **Data loss (RPO)** | The replication lag, for **message bodies only**. Metadata, folders and flags are in the shared database and lose nothing | Up to 5 minutes of message *files*. Their rows exist on the standby; the server reports a missing file as an error on access rather than crashing, so those specific messages are unreadable until the primary's disk is recovered and everything else serves normally |
| **Downtime (RTO)** | Fencing plus a service start plus the endpoint move | Minutes. Warm standby does not give you seconds, and building for seconds is how the duplicate-delivery scenario gets created by accident |

Failback
--------

Failback is the same procedure with the roles swapped, plus one step at the
front: **resynchronise the data directory backwards first** — the standby has
been accepting mail, and the primary's store is now the stale one. Then stop
the standby's service, replicate standby → primary once more for the final
delta, start the primary, move the endpoint back, re-enter the DPAPI
credentials on the primary, and re-establish primary → standby replication.

**If the primary comes back as new hardware** rather than the machine that failed,
build it as the standby was built, and mind what its fresh `hMailServer.INI` holds
before its service first starts. On 6.3.3, copy the running machine's `[Settings]`
section into it: a file with no `[Settings]` keys makes the mirror drop every agreeing
row from `hm_inisettings` and start on defaults. Since 6.3.4
the settings come from the shared database and are written into the new file
at that first start; write `[Database]`, `[Directories]`, `[Security]` and
`[GUILanguages]` by hand as for any new machine, and the `PasswordPepper` line, which is
in no database and no backup. The DPAPI walk applies to it as to any other machine.

Verify
------

After either direction:

* `GET /readyz` on the metrics listener answers 200 — that means the service
  is running *and* the database has answered a real round trip within 20 s.
* Send a message in from outside and read it back over IMAP or POP3.
* Send a message out through each credentialed route, if any — this is the
  DPAPI walk proving itself.
* Check the application log for `ERROR` entries since the failover timestamp.
* Confirm TLS on 25/143/110/587/993/995 presents the right certificate —
  this is the file-path row of the table above proving itself.

The whole verification as commands, run on the machine that has just become
active:

```powershell
# 1. Is it serving, and does the database really answer?
Invoke-RestMethod http://127.0.0.1:9100/readyz
Invoke-RestMethod http://127.0.0.1:9100/healthz

# 2. Is this the build and schema you expect? A mismatched pair refuses to start,
#    so this is a confirmation rather than a check - but it costs nothing.
(Invoke-RestMethod http://127.0.0.1:9100/metrics) -split "`n" | Select-String '^hmailserver_build_info'

# 3. Any errors since the failover?
$since = (Get-Date).AddHours(-1)
Get-ChildItem "C:\Program Files\hMailServer\Logs\ERROR_*.log" |
  Where-Object LastWriteTime -gt $since | ForEach-Object { Get-Content $_.FullName -Tail 50 }

# 4. Does every configured certificate still resolve to a file on THIS machine?
#    An empty result here is the failure this step exists to catch.
(Invoke-RestMethod http://127.0.0.1:9100/metrics) -split "`n" |
  Select-String '^hmailserver_tls_certificate_expiry_seconds'

# 5. Is the certificate actually served on each port?
foreach ($p in 25,110,143,465,587,993,995) {
    $r = Test-NetConnection 127.0.0.1 -Port $p -WarningAction SilentlyContinue
    "{0,-5} {1}" -f $p, $(if ($r.TcpTestSucceeded) { "listening" } else { "not configured" })
}

# 6. Is the message store there, and do the rows agree with it? Set
#    MessageStoreConsistencyCheck=1 and restart to have this answered hourly
#    (since 6.3.4, store it - Control Panel, PUT /api/v1/settings/ini,
#    hmctl ini set - rather than typing it into the INI, where an edit is not
#    used once the key has a stored value).
(Invoke-RestMethod http://127.0.0.1:9100/metrics) -split "`n" |
  Select-String '^hmailserver_messagestore_missing_files'
```

Then send a message in from outside and read it back, and send one out through each
credentialed route. Those two are the only checks that exercise the whole path, and
they are the ones people skip.

The rehearsal, 9 September 2026
-------------------------------

Everything above was argued from the code. This is what happened when it was
done, on two machines, with one database between them.

**The pair.** The primary was a Linux server on the development machine; the
standby was a second machine (`linix`, Ubuntu 26.04, a separate host with its
own filesystem and network stack) running the same build. Both were configured
against one PostgreSQL 18 database. The standby reached it over an SSH tunnel,
which is this lab's stand-in for a LAN route and changes nothing about the
topology: two servers, one database, two message stores.

That is not a Windows pair, and three things below therefore stand as arguments
rather than measurements: DPAPI itself (the Linux server seals secrets with a
key file instead), a Windows file-replication tool, and the service manager. The
rest is now measured, and the parts that are measured are the parts this
document's shape depends on.

**Exactly one service may run against the database - measured.** With the
primary running and holding a queued message (`hm_messages.messagelocked = 1`,
which is what a delivery in flight looks like), the standby was started on the
second machine. Two things happened at once. It bound the same ports - 2700,
1300, 1400 - because the listeners are rows in `hm_tcpipports` and both servers
read the same rows; and the lock went to 0. The message the primary was
delivering became a message anybody could deliver, which is the sentence at the
top of this document turned into an observation. Nothing warned, on either side.

**The store is replicated, not shared - and the failover works.** The primary
was stopped, its `Data` directory copied to the second machine, and the standby
started. A message delivered before the failover was readable over IMAP on the
standby; a message sent after it arrived and was read the same way. Two messages
in the mailbox, one from each side of the failure.

**What travelled, and what did not.** The standby inherited from the database
everything the `hm_settings` and `hm_inisettings` mirrors carry: the host name
(`pair.standby.test`) and the connection limit set on the primary, the domain,
the account, and the SMTP route with its host, port, authentication flag and
user name. Two things did not travel, and both are worth knowing before a real
failover rather than during one:

* **The administrator password.** It lives in `hMailServer.ini`, not in the
  database. Until the Control Panel (or `hmailserver --set-admin-password` on
  Linux) sets it on the standby, the standby has no REST API and no COM authentication - the API
  refuses to start at all with an empty administrator password. The failover
  checklist above now says so.
* **The route's relay password.** The route arrived; its password did not. The
  standby reported `HM6412` from `DataProtector::Unprotect` - the stored-secret
  key file does not exist here - every time it tried to use the route, and the
  delivery attempt went out unauthenticated. This is the DPAPI constraint in its
  Linux form, and it behaves exactly as the Windows one is argued to: the
  secrets are sealed to the installation, not to the database.

  There is one difference from DPAPI worth stating plainly. On Windows the
  secret is sealed by the machine and **cannot** be copied. On Linux it is
  sealed by `<DataFolder>/.hmailserver-secret-key`, which is a file - and a
  replication that copies the data directory wholesale will copy it too, and
  the standby will then read every secret the primary could. Decide which you
  want: exclude the key file and re-enter the passwords after a failover, as on
  Windows, or replicate it deliberately and accept that the standby holds the
  primary's secrets. The rehearsal excluded it.

**What is still not rehearsed.** A Windows-to-Windows pair; DPAPI itself; a
file-replication product rather than a copy at the moment of failure; DNS or IP
takeover; and failback. The failover procedure below has been walked end to end
once, on two machines, and the three constraints it is built around have been
observed rather than reasoned about.

Verified against the code
-------------------------

Checked 21 August 2026. The startup queue unlock is
`PersistentMessage::UnlockAll` (`update ... set messagelocked = 0`), called from
`SMTPDeliveryManager::Start`; the fetch twin is `PersistentFetchAccount::
UnlockAll` in `ExternalFetchManager`. Queue selection is
`SMTPDeliveryManager::LoadPendingMessageList_`
(`where messagelocked = 0 and messagenexttrytime <= now`). DPAPI protection is
`DataProtector`/`Crypt::ProtectSecret` with `CRYPTPROTECT_LOCAL_MACHINE` and a
fixed description string, used for route, fetch-account, per-domain-relay and
SSL-key passwords. The settings store and the reconciliation that keeps each
machine's INI matching it are `IniSettingStore`, whose header documents the
database-wins rules quoted here, and `IniFileSettings::LoadDatabaseSettings`,
which applies `[SettingsOverride]`. The `HM5804` report for a stale line and the
adoption of a line with no row are both `IniSettingStore::Synchronize`;
`IniSettingStore::IsFileOnlyName` is what keeps `PasswordPepper` out of the store,
and `XMLStore` skips it for the same reason. On 6.3.3 the `[Settings]` mirror and its
three-way merge are the same class, whose header there documents the file-wins/row-wins rules. Certificate and DKIM key *paths* (not blobs) are `hm_sslcertificates.
sslcertificatefile`/`sslprivatekeyfile` and `hm_domains.domaindkimprivatekeyfile`
in the create scripts. The schema pin is `REQUIRED_DB_VERSION` in `Constants.h`,
enforced by `Application::OnDatabaseConnected` in both directions. The
missing-message-file behaviour and the accept-path flush are
`PersistentMessage`/`TransparentTransmissionBuffer`. The SMB/CSV reasoning is
operational judgement built on those code facts, not itself a code fact — the
durability anchor, the per-recipient copy and the read-rewrite loop are in the
code; the handle-expiry and CSV redirected-I/O behaviour are Windows storage
semantics.

*Wiki additions, checked 8 September 2026 against 6.2.28.* The sequence diagram of
the duplicate-delivery race is `PersistentMessage::UnlockAll` against
`SMTPDeliveryManager::LoadPendingMessageList_` and `LockObject`, in the order the
delivery loop runs them. The COM properties in the credential-list script are
`IInterfaceRoute` (`DomainName`, `TargetSMTPHost`, `TargetSMTPPort`,
`RelayerRequiresAuth`, `RelayerAuthUsername`), `IInterfaceDomain`'s `RelayHost`,
`RelayPort`, `RelayRequiresAuthentication` and `RelayUsername`, and
`IInterfaceFetchAccount`'s `ServerAddress`, `Port` and `Username` — none of which
has a readable password getter, which is why the script lists names rather than
values. The verification commands use the probes and metric families documented in
[[Monitoring and Health]]; `hmailserver_messagestore_missing_files` is `0` unless
`MessageStoreConsistencyCheck=1`. The recovery-window table restates the
missing-message-file behaviour already cited above and adds no new claim about it.
