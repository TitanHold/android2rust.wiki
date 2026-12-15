# Workspace Architecture

`android2rust` is structured as a modular **8-crate Cargo workspace** (`edition = "2024"`, MSRV `1.89`, resolver `2`), integrating `guap-kit` (`guap-table`, `guap-export`, `guap-mcp`, `guap-gui-*`) while keeping ADB/Fastboot, offline forensics, and WPD/MTP cleanly modular.

```mermaid
flowchart LR
    CORE["android2rust-core<br/>AndroidJob, Quoting, Parsers, Validator,<br/>Status Decoder, APK/.ab/SQLite Forensics, Presets"]
    RUNNER["android2rust-runner<br/>Platform-Tools Probe, Streaming Runner,<br/>Dry-Run Simulator, Forensic Executor, SHA-256"]
    REPORT["android2rust-report<br/>Air-gapped HTML / JSON / MD,<br/>Artifact & Log Importer"]
    WPD["android2rust-wpd<br/>Windows Portable Devices (WPD/MTP),<br/>Offline Directory Fixtures, Search & Copy-Out"]
    MCP["android2rust-mcp<br/>JSON-RPC 2.0 stdio Server<br/>13 Tools + Policy + Schema + Rollback"]
    CLI["android2rust-cli<br/>14 Subcommands + Dual GUI Launcher"]
    WIN32["android2rust-win32<br/>Native WinSafe 0.0.29 GUI<br/>Windows Default"]
    ICED["android2rust-iced<br/>Iced 0.14 Cross-Platform GUI<br/>Windows, Linux"]

    RUNNER --> CORE
    REPORT --> CORE
    REPORT --> RUNNER
    MCP --> CORE
    MCP --> RUNNER
    MCP --> REPORT
    MCP --> WPD
    CLI --> CORE
    CLI --> RUNNER
    CLI --> REPORT
    CLI --> WPD
    CLI --> MCP
    WIN32 --> CORE
    WIN32 --> RUNNER
    WIN32 --> REPORT
    WIN32 --> WPD
    ICED --> CORE
    ICED --> RUNNER
    ICED --> REPORT
    ICED --> WPD
```

## 1. `android2rust-core`
- **`model.rs`**: `AndroidJob`, `ToolFamily` (`Adb`, `Fastboot`, `Forensics`), `TransportMode` (`Auto`, `Usb`, `Emulator`, `Serial`, `TransportId`), 27 `AndroidOperation` variants, typed option structs (`PackageOptions`, `TransferOptions`, `LogcatOptions`, `BackupOptions`, `FastbootOptions`, `ForensicOptions` with `CaseMetadata` and non-serialized `#[serde(skip)] ab_password`), and `is_destructive()` / `destructive_reasons()`.
- **`command.rs`**: Windows `CommandLineToArgvW` backslash-safe quoting (`quote_windows_arg`), POSIX quoting (`quote_posix_arg`), `build_args`, `format_command_line`, `.bat`, `.ps1`, `.sh`, and `schtasks` script generators.
- **`parser.rs` & `recipe.rs`**: Bidirectional `adb` / `fastboot` / `inspect` CLI parser and `.a2r` recipe JSON + key-value parser/serializer.
- **`forensics.rs` + submodules (`forensics/`)**: Pure-Rust offline inspection engine producing `ForensicReport` (dual `sha256` + `sha512`, `timeline: Vec<TimelineEvent>`, metadata, entries, warnings):
  - `forensics/abx.rs`: Android 12+ Binary XML (`ABX\0`) token/string-interning parser and millisecond epoch timeline extractor.
  - `forensics/axml.rs`: Structured binary AXML (`0x03 0x00 0x08 0x00`) & plaintext `AndroidManifest.xml` extractor (`Package Name`, SDK versions, `debuggable`, `allowBackup`, `usesCleartextTraffic`, `testOnly`, `networkSecurityConfig`, exported component counts, permissions).
  - `forensics/ab_crypto.rs`: Encrypted `.ab` PBKDF2-HMAC-SHA1 + AES-256-CBC header inspector and lawful passphased decryption (`aes 0.9`, `cbc 0.2`, `pbkdf2 0.13`, `sha1 0.11`).
  - `forensics/bugreport.rs`: Dedicated `adb bugreport` `.zip` inspector (`dumpstate` metadata, `dumpsys package`/`usagestats`/`account`/`battery`/`wifi`, crash tombstones & ANRs).
  - APK/ZIP Central Directory, `APK Sig Block 42` (`v2`/`v3`/`v3.1`/SourceStamp), Local-vs-Central & Zip-Slip/BiDi/Janus checks, SQLite 3 (`freelist_page_count`, `user_version`, `application_id`, companion `-wal`/`-shm`/`-journal` hashing + frame counts), TAR USTAR mtimes, `shared_prefs` epochs, and `logcat` timestamping.
- **`validation.rs`, `status_code.rs`, `presets.rs`, `profiles.rs`**: Validation diagnostics, Android/ADB/Fastboot status decoder, 8 built-in presets, and atomic `ProfileStore` under `%APPDATA%\android2rust`.

## 2. `android2rust-runner`, `android2rust-report`, `android2rust-wpd`, `android2rust-mcp`, `android2rust-cli` & Dual GUIs
- **`android2rust-runner`**: Locates `adb` and `fastboot` across `PATH`, `ANDROID_HOME`, `ANDROID_SDK_ROOT`, and standard SDK directories; streams `\r`/`\n` lines with `CREATE_NO_WINDOW` on Windows; parses devices, properties, packages, transfer `%`, logcat, and fastboot progress; executes Dry-Run pre-flight and offline forensic jobs directly with dual `log_sha256` / `log_sha512` and `CaseMetadata`.
- **`android2rust-report`**: Emits self-contained air-gapped HTML, JSON (`android2rust.audit.v1`), Markdown reports, and chronological CSV/JSONL timelines (`report::timeline`) from live runs, logs, or raw `.apk`/`.ab`/`ABX`/`bugreport.zip`/`.db` artifacts.
- **`android2rust-wpd`**: Live Windows Portable Devices (WPD/MTP) device enumeration, regex/wildcard/size search, copy-out, and policy-gated deletion, with deterministic offline JSON/directory fixture support on Linux (macOS currently unsupported) (`guap-table` + `guap-export` integration).
- **`android2rust-mcp`**: Exposes 13 JSON-RPC 2.0 tools (`9` read-only + `4` mutating) over `stdio` (`2024-11-05`) combining a legacy dispatcher (`10` tools) and a `guap_mcp::McpServerRegistry` WPD dispatcher (`3` tools), enforcing `-32003` policy gates (`ReadOnlyOnly` default / `--dry-run-only` / `--allow-mutating` + `confirm_destructive: true`) **before** `-32602` `validate_against_schema` validation, advertising `capabilities.experimental.guapRollback = true`, and handling `guap/rollback` compensating restores (`RollbackSnapshot` / `non_restorable`). See [MCP Server Guide](MCP-Server-Guide).
- **`android2rust-cli`, `android2rust-win32`, `android2rust-iced`**: Unified 14-subcommand CLI and twin native desktop consoles.

## Memory-Safety Boundary (`#![forbid(unsafe_code)]`)

Six of the eight workspace crates compile with `#![forbid(unsafe_code)]` at every crate root (`core`, `runner`, `report`, `mcp` lib + bin, `cli`, and `iced`), while `android2rust-wpd` enforces `#![deny(unsafe_code)]` outside bounded WPD/MTP COM interop:

| Crate | `unsafe_code` Policy | Rationale |
|---|---|---|
| `android2rust-core` | `#![forbid(unsafe_code)]` | Binary format parsers (APK/ZIP, AXML, `.ab` zlib/TAR, SQLite 3, WAL, XML) ingest potentially hostile evidence |
| `android2rust-runner` | `#![forbid(unsafe_code)]` | Process spawning (`adb`, `fastboot`), SHA-256 hashing, path validation |
| `android2rust-report` | `#![forbid(unsafe_code)]` | Log sniffing and HTML/JSON/CSV/TXT bundle emission with strict CSP |
| `android2rust-mcp` | `#![forbid(unsafe_code)]` | JSON-RPC stdio server and AI tool parameter dispatch |
| `android2rust-cli` | `#![forbid(unsafe_code)]` | CLI argument parsing and stdout/JSON rendering |
| `android2rust-iced` | `#![forbid(unsafe_code)]` | Cross-platform desktop GUI |
| `android2rust-wpd` | `#![deny(unsafe_code)]` | Windows Portable Devices (WPD/MTP) search & COM wrapper |
| `android2rust-win32` | Restricted to Win32 FFI only | Native Windows Common Controls windowing (`SendMessage` marshaling) |

## Hardened Offline Forensic Pipeline (`forensics.rs`)

Because malicious devices or tampered backups can carry crafted parser exploits (as highlighted by public disclosures of forensic-suite parser vulnerabilities such as Signal's April 2021 Cellebrite analysis), `android2rust-core::forensics` separates untrusted file parsing from all FFI and bounds every stage:

1. **Streaming Dual Digests + Bounded Memory (`256 MiB`)**: `inspect_artifact` streams the full file in `64 KiB` chunks for complete SHA-256 + SHA-512 chain-of-custody hashing while capping the in-memory structural buffer at `MAX_ARTIFACT_READ_BYTES` (`256 MiB`), emitting an explicit truncation warning for oversized images.
2. **Magic-First Sniffing (`64 B`)**: `android2rust-report::parse_log_file_with_options` reads a `64`-byte header first to route binary artifacts (`ANDROID BACKUP`, `SQLite format 3\0`, `PK\x03\x04`, `PK\x05\x06`, `dex\n`, `ABX\0`, `AXML`) directly to `InspectArtifact` without double-reading multi-GB blobs.
3. **Bounded Decompression & Crypto Caps**: `read_bounded` enforces hard caps of `128 MiB` (`MAX_AB_DECOMPRESS_BYTES`) on `.ab` zlib streams, `64 MiB` (`MAX_BUGREPORT_TEXT_BYTES`) on `bugreport` text, and `32 MiB` (`MAX_ZIP_ENTRY_DECOMPRESS_BYTES`) on individual ZIP/APK entries; `ab_crypto` rejects forged `.ab` headers exceeding `MAX_PBKDF2_ROUNDS` (`2,000,000`).
4. **APK Signature Block & SQLite Companion Correlation**: Parses `APK Sig Block 42` (`v2`, `v3`, `v3.1`, `SourceStamp-v1`/`v2`), extracts AXML manifest security metadata, inspects SQLite `freelist_page_count` / `user_version` / `application_id`, and streams sibling `-wal`, `-shm`, and `-journal` files for frame counts and independent SHA-256 digests.
