# CLI Reference (`android2rust`)

Invoking `android2rust` with no subcommand launches `android2rust-win32.exe` on Windows and `android2rust-iced` on Linux/macOS.

## Subcommands (12 Total)

1. `android2rust presets [--json]` — List all 8 built-in presets.
2. `android2rust env [--json]` — Detect host OS, `adb` & `fastboot` paths/versions, and config directory.
3. `android2rust build` — Validate & print command line (`--export-recipe`, `--export-bat`, `--export-ps1`, `--export-sh`, `--export-schtasks`, `--json`).
4. `android2rust parse <input> [--recipe] [--json]` — Parse raw `adb`/`fastboot` commands or `.a2r` files into `AndroidJob`.
5. `android2rust decode <code> [--json]` — Decode exit codes and Android/ADB/Fastboot error strings.
6. `android2rust inspect <path> [--report <file>] [--format html|json|markdown|all] [--json]` — Pure-Rust offline forensic inspection of `.apk`, `.ab`, `.db`, XML, directories, or logs.
7. `android2rust dry-run` — Non-destructive pre-flight simulation and optional local artifact verification.
8. `android2rust run [--yes]` — Live execution with mandatory `--yes` guard for destructive operations.
9. `android2rust profile <list|show|save|delete|import-recipe|export-recipe>` — Manage saved profiles in `%APPDATA%\android2rust\profiles.json`.
10. `android2rust report --log-file <path> --output <path> [--format html|json|markdown|all]` — Convert existing logs or binary artifacts into report bundles.
11. `android2rust mcp` — Start the JSON-RPC 2.0 `stdio` MCP server.
12. `android2rust gui [--iced] [--source <path>] [--target <path>] [--serial <serial>] [--recipe <file>] [--profile <name>]` — Launch the desktop GUI.
