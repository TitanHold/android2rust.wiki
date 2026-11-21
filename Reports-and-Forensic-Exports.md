# Reports, `.a2r` Recipes & Script Exports

## 1. Air-Gapped Audit Reports (`android2rust-report`)

Every live run, Dry-Run pre-flight check, offline forensic inspection, or imported log/artifact file can be rendered into standalone reports with **zero external CDN requests, fonts, or scripts**:

- **HTML (`.html`)**: Single-file dark/light interactive report containing KPI cards (Devices, Packages, Props, Transfers, Bytes, Errors), full quoted command line, decoded status guidance, Pure-Rust Forensic Inspection card (metadata table, extracted permissions / SQLite tables, and **Forensic Warnings**), live JS table filter (`Filter by class, key, path, or detail...`), and SHA-256 chain-of-custody footer.
- **JSON (`.json`)**: Structured envelope using schema identifier `android2rust.audit.v1` with `generated_at` timestamp and complete `RunResult` + `ForensicReport`.
- **Markdown (`.md`)**: Clean GitHub-Flavored Markdown report with summary tables, forensic metadata/warnings sections, and pipe/backtick/newline-escaped Extracted Records tables (`--format all` writes all three side by side).

### Supported Direct Log / Artifact Inputs (`parse_log_file_to_run_result`)
Passing a file directly to `android2rust inspect <path> --report <out>` or `android2rust report --log-file <path> --output <out>` detects both text logs and binary artifacts automatically:
- `.apk` / `.zip` (`PK\x03\x04`, `PK\x05\x06`)
- `.ab` Android Backups (`ANDROID BACKUP\n` and `ANDROID BACKUP\r\n`, including nested SQLite 3 and `AndroidManifest.xml` scanning inside unencrypted zlib TAR payloads)
- SQLite 3 databases (`SQLite format 3\0`, WAL flag check, `CREATE [VIRTUAL] TABLE` / `CREATE VIEW` recovery supporting `IF NOT EXISTS` and `main.` qualifiers)
- Plain XML (`<?xml`, `<map`, `<manifest`) and binary Android AXML (`0x03 0x00 0x08 0x00`)
- Directories (non-symlink-following walk counting all scanned files)
- `adb devices -l`, `getprop`, `pm list packages`, `pull`/`push`, `fastboot`, and `logcat` text dumps.

## 2. Portable `.a2r` Recipes

`android2rust` reads and writes `.a2r` workflow recipes across the Win32 GUI, Iced GUI, CLI (`build --export-recipe`, `parse --recipe`, `profile import-recipe`/`export-recipe`), and MCP server:
- **JSON `.a2r`**: Lossless serialized `AndroidJob` preserving every flag (packages, transfer compression, logcat buffers, fastboot slots, forensic toggles, and `extra_args`).
- **Line-Based `KEY=VALUE` `.a2r`**: Human-editable format supporting `name`, `description`, `tool`, `operation` (operation slug), `serial`, `source`, `target`, `partition`, `slot`, and `dry_run` (UTF-8, UTF-8 BOM, and UTF-16LE supported).

## 3. Standalone Script & Task Scheduler Generators

- **Windows Batch (`.bat`)**: `@echo off`, `setlocal EnableExtensions`, safely Windows-quoted command, `%ERRORLEVEL%` capture.
- **PowerShell (`.ps1`)**: `$ErrorActionPreference = 'Stop'`, splatted `@ArgsList` array preventing shell re-interpretation, `$LASTEXITCODE` propagation.
- **POSIX Bash (`.sh`)**: `#!/usr/bin/env bash`, `set -euo pipefail`, POSIX single-quote escaped arguments.
- **Windows Task Scheduler (`schtasks /Create`)**: Builds `/SC DAILY | WEEKLY | HOURLY | ONSTART | ONLOGON`, optional `/D` weekdays, `/ST HH:MM`, and `/RL HIGHEST`.
