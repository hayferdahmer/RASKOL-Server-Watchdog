# RASKOL Server Watchdog — Technical Specification

**Status:** Approved baseline; implementation pending  
**Specification version:** 1.0.0  
**Date:** 2026-12-02

## 1. Goals

- Detect Minecraft server availability and recovery.
- Collect reliable server performance telemetry.
- Monitor JVM memory and GC.
- Monitor active MythicMobs counts and trends.
- Track supported plugin/server diagnostics.
- Detect anomalies using thresholds and historical baselines.
- Preserve time-series history and incidents.
- Publish a GitHub Pages dashboard.
- Send Telegram alerts.
- Keep monitoring independent of the desktop control client.

## 2. Non-goals

- Automatically manage or restart the production server.
- Automatically kill entities or alter gameplay.
- Replace the hosting provider's control panel.
- Access private plugin databases or undocumented internals.
- Guarantee real-time monitoring from GitHub Actions.
- Audit or inspect RaskolNPC internals.

## 3. Target environment

Known project target:
- Minecraft server: Paper 26.2.
- Java target: Java 25.
- MythicMobs currently observed in the environment: 5.13.0-aad3f1c9.

Compatibility must be validated against the exact runtime before release. Do not infer API support from version labels alone.

## 4. Metric contract

Every metric must include:
- value;
- unit;
- sample timestamp;
- source;
- quality/status;
- optional explanatory metadata.

Missing values must be represented as unavailable/null with a reason, never silently converted to zero.

### 4.1 Availability
- DNS resolution result;
- TCP connection result;
- Minecraft Status Ping result;
- probe latency;
- HTTP status and latency for configured endpoints;
- last successful probe;
- consecutive failures.

### 4.2 Performance
- TPS for supported windows;
- tick duration minimum, median, p95, and maximum;
- process CPU and system CPU when available;
- JVM heap used, committed, and maximum;
- process/system memory only where source is reliable.

### 4.3 Garbage collection
- collector name;
- collection count;
- accumulated collection time;
- interval delta;
- mean pause estimate where meaningful.

Never label an aggregate as a per-pause percentile unless actual pause samples are available.

### 4.4 Entities
- total active MythicMobs;
- count by mob type;
- count by world where supported;
- boss/minion categories only where mapping is explicitly configured or exposed by the integration;
- interval deltas;
- spawn/despawn events only if safely observable.

Distinguish active entities from loaded mob definitions. Do not assume that all entities near a boss were spawned by that boss.

### 4.5 Plugin diagnostics
- Bridge health and version;
- supported lifecycle events;
- explicitly integrated diagnostics;
- structured warnings/errors supplied by supported APIs.

No arbitrary introspection into third-party plugin internals. RaskolNPC is excluded from internal analysis and source review.

### 4.6 Storage
- allocated server volume total/free/used only if the hosting environment exposes it;
- log growth where available;
- world data size only where safe to measure.

Do not confuse host-wide disk statistics with the server's allocated volume.

## 5. Telemetry envelope

Proposed JSON contract, subject to schema validation tests:

```json
{
  "schema_version": 1,
  "bridge_version": "1.0.0",
  "server_id": "raskol-production",
  "timestamp": "2026-12-02T19:45:00Z",
  "sequence_id": 1042,
  "metrics": {
    "tps": {
      "1m": {"value": 20.0, "unit": "tps", "status": "AVAILABLE"}
    },
    "tick_duration": {
      "p95": {"value": 3.2, "unit": "ms", "status": "AVAILABLE"}
    },
    "memory": {
      "heap_used": {"value": 1331, "unit": "MiB", "status": "AVAILABLE"},
      "heap_max": {"value": 3891, "unit": "MiB", "status": "AVAILABLE"}
    },
    "mythicmobs": {
      "total": {"value": 71, "unit": "entities", "status": "AVAILABLE"},
      "by_type": {
        "SkeletalMinion": 70,
        "WorldBoss_AncientLich": 1
      }
    }
  }
}
```

The example illustrates shape only; it is not a promise that every field is available from the first Bridge release.

## 6. Bridge requirements

- Standalone Paper plugin.
- Java 25 toolchain and verified Paper 26.2 API dependency.
- Minimal dependencies.
- Asynchronous HTTPS transport.
- Bounded in-memory queue and bounded retry policy.
- Exponential backoff with jitter.
- No network calls on the server main thread.
- No blocking filesystem work on the server main thread.
- Sampling intervals configurable within safe limits.
- Graceful shutdown and queue handling.
- Metrics and Bridge health exposed without command execution.

MythicMobs integration must use supported APIs or a separately tested compatibility adapter. If a safe supported API cannot be established, the metric is reported unavailable rather than using brittle reflection.

## 7. Collector API

Proposed endpoints:
- `POST /api/v1/telemetry`
- `GET /api/v1/status`
- `GET /api/v1/metrics`
- `GET /api/v1/incidents`
- `GET /api/v1/history`

The ingestion endpoint must:
- require authenticated signed requests;
- verify HMAC using constant-time comparison;
- enforce timestamp tolerance;
- enforce unique sequence/idempotency;
- limit payload size and request frequency;
- validate schema and allowed fields;
- reject malformed or replayed requests.

Public GET endpoints return sanitized read-only data only.

## 8. Storage model

Proposed D1 tables:
- `telemetry_snapshots`: raw accepted snapshots;
- `server_status`: latest status and last-seen timestamps;
- `entity_snapshots`: normalized entity counts;
- `incidents`: incident lifecycle;
- `daily_aggregates`: daily rollups.

Indexes must support server/time queries. Retention and aggregation jobs must bound database growth. Raw telemetry retention is configurable; daily aggregates and incident records have longer retention.

## 9. GitHub Actions

Initial workflows:
- `availability.yml`: scheduled external probes;
- `telemetry.yml`: freshness and schema checks;
- `performance.yml`: anomaly evaluation;
- `daily-report.yml`: daily rollup/report;
- CI workflow: lint, unit tests, integration tests, dependency/security checks, Pages build.

Schedules are best-effort. The system must track actual execution timestamps and distinguish scheduler delay from target outage.

## 10. Dashboard

Sections:
1. Overview.
2. Availability.
3. Performance.
4. Memory & GC.
5. Entities.
6. Diagnostics.
7. Incidents.
8. Historical reports.

Show data age and source health prominently. Handle empty history, unavailable metrics, stale telemetry, API errors, and partial data.

## 11. Telegram alerts

Severity levels:
- INFO: daily summary, confirmed recovery.
- WARNING: sustained degradation, stale telemetry, unusual entity growth.
- CRITICAL: confirmed outage or sustained severe performance degradation.

Initial threshold candidates (must be calibrated during observation):
- TPS warning below 19.0 for consecutive samples;
- TPS critical below 17.0 for consecutive samples;
- tick p95 warning above 25 ms;
- tick p95 critical above 40 ms;
- heap usage warning above 80% of configured maximum;
- heap usage critical above 90%;
- telemetry stale warning after 10 minutes and critical after 20 minutes, subject to actual sampling cadence.

Thresholds are configuration, not hardcoded policy. Use hysteresis, consecutive samples, and cooldowns. A single anomalous sample must not generate a critical alert.

## 12. Testing

Bridge:
- metric sampling;
- schema serialization;
- queue bounds;
- retry/backoff;
- shutdown;
- main-thread safety.

Collector:
- valid/invalid signature;
- replay;
- stale timestamp;
- duplicate sequence;
- malformed payload;
- oversized body;
- rate limit;
- database failure.

Monitoring:
- online/offline;
- DNS/TCP/Status Ping distinctions;
- latency;
- stale telemetry;
- recovery.

Dashboard:
- empty and partial data;
- stale values;
- API unavailable;
- incident timeline;
- responsive layout.

Security:
- no secret leakage;
- least-privilege GitHub permissions;
- public API sanitization;
- no RCON exposure;
- no command-execution endpoint.

## 13. Acceptance criteria

Production readiness requires:
1. independent external outage detection;
2. confirmed recovery detection;
3. valid signed Bridge telemetry;
4. Bridge network failure does not impair gameplay;
5. durable history across Actions runs;
6. correct dashboard data-age indication;
7. deduplicated Telegram alerts;
8. anomaly confirmation across multiple samples;
9. no automatic gameplay/server-control actions;
10. CI and security tests passing;
11. no credentials in source or public assets;
12. a sustained validation period before production installation.
