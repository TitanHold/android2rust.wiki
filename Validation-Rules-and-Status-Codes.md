# Validation Rules & Status Codes

## Real-Time Pre-Flight Validation Rules

Across the MCP surface (`android2rust-mcp`), `tools/call` enforces `-32003` policy gates **before** pre-execution JSON Schema validation (`guap_mcp::validate_against_schema` -> `-32602` invalid params), which in turn runs before `validate_job`:

| Code | Severity | Meaning |
| :--- | :--- | :--- |
| `TRANSPORT_OVERRIDE` | Warning | Serial `-s` is set alongside `-d` (USB) or `-e` (Emulator) |
| `DESTRUCTIVE_OP` | Warning | Destructive ADB/Fastboot operation active (`flash`, `erase`, `format`, `unlock`, `uninstall`, `restore`, `sideload`, destructive `shell`) |
| `CRITICAL_PARTITION_FLASH` | Warning | Boot-critical partition (`bootloader`, `aboot`, `xbl`, `abl`, `radio`, `modem`, `efs`) targeted for flash |
| `CRITICAL_PARTITION_ERASE` | Warning | Boot-critical partition (`bootloader`, `aboot`, `xbl`, `abl`, `radio`, `modem`, `efs`) targeted for erase or format |
| `INVALID_FASTBOOT_SLOT` | Warning | Fastboot `--slot` value is outside `a`, `b`, `all`, or `other` |
| `MISSING_INPUT_FILE` | Error | Local `.apk`, `.zip`, or `.ab` file missing |
| `INPUT_FILE_NOT_FOUND` | Warning | Local APK/image/zip/push input path does not currently exist on disk |
| `MISSING_ARTIFACT` | Error | Offline forensic artifact path is empty |
| `ARTIFACT_NOT_FOUND` | Warning | Target artifact path does not exist on disk |
| `MISSING_TRANSFER_PATHS` | Error | `adb push` missing local source or remote destination |
| `MISSING_REMOTE_PATH` | Error | `adb pull` missing remote device source path |
| `MISSING_PACKAGE_ID` | Error | `uninstall`, `disable-user`, or `enable` missing package ID |
| `MISSING_SHELL_COMMAND` | Error | `adb shell` missing remote shell command |
| `ADB_BACKUP_DEPRECATION` | Info | Android 12+ restricts `adb backup` on API 31+ apps |
| `EMPTY_BACKUP_SCOPE` | Warning | `adb backup` has neither `-all` nor specific packages |
| `MISSING_PARTITION` / `MISSING_IMAGE_FILE` | Error | Fastboot flash/boot/erase/format missing partition or `.img` |
| `CONFLICTING_PKG_FILTER` | Warning | Both `-3` and `-s` enabled on `pm list packages` |
| `DRY_RUN_ACTIVE` | Info | Non-destructive Dry-Run pre-flight mode active |

## Decoded Android / ADB / Fastboot Status Codes

Use `android2rust decode <code>` or the Status Code Decoder modal in the GUI for remediation guidance on:
- Exit codes `0`, `-1` (cancelled), `1`, `127`, `255`
- Transport errors: `DEVICE_UNAUTHORIZED`, `DEVICE_OFFLINE`, `NO_DEVICES_FOUND`
- Package Manager errors: `INSTALL_FAILED_ALREADY_EXISTS`, `INSTALL_FAILED_VERSION_DOWNGRADE`, `INSTALL_FAILED_UPDATE_INCOMPATIBLE`, `INSTALL_FAILED_INSUFFICIENT_STORAGE`, `INSTALL_FAILED_OLDER_SDK`, `INSTALL_PARSE_FAILED_NO_CERTIFICATES`, `INSTALL_FAILED_USER_RESTRICTED`, `DELETE_FAILED_INTERNAL_ERROR`
- Fastboot errors: `FASTBOOT_LOCKED`, `FASTBOOT_PARTITION_NOT_FOUND`
