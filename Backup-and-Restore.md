# Backup and Restore

> This page began as a chapter of the 6.2.10 manual and has been corrected for 6.2.24. The Control Panel's pages are grouped differently now, so the paths below use today's groups; the TLS ports 465, 993 and 995 exist only after you create them on the TCP/IP ports page (a fresh install seeds 25, 587, 110 and 143); and everything added since 6.2.10 is in [[Changes Since 6.2.10]]. Where a value here disagrees with the [[Settings Reference]], which is generated from the code, the reference is right.


### 15.1 What must be backed up

| What | Where | Why |
|---|---|---|
| **Messages** | The data directory (default `C:\Program Files\hMailServer\Data`) | The mail itself |
| **Database** | Your database server, or `Database\hMailServer.sdf` for the built-in | Accounts, domains, settings |
| **`hMailServer.INI`** | `Bin\hMailServer.INI` | Server configuration |
| **Certificates and DKIM keys** | Wherever you put them; `Data\ACME` for ACME | Recreating these is painful |

### 15.2 The built-in backup

**Maintenance → Backup & restore** backs up the database and settings, on a schedule if
you like.

![Backup and restore](images/cp-backup-restore.png)

The page's options are **Back up domains (accounts, aliases, lists)**, **Back up messages**
— or **Message metadata only — do not copy the message files** for a lighter run — **Back
up settings**, **Compress destination files (zip)**, and **Verify each backup by extracting
its message store and reconciling it against the rows**. A schedule is saved on the same
page.

> **The built-in backup does not copy your messages by default.** Tick the option to
> include them, or back up the data directory separately. Many people discover this at
> the worst possible moment.

### 15.3 Restoring

1. Install the **same version** of hMailServer.
2. Restore the data directory.
3. Restore the database.
4. Restore `hMailServer.INI`.
5. Start the service and check **Monitoring & troubleshooting → Server status**.

> **A caveat about secrets.** With `ProtectStoredSecretsWithDPAPI=1` (the default),
> stored passwords — the database password, route/fetch/relay passwords — are encrypted
> with **machine-scoped Windows DPAPI**. They **cannot be decrypted on a different
> machine**. Restoring onto new hardware means re-entering them. If you would rather have
> portable backups, set `ProtectStoredSecretsWithDPAPI=0` to keep the older portable
> encoding — weaker at rest, but movable.

---
