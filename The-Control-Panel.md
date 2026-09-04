# The Control Panel

> This page began as a chapter of the 6.2.10 manual and has been corrected for 6.2.24. The Control Panel's pages are grouped differently now, so the paths below use today's groups; the TLS ports 465, 993 and 995 exist only after you create them on the TCP/IP ports page (a fresh install seeds 25, 587, 110 and 143); and everything added since 6.2.10 is in [[Changes Since 6.2.10]]. Where a value here disagrees with the [[Settings Reference]], which is generated from the code, the reference is right.


The **hMailServer Control Panel** (`hMailCP.exe`) is how you administer the server. It
is a .NET 10 desktop application that talks to the server over the COM API — which means
it can administer a server on **another machine** just as easily as the local one.

Launch it from the Start menu.

### 5.1 Connecting

![The connection screen](images/cp-connect.png)

| Field | What to enter |
|---|---|
| **Host** | `localhost` for the machine you are sitting at, or the remote server's name/IP |
| **User name** | `Administrator` |
| **Password** | The administration password you set during installation |

If you have enabled two-factor authentication (§17.4), you are asked for a six-digit code
next.

### 5.2 The Welcome page

![The Welcome page](images/cp-welcome.png)

The Welcome page is a grid of quick-action tiles — the jobs you do most often, one click
away. It is the fastest route to "add a domain" when you are starting out.

### 5.3 Finding your way around

The left sidebar is the navigation tree. It is organised in the order you will need it:

```
Welcome            ← quick actions
Dashboard          ← live graphs
Status             ← is it working right now?
  Server status
  Delivery queue
  Live logs
Domains            ← your domains, accounts, aliases and lists
Rules              ← server-wide mail rules
Settings           ← everything configurable
  Protocols, Delivery of e-mail, Routes, Public folders
  Anti-spam ▸ Anti-virus ▸ Logging ▸ Security ▸ Network ▸ Maintenance
Utilities          ← backup, MX query, sendout, diagnostics
About
```

Press **Ctrl+K** at any time for the command palette — start typing a page name and jump
straight to it.

The window remembers its size, position and maximised state between sessions, and both
light and dark themes are fully supported (it follows your Windows setting).

### 5.4 The Dashboard

![The Dashboard](images/cp-dashboard.png)

Live view of the server: messages processed, active sessions, delivery activity over
time, and the state of each service. This is the page to leave open on a second monitor.

---
