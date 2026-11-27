---
name: local-file-drive-collector
description: Generates a PowerShell 7 (.ps1) collector script that gathers local Windows files, app configs, logs, or workspace folders into Google Drive (_Gemini_Drop) with automatic secret redaction and a manifest so Gemini can read them directly from Drive. Use whenever Gemini needs access to multiple local Windows files (2 or more files, nested directories, app configs, logs, diagnostics, or cross-folder audits) instead of asking the user to manually locate and upload files one by one, or whenever the user asks for a script to gather local files into Drive.
---
# Local File Drive Collector

Generate a ready-to-run PowerShell 7 (`.ps1`) collector script that snapshots local Windows files into the user's Google Drive (`My Drive\_Gemini_Drop`) with automatic secret redaction, so Gemini can read the full set directly from Drive once synced.

## When to Use

- Gemini needs 2 or more local Windows files (such as app configurations, rules, skills, MCP configs, logs, INI/TOML files, or repo metadata) to perform an audit, debug an issue, or review a setup.
- Requested files are scattered across multiple directories (for example, `%USERPROFILE%`, `%APPDATA%`, local dev folders, or synced workspaces).
- The user asks for a script to collect or stage local files into Google Drive for inspection.
- Skip for a single small file the user already has open and can drag-and-drop faster than running a script.

## Steps

1. **Choose a descriptive script and snapshot folder name.**
   - Name the script `Collect-<Topic>.ps1` (for example, `Collect-AntigravityConfig.ps1` or `Collect-AppLogs.ps1`).
   - Auto-detect the user's Google Drive root across both Mirror mode (`Join-Path $env:USERPROFILE 'My Drive'`) and Stream mode (scanning mounted drive letters `D:` through `Z:` for `<Drive>:\My Drive`, checking `G:\My Drive` first), while supporting an explicit `-OutputRoot` override.
   - Default the snapshot destination to `<My Drive>\_Gemini_Drop\<Topic>_Audit\snapshot_<yyyy-MM-dd_HHmm>` so repeated runs never collide or trigger Google Drive sync locks.

2. **Target PowerShell 7 (`pwsh`) with strict safety guards.**
   - Start with `#Requires -Version 7.0`, `[CmdletBinding()]`, `$ErrorActionPreference = 'Stop'`, and `[switch]$NoPause`.
   - Verify the resolved Google Drive root exists with `Test-Path -LiteralPath` and run `Set-Location -LiteralPath` before doing work so the script never runs blindly from `%USERPROFILE%` or `System32`.
   - Use `-LiteralPath` on all file operations and write generated text/JSON/Markdown files as UTF-8 without BOM (`[System.Text.UTF8Encoding]::new($false)`).
   - Wrap top-level execution in `try / catch / finally` with `if (-not $NoPause) { Read-Host 'Press Enter to close' | Out-Null }`.

3. **Sanitize secrets automatically on config and log files.**
   - Before writing any JSON, INI, TOML, ENV, YAML, or settings file into Drive, redact common secret keys (`api_key`, `token`, `access_token`, `refresh_token`, `client_secret`, `secret`, `password`, `authorization`, `x-api-key`, `cookie`, `bearer`, `private_key`) and token prefixes (`AIza...`, `ya29....`, `sk-...`, `ghp_...`, `github_pat_...`, `Bearer ...`) with `<REDACTED>`.
   - Preserve all non-secret structure, paths, tool names, and settings so the audit remains complete while safe for cloud sync.

4. **Include `MANIFEST.md` and `ENVIRONMENT.md` in every snapshot.**
   - `ENVIRONMENT.md`: collection timestamp (24-hour time), Windows OS caption and build number, PowerShell version, relevant tool paths/versions, total files collected, and count of redacted files.
   - `MANIFEST.md`: list of every collected file (relative path, byte size, whether redacted, original source path) plus a section listing checked paths that were not present on disk.

5. **Respect workspace boundaries and skip heavy build noise.**
   - Skip large binary caches, `.git` internals, `node_modules`, `target`, `dist`, and `build` directories unless specifically requested.
   - Respect any user-defined private folder exclusions recorded in the user's preferences or prompt.

6. **Deliver as a named `.ps1` file with a pasteable PowerShell 7 launch snippet.**
   - Save the script directly to the output directory with its `.ps1` extension and display it as a downloadable file (`file_type="text/plain"`).
   - Include a short PowerShell 7 (`pwsh`) launch snippet in chat that unblocks the downloaded file, sets `-Scope Process -ExecutionPolicy Bypass -Force`, and runs `& $script`.

## Gotchas

- Never target legacy Windows PowerShell 5.1 or use `Set-Content -Encoding UTF8` (which writes a BOM in older hosts); always use `[System.Text.UTF8Encoding]::new($false)`.
- Never skip secret redaction when copying `mcp_config.json`, `app_storage.json`, `settings.json`, or `.env` files into Google Drive.
- Do not copy files directly over an existing un-timestamped folder in Google Drive; sync locks can fail overwrites. Always write to a fresh `snapshot_<yyyy-MM-dd_HHmm>` subfolder.
- Remind the user to tell Gemini once Google Drive finishes syncing so Gemini can read the snapshot folder directly from Drive without manual uploads.