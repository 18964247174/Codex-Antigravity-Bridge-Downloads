# Codex ↔ Antigravity

Windows 桌面端双向协作插件。两个客户端可以互相提问，在独立对话中回复。聊天卡片显示提示词、模型、进度与耗时，反重力侧栏可以查看最近 50 条协作记录。

**[下载最新版 ZIP](https://github.com/18964247174/Codex-Antigravity-Bridge-Downloads/releases/latest/download/Codex-Antigravity-Bridge.zip)** · [SHA256 校验文件](https://github.com/18964247174/Codex-Antigravity-Bridge-Downloads/releases/latest/download/Codex-Antigravity-Bridge.zip.sha256) · [全部版本](https://github.com/18964247174/Codex-Antigravity-Bridge-Downloads/releases)

## 安装

1. 准备 Windows 10 或 11、Node.js 22 或更高版本，并将 Node.js 加入 PATH。
2. 安装并登录 Codex Desktop 和 Antigravity Desktop。先启动两个客户端，完成初始化。需要 Codex 的 app-server、MCP 功能和反重力的 Sidecar SDK。
3. 下载上方 ZIP 并完整解压。双击「一键安装.bat」，按提示操作后完全退出并重新启动两个客户端。
4. 在 Codex 中说「用 desktop_relay 问反重力，17 乘以 9 等于多少？」。也可以在反重力中说「用 desktop_relay 问 Codex，如何检查 Node.js 版本？」。

在反重力的 Overview → Plugins → 双向协作 中查看记录。遇到路径变化可运行「检查修复.bat」，移除插件使用「一键卸载.bat」。

## 数据与费用

两端应在同一台电脑的同一 Windows 用户下运行。提问会发给另一端的模型服务，使用各自账户额度。问题、回复和配置备份保存在本机用户目录的 .gemini/desktop-relay 下，卸载后保留。不要分享该目录或传入敏感信息。

这是第三方工具。请下载上方安装包，GitHub 自动生成的 Source code 压缩包只包含下载页文件。