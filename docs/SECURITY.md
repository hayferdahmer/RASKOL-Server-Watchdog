# Security Model

## 1. Security principles

- Least privilege.
- Read-only by default.
- Separate monitoring credentials from administration credentials.
- No public RCON.
- No general-purpose remote command execution endpoint.
- No secrets in source, artifacts, Pages, logs, or telemetry.
- Explicit confirmation for destructive or disruptive actions.
- Fail closed when authentication or capability checks fail.

## 2. Credential separation

Distinct credentials must be used for:
- Bridge telemetry ingestion;
- Collector administration, if ever required;
- Telegram bot;
- GitHub Actions;
- hosting provider API;
- SFTP/file access.

The Bridge telemetry secret must not authorize console commands or file access. Dashboard public access must never reveal ingestion secrets.

## 3. Bridge authentication

Use HTTPS and HMAC request signing with:
- timestamp;
- unique sequence or request ID;
- canonical request body;
- key identifier for rotation.

Reject invalid signatures, stale timestamps, duplicate/replayed requests, oversized payloads, and unsupported schema versions.

Secrets must be rotatable without publishing a new secret in source control. Rotation procedure must be documented before production rollout.

## 4. GitHub security

- Minimal workflow permissions.
- Pin third-party Actions to reviewed immutable versions/SHAs where practical.
- Protect secrets with GitHub Secrets/Environments.
- Avoid exposing secrets to untrusted pull-request workflows.
- Do not grant write permissions to workflows that only read data.
- Review dependency updates.
- Keep Pages output sanitized.

## 5. Desktop application

- Windows Credential Manager or DPAPI.
- TLS validation enabled.
- No embedded credentials.
- Least-privilege provider account and SFTP account.
- Explicit confirmation for writes, deletes, plugin changes, console commands, and lifecycle actions.
- No unauthenticated local control server.
- Redact sensitive command text and credentials from logs.
- Audit administrative actions locally.

## 6. File manager controls

- Constrain operations to the permitted server root.
- Normalize and validate paths.
- Reject traversal and unexpected symlink escapes.
- Enforce size limits and transfer timeouts.
- Stage uploads before replacement.
- Verify transfer checksums.
- Backup before replacement or deletion.
- Do not overwrite a file if its remote version changed since the user reviewed it; require refresh/reconciliation.

## 7. Plugin manager controls

- Verify backup exists before destructive changes.
- Display exact JAR path and filename.
- Do not auto-download arbitrary plugin binaries.
- Do not silently replace files.
- Treat plugin JARs as executable code.
- Require explicit confirmation and a separately confirmed restart where needed.

## 8. Operational safety

Watchdog is not allowed to:
- stop/restart the server;
- issue gameplay commands;
- kill entities;
- modify plugin configurations;
- upload or delete files.

Control may perform only capabilities explicitly supported by the provider and explicitly authorized by the administrator. Alerts never trigger administrative operations automatically.

## 9. Incident handling

Security-relevant events should be logged without secrets:
- authentication failure;
- rejected telemetry;
- credential rotation;
- file upload/replacement/deletion;
- configuration write;
- plugin change;
- console command submission;
- start/stop/restart request.

Logs must avoid storing passwords, tokens, private keys, or sensitive command arguments.
