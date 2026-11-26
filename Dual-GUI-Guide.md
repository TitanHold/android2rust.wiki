# Dual-GUI Guide (`android2rust-win32` & `android2rust-iced`)

`android2rust` ships two pure-Rust desktop consoles sharing the exact same `core`, `runner`, and `report` crates:

| Feature / Surface | `android2rust-win32` | `android2rust-iced` |
| :--- | :--- | :--- |
| **Rendering Stack** | Native Win32 Common Controls (`winsafe 0.0.29`) | Iced `0.14` (`wgpu` + `tiny-skia` CPU fallback) |
| **Platforms** | Windows (x64, default GUI) | Linux, macOS, Windows (`android2rust gui --iced`) |
| **Zero-GPU / RDP Safety** | 100% GDI / ComCtl v6 — works over Server RDP & VMs | `ICED_BACKEND=tiny-skia` software fallback |
| **Top Bar & Target Controls** | Operation combo, Serial, Source/Artifact File & Dir pickers (`.apk`, `.ab`, `.abx`, `.img`, `.zip`, `.db`, `.sqlite`, `.sqlite3`, `.xml`, `.log`), Target/Partition, Presets, Profiles, Dry-Run, Run, Queue +, Stop | Operation picker, Transport picker (`Auto`, `USB -d`, `Emulator -e`, `Serial -s`, `Transport ID -t`), Serial / Transport ID input, Source/Target inputs & pickers, Dry-Run, Run, Queue +, Stop, Dark/Light toggle |
| **Command Bar & Designer** | Live `CMD:` preview, Copy, `.a2r`, `.bat`, `.ps1`, `.sh` exports, Task Scheduler (`schtasks`) with editable `/D` weekdays | Live `CMD:` preview, Copy, Import CLI modal, `.a2r`, `.bat`, `.ps1`, `.sh`, Schedule, Status Codes |
| **Forensics & Case Provenance** | Forensics & Artifacts tab with dual SHA-256/SHA-512, AXML, SQLite/WAL, `.ab`/Bugreport toggles, `Case ID`, `Evidence ID`, `Examiner`, and masked RAM-only `.ab Passphrase` | Forensic Inspector tab with `Run Offline Inspection Now` action, Wave 2 toggles, `Case ID`, `Evidence ID`, `Examiner`, and masked RAM-only `.ab Passphrase` |
| **Audit & Timeline Exports** | Live Console buttons (`HTML...`, `TL CSV`, `TL JSONL`, `All...`) + File menu (`HTML`, `JSON`, `Markdown`, `Timeline CSV`, `Timeline JSONL`, `Bundle All`) | Live Console & History buttons (`HTML`, `JSON`, `MD`, `Timeline CSV`, `Timeline JSONL`, `All Bundle`) |
| **Workspace Tabs** | Designer & Diagnostics, ADB & Packages, Transfer & Logcat, Fastboot & Flash, Forensics & Artifacts, Live Console & Records, Batch & History | Designer, ADB & Packages, Transfer & Logcat, Fastboot & Flash, Forensic Inspector, Live Console & Records, Batch Queue, History & Reports |
| **Destructive Guard** | Native Win32 `MessageBox` (Yes = Execute, No = Dry-Run First, Cancel = Abort) | Modal overlay (`Run Safe Dry-Run First`, `Cancel`, `Execute Destructive Job`) |
| **WPD / MTP & `guap-kit` Views** | Native virtualized WPD/MTP search & `guap-export` integration alongside Forensics tabs | Cross-platform `guap-gui-iced` `IcedDataGrid` panels for WPD/MTP offline & live search |

## Launching

```powershell
# Default platform GUI
android2rust

# Explicitly launch Iced UI on Windows
android2rust gui --iced

# Pre-populate source artifact or serial on launch
android2rust gui --source "C:\Evidence\sample.apk" --serial R58M123
```
