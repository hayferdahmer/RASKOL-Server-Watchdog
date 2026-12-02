# RASKOL Server Watchdog

Independent monitoring and administration ecosystem for the RASKOL Minecraft server.

**Project status:** Architecture established; implementation not yet started.  
**Primary repository:** `hayferdahmer/RASKOL-Server-Watchdog`  
**Default branch:** `main`

## Product family

This workspace defines two related but independently operable products:

1. **RASKOL Server Watchdog** — external availability checks, telemetry ingestion, performance and entity monitoring, anomaly detection, historical reporting, Telegram alerts, and a GitHub Pages dashboard.
2. **RASKOL Server Control** — a separate Windows desktop application (`.exe`) for authorized server administration, file and plugin management, configuration editing, console access where supported, and operational panels.

Watchdog must continue to function when the desktop application is closed. Control must not be required for monitoring.

## Approved architecture choices

- Source of truth: this GitHub repository and its versioned documentation.
- External automation: GitHub Actions.
- Dashboard: GitHub Pages.
- Alerts: Telegram.
- Deep server telemetry: a separate Paper plugin named `RaskolWatchdogBridge`.
- Telemetry ingestion and durable storage: a small HTTPS Collector, provisionally Cloudflare Workers + D1.
- Desktop administration: separate Windows executable, provisionally C#/.NET 10 LTS + WPF (subject to a short technical spike).
- Operating model: read-only by default for monitoring; administrative actions require explicit user intent and confirmation.

## Documentation map

- [System architecture](docs/ARCHITECTURE.md)
- [Technical specification](docs/TECHNICAL-SPECIFICATION.md)
- [Desktop control application](docs/DESKTOP-CONTROL.md)
- [Security model](docs/SECURITY.md)
- [Implementation roadmap](docs/ROADMAP.md)
- [Architecture decisions](docs/DECISIONS.md)

## Non-negotiable project rules

- No production server changes without explicit approval.
- No automatic restart, stop, kill, reload, plugin replacement, or configuration mutation.
- No public RCON exposure.
- No secrets in source code, GitHub Pages, logs, screenshots, or telemetry payloads.
- Monitoring failure must not impair gameplay.
- Never assume the hosting provider exposes an API; verify actual capabilities before implementing an adapter.
- RaskolNPC is excluded from source audits, internal diagnostics, code review, and modification. Its presence may be listed as an installed plugin only.
- Keep documentation, implementation, tests, and CI contracts synchronized.
- Every implementation stage must begin by reviewing this repository's current architecture and relevant decisions.

## Current implementation state

No Bridge, Collector, Dashboard, Telegram integration, or desktop application has been deployed or installed on the production server. The repository currently records the approved design and roadmap, not a claim of working software.
