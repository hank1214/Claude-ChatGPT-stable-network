# Codex 下载安装与使用教程：官网入口、CLI / 桌面 App / VS Code 插件，国内网络怎么设置

> OpenAI Codex 官网在哪、怎么下载安装？讲清 Codex CLI、桌面 App、IDE 插件和云端 Codex 的区别，npm / Homebrew 安装命令，ChatGPT 账号登录，以及国内使用时代理、TUN 和常见报错的处理。
>
> 这是精简版。**完整图文版（含常见问题与更多步骤）：[Codex 下载安装与使用教程：官网入口、CLI / 桌面 App / VS Code 插件，国内网络怎么设置](https://go.tinyfernpot.garden/guide/codex-xiazai-anzhuang-jiaocheng.html)**

Codex 有四种形态：**CLI、桌面 App、IDE 插件、云端 Codex（chatgpt.com/codex）**。开发者首选 CLI。

## 安装

- npm（全平台）：`npm install -g @openai/codex`，项目目录运行 `codex`
- macOS：`brew install --cask codex`
- Windows 原生可用，兼容问题多时改用 WSL

## 登录

用 ChatGPT 账号登录（推荐）或 API Key。浏览器授权和终端要走同一网络出口。

## 国内网络

1. 代理客户端开 **TUN 模式**，终端自动走代理；
2. 或设置 `HTTPS_PROXY=http://127.0.0.1:7890`；
3. 出口选 OpenAI 支持的地区，**长期固定一个节点**。

## 常见报错

| 现象 | 处理 |
|---|---|
| stream disconnected | 开 TUN、换稳定节点 |
| unsupported_country_region_territory | 换支持地区出口 |
| 429 | 等额度重置、降低并发 |

---

## 云起机场：先试后买

「台湾原生家宽 · AI 专用」使用真实台湾住宅静态 IP，月付套餐出口固定不漂移，专门给 ChatGPT、Gemini、Claude 等 AI 服务使用。

- **免费试用**：6 小时 / 2GB，VPS 直连和台湾 AI 住宅各一次，不用付款。
- **1 天体验卡**：VPS 直连 ¥5 / 20GB；台湾原生家宽 · AI 专用 ¥10 / 10GB，24 小时。
- **AI 住宅月付**：新客首购 ¥88 / 月（之后 ¥100），每月 200GB。价格以官网为准。

Claude 账号需自备，限 Anthropic 支持的国家/地区使用。

👉 入口（发布页）：https://go.yqlink.top:8443/go/ · 完整版文章：https://go.tinyfernpot.garden/guide/codex-xiazai-anzhuang-jiaocheng.html

[← 返回指南目录](README.md) · [返回仓库首页](../README.md)
