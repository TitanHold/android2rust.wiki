# MCP Server Guide (`android2rust-mcp`)

Add `mcp.json` to your MCP client (`command: "android2rust"`, `args: ["mcp"]`, or `android2rust-mcp` directly) to expose **10 JSON-RPC 2.0 (`2024-11-05`) tools**:

1. `android2rust_environment` — Probe `adb` / `fastboot` availability and SDK paths.
2. `android2rust_presets` — List all 8 built-in presets.
3. `android2rust_build_command` — Build validated commands plus `.a2r`, `.bat`, `.ps1`, `.sh`, and `schtasks`.
4. `android2rust_parse_command` — Parse raw CLI commands or `.a2r` recipes into structured JSON.
5. `android2rust_decode_status` — Decode exit codes and Android/ADB/Fastboot status tokens.
6. `android2rust_profiles` — Saved profile CRUD (`list`, `get`, `save`, `delete`).
7. `android2rust_inspect_artifact` — Pure-Rust offline inspection of `.apk`, `.ab`, `.db`, XML, directories, or logs.
8. `android2rust_dry_run` — Safe non-destructive pre-flight simulation.
9. `android2rust_run` — Execute job; strictly refuses destructive operations (`flash`, `erase`, `format`, `unlock`, `uninstall`, `restore`, `sideload`) unless `confirm_destructive: true` is passed.
10. `android2rust_report` — Write offline HTML, JSON, or Markdown audit reports.
