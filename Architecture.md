# Workspace Architecture

`android2rust` is structured as a modular **7-crate Cargo workspace** (`edition = "2024"`, resolver `2`), templated directly on `robocopy2rust`.

```mermaid
flowchart LR
    CORE["android2rust-core<br/>AndroidJob, Quoting, Parsers, Validator,<br/>Status Decoder, APK/.ab/SQLite Forensics, Presets"]
    RUNNER["android2rust-runner<br/>Platform-Tools Probe, Streaming Runner,<br/>Dry-Run Simulator, Forensic Executor, SHA-256"]
    REPORT["android2rust-report<br/>Air-gapped HTML / JSON / MD,<br/>Artifact & Log Importer"]
    MCP["android2rust-mcp<br/>JSON-RPC 2.0 stdio Server<br/>10 Tools + Safety Guard"]
    CLI["android2rust-cli<br/>12 Subcommands + Dual GUI Launcher"]
    WIN32["android2rust-win32<br/>Native WinSafe 0.0.29 GUI<br/>Windows Default"]
    ICED["android2rust-iced<br/>Iced 0.14 Cross-Platform GUI<br/>Linux, macOS, Windows"]

    RUNNER --> CORE
    REPORT --> CORE
    REPORT --> RUNNER
    MCP --> CORE
    MCP --> RUNNER
    MCP --> REPORT
    CLI --> CORE
    CLI --> RUNNER
    CLI --> REPORT
    CLI --> MCP
    WIN32 --> CORE
    WIN32 --> RUNNER
    WIN32 --> REPORT
    ICED --> CORE
    ICED --> RUNNER
    ICED --> REPORT
```

## 1. `android2rust-core`
- **`model.rs`**: `AndroidJob`, `ToolFamily` (`Adb`, `Fastboot`, `Forensics`), `TransportMode` (`Auto`, `Usb`, `Emulator`, `Serial`, `TransportId`), 27 `AndroidOperation` variants, typed option structs (`PackageOptions`, `TransferOptions`, `LogcatOptions`, `BackupOptions`, `FastbootOptions`, `ForensicOptions`), and `is_destructive()` / `destructive_reasons()`.
- **`command.rs`**: Windows `CommandLineToArgvW` backslash-safe quoting (`quote_windows_arg`), POSIX quoting (`quote_posix_arg`), `build_args`, `format_command_line`, `.bat`, `.ps1`, `.sh`, and `schtasks` script generators.
- **`parser.rs` & `recipe.rs`**: Bidirectional `adb` / `fastboot` / `inspect` CLI parser and `.a2r` recipe JSON + key-value parser/serializer.
- **`forensics.rs`**: Pure-Rust offline inspection engine:
  - `.ab` Android Backup (`ANDROID BACKUP\n` header, zlib inflation via `flate2`, POSIX USTAR TAR header walker).
  - `.apk` / ZIP central directory & local file header parser, `AndroidManifest.xml` binary AXML UTF-16LE + ASCII `android.permission.*` scanner, DEX & native `.so` ABI inventory.
  - SQLite 3 (`SQLite format 3\0`) page-size, WAL mode, encoding, and `CREATE TABLE` schema scanner.
  - `shared_prefs` XML key extraction, directory tree walk (`walkdir`), and `getprop`/`logcat` dump analysis with SHA-256 chain-of-custody hashing.
- **`validation.rs`, `status_code.rs`, `presets.rs`, `profiles.rs`**: Validation diagnostics, Android/ADB/Fastboot status decoder, 8 built-in presets, and atomic `ProfileStore` under `%APPDATA%\android2rust`.

## 2. `android2rust-runner`, `android2rust-report`, `android2rust-mcp`, `android2rust-cli` & Dual GUIs
- **`android2rust-runner`**: Locates `adb` and `fastboot` across `PATH`, `ANDROID_HOME`, `ANDROID_SDK_ROOT`, and standard SDK directories; streams `\r`/`\n` lines with `CREATE_NO_WINDOW` on Windows; parses devices, properties, packages, transfer `%`, logcat, and fastboot progress; executes Dry-Run pre-flight and offline forensic jobs directly.
- **`android2rust-report`**: Emits self-contained air-gapped HTML, JSON (`android2rust.audit.v1`), and Markdown reports from live runs, logs, or raw `.apk`/`.ab`/`.db` artifacts.
- **`android2rust-mcp`**: Exposes 10 JSON-RPC 2.0 tools over `stdio` (`2024-11-05`) with strict `confirm_destructive: true` enforcement.
- **`android2rust-cli`, `android2rust-win32`, `android2rust-iced`**: Unified 12-subcommand CLI and twin native desktop consoles.

## Memory-Safety Boundary (`#![forbid(unsafe_code)]`)

Six of the seven workspace crates compile with `#![forbid(unsafe_code)]` at every crate root (`core`, `runner`, `report`, `mcp` lib + bin, `cli`, and `iced`):

| Crate | `unsafe_code` Policy | Rationale |
|---|---|---|
| `android2rust-core` | `#![forbid(unsafe_code)]` | Binary format parsers (APK/ZIP, AXML, `.ab` zlib/TAR, SQLite 3, WAL, XML) ingest potentially hostile evidence |
| `android2rust-runner` | `#![forbid(unsafe_code)]` | Process spawning (`adb`, `fastboot`, `scrcpy`), SHA-256 hashing, path validation |
| `android2rust-report` | `#![forbid(unsafe_code)]` | Log sniffing and HTML/JSON/CSV/TXT bundle emission with strict CSP |
| `android2rust-mcp` | `#![forbid(unsafe_code)]` | JSON-RPC stdio server and AI tool parameter dispatch |
| `android2rust-cli` | `#![forbid(unsafe_code)]` | CLI argument parsing and stdout/JSON rendering |
| `android2rust-iced` | `#![forbid(unsafe_code)]` | Cross-platform desktop GUI |
| `android2rust-win32` | Restricted to Win32 FFI only | Native Windows Common Controls windowing (`SendMessage` marshaling) |

## Hardened Offline Forensic Pipeline (`forensics.rs`)

Because malicious devices or tampered backups can carry crafted parser exploits (as highlighted by public disclosures of forensic-suite parser vulnerabilities such as Signal's April 2021 Cellebrite analysis), `android2rust-core::forensics` separates untrusted file parsing from all FFI and bounds every stage:

1. **Streaming SHA-256 + Bounded Memory (`256 MiB`)**: `inspect_artifact` streams the full file in `64 KiB` chunks for complete SHA-256 chain-of-custody hashing while capping the in-memory structural buffer at `MAX_ARTIFACT_READ_BYTES` (`256 MiB`), emitting an explicit truncation warning for oversized images.
2. **Magic-First Sniffing (`64 B`)**: `android2rust-report::parse_log_file_to_run_result` reads a `64`-byte header first to route binary artifacts (`ANDROID BACKUP`, `SQLite format 3\0`, `PK\x03\x04`, `PK\x05\x06`, `dex\n`, `AXML`) directly to `InspectArtifact` without double-reading multi-GB blobs.
3. **Bounded Decompression**: `read_bounded` enforces hard caps of `128 MiB` (`MAX_AB_DECOMPRESS_BYTES`) on `.ab` zlib streams and `32 MiB` (`MAX_ZIP_ENTRY_DECOMPRESS_BYTES`) on individual ZIP/APK entries.
4. **APK Signature Block & SQLite Companion Correlation**: Parses `APK Sig Block 42` (`v2`, `v3`, `v3.1`, `SourceStamp-v1`/`v2`), inspects SQLite `freelist_page_count` / `user_version` / `application_id`, and streams sibling `-wal`, `-shm`, and `-journal` files for frame counts and independent SHA-256 digests.
