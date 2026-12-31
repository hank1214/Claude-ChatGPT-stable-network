# Google Antigravity 国内怎么用？代理设置、登录卡住与「不支持所在地区」的处理

> Google Antigravity（反重力）在国内打开后登录卡住、Agent 一直转圈、提示账号不符合条件或所在地区不可用？讲清 Antigravity 的网络请求有哪些、为什么推荐 TUN 模式、代理设置方法、谷歌账号地区检查与排查顺序。
>
> 这是精简版。**完整图文版（含常见问题与更多步骤）：[Google Antigravity 国内怎么用？代理设置、登录卡住与「不支持所在地区」的处理](https://go.tinyfernpot.garden/guide/antigravity-guonei-daili.html)**

Antigravity 的网络请求分四类：界面 / 扩展、浏览器登录、**后台 Agent 模型请求**、Agent 执行的命令。只要一类没走代理，就会「界面能开、Agent 不动」。

## 推荐：TUN 模式

Clash Verge Rev 打开「虚拟网卡模式」（Windows 先装服务模式），系统所有进程都被接管。

## 不开 TUN 时

1. 设置搜 `proxy`，Http: Proxy 填 `http://127.0.0.1:端口`。
2. 系统环境变量加 `HTTPS_PROXY` / `HTTP_PROXY`，完全退出重开。
3. 打开系统代理。仍转圈就改用 TUN。

## 登录卡住

浏览器与 Antigravity 同一出口；授权后允许「打开 Antigravity」弹窗；必要时换 Chrome 为默认浏览器。

## 「not eligible … not available in your location」

1. 出口 IP 在支持地区。
2. 谷歌账号关联地区：`policies.google.com/terms` 查看，不支持就用 `country-association-form` 申请。
3. Workspace / 未满 18 岁账号可能受限，换个人 Gmail。

---

## 云起机场：先试后买

「台湾原生家宽 · AI 专用」使用真实台湾住宅静态 IP，月付套餐出口固定不漂移，专门给 ChatGPT、Gemini、Claude 等 AI 服务使用。

- **免费试用**：6 小时 / 2GB，VPS 直连和台湾 AI 住宅各一次，不用付款。
- **1 天体验卡**：VPS 直连 ¥5 / 20GB；台湾原生家宽 · AI 专用 ¥10 / 10GB，24 小时。
- **AI 住宅月付**：新客首购 ¥88 / 月（之后 ¥100），每月 200GB。价格以官网为准。

Claude 账号需自备，限 Anthropic 支持的国家/地区使用。

👉 入口（发布页）：https://go.yqlink.top:8443/go/ · 完整版文章：https://go.tinyfernpot.garden/guide/antigravity-guonei-daili.html

[← 返回指南目录](README.md) · [返回仓库首页](../README.md)
