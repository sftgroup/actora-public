---
doc: integration-contract
project: actora
owner_group: actora 组
maintainer: "@sftgroup"
updated: 2026-12-04
version: 1.0
status: active
frozen: false
---

# web → gateway 集成契约

## 1. 范围

`actora-web`（`@actora/web 1.0.0`，Next 16.4.6）作为浏览器前端，经网关公共 HTTP API 读写平台数据。本契约只覆盖 web 对 gateway 的调用边界，不包含 web 自身的服务端渲染逻辑。

## 2. 传输与鉴权

| 项 | 约定 |
| --- | --- |
| Base URL | 浏览器：`https://actora.codes`（同源反代）；服务端：`PUBLIC_GATEWAY_URL` |
| 认证 | 钱包登录：`GET /api/v1/auth/challenge` → `POST /api/v1/auth/verify` 获取 `access_token` |
| 令牌 | `Authorization: Bearer <access_token>`，`expires_in` 秒后过期，过期需重新走 challenge |
| SIWE 版本 | 登录需携带 `X-Auth-Version: 2` |
| 内容类型 | `application/json; charset=utf-8` |
| 请求标识 | 透传 `X-Request-Id`（缺失由网关生成），日志可追溯 |

## 3. 主要交互

| 场景 | 端点 | 方法 | 输入 | 输出 |
| --- | --- | --- | --- | --- |
| 登录挑战 | `/api/v1/auth/challenge` | GET | `address`、`origin` | `challenge/message/version/domain/uri/issued_at/timestamp/nonce` |
| 登录校验 | `/api/v1/auth/verify` | POST | `wallet_address/signature/nonce/intent?` | `access_token/expires_in/tenant/api_key/is_new` |
| 健康探活 | `/api/v1/health` | GET | — | `status=ok` 或 `degraded` |
| Agent 列表 | `/api/v1/agents` | GET | 分页参数 | Agent 列表 |
| Agent 调用 | `/api/v1/agents/{id}/call` | POST | 调用入参 | 运行结果或 `402` 支付挑战 |
| 支付信息 | `/api/v1/payments/info` | GET | — | `rails/x402/stablecoin/chains` |
| 报价 | `/api/v1/payments/quote` | GET | `url` | `{free:true,status}` 或 `{free:false,challenge}` |
| 订阅查询 | `/api/v1/fiat/subscriptions` | GET | `subscriber` | `{subscriptions:[...]}` |

## 4. 失败语义

| 状态码 | 语义 | web 处理 |
| --- | --- | --- |
| 400 | 参数校验失败 | 展示字段错误，不重试 |
| 401 | 未认证 / 令牌过期 | 清除本地令牌，重新 challenge |
| 403 | 拒绝（Host 不在白名单、归属不符） | 提示无权限，不重试 |
| 402 | 需支付（x402） | 触发支付流程，不自动重试 |
| 429 | 限流 | 读取 `Retry-After`，退避重试 |
| 5xx | 网关/上游异常 | 有限重试，超限提示稍后再试 |

## 5. 重试与幂等

- 仅对 `429`、`502`、`503`、`504` 做指数退避重试，上限 3 次；`400/401/402/403` 不重试。
- 写操作（`/auth/verify`、`/agents/{id}/call`）不做客户端自动重试，避免重复计费；需要重试时由用户显式触发。
- 读接口天然幂等，可安全重试。

## 6. 版本兼容

- 网关公共 API 前缀统一 `/api/v1`；破坏性变更需新增版本前缀并保留旧版过渡期。
- web 与 gateway 的兼容以 `docs/api/actora-gateway.openapi.yaml` 为准；字段新增向后兼容，字段删除/语义变更视为破坏性变更。
- 上线顺序：gateway 先于 web（见 `docs/modules/web/DEPLOY.md`）。
