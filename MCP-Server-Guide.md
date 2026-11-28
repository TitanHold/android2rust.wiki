# MCP Server Guide (`android2rust-mcp`)

`android2rust` implements a policy-gated **Model Context Protocol (MCP)** JSON-RPC 2.0 `stdio` server (protocol version `2024-11-05`), available either via `android2rust mcp` or the standalone `android2rust-mcp` binary. It exposes **13 structured tools (`9` read-only + `4` mutating)** enforced via `guap-mcp` `PolicyMode`.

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

Launch with policy flags:
```bash
android2rust mcp --tools
android2rust mcp                       # Default: ReadOnlyOnly (-32003 on mutating tools/writes)
android2rust mcp --dry-run-only        # Permit dry_run=true previews; deny live mutations (-32003)
android2rust mcp --allow-mutating      # Permit mutating tools when confirm_destructive=true
```

See also [smithery.yaml](https://github.com/adpaolucci/android2rust/blob/main/smithery.yaml) for Cargo build metadata and tool declarations. `RUST_LOG` is checked first at startup (`EnvFilter::try_from_default_env()`), and all server diagnostics write strictly to `stderr` so `stdout` carries clean JSON-RPC 2.0 lines only.

## Policy Modes & `-32003` Safety Gating

- **`ReadOnlyOnly` (Default):** All **9 read-only tools** execute freely. Mutating tools (`android2rust_profiles` `save`/`delete`, `android2rust_run`, `android2rust_report`, `android2rust_wpd_delete`) and disk-writing flags on `android2rust_mobile_file_search` (`copy_out_dir`/`export_path`) fail closed with **JSON-RPC error `-32003` (`SAFETY REFUSAL`)**.
- **`--dry-run-only` (`DryRunOnly`):** Permits `dry_run: true` previews of mutating tools while denying all live mutations (`-32003`); takes fail-safer precedence over `--allow-mutating`.
- **`--allow-mutating` (`AllowMutating`):** Permits mutating tools and disk writes only when `confirm_destructive: true` is passed explicitly; unconfirmed calls fail closed with `-32003`.

## Supported JSON-RPC Lifecycle Methods
- `initialize` — Returns `protocolVersion: "2024-11-05"`, `capabilities.tools`, and `serverInfo` (`android2rust-mcp`).
- `ping` — Empty `{}` heartbeat response.
- `notifications/initialized`, `notifications/cancelled` — Notification acknowledgments (no response frame).
- `tools/list` — Returns schemas for all 13 tools (`9` read-only + `4` mutating).
- `tools/call` — Executes the requested tool with structured JSON responses and `isError` flags, or JSON-RPC `-32003` on policy refusal.

## MCP Tools (13 Total: 9 Read-Only + 4 Mutating)

| Tool Name | Mode | Arguments | Purpose |
| :--- | :---: | :--- | :--- |
| `android2rust_environment` | Read-Only | `{}` | Probe host OS, `adb`/`fastboot` paths, versions, and config directory. |
| `android2rust_presets` | Read-Only | `{}` | List all 8 built-in ADB, Fastboot, and Forensic presets. |
| `android2rust_build_command` | Read-Only | `job`, `op`, `preset`, `source`, `target`, `serial`, `slot`, `dry_run`, `include_scripts`, `task_name`, `cadence`, `start_time` | Build validated command lines, validation diagnostics, and optional `.a2r` / `.bat` / `.ps1` / `.sh` / `schtasks` outputs. |
| `android2rust_parse_command` | Read-Only | `command` or `recipe_path` | Parse raw `adb`/`fastboot` CLI strings or `.a2r` files into `AndroidJob` + findings. |
| `android2rust_decode_status` | Read-Only | `code` *(required)* | Decode numeric exit codes or Android/ADB/Fastboot tokens (e.g. `INSTALL_FAILED_VERSION_DOWNGRADE`, `DEVICE_UNAUTHORIZED`, `FASTBOOT_LOCKED`). |
| `android2rust_inspect_artifact` | Read-Only | `path` *(required)*, `max_entries`, `ab_password`, `case_id`, `evidence_id`, `examiner` | Pure-Rust offline inspection of `.apk`, `.ab` (optionally decrypted), Android 12+ `ABX\0`, `bugreport` ZIP, SQLite `.db`, XML, directories, or text dumps with dual SHA-256 + SHA-512 and extracted timelines. |
| `android2rust_dry_run` | Read-Only | `job`, `op`, `command`, `source`, `target`, `serial`, `slot`, `preset`, `ab_password`, `case_id`, `evidence_id`, `examiner` | Safe non-destructive pre-flight validation + local artifact verification. |
| `android2rust_wpd_devices` | Read-Only | `fixture` (optional) | Enumerate connected Windows Portable Devices (WPD/MTP) and storages or offline JSON fixture (`readOnlyHint: true`). |
| `android2rust_mobile_file_search` | Read-Only *(copy/export gated)* | `pattern` / filters / `fixture`, `copy_out_dir`, `export_path`, `dry_run`, `confirm_destructive` | Search files across connected WPD/MTP devices or directory fixtures via `guap-table` queries (`copy_out_dir`/`export_path` writes require `--allow-mutating` + `confirm_destructive: true`, else `-32003`). |
| `android2rust_profiles` | **`[MUT]`** | `action` (`list` \| `get` \| `save` \| `delete`), `name`, `description`, `job`, `store_dir`, `dry_run`, `confirm_destructive` | Persistent CRUD over saved workflow profiles (`list`/`get` read-only; `save`/`delete` gated by `-32003` under `ReadOnlyOnly` and require `--allow-mutating` + `confirm_destructive: true`). |
| `android2rust_run` | **`[MUT]`** | `job`, `op`, `command`, `source`, `target`, `serial`, `slot`, `preset`, `ab_password`, `case_id`, `evidence_id`, `examiner`, `dry_run`, `confirm_destructive` | Execute live ADB, Fastboot, or forensic jobs (`-32003` under `ReadOnlyOnly`; requires `--allow-mutating` + `confirm_destructive: true`). |
| `android2rust_report` | **`[MUT]`** | `output` *(required)*, `format`, `timeline_output`, `log_path`, `ab_password`, `case_id`, `evidence_id`, `examiner`, `job`, `source`, `target`, `dry_run`, `confirm_destructive` | Generate validated air-gapped `html`, `json`, `markdown`, `timeline-csv`, `timeline-jsonl`, or `all` audit reports on disk (`-32003` under `ReadOnlyOnly`; requires `--allow-mutating` + `confirm_destructive: true`). |
| `android2rust_wpd_delete` | **`[MUT]`** | `device_id`, `object_id`, `dry_run`, `confirm_destructive` | Policy-gated mutating WPD/MTP object deletion (`-32003` under `ReadOnlyOnly`; requires `--allow-mutating` + `confirm_destructive: true`). |

## Safety Refusal Gate Example

Calling any mutating tool under default `ReadOnlyOnly` mode, or calling `android2rust_run` under `--allow-mutating` without `confirm_destructive: true`, fails closed at the MCP boundary with JSON-RPC error `-32003`:

```text
SAFETY REFUSAL (-32003): Mutating tool blocked under ReadOnlyOnly policy (start with --allow-mutating and pass confirm_destructive=true, or use --dry-run-only / android2rust_dry_run for a preview).
```
