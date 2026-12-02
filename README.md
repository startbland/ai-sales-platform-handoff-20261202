# AI 销售平台 Windows 迁移包

[打开下载页](https://github.com/startbland/ai-sales-platform-handoff-20261202/releases/tag/windows-2026-12-02)

# AI 销售平台 Windows 交接包

1. 下载 `ai-sales-windows-2026-12-02.7z.001` 到 `.005` 共 5 个分卷，保留文件名并放在同一个目录。
2. 用 7-Zip 打开 `.001`，输入交接负责人单独提供的密码，解压到新的英文路径，例如 `D:\AI-Sales`。解压前至少预留 15 GB 可用空间。
3. 双击解压目录里的 `Start-AI-Sales.cmd`。首次启动会恢复数据库和搜索索引。使用备份时的企业账号和密码登录工作台。

`SHA256SUMS.txt` 提供各分卷的 SHA-256 校验值。没有安装 7-Zip 的同事可下载 `7zip-portable.zip`，按其中的说明使用便携解压工具。

这个本机实例从交接快照恢复，使用者后续的修改在自己的电脑上保存。WhatsApp 默认关闭。需要切换接入时，参照解压目录中的 `使用说明.md`。
