# Clash for Windows 停更了还能用吗？替代客户端推荐与订阅迁移教程（Clash Verge Rev / FlClash / v2rayN）

> Clash for Windows（CFW）已停止更新，还能继续用吗？讲清停更带来的协议不支持和安全问题，对比 Clash Verge Rev、FlClash、v2rayN 等替代客户端，并给出从 CFW 迁移订阅、清理系统代理的完整步骤。
>
> 这是精简版。**完整图文版（含常见问题与更多步骤）：[Clash for Windows 停更了还能用吗？替代客户端推荐与订阅迁移教程（Clash Verge Rev / FlClash / v2rayN）](https://go.tinyfernpot.garden/guide/clash-for-windows-tingeng-tihuan.html)**

CFW 已停更（作者 2023 年底删库），旧内核**不支持 VLESS Reality、Hysteria2、TUIC、AnyTLS** 等新协议，也没有安全更新。网上的「最新版 / 汉化版」都是第三方重打包。

## 替代客户端

| 客户端 | 内核 | 适合 |
|---|---|---|
| Clash Verge Rev | mihomo | CFW 老用户首选 |
| FlClash | mihomo | 多平台统一 |
| Clash Party | mihomo | 喜欢细调 |
| v2rayN | Xray / sing-box / mihomo | 手动选节点 |

## 迁移

1. 复制订阅链接（或从机场用户中心重新复制）；
2. 退出 CFW，确认系统代理关闭；
3. 从官方 GitHub Releases 装新客户端；
4. 导入订阅、更新；
5. 先系统代理测试，需要时开 TUN。

## 清理

关闭 Windows 手动代理、卸载 Service Mode、删开机自启、删 `.config/clash`。

---

## 云起机场：先试后买

「台湾原生家宽 · AI 专用」使用真实台湾住宅静态 IP，月付套餐出口固定不漂移，专门给 ChatGPT、Gemini、Claude 等 AI 服务使用。

- **免费试用**：6 小时 / 2GB，VPS 直连和台湾 AI 住宅各一次，不用付款。
- **1 天体验卡**：VPS 直连 ¥5 / 20GB；台湾原生家宽 · AI 专用 ¥10 / 10GB，24 小时。
- **AI 住宅月付**：新客首购 ¥88 / 月（之后 ¥100），每月 200GB。价格以官网为准。

Claude 账号需自备，限 Anthropic 支持的国家/地区使用。

👉 入口（发布页）：https://go.yqlink.top:8443/go/ · 完整版文章：https://go.tinyfernpot.garden/guide/clash-for-windows-tingeng-tihuan.html

[← 返回指南目录](README.md) · [返回仓库首页](../README.md)
