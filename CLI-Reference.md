# CLI Reference (`android2rust`)

Invoking `android2rust` with no arguments launches the platform-default GUI (`android2rust-win32.exe` on Windows; `android2rust-iced` on Linux/macOS).

## Global Flags & Signal Handling
- `-l, --log-level <LEVEL>`: `error`, `warn` *(default)*, `info`, `debug`, `trace`. Overridden by `RUST_LOG` when set.
- `--log-file <PATH>`: Append structured logs to a file.
- `--mtp`: Run WPD/MTP File Search directly when no subcommand is specified.
- `-h, --help` / `-V, --version`: Show command usage or crate version (`0.1.0`).
- **Two-Stage `Ctrl+C` Cancellation**: First `Ctrl+C` triggers `CancelToken` to terminate active child process trees cleanly; second `Ctrl+C` exits immediately with code `130`.

## Shared Job Builder Options (`build`, `dry-run`, `run`, `profile save`)
- `-s, --source <PATH>`: Local `.apk` / `.ab` / `.db` / `.img` / push file, or remote `adb pull` path.
- `-t, --target <TARGET>`: Destination path, Android package ID, Fastboot partition, `getprop`/`dumpsys` target, or `adb shell` command.
- `--serial <SERIAL>`: Target specific device (`-s <serial>`).
- `--op <SLUG>`: Typed operation slug (e.g. `devices`, `props`, `packages`, `install`, `uninstall`, `disable`, `enable`, `pull`, `push`, `backup`, `restore`, `bugreport`, `logcat`, `dumpsys`, `shell`, `sideload`, `reboot`, `fastboot-devices`, `fastboot-getvar`, `fastboot-flash`, `fastboot-boot`, `fastboot-erase`, `fastboot-format`, `fastboot-unlock`, `fastboot-lock`, `fastboot-reboot`, `inspect`).
- `--preset <ID_OR_NAME>`: Load one of the 8 built-in presets before applying flag overrides.
- `--profile <NAME>` / `--recipe <FILE>`: Load a saved profile or `.a2r` recipe file.
- `--slot <SLOT>`: Fastboot A/B slot (`a`, `b`, `all`).
- `--dry-run`: Force Dry-Run pre-flight mode.

## Subcommands (14 Total)

1. **`presets [--json]`** — List all 8 built-in ADB, Fastboot, and Forensic presets.
2. **`env [--json]`** — Probe host OS, `adb` & `fastboot` binary paths (`PATH`, `ANDROID_HOME`, `ANDROID_SDK_ROOT`, SDK defaults), versions, and config directory.
3. **`build`** — Validate configuration and print the normalized command, plus optional exports: `--export-recipe`, `--export-bat`, `--export-ps1`, `--export-sh`, `--export-schtasks`, `--task-name`, `--json`.
4. **`parse <INPUT> [--recipe] [--json]`** — Parse a raw `adb`/`fastboot`/`inspect` command string (or `.a2r` file with `--recipe`) into a normalized command, validation findings, and JSON `AndroidJob`.
5. **`decode <CODE> [--json]`** — Decode numeric exit codes (`0`, `1`, `127`, `255`, `-1`) and Android/ADB/Fastboot error tokens (`DEVICE_UNAUTHORIZED`, `INSTALL_FAILED_*`, `FASTBOOT_LOCKED`, `FASTBOOT_PARTITION_NOT_FOUND`, etc.).
6. **`inspect <PATH> [--report <OUT>] [--format html|json|markdown|timeline-csv|timeline-jsonl|all] [--timeline <FILE>] [--password <PASS>] [--case-id <ID>] [--evidence-id <ID>] [--examiner <NAME>] [--json]`** — Pure-Rust single-pass offline forensic inspection of `.apk`, `.ab` (optionally decrypted with `--password` or `ANDROID2RUST_AB_PASSWORD`), Android 12+ `ABX\0`, `adb bugreport` `.zip`, SQLite `.db`, XML / AXML, directories, or log dumps (displays warnings, timeline count, case provenance, and dual SHA-256 + SHA-512 hashes).
7. **`dry-run [--report <OUT>] [--report-format ...] [--timeline <FILE>] [--password <PASS>] [--case-id <ID>] [--evidence-id <ID>] [--examiner <NAME>] [--json]`** — Safe non-destructive pre-flight validation and local artifact pre-verification (merges provenance overrides cleanly on top of imported recipes/profiles).
8. **`run [-y|--yes] [--report <OUT>] [--report-format ...] [--timeline <FILE>] [--password <PASS>] [--case-id <ID>] [--evidence-id <ID>] [--examiner <NAME>] [--json]`** — Execute a job with live streaming telemetry, stderr/status auto-decoding, persistent run history, and mandatory `--yes` confirmation for destructive operations.
9. **`profile <ACTION>`** — Manage `%APPDATA%\android2rust\profiles.json`: `list [--json]`, `show <NAME> [--json]`, `save <NAME> [--description ...]`, `delete <NAME>`, `import-recipe <NAME> <FILE>`, `export-recipe <NAME> <OUT>`.
10. **`report --log-file <PATH> --output <OUT> [--format html|json|markdown|timeline-csv|timeline-jsonl|all] [--timeline <FILE>] [--password <PASS>] [--case-id <ID>] [--evidence-id <ID>] [--examiner <NAME>]`** — Convert existing ADB/Fastboot logs or binary Android artifacts into air-gapped audit bundles and chronological timelines.
11. **`mcp`** — Start the JSON-RPC 2.0 `stdio` MCP server (`android2rust-mcp`, 13 tools, `ReadOnlyOnly` default, policy-first schema validation, `capabilities.experimental.guapRollback = true`).
12. **`mtp <devices|search>`** — Search or enumerate Windows Portable Devices (WPD/MTP) and copy out matched files.
13. **`mobile-search`** — Search files across WPD/MTP devices or an offline directory fixture (alias for `mtp search`).
14. **`gui [--iced] [--source <PATH>] [--target <TARGET>] [--serial <SERIAL>] [--recipe <FILE>] [--profile <NAME>]`** — Launch the desktop GUI (`--iced` forces the Iced interface on Windows).

## Examples

```powershell
# Parse pm disable-user with explicit --user ID
android2rust parse "adb shell pm disable-user --user 10 com.example.bloat" --json

# Offline inspection of an encrypted .ab backup with case provenance, HTML+JSON+MD bundle, and CSV timeline
android2rust inspect "C:\Evidence\backup.ab" --password "backup_pass" --case-id "IR-2026-09" --evidence-id "PIXEL-01" --examiner "A. Examiner" --report "C:\Evidence\audit_bundle" --format all --timeline "C:\Evidence\timeline.csv"

# Inspect an Android 12+ ABX file or bugreport ZIP and emit a JSONL timeline
android2rust inspect "C:\Evidence\bugreport.zip" --timeline "C:\Evidence\events.jsonl" --json

# Dry-run before flashing a partition on slot b
android2rust dry-run --op fastboot-flash --slot b --source boot.img --target init_boot
```
