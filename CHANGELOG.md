# Changelog

All notable changes to this project are documented here.

## 1.2.0 — 2026-10-31

### Added

- One rollback record per managed workspace, stored under
  `%LOCALAPPDATA%\dsh-lowlabel-fix\rollback\<path-key>\`.
- `records` and `delete-record` engine actions.
- Rollback by workspace path, even if the workspace folder was removed.
- `可回滚` badge and a detail panel with `回滚到上次状态` and `删除记录`.
- A rollback record is replaced on the next successful fix; a no-op fix does
  not create one.

### Changed

- Fix now returns the rollback record list and no longer keeps timestamped
  `backup-*` directories.
- Route moved to `/api/dsh-file-integrity-check/v2`.
- White UI theme, workspace-mapped cards, and scan-all root counting.

### Fixed

- `扫描全部工作区` now passes all roots as one pipe-separated `-Roots` value,
  so every workspace is scanned.
- Deleting a record removes the record directory and empty parent directories.

## 1.1.0 — 2026-10-31

### Added

- Standalone `scan`, `fix`, `verify`, and `rollback` engine actions.
- Multi-root scan-all support from the plugin page.
- Windows PowerShell 5.1 / PowerShell 7 compatibility, including long paths
  and UTF-8 BOM-safe Chinese output.

### Changed

- Renamed the plugin to `dsh-file-integrity-check`.
- Restored the Medium integrity label at the workspace root with an inheritable
  `(OI)(CI)M` label.

## 1.0.0 — 2026-10-31

- Initial local release: scan and repair Low integrity labels and
  non-inherited `S-1-4-*` sandbox ACEs in DSH workspaces.
- Read-only scan by default; `-Apply` is required to modify ACLs.
