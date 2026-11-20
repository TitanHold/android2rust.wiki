# Dual-GUI Guide (`android2rust-win32` & `android2rust-iced`)

`android2rust` ships two pure-Rust desktop consoles sharing the exact same `core`, `runner`, and `report` crates:

| Feature / Surface | `android2rust-win32` | `android2rust-iced` |
| :--- | :--- | :--- |
| **Rendering Stack** | Native Win32 Common Controls (`winsafe 0.0.29`) | Iced `0.14` (`wgpu` + `tiny-skia` CPU fallback) |
| **Platforms** | Windows (x64, default GUI) | Linux, macOS, Windows (`android2rust gui --iced`) |
| **Zero-GPU / RDP Safety** | 100% GDI / ComCtl v6 — works over Server RDP & VMs | `ICED_BACKEND=tiny-skia` software fallback |
| **Top Bar & Target Controls** | Operation combo, Serial, Source/Artifact File & Dir pickers, Target/Partition, Presets, Profiles, Dry-Run, Run, Queue +, Stop | Operation picker, Transport picker, Serial, Source/Target inputs & pickers, Dry-Run, Run, Queue +, Stop, Dark/Light toggle |
| **Command Bar** | Live `CMD:` preview, Copy, `.a2r`, `.bat`, `.ps1`, `.sh` exports | Live `CMD:` preview, Copy, Import CLI modal, `.a2r`, `.bat`, `.ps1`, `.sh`, Schedule, Status Codes |
| **Workspace Tabs** | Designer & Diagnostics, ADB & Packages, Transfer & Logcat, Fastboot & Flash, Forensics & Artifacts, Live Console & Records, Batch & History | Designer, ADB & Packages, Transfer & Logcat, Fastboot & Flash, Forensic Inspector, Live Console & Records, Batch Queue, History & Reports |
| **Destructive Guard** | Native Win32 `MessageBox` (Yes = Execute, No = Dry-Run First, Cancel = Abort) | Modal overlay (`Run Safe Dry-Run First`, `Cancel`, `Execute Destructive Job`) |

## Launching

```powershell
# Default platform GUI
android2rust

# Explicitly launch Iced UI on Windows
android2rust gui --iced

# Pre-populate source artifact or serial on launch
android2rust gui --source "C:\Evidence\sample.apk" --serial R58M123
```
