# Building, Testing & CI/CD

## Local Build & Verification

Requires **Rust 1.89+** (`edition = "2024"`).

```powershell
cargo fmt --all -- --check
cargo check --workspace --all-targets
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
cargo build --workspace --release
```

On **Linux**, install the GTK/X11/Wayland/Mesa development packages listed in `.github/workflows/ci.yml` so `rfd` and `iced` link cleanly.

## GitHub Actions, CodeQL & Policy G10 Releases
- **`.github/workflows/ci.yml`**: Cross-platform matrix (`ubuntu-latest`, `windows-latest`) plus `cargo-deny` (`advisories bans licenses sources`) auditing.
- **`.github/workflows/codeql.yml`**: Automated GitHub CodeQL static security scanning covering Rust source code and GitHub Actions workflows on pushes, pull requests, and weekly schedules.
- **`.github/workflows/release.yml`**: Multi-target release archive builder governed by **GUAP Policy G10** (`YYYY.MM.DD-<h4 >` UTC date + 4-character lowercase commit SHA Git tags; Cargo SemVer `YYYY.M.D+<h4 >`) and `workflow_dispatch` with protected `release-approval` environments, producing `.zip`/`.tar.gz`, `SBOM-crates.txt`, and `SHA256SUMS.txt`.
- **`packaging/`**: Ready-to-submit **WinGet** (`1.9.0`) and **Homebrew** manifests.

## Workspace Verification Commands

Run the full formatting, strict lint, unit/integration test suite (including `android2rust-mcp` schema precedence, `RollbackSnapshot`, and `guap/rollback` tests), and release compilation checks locally before pushing:

```powershell
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
cargo build --workspace --release
```

## Release Hardening & Reproducible SBOMs (`.github/workflows/release.yml`)

- **Windows MSVC Exploit Mitigations (`x86_64-pc-windows-msvc`)**: Release builds inject `RUSTFLAGS="-C link-arg=/STACK:16777216 -C control-flow-guard=on -C link-arg=/CETCOMPAT"`, preserving the 16 MiB thread stack alongside Microsoft Control Flow Guard (CFG) and Intel/AMD Control-flow Enforcement Technology (CET) Shadow Stack compatibility on Windows release executables (`android2rust.exe`, `android2rust-win32.exe`, `android2rust-iced.exe`, `android2rust-mcp.exe`).
- **Cryptographic Release Checksums**: Every Windows `.zip` and Linux `.tar.gz` asset ships with an individual `.sha256` file and a unified `SHA256SUMS.txt` manifest attached to the GitHub Release.
- **Crate Dependency SBOM (`SBOM-crates.txt`)**: Both Windows (`pwsh`) and Unix packaging steps execute `cargo tree --workspace --locked` and embed `SBOM-crates.txt` inside every release archive for offline dependency auditing.
- **Unsafe Code Gate**: Every workspace crate except the native Win32 wrapper enforces `#![forbid(unsafe_code)]` at compile time, complemented by GitHub Actions CI + CodeQL security scanning on pushes and pull requests.


> **Platform Support:** Windows (`x86_64`) and Linux (`x86_64`). macOS is currently not supported for the time being.
