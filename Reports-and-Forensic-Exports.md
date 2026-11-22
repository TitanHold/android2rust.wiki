# Reports, `.a2r` Recipes & Script Exports

## 1. Air-Gapped Audit Reports (`android2rust-report`)

Every live run, Dry-Run pre-flight check, offline forensic inspection, or imported log/artifact file can be rendered into standalone reports with **zero external CDN requests, fonts, or scripts**:

- **HTML (`.html`)**: Single-file dark/light interactive report locked down with strict `<meta http-equiv="Content-Security-Policy" content="default-src 'none'; style-src 'unsafe-inline'; script-src 'unsafe-inline'; img-src data:; base-uri 'none'; form-action 'none';">`, containing KPI cards (Devices, Packages, Props, Transfers, Bytes, Errors), optional **Case Provenance** (`Case ID`, `Evidence ID`, `Examiner`), full quoted command line, decoded status guidance, Pure-Rust Forensic Inspection card (metadata table, timeline count, extracted permissions / SQLite tables / bugreport packages, and **Forensic Warnings**), **Chronological Timeline** table (up to 500 events inline), live JS table filter (`Filter by class, key, path, or detail...`), and dual **SHA-256 + SHA-512** chain-of-custody footer.
- **JSON (`.json`)**: Structured envelope using schema identifier `android2rust.audit.v1` with `generated_at` timestamp and complete `RunResult` (including `log_sha512`, `case_meta`) + `ForensicReport` (including `sha512`, `timeline`).
- **Markdown (`.md`)**: Clean GitHub-Flavored Markdown report with case provenance, dual SHA-256 + SHA-512 hashes, summary tables, forensic metadata/warnings sections, **Chronological Timeline** table (up to 500 events inline), and pipe/backtick/newline-escaped Extracted Records tables (`--format all` writes `.html`, `.json`, and `.md` side by side).
- **Chronological Timeline (`timeline-csv` / `timeline-jsonl` / `--timeline <out>`)**: Merges `ForensicReport::timeline` (ABX epochs, UsageStats events, Bugreport timestamps, APK/ZIP DOS mtimes, TAR USTAR mtimes, SharedPrefs `<long>` epochs, Logcat timestamps) with timestamped `FileActionRecord`s, sorted chronologically (full-year timestamps ordered before year-less `MM-DD` logcat entries, without fabricating UTC `Z` on device-local wall-clock times) and deduplicated into CWE-1236 formula-neutralized RFC 4180 CSV (`timestamp,source,category,target,detail`) or newline-delimited JSONL (`--format timeline-csv|timeline-jsonl` or secondary `--timeline timeline.csv`).

### Supported Direct Log / Artifact Inputs (`parse_log_file_with_options`)
Passing a file directly to `android2rust inspect <path> --report <out>` or `android2rust report --log-file <path> --output <out>` sniffs only the leading **64 bytes** first to route binary artifacts without double-reading multi-GB images:
- `.apk` / `.zip` (`PK\x03\x04`, `PK\x05\x06`, plus Janus `dex\n`-prepended APK polyglots): Reports ZIP entries, structured `AndroidManifest.xml` AXML/XML security attributes (`Package Name`, `Version Name`/`Code`, `Min/Target SDK`, `Debuggable`, `Allow Backup`, `Cleartext Traffic`, `Test Only`, `Network Security Config`, `Exported Components` + warnings), extracted permissions, `Signature Schemes` combining v1 `META-INF` and `APK Sig Block 42` (`v2`, `v3`, `v3.1`, `SourceStamp-v1`, `SourceStamp-v2`), ZIP DOS timestamps, plus tamper warnings for Zip-Slip (`..`), `NUL`, BiDi controls, Local-vs-Central header mismatches, and decompression-bomb truncation.
- **Android Bugreport Archives (`BugreportZip`)**: Automatically detects `adb bugreport` `.zip` archives (`bugreport-*.txt`, `main_entry.txt` + `version.txt`, `FS/data/tombstones/`, `FS/data/anr/`) via `bugreport.rs`, parsing `== dumpstate:` headers, build/kernel/uptime/battery/Wi-Fi metadata, `dumpsys package` packages, `usagestats` event timelines, `account` entries, and crash tombstone/ANR counts (bounded at `MAX_BUGREPORT_TEXT_BYTES = 64 MiB`).
- **Android 12+ Binary XML (`ABX\0`)**: Parses `ABX\0` protocol version 0 tokens (`START_TAG`, `END_TAG`, `ATTRIBUTE`, `TEXT`), string interning table, big-endian ints/floats/booleans/hex/bytes, millisecond epoch timestamps into `TimelineEvent`s, and `android.permission.*` strings.
- `.ab` Android Backups (`ANDROID BACKUP\n` and `ANDROID BACKUP\r\n`): Displays PBKDF2 rounds/salt/IV encryption metadata; supports lawful pure-Rust PBKDF2-HMAC-SHA1 + AES-256-CBC decryption via `--password` / `ANDROID2RUST_AB_PASSWORD`; runs bounded (`128 MiB` max) zlib inflation + TAR header/mtime/nested SQLite 3 & `AndroidManifest.xml` scanning + TAR path/symlink traversal checks.
- SQLite 3 databases (`SQLite format 3\0`): Extracts page size, page count, `Freelist Pages`, `User Version`, `Application ID`, WAL mode, `CREATE [VIRTUAL] TABLE` / `CREATE VIEW` recovery (`IF NOT EXISTS` and `main.` supported), and automatically records sibling `-wal`, `-shm`, and `-journal` `SQLite Companion` entries with independent SHA-256 hashes and `-wal` frame counts.
- Plain XML (`<?xml`, `<map`, `<manifest`) with SharedPrefs `<long>` epoch timestamps and binary Android AXML (`0x03 0x00 0x08 0x00`).
- Directories (non-symlink-following walk counting all scanned files).
- `adb devices -l`, `getprop`, `pm list packages`, `pull`/`push`, `fastboot`, and `logcat` text dumps (UTF-8 and Windows PowerShell UTF-16LE/BE BOM logs supported; extracting logcat timestamps into `TimelineEvent`s).

## 2. Portable `.a2r` Recipes

`android2rust` reads and writes `.a2r` workflow recipes across the Win32 GUI, Iced GUI, CLI (`build --export-recipe`, `parse --recipe`, `profile import-recipe`/`export-recipe`), and MCP server:
- **JSON `.a2r`**: Lossless serialized `AndroidJob` preserving every flag (packages, transfer compression, logcat buffers, fastboot slots, forensic toggles, `case_meta`, and `extra_args`).
- **Line-Based `KEY=VALUE` `.a2r`**: Human-editable format supporting `name`, `description`, `tool`, `operation` (operation slug), `serial`, `source`, `target`, `partition`, `slot`, `case_id`, `evidence_id`, `examiner`, and `dry_run` (UTF-8, UTF-8 BOM, UTF-16LE, and UTF-16BE supported; bounded to `4 MiB` on CLI/MCP recipe loads).

## 3. Standalone Script & Task Scheduler Generators

- **Windows Batch (`.bat`)**: `@echo off`, `setlocal EnableExtensions`, safely Windows-quoted command with `%` -> `%%` doubling and `cmd.exe` echo metacharacter (`^&`, `^|`, `^<`, `^>`, `^(`, `^)`, `^^`, `^"`, `%%`) escaping, plus `%ERRORLEVEL%` capture.
- **PowerShell (`.ps1`)**: `$ErrorActionPreference = 'Stop'`, splatted `@ArgsList` array preventing shell re-interpretation, `$LASTEXITCODE` propagation.
- **POSIX Bash (`.sh`)**: `#!/usr/bin/env bash`, `set -euo pipefail`, POSIX single-quote escaped arguments.
- **Windows Task Scheduler (`schtasks /Create`)**: Builds `/SC DAILY | WEEKLY | HOURLY | ONSTART | ONLOGON`, optional `/D` weekdays, `/ST HH:MM`, and `/RL HIGHEST`.
