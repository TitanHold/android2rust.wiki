# ADB, Fastboot & Forensic Presets

`android2rust` covers **27 typed Android operations** across three tool families (`Adb`, `Fastboot`, `Forensics`) and ships **8 ready-to-use presets** that preserve your active paths and device serial when applied.

## Built-in Presets

| Preset ID | Category | Destructive | Summary |
| :--- | :--- | :---: | :--- |
| `device-triage` | Discovery | No | `adb devices -l` transport & model inventory |
| `props-fingerprint` | Discovery | No | `adb shell getprop` Android OS/build/security fingerprint |
| `third-party-packages` | Packages | No | `adb shell pm list packages -3 -f -i` third-party APK + installer audit |
| `apk-install-grant` | Packages | No | `adb install -r -g <apk>` preserving data & granting permissions |
| `logcat-crash-snapshot` | Diagnostics | No | `adb logcat -b main -b system -b crash -v threadtime -d -t 500` |
| `adb-pull-evidence` | Transfer | No | `adb pull -a /sdcard/Download <dest>` preserving timestamps |
| `fastboot-flash-image` | Fastboot | **Yes** | `fastboot flash <partition> <image>` (requires confirmation / Dry-Run) |
| `forensic-artifact-inspect` | Forensics | No | Pure-Rust offline SHA-256/SHA-512 & metadata audit of .apk, .ab (encrypted/unencrypted), .db, AXML/ABX\0 XML, bugreport.zip, or dirs |
