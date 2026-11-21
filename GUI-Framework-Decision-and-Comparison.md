# GUI Framework Decision & Comparison

Following the `robocopy2rust` architecture, **`android2rust`** pairs **`winsafe 0.0.29`** (native Win32 Common Controls on Windows) with **`iced 0.14`** (retained-mode cross-platform UI on Linux, macOS, and `--iced` on Windows), sharing identical core job schemas, validation, runner streaming, and audit reporting from `android2rust-core`, `android2rust-runner`, and `android2rust-report`.

## Why Dual Native Pure-Rust GUIs?

| Criterion | `android2rust-win32` (`WinSafe 0.0.29`) | `android2rust-iced` (`Iced 0.14`) | Electron / WebView2 / JVM GUIs |
| :--- | :--- | :--- | :--- |
| **Release Binary Size (Windows x64)** | **~2.86 MiB** | **~10.77 MiB** | 120–300+ MiB runtime payload |
| **GPU / OpenGL Dependency** | **Zero** — pure Win32 GDI & Common Controls v6 | `wgpu` hardware + **`tiny-skia` CPU fallback** | Chromium ANGLE / Skia / GPU process |
| **Windows Server RDP & Hyper-V / VM Stability** | **100% immune to RDP / headless DXGI failures** | Safe with `ICED_BACKEND=tiny-skia` | Frequent black windows / WebView2 elevation issues |
| **Platform Support** | Windows (`x86_64` / `aarch64`) | **Linux, macOS, Windows** | Multi-OS with heavy runtime cost |
| **UI Architecture** | Event callbacks + `WindowMain::run_ui_thread` | Elm Model-View-Update (`Message` / `Subscription`) | DOM + IPC bridge |
| **System Dialogs** | Native COM `IFileOpenDialog` / `IFileSaveDialog` | `rfd` native OS file/folder dialogs | IPC file pickers |

## Key Technical Implementation Notes

- **Common Controls v6 & High-DPI Manifest (`android2rust-win32`)**:
  - `build.rs` embeds `app.manifest` (`Microsoft.Windows.Common-Controls` v6 + `PerMonitorV2` DPI awareness) and application icon resource `101` (`app.ico`) on both MSVC (`/MANIFEST:EMBED`) and GNU (`windres` compiling `app.rc`) toolchains.
  - On `x86_64-pc-windows-gnu`, `app_manifest.o` must remain linked so Windows resolves Common Controls v6 symbols (such as `SetWindowSubclass` and `TaskDialogIndirect`) instead of falling back to `comctl32.dll` v5 (`0xc0000139 STATUS_ENTRYPOINT_NOT_FOUND`).
- **Dispatcher Behavior (`android2rust`)**:
  - Invoking `android2rust` with no arguments or `android2rust gui` launches **`android2rust-win32.exe`** on Windows (falling back to `android2rust-iced.exe` if absent) and **`android2rust-iced`** on Linux/macOS.
  - Passing `android2rust gui --iced` explicitly launches `android2rust-iced` on Windows, forwarding `--source`, `--target`, `--serial`, `--recipe`, and `--profile`.
- **Feature Parity**:
  - Both GUIs expose preset application (preserving active source/target/serial and keeping Fastboot `partition` synchronized), command-line import parsing, Task Scheduler (`schtasks /Create`) command generation, Batch Queue execution with destructive guards, Status Code decoding, Run History reload, and air-gapped HTML/JSON/Markdown report exports.
