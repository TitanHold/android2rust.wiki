# Building, Testing & CI/CD

## Local Build & Verification

Requires **Rust 1.88+** (`edition = "2024"`).

```powershell
cargo fmt --all -- --check
cargo check --workspace --all-targets
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
cargo build --workspace --release
```

On **Linux**, install the GTK/X11/Wayland/Mesa development packages listed in `.github/workflows/ci.yml` so `rfd` and `iced` link cleanly.

## GitHub Actions & Packaging
- **`.github/workflows/ci.yml`**: Cross-platform matrix (`ubuntu-latest`, `windows-latest`, `macos-latest`) plus `cargo-deny` advisory/license/source auditing.
- **`.github/workflows/release.yml`**: Multi-target release archive builder producing `.zip`/`.tar.gz`, `SHA256SUMS.txt`, and GitHub Releases on `v*` tags.
- **`packaging/`**: Ready-to-submit **WinGet** (`1.9.0`) and **Homebrew** manifests.
