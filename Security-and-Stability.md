# Security & Stability Considerations

## 1. Multi-Surface Destructive Operation Guards

Destructive Android operations are never executed silently across any surface:

| Surface | Guard Mechanism | Dry-Run Override |
| :--- | :--- | :--- |
| **`android2rust-win32`** | Native Win32 `MessageBox(YESNOCANCEL \| ICONWARNING)` on both **Run Job** and live **Run Queue** | Clicking **No** converts execution into a safe Dry-Run |
| **`android2rust-iced`** | Modal overlay `ActiveModal::ConfirmDestructive` on both **Run (!)** and live **Run Queue** | Clicking **Run Safe Dry-Run First** runs in Dry-Run mode |
| **`android2rust` CLI** | Refuses `android2rust run` without `-y` / `--yes` | `android2rust dry-run` |
| **`android2rust-mcp`** | Rejects `android2rust_run` with `isError: true` unless `confirm_destructive: true` | Call `android2rust_dry_run` |

### Operations Classified as Destructive (`AndroidJob::is_destructive`)
- **Fastboot**: `fastboot flash`, `fastboot erase`, `fastboot format`, `fastboot flashing unlock` (wipes userdata), `fastboot flashing lock` (wipes userdata), and any Fastboot invocation passing `-w`.
- **ADB Device State**: `adb uninstall` (unless `-k` keep-data is enabled), `adb restore`, and `adb sideload`.
- **ADB Shell**: Commands containing `rm -rf`, `rm -fr`, `rm -r `, `dd `, `pm clear`, `pm uninstall`, `cmd package uninstall`, `wipe`, `format `, or `flash_image`.
- **Boot-Critical Partition Warnings**: Flashing `bootloader`, `aboot`, `xbl`, `abl`, `radio`, `modem`, or `efs` additionally raises `CRITICAL_PARTITION_FLASH`.

## 2. Offline Forensic Memory & Process Safety
- **Zero Untrusted Subprocess Execution**: Inspecting `.apk`, `.ab`, SQLite `.db`, `shared_prefs` XML, directories, or text dumps executes **100% in safe Rust** without invoking Java (`abe.jar`), `aapt2`, or `sqlite3`.
- **Bounded Nesting & Truncation**:
  - Directory traversal uses `WalkDir::new(dir).follow_links(false)` to prevent symlink loops.
  - Archive/TAR/directory entry collection is bounded by `ForensicOptions::max_entries` (default `2000`, `>= 10` configurable in UI).
  - Recursive inspection of SQLite `.db` and `AndroidManifest.xml` entries inside `.ab` TAR streams is capped at `32 MiB` per nested entry.

## 3. Chain-of-Custody Integrity & Auditability
- **Artifact Digest**: `ForensicReport::sha256` computes the lowercase SHA-256 hash of inspected artifact files.
- **Execution Stream Digest**: `RunResult::log_sha256` hashes every streamed line of execution/inspection output and is embedded into HTML, JSON (`android2rust.audit.v1`), and Markdown reports.

## 4. Process Hygiene, Quoting & Atomic Persistence
- **Windows Quoting**: `quote_windows_arg` handles shell metacharacters, embedded quotes, and trailing backslashes (`C:\` -> `"C:\\"`) per Windows `CommandLineToArgvW` rules.
- **No Console Flash**: Windows child processes (`adb`, `fastboot`, `taskkill`) are spawned with `CREATE_NO_WINDOW` (`0x0800_0000`).
- **Two-Stage Cancellation**: CLI (`Ctrl+C`) and GUI **Stop** trigger `CancelToken`, terminating process trees (`taskkill /PID <pid> /T /F` on Windows; `kill -TERM` on Unix).
- **Atomic Config Writes**: `ProfileStore` writes `profiles.json` and `history.json` to unique per-process/nanosecond `.tmp` files before renaming into place.
- **Configurable Diagnostics**: Logging respects `RUST_LOG` first before falling back to `--log-level`.
