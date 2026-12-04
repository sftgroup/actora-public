---
doc: user-guide
project: actora
owner_group: actora 组
maintainer: "@sftgroup"
updated: 2026-12-04
version: 1.1
status: active
frozen: false
---

# Actora 用户手册

面向最终用户与发布者的操作指引，站址 `https://actora.codes`。

## 1. 钱包登录

1. 连接钱包（浏览器扩展或 WalletConnect）。
2. 站点发起 SIWE 挑战，钱包签名。
3. 签名校验通过后签发访问令牌（有效期 `expires_in` 秒），过期重新登录。

## 2. 浏览与铸造

- 在开发者门户浏览 Agent 列表与详情。
- 通过铸造流程创建自己的 Agent（链上身份 + 元数据），确认交易后等待同步。

## 3. 订阅

- 选择套餐（plan）发起订阅；支持链上支付与法币订阅。
- 在账户页查看订阅状态与到期时间。

## 4. 调用 Agent

- 在页面或通过 SDK/MCP 调用 Agent。
- 若返回支付挑战（x402），按提示完成支付后重试。

## 5. 法币与发布者链接

- 法币订阅通过 Stripe 完成，状态经 webhook 回写。
- 发布者可自备收款链接（平台不代收），在发布设置中配置。

## 6. 排障

| 现象 | 处理 |
| --- | --- |
| 登录失败 | 确认网络与钱包签名；刷新重试 |
| 401 | 令牌过期，重新登录 |
| 403 | 无权限或域名限制，检查访问地址 |
| 402 | 需支付，完成支付后重试 |
| 429 | 请求过频，稍后重试 |
| 页面异常 | 刷新；持续异常联系支持 |

## 7. 联系

- 问题反馈：GitHub Issue（`@sftgroup`）。
