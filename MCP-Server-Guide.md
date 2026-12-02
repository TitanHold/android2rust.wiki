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
- `initialize` — Returns `protocolVersion: "2024-11-05"`, `capabilities` (`tools: {}`, `experimental: { "guapRollback": true }`), and `serverInfo` (`android2rust-mcp`). Exact tool count remains `13` (`9` read-only + `4` mutating).
- `ping` — Empty `{}` heartbeat response.
- `notifications/initialized`, `notifications/cancelled` — Notification acknowledgments (no response frame).
- `tools/list` — Returns schemas for all 13 tools (`10` legacy + `3` WPD registry tools; `9` read-only + `4` mutating).
- `tools/call` — Enforces `-32003` policy gates (`ReadOnlyOnly` default / `DryRunOnly` / `AllowMutating`, including `enforce_conditional_wpd_policy` for `android2rust_mobile_file_search` `copy_out_dir`/`export_path`) **before** `guap_mcp::validate_against_schema` (`-32602`), then executes the tool with structured JSON responses and `isError` flags.
- `guap/rollback` — Executes or dry-runs compensating restores from `RollbackSnapshot` payloads under the active `PolicyMode` (`ReadOnlyOnly` -> `-32003`, `DryRunOnly` requires `dry_run: true`, `AllowMutating` requires `confirm_destructive: true` unless `dry_run: true`).

## Schema Parity & Validation
- `android2rust_build_command` accepts `command` and `days` in its `inputSchema`.
- `android2rust_decode_status` accepts `code` as `["string", "integer"]`.
- `android2rust_report` accepts `command` alongside `log_path`, `job`, `op`, `preset`, `source`, `target`, `serial`, and `slot`.
- Legacy tool schemas dynamically expose `dry_run` (and `confirm_destructive` on mutating tools) via `ensure_legacy_schema_properties`.

## MCP Tools (13 Total: 9 Read-Only + 4 Mutating)

| Tool Name | Mode | Arguments | Purpose |
| :--- | :---: | :--- | :--- |
| `android2rust_environment` | Read-Only | `{}` | Probe host OS, `adb`/`fastboot` paths, versions, and config directory. |
| `android2rust_presets` | Read-Only | `{}` | List all 8 built-in ADB, Fastboot, and Forensic presets. |
| `android2rust_build_command` | Read-Only | `job`, `op`, `command`, `preset`, `source`, `target`, `serial`, `slot`, `dry_run`, `include_scripts`, `task_name`, `cadence`, `days`, `start_time` | Build validated command lines, validation diagnostics, and optional `.a2r` / `.bat` / `.ps1` / `.sh` / `schtasks` outputs. |
| `android2rust_parse_command` | Read-Only | `command` or `recipe_path` | Parse raw `adb`/`fastboot` CLI strings or `.a2r` files into `AndroidJob` + findings. |
| `android2rust_decode_status` | Read-Only | `code` *(required)* | Decode numeric exit codes or Android/ADB/Fastboot tokens (e.g. `INSTALL_FAILED_VERSION_DOWNGRADE`, `DEVICE_UNAUTHORIZED`, `FASTBOOT_LOCKED`). |
| `android2rust_inspect_artifact` | Read-Only | `path` *(required)*, `max_entries`, `ab_password`, `case_id`, `evidence_id`, `examiner` | Pure-Rust offline inspection of `.apk`, `.ab` (optionally decrypted), Android 12+ `ABX\0`, `bugreport` ZIP, SQLite `.db`, XML, directories, or text dumps with dual SHA-256 + SHA-512 and extracted timelines. |
| `android2rust_dry_run` | Read-Only | `job`, `op`, `command`, `source`, `target`, `serial`, `slot`, `preset`, `ab_password`, `case_id`, `evidence_id`, `examiner` | Safe non-destructive pre-flight validation + local artifact verification. |
| `android2rust_wpd_devices` | Read-Only | `fixture` (optional) | Enumerate connected Windows Portable Devices (WPD/MTP) and storages or offline JSON fixture (`readOnlyHint: true`). |
| `android2rust_mobile_file_search` | Read-Only *(copy/export gated)* | `pattern` / filters / `fixture`, `copy_out_dir`, `export_path`, `dry_run`, `confirm_destructive` | Search files across connected WPD/MTP devices or directory fixtures via `guap-table` queries (`copy_out_dir`/`export_path` writes require `--allow-mutating` + `confirm_destructive: true` and emit `RollbackSnapshot`, else `-32003`). |
| `android2rust_profiles` | **`[MUT]`** | `action` (`list` \| `get` \| `save` \| `delete`), `name`, `description`, `job`, `store_dir`, `dry_run`, `confirm_destructive` | Persistent CRUD over saved workflow profiles (`list`/`get` read-only; `save`/`delete` gated by `-32003` under `ReadOnlyOnly` and require `--allow-mutating` + `confirm_destructive: true`; emits `RollbackSnapshot`). |
| `android2rust_run` | **`[MUT]`** | `job`, `op`, `command`, `source`, `target`, `serial`, `slot`, `preset`, `ab_password`, `case_id`, `evidence_id`, `examiner`, `dry_run`, `confirm_destructive` | Execute live ADB, Fastboot, or forensic jobs (`-32003` under `ReadOnlyOnly`; requires `--allow-mutating` + `confirm_destructive: true`; emits `RollbackSnapshot::non_restorable`). |
| `android2rust_report` | **`[MUT]`** | `output` *(required)*, `format`, `timeline_output`, `log_path`, `ab_password`, `case_id`, `evidence_id`, `examiner`, `job`, `op`, `command`, `preset`, `source`, `target`, `serial`, `slot`, `dry_run`, `confirm_destructive` | Generate validated air-gapped `html`, `json`, `markdown`, `timeline-csv`, `timeline-jsonl`, or `all` audit reports on disk (`-32003` under `ReadOnlyOnly`; requires `--allow-mutating` + `confirm_destructive: true`; returns `log_sha256`, `log_sha512`, `files_written`, optional `timeline_written`, and `RollbackSnapshot`). |
| `android2rust_wpd_delete` | **`[MUT]`** | `device_id`, `object_id`, `dry_run`, `confirm_destructive` | Policy-gated mutating WPD/MTP object deletion (`-32003` under `ReadOnlyOnly`; requires `--allow-mutating` + `confirm_destructive: true`; emits `RollbackSnapshot::non_restorable`). |

## Compensating Rollback (`guap/rollback` & `RollbackSnapshot`)

| Tool | `RollbackSnapshot` Behavior | Compensating Restore (`guap/rollback`) |
| :--- | :--- | :--- |
| **`android2rust_profiles`** (`save`/`delete`) | Captures prior profile, `profiles_file_existed`, and `store_dir_existed` | Restores overwritten/deleted profile or removes newly created profile and empty store files/dirs |
| **`android2rust_report`** | Captures prior bytes (up to `4 MiB`) across single/`all` outputs + `timeline_output` and `missing_dirs` | Restores pre-existing files or deletes newly created files and missing parent dirs |
| **`android2rust_mobile_file_search`** (`copy_out_dir` / `export_path`) | Tracks copied files, exported file, and `custody_sidecar` (up to `4 MiB` prior-byte backup when `overwrite: true`) | Restores pre-existing files or removes copied/exported files, sidecar, and empty created dirs |
| **`android2rust_run`** | Emits explicit **`RollbackSnapshot::non_restorable`** (`restorable: false`) | Rejected by `guap/rollback` with `-32602` |
| **`android2rust_wpd_delete`** | Emits explicit **`RollbackSnapshot::non_restorable`** (`restorable: false`) | Rejected by `guap/rollback` with `-32602` |

## Safety Refusal Gate Example

Calling any mutating tool under default `ReadOnlyOnly` mode, or calling `android2rust_run` under `--allow-mutating` without `confirm_destructive: true`, fails closed at the MCP boundary with JSON-RPC error `-32003`:

```text
SAFETY REFUSAL (-32003): Mutating tool blocked under ReadOnlyOnly policy (start with --allow-mutating and pass confirm_destructive=true, or use --dry-run-only / android2rust_dry_run for a preview).
```
