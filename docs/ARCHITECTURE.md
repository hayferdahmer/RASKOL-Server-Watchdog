# RASKOL Server Watchdog — System Architecture

**Status:** Approved design  
**Scope:** Monitoring platform and its relationship to the separate desktop administration product.

## 1. Product boundaries

### RASKOL Server Watchdog

An independent observability system. It monitors the production Minecraft server, stores measurements, detects anomalies, publishes dashboards, and sends Telegram notifications.

It must not depend on the desktop application being open or running.

### RASKOL Server Control

A separate Windows desktop application. It provides authenticated, deliberate administrative operations through supported provider APIs and secure file-transfer protocols. It consumes Watchdog information but is not the monitoring runtime.

The products may share API contracts, server identity, and UI design language. They must not share privileged credentials unnecessarily.

## 2. Logical topology

```text
                         GitHub
              ┌──────────────────────────┐
              │ Actions / CI / schedules│
              │ Source / docs / Pages   │
              └────────────┬─────────────┘
                           │ HTTPS read API
                           ▼
┌──────────────────┐  HTTPS telemetry  ┌─────────────────────┐
│ RASKOL Minecraft │ ─────────────────► │ Watchdog Collector  │
│ Paper server     │                    │ Worker + validation │
│                  │                    └──────────┬──────────┘
│ RaskolWatchdog   │                               │
│ Bridge           │                               ▼
└──────────────────┘                         ┌───────────────┐
                                             │ D1 storage    │
External probes ───── Minecraft/TCP/HTTP ──►│ history       │
                                             └──────┬────────┘
                                                    │
                              ┌─────────────────────┴────────────┐
                              ▼                                  ▼
                       GitHub Pages                         Telegram
                       Dashboard                            Alerts

Windows administrator
        │
        ▼
RASKOL Server Control (.exe)
        │
        ├── Hosting provider API (only if verified and supported)
        ├── SFTP/SCP (least privilege; if provider supports it)
        └── Watchdog read API
```

The desktop client must not connect directly to the telemetry database. It must not expose the Collector as a general-purpose command execution service.

## 3. Components

### 3.1 External probes

Run as scheduled GitHub Actions workflows:
- DNS resolution;
- TCP connection to the configured Minecraft endpoint;
- Minecraft Java Status Ping;
- response latency;
- HTTP/HTTPS checks for explicitly configured public endpoints.

A failed scheduled run is not automatically equivalent to a server outage. Use repeated probes and distinguish probe execution failure from target failure.

### 3.2 RaskolWatchdogBridge

A standalone Paper plugin, separate from gameplay plugins.

Responsibilities:
- collect supported Paper/server performance metrics;
- collect JVM memory and garbage-collection metrics;
- collect entity counts, including MythicMobs counts where a supported integration is available;
- publish diagnostic events that the Bridge can legitimately observe;
- send signed telemetry asynchronously;
- maintain a bounded queue during temporary network failure.

Non-responsibilities:
- controlling or changing other plugins;
- removing or limiting entities;
- running console commands;
- changing server configuration;
- exposing remote administration.

All Bukkit/Paper API access must respect thread-affinity requirements. Network I/O and serialization must not block the main server thread.

### 3.3 Collector

Provisional implementation: Cloudflare Worker + D1.

Responsibilities:
- authenticate telemetry;
- validate schema, timestamp, sequence, and payload size;
- rate-limit requests;
- reject replayed or malformed data;
- persist accepted snapshots;
- expose a read-only public API for non-sensitive dashboard data;
- expose authenticated administrative APIs only if a later design explicitly requires them.

Cloudflare is a proposed implementation choice, not a dependency that may be assumed available until account setup and quotas are verified.

### 3.4 GitHub Actions

Workflows:
- availability probes;
- telemetry freshness checks;
- periodic anomaly evaluation;
- daily report generation;
- CI and security checks;
- Pages publication.

GitHub scheduled workflows are best-effort and may be delayed. A five-minute schedule is a target interval, not a real-time guarantee. Actions is not a permanently running daemon or durable time-series database.

### 3.5 Dashboard

GitHub Pages hosts a static web application. It reads sanitized data from the Collector API and displays:
- current status and last successful check;
- TPS and tick-duration history;
- CPU, memory, and GC;
- players online when available;
- entity counts and trends;
- incident timeline;
- daily summaries.

No API secrets, host credentials, player-sensitive information, or internal infrastructure details may be embedded in the static site.

### 3.6 Telegram alerting

A dedicated notification component sends:
- outage and recovery notices;
- confirmed performance warnings;
- stale telemetry alerts;
- unusual entity growth;
- daily summaries.

Use deduplication, cooldowns, severity transitions, and recovery messages. Telegram bot tokens and destination identifiers must be protected as secrets.

### 3.7 Desktop Control

A separate Windows executable with its own security boundary. It reads Watchdog status and uses provider-supported control/file APIs for administrative tasks. See [DESKTOP-CONTROL.md](DESKTOP-CONTROL.md).

## 4. Data flow

1. Bridge samples supported metrics.
2. Bridge builds a versioned telemetry envelope.
3. Bridge signs and submits it over HTTPS.
4. Collector authenticates and validates the envelope.
5. Collector persists valid data.
6. Actions and dashboard read sanitized snapshots.
7. anomaly rules create/update incidents.
8. Telegram receives deduplicated notifications.

External probes operate independently of Bridge and Collector. If the Minecraft server is offline, external probes can still record that fact.

## 5. Failure isolation

- Collector outage: Bridge queues a bounded amount of data and continues gameplay normally.
- Bridge outage: external availability probes continue.
- GitHub Actions delay: dashboard shows last successful probe and data age.
- Dashboard outage: collection and Telegram alerting continue.
- Telegram outage: incidents remain stored and can be displayed later.
- Desktop application closed: monitoring continues.
- Desktop application compromised: it must not grant access to telemetry signing secrets or unrestricted server execution.

## 6. Identity and environments

Use stable logical identifiers such as `raskol-production` and separate test identifiers. Never put host account IDs, panel credentials, or private addresses into public telemetry.

Production and test environments must have separate credentials and data partitions.

## 7. Repository source of truth

Before implementing or changing a component:
1. read this document;
2. read the relevant technical specification and decision records;
3. verify the current provider/API capabilities;
4. update contracts and tests;
5. document any architectural deviation in DECISIONS.md.
