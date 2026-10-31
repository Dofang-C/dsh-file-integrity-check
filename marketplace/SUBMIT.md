# Publishing checklist

## 1. Create the GitHub repository

- Owner: `Dofang-C`
- Name: `dsh-file-integrity-check`
- Visibility: Public
- Do **not** add a README, `.gitignore`, or license from the GitHub form; this
  repository already contains them.

Suggested **About** description:

```text
Windows 专用 DSH 插件：扫描并修复工作区中的 Low 完整性标签、非继承 S-1-4-* 沙箱 ACE 及同目录 Everyone 拒绝项；确认后修复并复扫校验，每个工作区保留一条可替换回滚记录。

EN: Windows-only DSH plugin that repairs Low integrity labels, non-inherited S-1-4 sandbox ACEs, and co-located Everyone deny ACEs in DSH workspaces, verifies the result, and keeps one replaceable rollback record per workspace.
```

Suggested **Topics**:

```text
dsh-plugin dsh windows acl integrity-level security powershell
```

The `dsh-plugin` topic is required by dsh-market. The others are optional but
help discovery.

## 2. Push this directory

From this directory, the initial commit already exists. Add the remote and push:

```powershell
git remote add origin https://github.com/Dofang-C/dsh-file-integrity-check.git
git push -u origin main
```

Then create a release/tag (optional but recommended):

```powershell
git tag v1.2.0
git push origin v1.2.0
```

dsh-market can install from the repository source directly; a release tarball
is only a fallback optimization.

## 3. Wait for the repository age gate

dsh-market requires the repository to be at least **1 day old** before the
catalog PR can pass review. Push first, then submit the catalog PR the next day.

## 4. Submit the dsh-market entry

1. Fork `https://github.com/awesome-dsh-plugin/awesome-dsh-plugin`.
2. Copy `marketplace/Dofang-C__dsh-file-integrity-check.yml` to
   `data/plugins/Dofang-C__dsh-file-integrity-check.yml` in the fork.
3. Do not edit `README.md`; dsh-market generates its list from `data/plugins`.
4. Open a PR with the title:

```text
Add Dofang-C/dsh-file-integrity-check
```

PR body:

```markdown
## Plugin

- Repository: https://github.com/Dofang-C/dsh-file-integrity-check
- Category: security
- Description (EN): Scan and fix Low integrity labels, non-inherited S-1-4 sandbox ACEs, and related Everyone deny ACEs in DSH workspaces on Windows. Maps live DSH workspaces, defaults to read-only, repairs after confirmation, verifies the result, and keeps one replaceable ACL rollback record per workspace.
- Description (ZH): 扫描并修复 Windows 上 DSH 工作区中的 Low 完整性标签、非继承 S-1-4-* 沙箱授权 ACE 及关联的 Everyone 拒绝项。按 DSH 实时工作区映射，默认只读，确认后修复并复扫校验；每个工作区保留一条可替换的 ACL 回滚记录。

## What it does

DSH's restricted Windows sandbox can leave a Low mandatory integrity label and
non-inherited `S-1-4-*` allow ACEs on a workspace directory. The plugin scans
the live DSH workspace list, reports findings, repairs them after confirmation,
and keeps one rollback record per workspace. The record can be kept or deleted
permanently.

## Checklist

- [x] `package.json` declares `dsh.bundle`
- [x] Working `index.js` and `client.js`
- [x] Windows-only; PowerShell 5.1/7, no third-party dependencies
- [x] GitHub-only installation supported
- [x] Repository has the `dsh-plugin` topic
- [x] One entry only; no README edits
```

The catalog file must keep this exact shape:

```yaml
url: https://github.com/Dofang-C/dsh-file-integrity-check
name: Dofang-C/dsh-file-integrity-check
category: security
description:
  en: Scan and fix Low integrity labels, non-inherited S-1-4 sandbox ACEs, and related Everyone deny ACEs in DSH workspaces on Windows. Maps live DSH workspaces, defaults to read-only, repairs after confirmation, verifies the result, and keeps one replaceable ACL rollback record per workspace.
  zh: 扫描并修复 Windows 上 DSH 工作区中的 Low 完整性标签、非继承 S-1-4-* 沙箱授权 ACE 及关联的 Everyone 拒绝项。按 DSH 实时工作区映射，默认只读，确认后修复并复扫校验；每个工作区保留一条可替换的 ACL 回滚记录。
```

## 5. After merge

dsh-market usually refreshes within a day. Verify by searching
**文件完整性检查** or **File Integrity Check** in the market, then install and
open the sidebar page.

## Notes

- npm publication is **not** required. dsh-market falls back to the GitHub
  release tarball and then the repository source.
- An optional icon must be a GitHub-hosted raster image (PNG/JPEG/WebP/GIF);
  do not add an SVG-only icon to the catalog.
- Do not submit more than 3 entries in one PR.
