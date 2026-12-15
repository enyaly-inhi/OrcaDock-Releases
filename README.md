# OrcaDock · Windows x64

[下载最新正式版](https://github.com/enyaly-inhi/OrcaDock-Releases/releases/latest) · [查看版本说明和历史安装包](https://github.com/enyaly-inhi/OrcaDock-Releases/releases)

OrcaDock 在 Windows 任务栏附近显示本机 Orca 的 Bot 头像、对话提醒和分屏入口。适用于已安装 Orca 的 Windows 11 x64 设备。此仓库只分发正式安装包与使用说明。

## 安装或从旧版本迁移

1. 在最新正式版页面的 Assets 中下载名称以 OrcaDock-Setup- 开头、以 -win-x64.exe 结尾的安装程序。GitHub 自动生成的 Source code 压缩包只含此仓库的说明，无需下载。
2. 新用户双击安装程序，按向导选择位置与快捷方式。
3. 如果已装 1.4.3 或更早的安装版，先还原分屏、保存设置。在原程序的“设置 → 更新中心 → 从本地安装包更新”中选下载的新版，核对签名提示和版本后继续。没有本地更新入口时，先退出旧程序再运行新版安装程序。仅需手动迁移一次。

## 更新与校验

从 1.4.4 起，正式安装版可在“设置 → 更新中心”直接检查公开正式版，无需 GitHub 账号或 GitHub CLI。启动时自动更新默认关闭，开启后正常启动时检查并下载，在下一次独立启动时验签安装。已运行时重复双击不会重启。网络受限时可继续使用本地安装包。

请从本仓库下载。可用 PowerShell 的 Get-FileHash 核对附件 SHA-256。应用内更新会另行校验发布签名。此签名与 Windows Authenticode 不同，首次手动安装可能显示未知发布者。若来源不明、摘要不符或应用拒绝签名，请停止安装。

安装包包含运行所需的解释器、第三方组件及许可文本。安装时按当前 Windows 用户保存设置。需要回退时，先关闭自动更新并还原分屏，再在“设置 → 修复或卸载”中选择可用的上一版本。
