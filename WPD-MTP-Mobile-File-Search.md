# WPD / MTP Mobile File Search (`android2rust-wpd`)

Beginning with **`android2rust-wpd`**, `android2rust` integrates live **Windows Portable Devices (WPD) / Media Transfer Protocol (MTP)** enumeration and mobile file searching directly alongside ADB and Fastboot workflows, with deterministic offline directory/JSON fixture fallbacks for cross-platform testing on Linux (macOS currently unsupported).

---

## 1. CLI & Shorthand Invocation

```powershell
# Launch WPD/MTP File Search directly via global shorthand flag
android2rust --mtp

# Enumerate connected WPD/MTP devices and storage roots
android2rust mtp devices

# Search files across connected WPD/MTP devices or an offline fixture directory
android2rust mtp search
android2rust mobile-search
```

All WPD/MTP tabular outputs plug into **`guap-table`** and **`guap-export`**, supporting `GuapQuery` filter expressions, multi-column sorting, pagination, SHA-256/SHA-512 Merkle custody manifests, and 7 export formats (`csv`, `tsv`, `json`, `jsonl`, `html`, `html-vertical`, `markdown`).

---

## 2. MCP Tools & Safety Gate

| MCP Tool ID | Mode | Capability |
| :--- | :---: | :--- |
| **`android2rust_wpd_devices`** | Read-Only (`readOnlyHint: true`) | Enumerate connected WPD/MTP devices and storages (live Windows WPD API or offline JSON fixture). |
| **`android2rust_mobile_file_search`** | Read-Only (`readOnlyHint: true`) | Search mobile files across WPD/MTP storages by pattern, extension, size, or timestamp. |
| **`android2rust_wpd_delete`** | Mutating (`destructiveHint: true`) | Policy-gated deletion of a specific WPD object ID; strictly refused without explicit confirmation and mutating opt-in. |
