# Monitoring and Health

> This page began as a chapter of the 6.2.10 manual and has been corrected for 6.2.24. The Control Panel's pages are grouped differently now, so the paths below use today's groups; the TLS ports 465, 993 and 995 exist only after you create them on the TCP/IP ports page (a fresh install seeds 25, 587, 110 and 143); and everything added since 6.2.10 is in [[Changes Since 6.2.10]]. Where a value here disagrees with the [[Settings Reference]], which is generated from the code, the reference is right.


### 16.1 The live view

- **Monitoring & troubleshooting → Server status** — which services are running, and current connections.
- **Monitoring & troubleshooting → Delivery queue** — messages waiting to go out. A growing queue is your
  earliest warning.
- **Monitoring & troubleshooting → Live logs** — a real-time, colour-coded log tail.

![Server status](images/cp-server-status.png)

![The delivery queue](images/cp-delivery-queue.png)

### 16.2 Logs on disk

Logs live in the `Logs` directory. **Monitoring & troubleshooting → Logging** controls what is written.

![Logging settings](images/cp-logging.png)

- Turn **debug logging** on only while diagnosing something — it is verbose and it will
  fill your disk.
- `LogDeleteDays=30` prunes logs older than 30 days.
- `JsonLogging=1` writes JSON lines, for ingestion into Elasticsearch, Loki or Splunk.

### 16.3 Prometheus metrics and health probes

```ini
MetricsServerPort=9100
MetricsServerBindAddress=127.0.0.1
```

- `/metrics` — Prometheus format: messages processed, spam and virus counts, TLS
  handshake success/failure, authentication success/failure, sessions per protocol,
  uptime, database pool state, delivery-queue depth, delivery outcomes
  (`hmailserver_messages_delivered_total`, `_deferred_total`, `_bounced_total`) and
  per-command latency.
- `/livez` — is the process alive?
- `/readyz` — 200 when running with a connected database; 503 while starting or draining.
- `/healthz` — JSON summary of status, server state and database.

The `/readyz` and `/livez` shapes are deliberately Kubernetes-compatible, so a load
balancer or orchestrator can use them directly.

Configure this under **Monitoring & troubleshooting → API & monitoring**.

![API and monitoring](images/cp-api-monitoring.png)

### 16.4 Diagnostics

**Monitoring & troubleshooting → Diagnostics** runs a self-test — DNS resolution, database connectivity,
port bindings, disk access — and reports what is wrong in plain language. **Run this
first when something breaks.**

![Diagnostics](images/cp-diagnostics.png)

---
