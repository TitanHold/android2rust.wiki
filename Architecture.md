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
