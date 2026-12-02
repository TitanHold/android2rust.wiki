# Security & Stability Considerations

## 1. Multi-Surface Destructive Operation Guards

Destructive Android operations are never executed silently across any surface:

| Surface | Guard Mechanism | Dry-Run Override |
| :--- | :--- | :--- |
| **`android2rust-win32`** | Native Win32 `MessageBox(YESNOCANCEL \| ICONWARNING)` on both **Run Job** and live **Run Queue** | Clicking **No** converts execution into a safe Dry-Run |
| **`android2rust-iced`** | Modal overlay `ActiveModal::ConfirmDestructive` on both **Run (!)** and live **Run Queue** | Clicking **Run Safe Dry-Run First** runs in Dry-Run mode |
| **`android2rust` CLI** | Refuses `android2rust run` without `-y` / `--yes` | `android2rust dry-run` |
| **`android2rust-mcp`** | Enforces `-32003` `SAFETY REFUSAL` (`ReadOnlyOnly` default / `--dry-run-only` / `--allow-mutating` + `confirm_destructive: true` on `profiles` `save`/`delete`, `run`, `report`, `wpd_delete`, and `mobile_file_search` disk writes) **before** `-32602` JSON Schema validation; `guap/rollback` enforces the same policy matrix, while `android2rust_run` and `android2rust_wpd_delete` emit `RollbackSnapshot::non_restorable` | Start with `--dry-run-only`, call `android2rust_dry_run`, or pass `dry_run: true` |

### Operations Classified as Destructive (`AndroidJob::is_destructive`)
- **Fastboot**: `fastboot flash`, `fastboot erase`, `fastboot format`, `fastboot flashing unlock` (wipes userdata), `fastboot flashing lock` (wipes userdata), and any Fastboot invocation passing `-w`.
- **ADB Device State**: `adb uninstall` (unless `-k` keep-data is enabled), `adb restore`, and `adb sideload`.
- **ADB Shell**: Commands containing `rm -rf`, `rm -fr`, `rm -r `, `dd `, `pm clear`, `pm uninstall`, `cmd package uninstall`, `wipe`, `format `, or `flash_image`.
- **Boot-Critical Partition Warnings**: Flashing `bootloader`, `aboot`, `xbl`, `abl`, `radio`, `modem`, or `efs` raises `CRITICAL_PARTITION_FLASH`; erasing or formatting them raises `CRITICAL_PARTITION_ERASE`.
- **Safe Boundary Checks Across Parsers & Runners**:
  - `scan_sqlite_schema_tables`, `parse_logcat_timestamp`, and `bugreport::normalize_space_ts_to_iso` enforce UTF-8 char boundaries (`floor_char_boundary` / `ceil_char_boundary` and ASCII-byte verification) so binary bytes or multi-byte sequences never trigger slice panics.
  - `parse_log_file_with_options` sniffs only 64 header bytes first, handles UTF-16LE/BE BOM Windows logs (up to `64 MiB`), routes non-UTF-8/binary inputs directly to `InspectArtifact` (using the streaming `256 MiB` cap), and streams text logs line-by-line via `BufReader` (`1 MiB` single-line bound, `200,000` max retained lines/actions, `10,000` errors). Live `runner::execute_job_internal` enforces matching `1 MiB` line-stream caps and `200,000`/`10,000` in-memory limits while still hashing 100% of bytes.

## 2. Offline Forensic Memory, Parser & Hostile-Evidence Safety

Commercial mobile forensics tools have historically suffered from memory-corruption bugs and weak archive validation when ingesting untrusted device files (highlighted publicly by Signal's April 2021 analysis). `android2rust` mitigates those failure modes structurally:

- **Compile-Time `#![forbid(unsafe_code)]`**: Every workspace crate that parses untrusted bytes, spawns device tools, renders reports, serves MCP requests, or drives the CLI/Iced UI (`android2rust-core`, `android2rust-runner`, `android2rust-report`, `android2rust-mcp`, `android2rust-cli`, and `android2rust-iced`) compiles under `#![forbid(unsafe_code)]`. Raw pointer/FFI calls live solely in `android2rust-win32` (`SendMessage`).
- **Zero Untrusted Subprocess Execution**: Inspecting `.apk`, `.ab`, SQLite `.db`, `shared_prefs` XML, directories, or text dumps executes **100% in safe Rust** without invoking Java (`abe.jar`), `aapt2`, or `sqlite3`.
- **Streaming Chain-of-Custody & Memory Caps**:
  - `read_artifact_streaming` hashes the **entire file** via `64 KiB` chunks for dual `ForensicReport::sha256` + `ForensicReport::sha512` while capping the in-memory structural inspection buffer at `MAX_ARTIFACT_READ_BYTES` (`256 MiB`) and adding an explicit warning when a larger artifact is truncated.
  - `parse_log_file_with_options` sniffs only 64 header bytes first, routes non-UTF-8/binary inputs directly to `InspectArtifact` (using the streaming `256 MiB` cap), and streams text logs line-by-line via `BufReader` (1 MiB single-line bound, `200,000` max retained in-memory lines).
  - Directory traversal uses `WalkDir::new(dir).follow_links(false)` to prevent symlink loops.
  - Archive/TAR/directory entry collection is bounded by `ForensicOptions::max_entries` (default `2000`, `>= 10` configurable in UI).
  - Recursive inspection of SQLite `.db` and `AndroidManifest.xml` entries inside `.ab` TAR streams is capped at `32 MiB` per nested entry.
  - `adb bugreport` main text inspection (`bugreport.rs`) is bounded by `MAX_BUGREPORT_TEXT_BYTES` (`64 MiB`), while binary ABX/AXML parsers bound interned strings (`MAX_ABX_INTERNED = 65_535`, `MAX_ABX_TOKENS = 200_000`, `MAX_ABX_DEPTH = 128`) and resource string pools/maps (`MAX_AXML_STRINGS = 200_000`, `MAX_AXML_ATTRS = 512`).
- **Decompression-Bomb & Crypto DoS Guards**:
  - `.ab` zlib payload inflation (`read_bounded`) stops cleanly at `MAX_AB_DECOMPRESS_BYTES` (`128 MiB`) and emits a truncation warning if exceeded.
  - Encrypted `.ab` decryption (`ab_crypto.rs`) rejects headers declaring `rounds == 0` or `> MAX_PBKDF2_ROUNDS` (`2,000,000`) to prevent CPU exhaustion from forged headers.
  - `ForensicOptions::ab_password` is annotated with `#[serde(skip)]`, ensuring passphrases are never serialized into `.a2r` recipes, `profiles.json`, JSON reports, or MCP responses.
  - Individual APK/ZIP entry decompression stops at `MAX_ZIP_ENTRY_DECOMPRESS_BYTES` (`32 MiB`).
- **Archive Tamper, Spoofing & Polyglot Detection**:
  - **`detect_suspicious_entry_name` (ZIP/APK & TAR paths + TAR symlink targets)**: Flags parent-directory traversal (`..` Zip-Slip), embedded `NUL` bytes, absolute or Windows drive-qualified paths (`/`, `\`, `C:`), and Unicode BiDi override/isolate controls (`U+202A..U+202E`, `U+2066..U+2069`).
  - **`check_zip_local_vs_central`**: Compares ZIP Central Directory records against Local File Headers for filename, compression method, and (outside bit-`0x0008` streaming data-descriptor entries) size mismatches or out-of-bounds offsets.
  - **Janus Polyglot Check**: Detects `dex\n` headers and nonzero preambles before the first ZIP Local File Header (`CVE-2017-13156`-style APKs).

## 3. Chain-of-Custody Integrity, Report CSP & Companion Files
- **Artifact & SQLite Companion Digests**: `ForensicReport::sha256` and `ForensicReport::sha512` compute dual digests of inspected artifact files; `inspect_sqlite_companion_files` automatically hashes sibling `-wal`, `-shm`, and `-journal` files and parses `-wal` frame counts without needing write access.
- **Execution Stream Digest, CSV Safety & Case Provenance**: `RunResult::log_sha256` and `RunResult::log_sha512` hash every streamed line alongside optional `CaseMetadata` (`case_id`, `evidence_id`, `examiner`) across HTML, JSON (`android2rust.audit.v1`), Markdown (safe backtick-fence/pipe escaping), and CSV/JSONL timelines (with CWE-1236 spreadsheet formula neutralization `'` prefixing `=`, `+`, `-`, `@`, `\t`, `\r`).
- **Strict HTML Report CSP**: Generated HTML reports inject `<meta http-equiv="Content-Security-Policy" content="default-src 'none'; style-src 'unsafe-inline'; script-src 'unsafe-inline'; img-src data:; base-uri 'none'; form-action 'none';">`, blocking outbound fetches, frames, plugins, and form exfiltration even when opened on an internet-connected workstation.

## 4. Process Hygiene, Binary Mitigations & Atomic Persistence
- **Windows MSVC Exploit Mitigations**: Official `x86_64-pc-windows-msvc` releases compile with `-C link-arg=/STACK:16777216 -C control-flow-guard=on -C link-arg=/CETCOMPAT` (16 MiB stack + CFG + CET Shadow Stack) and bundle `SBOM-crates.txt`.
- **Windows Quoting & Batch Script Hardening**: `quote_windows_arg` handles shell metacharacters, embedded quotes, and trailing backslashes (`C:\` -> `"C:\\"`) per Windows `CommandLineToArgvW` rules; generated `.bat` scripts double `%` to `%%` and escape `cmd.exe` echo metacharacters (`^&`, `^|`, `^<`, `^>`, `^(`, `^)`, `^^`, `^"`, `%%`).
- **No Console Flash**: Windows child processes (`adb`, `fastboot`, `taskkill`) are spawned with `CREATE_NO_WINDOW` (`0x0800_0000`).
- **Two-Stage Cancellation**: CLI (`Ctrl+C`) and GUI **Stop** trigger `CancelToken`, terminating process trees (`taskkill /PID <pid> /T /F` on Windows; `kill -TERM` on Unix) and preserving `Cancelled (-1)` priority over prior output tokens.
- **Atomic & Loss-Safe Config Store**: `ProfileStore` propagates read/parse errors rather than overwriting corrupted `profiles.json`/`history.json` files, uses SHA-256 suffixes to prevent non-ASCII slug collisions, and writes via unique `.tmp` files before renaming into place.
- **Configurable Diagnostics**: Logging respects `RUST_LOG` first before falling back to `--log-level`.
