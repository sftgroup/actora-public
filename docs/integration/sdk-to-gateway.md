---
doc: integration-contract
project: actora
owner_group: actora 组
maintainer: "@sftgroup"
updated: 2026-12-04
version: 1.1
status: active
frozen: false
---

# sdk → gateway 集成契约

## 1. 范围

`actora-sdk`（`@actora/sdk 0.27.2`）为 Node/浏览器客户端库，封装 gateway 公共 HTTP API 与 MCP 连接。本契约覆盖 SDK 对 gateway 的请求/响应、错误与重试约定。

## 2. 传输与鉴权

| 项 | 约定 |
| --- | --- |
| Base URL | 默认 `PUBLIC_GATEWAY_URL`，可由 `new ActoraClient({ baseUrl })` 覆盖 |
| 认证 | SIWE 登录后持有 `access_token`；`Authorization: Bearer <token>` |
| API Key | 租户级 `api_key` 用于服务端调用，`Authorization: Bearer <api_key>` |
| 多链 | 链上读取通过 `src/chains`，地址来源 `actora-contracts/deployments/addresses.json` |
| 超时 | 默认请求超时由 SDK 配置，超时视为可重试失败 |

## 3. 主要能力映射

| SDK 能力 | 网关端点 | 说明 |
| --- | --- | --- |
| 认证 `auth` | `/api/v1/auth/challenge`、`/verify` | SIWE 登录，`X-Auth-Version: 2` |
| 会话 `conversation` | `/api/v1/agents/{id}/call`、SSE | 流式响应 |
| 支付 `payment` | `/api/v1/payments/info`、`/quote` | x402 支付与报价 |
| 订阅 `subscription` | `/api/v1/fiat/subscriptions` | 订阅查询 |
| MCP `mcp` | `/mcp`、`/mcp/platform`、`/mcp/tenant` | 连接器封装 |
| 证明 `proofs` | `/api/v1/proofs` | 执行证明 |
| 声誉 `reputation` | `/api/v1/reputation` 及链上合约 | 读写分离 |

## 4. 失败语义

| 分类 | 状态码 | SDK 行为 |
| --- | --- | --- |
| 参数错误 | 400 | 抛 `ValidationError`，不重试 |
| 未认证 | 401 | 抛 `AuthError`，提示重新登录 |
| 无权限 | 403 | 抛 `ForbiddenError`，不重试 |
| 需支付 | 402 | 抛 `PaymentRequiredError`，携带支付挑战 |
| 限流 | 429 | 按 `Retry-After` 退避重试 |
| 服务端错误 | 5xx | 指数退避重试（可配置） |

## 5. 重试与幂等

- SDK 仅对网络错误与 `429/5xx` 自动重试，默认最多 3 次，指数退避并尊重 `Retry-After`。
- 幂等写操作依赖服务端幂等键；SDK 不擅自重放计费类调用（`/call`、`/verify`）。
- 链上交易由调用方管理 nonce 与 gas，SDK 不自动重发交易。

## 6. 版本兼容

- SDK 版本 `0.27.x` 对应 gateway `/api/v1`；SDK 语义化版本（MAJOR.MINOR.PATCH）。
- 破坏性变更升 MAJOR，弃用先在 `UPGRADE.md` 标注一个 MINOR 周期。
- 兼容以 `docs/api/actora-gateway.openapi.yaml` 为准；SDK 与 gateway 的联调回归见 `actora-examples/e2e`。
- **支持线**：`0.27.x`（最新 0.27.2）；`< 0.25.0` 不再受支持（AA/按次 session API 已从网关删除）。
- **弃用中**：旧登录消息格式 `actora:auth:<timestamp>:<nonce>` —— 网关仅在请求未带
  `X-Auth-Version: 2` 时按旧格式验签；新接入必须使用 SIWE-lite。移除按破坏性变更公告。
- **npm 不可变**：已发布版本不回溯修改，兼容修复通过新版本发布。
