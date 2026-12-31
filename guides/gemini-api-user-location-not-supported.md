# Gemini API 报错「User location is not supported for the API use」是什么意思？原因与排查（2027 最新）

> 调用 Gemini API、Gemini CLI 或 AI Studio 时提示 User location is not supported for the API use（400 FAILED_PRECONDITION）？讲清报错含义、Google 官方可用地区名单、Colab 按实例所在地判断的特殊情况，以及和免费层资格、计费报错的区别与排查步骤。
>
> 这是精简版。**完整图文版（含常见问题与更多步骤）：[Gemini API 报错「User location is not supported for the API use」是什么意思？原因与排查（2027 最新）](https://go.tinyfernpot.garden/guide/gemini-api-user-location-not-supported.html)**

## 报错含义

`400 FAILED_PRECONDITION` + `User location is not supported for the API use.` = Google 判断请求来自 Gemini API 不提供服务的地区。和 Key 是否有效无关。

官方名单：aistudio.google.com/docs/available-regions。截至 2026-12：台湾、日本、新加坡、美国等在名单内；中国大陆、香港、澳门不在。Colab 按实例所在地判断（`!curl ipinfo.io`）。

> 本文只讲报错含义与网络排查。服务是否可用由平台按使用者实际所在地决定，不提供规避地区限制的方法。

## 和相似报错的区别

| 报错 | 意思 |
|---|---|
| FAILED_PRECONDITION + User location is not supported | 地区不在服务范围 |
| FAILED_PRECONDITION（无地区字样） | 常见是计费未开通 |
| 免费层资格不符 | 按项目判断，新建 Key 无效 |
| API_KEY_INVALID | Key 无效 |

## 排查步骤

1. 在报错的同一环境执行 `curl -s https://ipinfo.io` 看 country。
2. 确认 SDK / CLI 读取了 `HTTPS_PROXY`（IDE、Docker、WSL 各自独立）。
3. `curl "https://generativelanguage.googleapis.com/v1beta/models?key=$GEMINI_API_KEY"` 复现。
4. Google 相关域名固定走同一出口，不要自动测速换地区。
5. 对照上表排除计费 / 免费层问题。

---

## 云起机场：先试后买

「台湾原生家宽 · AI 专用」是真实台湾住宅静态 IP，月付套餐出口固定不漂移。各 AI 服务请遵守其条款与支持地区政策，账号状态由平台决定。

- **免费试用**：6 小时 / 2GB，VPS 直连和台湾 AI 住宅各一次，不用付款。
- **1 天体验卡**：VPS 直连 ¥5 / 20GB；台湾原生家宽 · AI 专用 ¥10 / 10GB，24 小时。
- **AI 住宅月付**：新客首购 ¥88 / 月（之后 ¥100），每月 200GB。价格以官网为准。

Claude 账号需自备，限 Anthropic 支持的国家/地区使用。

👉 官网：https://go.tinyfernpot.garden/?utm_source=github&utm_medium=guide · 完整版文章：https://go.tinyfernpot.garden/guide/gemini-api-user-location-not-supported.html

[← 返回指南目录](README.md) · [返回仓库首页](../README.md)
