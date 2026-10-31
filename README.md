# dsh-file-integrity-check
DSH 在 Windows 上运行受限工作区时，会把目录降到 Low 完整性并写入显式的 S-1-4 沙箱授权 ACE，让受限令牌可以写入。这些标记保存在磁盘 ACL 中，可能在会话结束、工作区移出 DSH、甚至 DSH 升级后继续存在，导致安装器、IDE、备份工具在后续访问时遇到异常权限检查。插件读取 DSH 的实时工作区列表而不是全盘遍历，报告 Low 标签、非继承 S-1-4 授权 ACE 以及同目录下的 Everyone 拒绝项，确认后修复；并保留一条可替换回滚记录，可回滚或彻底删除。(Scan and fix Low integrity labels and sandbox S-1-4 ACL residue in DSH workspaces on Windows)
