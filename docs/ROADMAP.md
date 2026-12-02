# Implementation Roadmap

**Status:** Planned; no production deployment authorized by this roadmap alone.

## Stage 0 — Repository foundation
- [x] Establish architecture documentation.
- [x] Establish technical specification.
- [x] Establish desktop product boundary.
- [x] Establish security rules.
- [x] Establish implementation roadmap.
- [ ] Add CI skeleton and documentation validation.
- [ ] Add issue templates and PR template.
- [ ] Define config and telemetry schemas as machine-validated contracts.

Exit: repository structure and CI baseline are ready.

## Stage 1 — External monitoring
- [ ] DNS probe.
- [ ] TCP probe.
- [ ] Minecraft Java Status Ping.
- [ ] HTTP/HTTPS probes for approved endpoints.
- [ ] Latency and consecutive-failure tracking.
- [ ] GitHub Actions schedule and manual dispatch.
- [ ] Initial Telegram outage/recovery alerts.

Exit: external availability monitoring works without a server plugin.

## Stage 2 — Collector and storage
- [ ] Verify Cloudflare account, Worker, D1 availability and limits.
- [ ] Implement versioned ingestion schema.
- [ ] Implement HMAC authentication and replay protection.
- [ ] Implement rate and payload limits.
- [ ] Implement persistence and retention.
- [ ] Implement sanitized read API.
- [ ] Add Collector integration tests.

Exit: authenticated telemetry can be stored and queried safely.

## Stage 3 — Bridge prototype
- [ ] Verify exact Paper 26.2 API and Java 25 build compatibility.
- [ ] Implement plugin skeleton and lifecycle.
- [ ] Implement performance/JVM collectors.
- [ ] Implement bounded asynchronous queue.
- [ ] Implement signed HTTPS sender.
- [ ] Implement supported MythicMobs integration or explicitly mark unavailable.
- [ ] Add test-server validation and load tests.

Exit: Bridge passes tests without blocking gameplay.

## Stage 4 — Dashboard
- [ ] Implement GitHub Pages application.
- [ ] Overview and data freshness.
- [ ] Availability history.
- [ ] Performance and memory charts.
- [ ] Entity trends.
- [ ] Incident timeline.
- [ ] Responsive desktop/mobile layout.

Exit: dashboard reliably visualizes stored data.

## Stage 5 — Anomaly detection and reporting
- [ ] Configurable thresholds.
- [ ] Consecutive-sample confirmation and hysteresis.
- [ ] Historical baseline comparisons.
- [ ] Alert deduplication and cooldowns.
- [ ] Recovery notices.
- [ ] Daily reports.

Exit: alerts are useful, explainable, and resistant to noise.

## Stage 6 — Desktop Control feasibility spike
- [ ] Verify Hosting-Minecraft.pro documented API/capabilities.
- [ ] Verify SFTP/SSH support and scope.
- [ ] Verify console/log access.
- [ ] Verify file upload and backup support.
- [ ] Prototype .NET/WPF shell and secure credential storage.
- [ ] Define provider adapter contracts.

Exit: a capability matrix establishes which controls can be safely implemented.

## Stage 7 — Desktop Control MVP
- [ ] Connection profiles.
- [ ] Watchdog overview.
- [ ] Read-only logs if supported.
- [ ] Read-only file browser/download if supported.
- [ ] Windows credential protection.
- [ ] Installer/single-file packaging and release checks.

Exit: safe read-only desktop application.

## Stage 8 — Administrative operations
- [ ] File upload and staged replacement.
- [ ] Configuration editor with diff and validation.
- [ ] Plugin manager with backup and confirmation.
- [ ] Console command submission only if provider API supports it.
- [ ] Start/stop/restart only if provider API supports it.
- [ ] Audit history and confirmation UX.
- [ ] Security review and user acceptance testing.

Exit: approved administration capabilities work with documented safeguards.

## Stage 9 — Production validation
- [ ] Long-duration monitoring test.
- [ ] Collector outage and recovery test.
- [ ] Bridge network failure test.
- [ ] Dashboard and Telegram failure tests.
- [ ] Desktop credential and file-boundary tests.
- [ ] Final production installation approval.

Exit: production rollout is explicitly approved.

## Change control

Each stage should be implemented on a dedicated branch and reviewed through a PR. Do not merge to main or deploy to the production server without explicit approval. Keep the architecture and this roadmap updated whenever a decision changes.
