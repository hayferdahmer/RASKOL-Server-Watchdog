# Architecture Decision Records

## ADR-001 — GitHub repository is the project workspace
**Status:** Accepted  
The repository `hayferdahmer/RASKOL-Server-Watchdog` is the canonical workspace for architecture, specifications, implementation, tests, and roadmap. Future work must consult these documents before making changes.

## ADR-002 — Separate monitoring from administration
**Status:** Accepted  
Watchdog remains independent monitoring software. RASKOL Server Control is a separate Windows desktop application. Closing the desktop app must not stop monitoring.

## ADR-003 — Notifications use Telegram
**Status:** Accepted  
Telegram is the approved primary notification channel. Tokens are stored as secrets and never included in public assets or logs.

## ADR-004 — Deep telemetry uses a dedicated Paper plugin
**Status:** Accepted  
A separate plugin named `RaskolWatchdogBridge` provides deep telemetry. It must be asynchronous for network operations and must not change gameplay or control other plugins.

## ADR-005 — Dashboard uses GitHub Pages
**Status:** Accepted  
The dashboard is a static GitHub Pages application that reads sanitized data from the Collector API.

## ADR-006 — Collector and durable storage
**Status:** Proposed implementation accepted for planning  
Cloudflare Workers + D1 are the preferred Collector/storage implementation. Account access, quotas, pricing, and technical feasibility must be verified before implementation.

## ADR-007 — Windows desktop technology
**Status:** Proposed  
C#/.NET 10 LTS + WPF is the preferred initial stack for the Windows `.exe`. Validate with a prototype before locking the implementation.

## ADR-008 — Hosting provider integration must be evidence-based
**Status:** Accepted  
Hosting-Minecraft.pro API, console, lifecycle, backup, and SFTP capabilities are not assumed. Stage 6 must verify documented capabilities. No private endpoint reverse engineering or unsafe workaround.

## ADR-009 — Read-only by default
**Status:** Accepted  
Monitoring is read-only. Desktop mutations require explicit user confirmation. Alerts never trigger server operations.

## ADR-010 — RaskolNPC exclusion
**Status:** Accepted  
RaskolNPC is excluded from source audits, internal diagnostics, code review, and modifications. Its installed presence may be displayed as inventory metadata only.

## ADR-011 — Production changes require explicit approval
**Status:** Accepted  
No production installation, restart, configuration change, plugin upload/replacement/deletion, or other operational mutation without explicit user authorization.

## ADR-012 — Documentation-first workflow
**Status:** Accepted  
Before each implementation stage, review current architecture, specification, security policy, and relevant ADRs. Update documentation and tests with any approved design change. PRs are the review boundary; do not merge without approval.
