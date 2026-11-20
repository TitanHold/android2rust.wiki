# Reports, `.a2r` Recipes & Script Exports

## Air-Gapped Audit Reports (`android2rust-report`)
Every live execution, dry-run simulation, offline forensic artifact inspection, or imported log file can be exported into self-contained reports with zero external CDN dependencies:
- **HTML** (`.html`): Dark/light themed single-file report with KPI summary cards, command line, decoded status breakdown, forensic inspection metadata/permissions/SQLite tables, filterable record table, and SHA-256 chain-of-custody footer.
- **JSON** (`.json`): Schema `android2rust.audit.v1` containing the complete `RunResult` and optional `ForensicReport`.
- **Markdown** (`.md`): GitHub-Flavored Markdown audit summary.

## Portable `.a2r` Recipes & Script Generators
- **`.a2r` Recipe**: JSON or `KEY=VALUE` workflow configuration imported/exported across GUI and CLI.
- **`.bat` / `.ps1` / `.sh`**: Ready-to-run Windows Batch, PowerShell, and POSIX Bash wrapper scripts.
- **`schtasks /Create`**: Automated Windows Task Scheduler command builder.
