# Gemini CLI 安装教程：npm 一行命令安装、Google 账号登录、API Key 配置与国内代理设置

> Gemini CLI 怎么安装和登录？Node.js 版本要求、npm 安装命令、Google 账号 / API Key / Vertex AI 三种认证方式，国内终端代理和 TUN 设置，以及登录卡住、地区不支持、429 等常见问题处理。
>
> 这是精简版。**完整图文版（含常见问题与更多步骤）：[Gemini CLI 安装教程：npm 一行命令安装、Google 账号登录、API Key 配置与国内代理设置](https://go.tinyfernpot.garden/guide/gemini-cli-anzhuang-jiaocheng.html)**

## 安装

- 需要 Node.js 20+
- `npm install -g @google/gemini-cli`（或 `npx @google/gemini-cli` 临时试用，macOS 可 `brew install gemini-cli`）
- 项目目录运行 `gemini`

## 登录方式

| 方式 | 适合 |
|---|---|
| Google 账号登录 | 个人，有免费额度 |
| `GEMINI_API_KEY` | 脚本、自动化 |
| Vertex AI | 企业团队 |

## 国内代理

终端默认不走系统代理。开客户端 **TUN 模式**，或设置：

- macOS / Linux：`export HTTPS_PROXY=http://127.0.0.1:7890`
- PowerShell：`$env:HTTPS_PROXY="http://127.0.0.1:7890"`

出口选台湾、日本、新加坡、美国，**香港不支持**。

---

## 云起机场：先试后买

「台湾原生家宽 · AI 专用」使用真实台湾住宅静态 IP，月付套餐出口固定不漂移，专门给 ChatGPT、Gemini、Claude 等 AI 服务使用。

- **免费试用**：6 小时 / 2GB，VPS 直连和台湾 AI 住宅各一次，不用付款。
- **1 天体验卡**：VPS 直连 ¥5 / 20GB；台湾原生家宽 · AI 专用 ¥10 / 10GB，24 小时。
- **AI 住宅月付**：新客首购 ¥88 / 月（之后 ¥100），每月 200GB。价格以官网为准。

Claude 账号需自备，限 Anthropic 支持的国家/地区使用。

👉 入口（发布页）：https://go.yqlink.top:8443/go/ · 完整版文章：https://go.tinyfernpot.garden/guide/gemini-cli-anzhuang-jiaocheng.html

[← 返回指南目录](README.md) · [返回仓库首页](../README.md)
