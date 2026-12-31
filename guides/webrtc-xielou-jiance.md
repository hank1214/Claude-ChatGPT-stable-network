# WebRTC 泄露检测与解决：Chrome、Edge、Firefox 怎么防止真实 IP 暴露

> 开了代理，WebRTC 检测却显示本地真实 IP？讲清 WebRTC 泄露是什么、用 browserleaks / ipleak 怎么检测、结果怎么看，以及 Chrome、Edge、Firefox、手机端的具体解决方法和 TUN 模式的作用。
>
> 这是精简版。**完整图文版（含常见问题与更多步骤）：[WebRTC 泄露检测与解决：Chrome、Edge、Firefox 怎么防止真实 IP 暴露](https://go.tinyfernpot.garden/guide/webrtc-xielou-jiance.html)**

WebRTC 用 UDP 向 STUN 服务器探测地址。**系统代理不接管 UDP**，所以网站可能通过 WebRTC 读到你的真实公网 IP。

## 检测

开代理后访问 browserleaks.com/webrtc 或 ipleak.net，对比 WebRTC 栏和页面显示的出口 IP。

| WebRTC 显示 | 处理 |
|---|---|
| 与代理出口相同 | 不需要 |
| 只有 .local / 无 | 不需要 |
| 本地宽带公网 IP | **需要处理** |

## 解决

1. **TUN 模式**（最根本）：UDP 也走代理，不影响视频通话。
2. Chrome / Edge：WebRTC Network Limiter 或 WebRTC Leak Prevent 扩展，选「只用代理的连接」；组策略 `WebRtcIPHandling=disable_non_proxied_udp`。
3. Firefox：`about:config` 设 `media.peerconnection.ice.default_address_only=true`、`media.peerconnection.ice.proxy_only_if_behind_proxy=true`，或 `media.peerconnection.enabled=false`。

关掉 WebRTC 会影响网页会议和 AI 实时语音，优先用 TUN。

---

## 云起机场：先试后买

「台湾原生家宽 · AI 专用」使用真实台湾住宅静态 IP，月付套餐出口固定不漂移，专门给 ChatGPT、Gemini、Claude 等 AI 服务使用。

- **免费试用**：6 小时 / 2GB，VPS 直连和台湾 AI 住宅各一次，不用付款。
- **1 天体验卡**：VPS 直连 ¥5 / 20GB；台湾原生家宽 · AI 专用 ¥10 / 10GB，24 小时。
- **AI 住宅月付**：新客首购 ¥88 / 月（之后 ¥100），每月 200GB。价格以官网为准。

Claude 账号需自备，限 Anthropic 支持的国家/地区使用。

👉 入口（发布页）：https://go.yqlink.top:8443/go/ · 完整版文章：https://go.tinyfernpot.garden/guide/webrtc-xielou-jiance.html

[← 返回指南目录](README.md) · [返回仓库首页](../README.md)
