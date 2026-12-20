# `android2rust` Project Wiki

> [!WARNING]
> **Status: Active Development — Not Ready for Public Use.** This project is under active pre-release development; APIs, CLI flags, schemas, and packaging may change without notice.

Welcome to the official documentation hub for **`android2rust`** — a **100% pure-Rust desktop GUI wrapper, bidirectional ADB/Fastboot command & `.a2r` recipe orchestrator, live telemetry runner, pure-Rust offline Android forensics workstation (`.apk`, `.ab`, SQLite `.db`, XML, logs), air-gapped audit reporter, CLI, and Model Context Protocol (MCP) server**.

- **Repository:** <https://github.com/TitanHold/android2rust>
- **Ecosystem Hub:** <https://guap.ca/android2rust/> (part of the GUAP ecosystem)
- **Current Version:** `0.1.0` (`Rust 2024 Edition`, requires Rust `1.92+`)
- **License:** Apache-2.0

> **Platform Support:** Windows (`x86_64`) and Linux (`x86_64`). macOS is currently not supported for the time being.

<!-- GUAP-ALPHA-START -->
## v1 Alpha Pre-Release & Screenshots

- **Initial v1 Alpha Release (`2026.12.15-7e62`)**: [Android2Rust v1 Alpha (2026.12.15-7e62)](https://github.com/TitanHold/android2rust/releases/tag/2026.12.15-7e62) *(Windows `x86_64` static CRT + Linux `x86_64`; macOS not currently supported; Windows Sandbox verified `20/20`)*.

| Native Win32 (`android2rust-win32.exe`) | Cross-Platform Iced 0.14 (`android2rust-iced`) |
| :---: | :---: |
| ![android2rust Win32 GUI](https://raw.githubusercontent.com/TitanHold/android2rust/main/docs/screenshots/android2rust-win32.png) | ![android2rust Iced GUI](https://raw.githubusercontent.com/TitanHold/android2rust/main/docs/screenshots/android2rust-iced.png) |
<!-- GUAP-ALPHA-END -->

---

## Core Design Goals

1. **Zero Heavy Runtimes:** No Electron, no WebView2/Chromium, no Node.js, and no JVM/Python runtime dependencies.
2. **Maximum Windows Admin, VM & Server RDP Safety:** Ships **`android2rust-win32`** on native **WinSafe `0.0.29`** Win32 Common Controls — requiring zero GPU/OpenGL hardware acceleration when run elevated or over Windows Server RDP.
3. **Full Cross-Platform Parity:** Ships **`android2rust-iced`** on **Iced `0.14`** (`wgpu` + `tiny-skia` CPU fallback) across **Windows and Linux** (`android2rust gui --iced`).
4. **Pure-Rust Offline Forensics:** Inspect `.apk` archives (`AndroidManifest.xml` AXML security flags & permissions, DEX bytecode, native `.so` ABIs, v1 + `APK Sig Block 42` v2/v3/v3.1 signatures, Janus & Zip-Slip checks), Android `.ab` backups (plain or PBKDF2/AES-256-CBC decrypted + TAR entries), Android 12+ `ABX\0`, `adb bugreport` `.zip` dumps, SQLite 3 `.db` schemas/freelist/WAL companions (`-wal`/`-shm`/`-journal`), `shared_prefs` XML keys, and `getprop`/`logcat` dumps with dual SHA-256 + SHA-512 chain-of-custody digests, case provenance (`--case-id`, `--evidence-id`, `--examiner`), and chronological CSV/JSONL timelines — without needing `adb`, `aapt2`, or `sqlite3` installed.
5. **Safety by Default:** Non-destructive Dry-Run pre-flight previews and explicit confirmation guards across GUI, CLI (`--yes`), and MCP (`confirm_destructive: true`) for `fastboot flash`, `fastboot erase`, `fastboot format`, `fastboot flashing unlock/lock`, `adb uninstall`, `adb restore`, `adb sideload`, and dangerous shell commands.

---

## Quick Start

```powershell
# Launch the default GUI (android2rust-win32 on Windows; android2rust-iced on Linux)
android2rust

# Launch the cross-platform Iced UI explicitly on Windows
android2rust gui --iced

# Perform pure-Rust offline forensic inspection on an APK, .ab backup, or SQLite DB
android2rust inspect "C:\Evidence\backup.ab" --report "C:\Evidence\backup_audit.html"

# Run a safe Dry-Run pre-flight simulation
android2rust dry-run --preset fastboot-flash-image --source boot.img --target boot

# Parse an existing adb/fastboot command or .a2r recipe into structured JSON
android2rust parse 'adb -s R58M123 install -r -g app.apk' --json

# Decode an Android / ADB / Fastboot status or exit code
android2rust decode INSTALL_FAILED_VERSION_DOWNGRADE

# Start the stdio MCP server (13 structured tools)
android2rust mcp
```

---

## Wiki Directory

- **[Workspace Architecture](Architecture)** — 8-crate dependency graph (`android2rust-wpd` + `guap-kit`), `AndroidJob` schema, quoting engine, pure-Rust forensic parsers, streaming runner, and persistence store.
- **[Dual-GUI Guide (Win32 & Iced)](Dual-GUI-Guide)** — Launcher behavior, ComCtl v6 manifest/resources, `run_ui_thread` live stream, batch queue, and Iced/WinSafe parity.
- **[GUI Framework Decision & Comparison](GUI-Framework-Decision-and-Comparison)** — Why `android2rust` pairs native WinSafe Win32 with Iced `0.14` (`wgpu` + `tiny-skia`).
- **[ADB, Fastboot & Forensic Presets](ADB-Fastboot-and-Forensic-Presets)** — Complete operation matrix and all 8 built-in presets.
- **[WPD/MTP Mobile File Search](WPD-MTP-Mobile-File-Search)** — Windows Portable Devices (`android2rust-wpd`) device enumeration, offline directory fixtures, file search, copy-out, and policy-gated deletion (`--mtp`, `mtp`, `mobile-search`).
- **[Validation Rules & Status Codes](Validation-Rules-and-Status-Codes)** — All validation diagnostics and Android/ADB/Fastboot status code decoders.
- **[Reports, .a2r & Script Exports](Reports-and-Forensic-Exports)** — Offline HTML/JSON/Markdown audit bundles, `.a2r` recipe codec, `.bat`, `.ps1`, `.sh`, and `schtasks`.
- **[CLI Reference](CLI-Reference)** — Global flags, two-stage Ctrl+C handler, and all 14 subcommands.
- **[MCP Server Guide](MCP-Server-Guide)** — JSON-RPC 2.0 `stdio` setup (`mcp.json`, Smithery), `ReadOnlyOnly` (`-32003`) / `--dry-run-only` / `--allow-mutating` policy gates, policy-first schema validation (`-32003` before `-32602`), `guap/rollback` compensating restore, and all 13 MCP tools (`9` read-only + `4` mutating).
- **[Building, Testing & CI/CD](Building-Testing-and-CI-CD)** — Rust `1.92+`, Windows/Linux builds, tests, GitHub Actions, CodeQL, `cargo-deny`, Policy G10 releases, and WinGet/Homebrew packaging.
- **[Security & Stability Considerations](Security-and-Stability)** — Destructive guards, hostile-evidence parser hardening, dual SHA-256 + SHA-512 digests, batch/CSV escaping, and RDP/VM stability.
