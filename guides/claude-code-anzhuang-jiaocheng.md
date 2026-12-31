# Claude Code 安装教程：Windows、macOS、Linux 一行命令安装与国内网络超时处理

> Claude Code 怎么安装？Windows PowerShell 运行 irm https://claude.ai/install.ps1 | iex、macOS / Linux 运行 install.sh、npm 安装三种方式逐步讲，并解决安装脚本下载超时、claude 不是内部命令、登录卡住等国内常见问题。
>
> 这是精简版。**完整图文版（含常见问题与更多步骤）：[Claude Code 安装教程：Windows、macOS、Linux 一行命令安装与国内网络超时处理](https://go.tinyfernpot.garden/guide/claude-code-anzhuang-jiaocheng.html)**

## 安装命令

- **Windows PowerShell**（不是 CMD）：`irm https://claude.ai/install.ps1 | iex`
- **Windows CMD**：`curl -fsSL https://claude.ai/install.cmd -o install.cmd && install.cmd && del install.cmd`
- **WinGet**：`winget install Anthropic.ClaudeCode`
- **macOS / Linux / WSL**：`curl -fsSL https://claude.ai/install.sh | bash`
- **Homebrew**：`brew install --cask claude-code`
- **npm**（Node 18+）：`npm install -g @anthropic-ai/claude-code`

装完重开终端，`claude --version` 确认，`claude doctor` 自检。Windows 先装 Git for Windows。

## 国内网络

终端默认不读浏览器代理，三选一：

1. 客户端开 **TUN 模式**（最省事）。
2. 设环境变量：`$env:HTTPS_PROXY="http://127.0.0.1:端口"` / `export HTTPS_PROXY=http://127.0.0.1:端口`（不支持 SOCKS）。
3. `irm ... -Proxy http://127.0.0.1:端口 | iex`，同时开系统代理。

## 常见报错

| 报错 | 处理 |
|---|---|
| irm 不是内部或外部命令 | 换 PowerShell |
| 无法连接 / 超时 | 开 TUN 或设 HTTPS_PROXY |
| claude 不是内部命令 | 重开终端，把 .local\bin 加 PATH |
| 登录页一直转圈 | 浏览器和终端同一出口、出口在支持地区 |

---

## 云起机场：先试后买

「台湾原生家宽 · AI 专用」使用真实台湾住宅静态 IP，月付套餐出口固定不漂移，专门给 ChatGPT、Gemini、Claude 等 AI 服务使用。

- **免费试用**：6 小时 / 2GB，VPS 直连和台湾 AI 住宅各一次，不用付款。
- **1 天体验卡**：VPS 直连 ¥5 / 20GB；台湾原生家宽 · AI 专用 ¥10 / 10GB，24 小时。
- **AI 住宅月付**：新客首购 ¥88 / 月（之后 ¥100），每月 200GB。价格以官网为准。

Claude 账号需自备，限 Anthropic 支持的国家/地区使用。

👉 入口（发布页）：https://go.yqlink.top:8443/go/ · 完整版文章：https://go.tinyfernpot.garden/guide/claude-code-anzhuang-jiaocheng.html

[← 返回指南目录](README.md) · [返回仓库首页](../README.md)
