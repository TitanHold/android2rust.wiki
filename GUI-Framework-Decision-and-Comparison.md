# GUI Framework Decision & Comparison

Following the `robocopy2rust` architecture, `android2rust` pairs **`winsafe 0.0.29`** (native Win32 Common Controls on Windows) with **`iced 0.14`** (retained-mode cross-platform UI on Linux, macOS, and `--iced` on Windows):

- **No Electron / No WebView2**: Avoids Chromium binary bloat, Edge WebView2 elevation issues on Windows Server / Admin sessions, and multi-hundred-megabyte memory footprints.
- **Guaranteed Remote Desktop & VM Stability**: `android2rust-win32` uses pure Win32 `ComCtl32` v6 controls (`Tab`, `ListView`, `ComboBox`, `ProgressBar`, `StatusBar`) and `PerMonitorV2` DPI awareness, eliminating GPU/Vulkan/DirectX driver crashes over RDP or headless hypervisor consoles.
- **Cross-Platform Parity**: `android2rust-iced` renders identically across macOS, Linux (Wayland/X11), and Windows, with `tiny-skia` CPU software rasterization whenever GPU acceleration is unavailable.
