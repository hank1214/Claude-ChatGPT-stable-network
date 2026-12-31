# IP 纯净度怎么检测？ippure、ping0 结果逐项看懂，AI 用户该看哪几项

> IP 纯净度检测怎么做、结果怎么看？逐项解释 ippure、ping0 等工具里的纯净度分数、IP 类型、原生 IP / 广播 IP、风控值和共享人数，给出用 ChatGPT、Claude 等 AI 服务前的判断标准与常见误区。
>
> 这是精简版。**完整图文版（含常见问题与更多步骤）：[IP 纯净度怎么检测？ippure、ping0 结果逐项看懂，AI 用户该看哪几项](https://go.tinyfernpot.garden/guide/ip-chunjingdu-jiance.html)**

IP 纯净度不是官方指标，而是 **IP 类型、是否原生、风险记录、共享程度** 几项的统称。AI 平台的风控也参考类似数据。

## 检测结果怎么看

| 字段 | 怎么看 |
|---|---|
| IP 类型 | 最重要。家庭宽带 / 住宅最好，IDC / Hosting 是机房 |
| 原生 / 广播 | 广播 IP 注册地与实际位置不一致，容易被识别 |
| 风控值 / 欺诈分 | 越低越好，不同网站刻度不同，不要跨站比较 |
| 共享人数 | 估算值，数字大说明是热门共享出口 |

## 5 分钟检测流程

1. 测试时切到全局模式，确保检测网站和 AI 网站走同一个出口。
2. 测两三个网站（ippure、ping0.cc、scamalytics），以多数结论为准。
3. 用 browserleaks.com / ipleak.net 测 IPv6、DNS、WebRTC 泄露。
4. 断开重连、隔一两小时再测，确认出口固定。

## 判断标准

- 必须：地区受支持、没有泄露。
- 强烈建议：住宅 IP、出口固定。
- 加分：原生 IP、风控值低、共享少。

**固定往往比分数更重要**：分数再高、每几分钟换一个出口，对 AI 账号反而不友好。

---

## 云起机场：先试后买

「台湾原生家宽 · AI 专用」使用真实台湾住宅静态 IP，月付套餐出口固定不漂移，专门给 ChatGPT、Gemini、Claude 等 AI 服务使用。

- **免费试用**：6 小时 / 2GB，VPS 直连和台湾 AI 住宅各一次，不用付款。
- **1 天体验卡**：VPS 直连 ¥5 / 20GB；台湾原生家宽 · AI 专用 ¥10 / 10GB，24 小时。
- **AI 住宅月付**：新客首购 ¥88 / 月（之后 ¥100），每月 200GB。价格以官网为准。

Claude 账号需自备，限 Anthropic 支持的国家/地区使用。

👉 入口（发布页）：https://go.yqlink.top:8443/go/ · 完整版文章：https://go.tinyfernpot.garden/guide/ip-chunjingdu-jiance.html

[← 返回指南目录](README.md) · [返回仓库首页](../README.md)
