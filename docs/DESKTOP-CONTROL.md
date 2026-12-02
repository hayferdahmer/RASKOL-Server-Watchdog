# RASKOL Server Control — Windows Desktop Application

**Status:** Proposed product architecture; implementation not started  
**Product:** Separate Windows `.exe`  
**Working name:** RASKOL Server Control

## 1. Purpose

RASKOL Server Control is a Windows desktop administration application for the RASKOL Minecraft server.

It complements Watchdog but is not required for monitoring. Watchdog remains operational if Control is closed or the administrator's PC is offline.

The application should provide a coherent administrative workspace for server status, console, files, plugins, configuration, backups, players, and diagnostics—only to the extent that the hosting provider exposes supported and secure interfaces.

## 2. Proposed technology

Initial recommendation:
- C#;
- .NET 10 LTS;
- WPF with MVVM;
- Windows 11 x64;
- self-contained single-file publish for the distributable `.exe`;
- HTTPS API clients;
- SSH/SFTP client only if supported by the host;
- structured local logs with secret redaction.

This stack is a proposal. A small UI and deployment spike should validate visual quality, packaging, update strategy, and accessibility before the full application is committed.

## 3. Main navigation and panels

### 3.1 Overview
- online/offline status;
- server uptime when supplied by host;
- player count;
- TPS and tick duration from Watchdog;
- CPU and RAM;
- recent alerts;
- last telemetry timestamp.

### 3.2 Console
- live log stream where the host provides it;
- command input only through an authenticated provider-supported console API;
- command history with sensitive argument redaction;
- clear visual distinction between read-only log viewing and command execution;
- confirmation for high-impact commands;
- no exposed public RCON service.

If the host does not provide a secure console API, do not tunnel arbitrary console commands through the Watchdog Bridge. Show the provider panel link or an explicitly supported alternative.

### 3.3 File Manager
- browse permitted server directories;
- upload and download;
- create folders;
- rename and move;
- view/edit supported text configuration files;
- file size and modification time;
- progress, cancellation, and transfer error reporting.

Use least-privilege SFTP/SCP or a documented hosting API. Never assume filesystem access exists. Protect against path traversal, symlink escape, and writes outside the permitted server root.

### 3.4 Plugin Manager
- list installed plugin JARs;
- upload a plugin;
- download a backup copy;
- inspect filename, size, version metadata where reliably available;
- stage replacement files;
- enable/disable/remove only with explicit confirmation and a backup;
- show compatibility notes and restart requirements.

Do not promise safe hot installation. Most plugin changes require a controlled server restart. The UI must explain when restart is necessary and require explicit confirmation through the provider's supported control interface.

Plugin deletion/replacement must use a staged workflow:
1. select plugin;
2. create/verify backup;
3. stage new file or removal;
4. show exact target and consequences;
5. request confirmation;
6. execute through authorized file API;
7. report result;
8. leave restart as a separate confirmed action.

### 3.5 Configuration
- YAML/text editor with syntax highlighting;
- validation before upload;
- diff against current remote version;
- backup before write;
- explicit Apply action;
- no silent edits;
- no automatic normalization of unknown plugin settings.

### 3.6 Server Operations
- start;
- stop;
- restart;
- scheduled restart only if provider API supports it;
- server backup trigger if supported;
- status and operation history.

These are high-impact actions. Each requires explicit confirmation. Stop/restart dialogs must explain expected player impact. No action may be inferred from a monitoring alert.

### 3.7 Players and diagnostics
- online players and basic session information if provided;
- logs and crash reports;
- performance history;
- incident timeline;
- links to Watchdog dashboard.

Player moderation actions are outside the first release and require a separate permission/security design.

## 4. Connectivity adapters

Implement an adapter boundary so provider-specific details do not leak into UI code:

- `IHostingProviderClient`: status and lifecycle operations;
- `IRemoteFileSystemClient`: list/read/write/transfer;
- `IConsoleClient`: supported console/log streaming;
- `IWatchdogApiClient`: read-only telemetry and incidents.

The first implementation task is a capability investigation of Hosting-Minecraft.pro:
- documented API availability;
- authentication method;
- server status and lifecycle endpoints;
- console/log access;
- SFTP/SSH availability;
- file transfer permissions;
- backup support;
- API rate limits and terms.

Do not reverse-engineer private endpoints, automate browser sessions that violate provider terms, or assume the provider panel exposes an API.

If a capability is unavailable, the UI must state that it is unavailable rather than simulate success.

## 5. Security model

- Store credentials in Windows Credential Manager or DPAPI-protected storage.
- Never store plaintext passwords or API tokens in configuration files.
- Prefer scoped, revocable credentials.
- Support disconnect/revoke and credential removal.
- TLS certificate validation must remain enabled.
- Do not log secrets or console command arguments containing credentials.
- Require explicit confirmation for writes, deletes, plugin replacement, and lifecycle operations.
- Show a final operation summary and audit record.
- Use least privilege for SFTP and provider accounts.
- Do not embed provider credentials in the executable.
- Do not expose a local unauthenticated HTTP listener.

## 6. Operational safety

Default mode is Read-Only.

Separate permissions/capabilities:
- ViewStatus;
- ViewLogs;
- ViewFiles;
- UploadFiles;
- EditConfiguration;
- ManagePlugins;
- SendConsoleCommand;
- StartServer;
- StopServer;
- RestartServer;
- TriggerBackup.

Unavailable capabilities must be disabled and clearly explained.

High-impact actions must not be triggered by background automation. No automatic server restart based solely on Watchdog detection.

## 7. Packaging and updates

- signed executable when a signing certificate is available;
- reproducible CI build;
- versioned release artifacts;
- SHA-256 checksums;
- update manifest from a trusted release source;
- update signature/checksum verification;
- no self-update from arbitrary URLs;
- clear version and release notes.

## 8. MVP scope

MVP should include:
1. connection profile;
2. Watchdog overview;
3. availability and performance dashboard;
4. read-only logs if supported;
5. file listing and download if supported;
6. secure credential storage;
7. capability discovery and provider adapter interface.

Plugin upload, configuration writes, console commands, and lifecycle controls should follow only after provider API feasibility and security review.

## 9. Acceptance criteria

- application runs on supported Windows 11 systems;
- credentials are protected at rest;
- no secret appears in logs;
- unavailable provider capabilities are reported honestly;
- read-only mode cannot mutate server state;
- all mutating operations require explicit confirmation;
- file operations are confined to permitted paths;
- plugin replacement includes backup and staged confirmation;
- lifecycle operations use provider-supported interfaces;
- Watchdog continues when the desktop app is closed.
