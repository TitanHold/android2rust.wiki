# Security & Stability Considerations

1. **Destructive Operation Guards**: Every surface (Win32 GUI, Iced GUI, CLI `--yes`, and MCP `confirm_destructive: true`) explicitly blocks unconfirmed execution of:
   - `fastboot flash`, `fastboot erase`, `fastboot format`, `fastboot flashing unlock`, `fastboot flashing lock`, and `fastboot -w`
   - `adb uninstall` (unless `-k` keep-data is enabled)
   - `adb restore` and `adb sideload`
   - `adb shell` commands containing `rm -rf`, `rm -r `, `dd `, `pm clear`, `wipe`, `format `, or `flash_image`.
2. **Offline Forensic Safety**: `.apk`, `.ab`, SQLite `.db`, and XML files are parsed in safe, pure Rust using bounded slices and `flate2` without spawning `java`, `sqlite3`, or `aapt2` or executing untrusted APK code.
3. **Chain-of-Custody Integrity**: Every forensic inspection and execution run computes a continuous SHA-256 digest (`log_sha256` and artifact `sha256`) embedded in HTML, JSON, and Markdown audit reports.
4. **Windows Argument Quoting & Window Suppression**: `quote_windows_arg` handles embedded spaces and trailing backslashes (`CommandLineToArgvW`), while `runner.rs` spawns child processes with `CREATE_NO_WINDOW` (`0x0800_0000`) on Windows.
