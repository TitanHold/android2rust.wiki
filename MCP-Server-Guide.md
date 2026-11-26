# MCP Server Guide (`android2rust-mcp`)

`android2rust` implements a **Model Context Protocol (MCP)** JSON-RPC 2.0 `stdio` server (protocol version `2024-11-05`), available either via `android2rust mcp` or the standalone `android2rust-mcp` binary.

## Client Configuration (`mcp.json`)

```json
{
  "mcpServers": {
    "android2rust": {
      "command": "android2rust",
      "args": ["mcp"],
      "env": {
        "RUST_LOG": "warn"
      }
    }
  }
}
```

See also [smithery.yaml](https://github.com/adpaolucci/android2rust/blob/main/smithery.yaml) for Cargo build metadata and tool declarations. `RUST_LOG` is checked first at startup (`EnvFilter::try_from_default_env()`), and all server diagnostics write strictly to `stderr` so `stdout` carries clean JSON-RPC 2.0 lines only.

## Supported JSON-RPC Lifecycle Methods
- `initialize` — Returns `protocolVersion: "2024-11-05"`, `capabilities.tools`, and `serverInfo` (`android2rust-mcp`).
- `ping` — Empty `{}` heartbeat response.
- `notifications/initialized`, `notifications/cancelled` — Notification acknowledgments (no response frame).
- `tools/list` — Returns schemas for all 13 tools.
- `tools/call` — Executes the requested tool with structured JSON responses and `isError` flags.

## MCP Tools (13 Total)

| Tool Name | Arguments | Purpose |
| :--- | :--- | :--- |
| `android2rust_environment` | `{}` | Probe host OS, `adb`/`fastboot` paths, versions, and config directory. |
| `android2rust_presets` | `{}` | List all 8 built-in ADB, Fastboot, and Forensic presets. |
| `android2rust_build_command` | `job`, `op`, `preset`, `source`, `target`, `serial`, `slot`, `dry_run`, `include_scripts`, `task_name`, `cadence`, `start_time` | Build validated command lines, validation diagnostics, and optional `.a2r` / `.bat` / `.ps1` / `.sh` / `schtasks` outputs. |
| `android2rust_parse_command` | `command` or `recipe_path` | Parse raw `adb`/`fastboot` CLI strings or `.a2r` files into `AndroidJob` + findings. |
| `android2rust_decode_status` | `code` *(required)* | Decode numeric exit codes or Android/ADB/Fastboot tokens (e.g. `INSTALL_FAILED_VERSION_DOWNGRADE`, `DEVICE_UNAUTHORIZED`, `FASTBOOT_LOCKED`). |
| `android2rust_profiles` | `action` (`list` \| `get` \| `save` \| `delete`), `name`, `description`, `job`, `store_dir` | Persistent CRUD over saved workflow profiles. |
| `android2rust_inspect_artifact` | `path` *(required)*, `max_entries`, `ab_password`, `case_id`, `evidence_id`, `examiner` | Pure-Rust offline inspection of `.apk`, `.ab` (optionally decrypted), Android 12+ `ABX\0`, `bugreport` ZIP, SQLite `.db`, XML, directories, or text dumps with dual SHA-256 + SHA-512 and extracted timelines. |
| `android2rust_dry_run` | `job`, `op`, `command`, `source`, `target`, `serial`, `slot`, `preset`, `ab_password`, `case_id`, `evidence_id`, `examiner` | Safe non-destructive pre-flight validation + local artifact verification. |
| `android2rust_run` | `job`, `op`, `command`, `source`, `target`, `serial`, `slot`, `preset`, `ab_password`, `case_id`, `evidence_id`, `examiner`, `confirm_destructive` | Execute live ADB, Fastboot, or forensic jobs. **Strictly refuses** destructive jobs unless `confirm_destructive: true`. |
| `android2rust_report` | `output` *(required)*, `format`, `timeline_output`, `log_path`, `ab_password`, `case_id`, `evidence_id`, `examiner`, `job`, `source`, `target` | Generate validated air-gapped `html`, `json`, `markdown`, `timeline-csv`, `timeline-jsonl`, or `all` audit reports (returns `log_sha256`, `log_sha512`, `files_written`, and optional `timeline_written`). |
| `android2rust_wpd_devices` | `fixture` (optional) | Enumerate connected Windows Portable Devices (WPD/MTP) and storages or offline JSON fixture (`readOnlyHint: true`). |
| `android2rust_mobile_file_search` | `pattern` / filters / `fixture` | Search files across connected WPD/MTP devices or directory fixtures via `guap-table` queries (`readOnlyHint: true`). |
| `android2rust_wpd_delete` | `device_id`, `object_id`, `confirm_destructive` | Policy-gated mutating WPD/MTP object deletion; **refused** unless `allow_mutating` + `confirm_destructive` gates are satisfied. |

## Safety Refusal Gate Example

Calling `android2rust_run` on a destructive operation (e.g. `op: "fastboot-flash"` or `preset: "fastboot-flash-image"`) without `confirm_destructive: true` fails fast at the MCP boundary:

```text
SAFETY REFUSAL: Job includes destructive operation(s) (fastboot flash boot). Re-run with android2rust_dry_run first or set confirm_destructive=true.
```
