---
doc: architecture
project: actora
owner_group: actora 组
maintainer: "@sftgroup"
updated: 2026-12-04
version: 1.1
status: active
frozen: false
---

# Actora 架构总览

## 一、系统上下文

```text
终端用户 / 开发者
   │
   ├── 浏览器 ──► actora-web（Next.js）
   │                 │ REST / SSE
   │                 ▼
   ├── SDK ──────► actora-gateway（REST / JSON-RPC）
   │                 │
   ├── MCP 客户端 ─► /mcp、/mcp/platform、/mcp/tenant
   │                 │
   │                 ├── PostgreSQL（业务库）
   │                 ├── Redis（限流 / 会话 / 幂等）
   │                 └── 链 RPC（BSC / Ethereum / Base / Sepolia）
   │
   └── 链上钱包 ──► contracts（IdentityRegistry / SubscriptionManager / 信誉 / 结算）
```

## 二、模块职责

| 模块 | 职责 | 对外接口 |
|------|------|----------|
| contracts | Agent 身份、订阅、A2A、信誉、结算合约 | 链上 ABI / 事件 |
| gateway | 钱包登录、Agent 运行时、计费、限流、链上索引、MCP 服务 | REST `/api/v1/*`、JSON-RPC `/mcp`、`/rpc`、`/bundler` |
| web | 开发者门户：浏览、铸造、身份/信誉、订阅、控制台与文档 | 浏览器页面 |
| sdk | 链上读写与托管对话客户端 | npm `@actora/sdk` |
| mcp | 远程 MCP 工具客户端 | npm `@actora/mcp` |
| examples | 可运行示例与 E2E | 示例脚本 |

## 三、网关内部分层

| 层 | 组成 | 说明 |
|----|------|------|
| 接入层 | helmet、CORS、全局限流、`accessLog`、body parser | 先于业务路由执行 |
| 鉴权层 | `authMiddleware`、`apiKeyAuth`、`tenantRateLimiter` | 钱包 JWT / `X-Api-Key` |
| 路由层 | `/api/v1/*`、`/mcp*`、`/rpc`、`/bundler` | 按发布单元代理 |
| 领域服务 | agents、payments、x402、fiat、receipts、reputation、skills | `src/services/` |
| 持久化 | PostgreSQL、Redis | `src/lib/db.ts`、`rate-limiter.ts` |
| 链交互 | `chain-config`、`chain-data-reader`、indexer | 多链 RPC |

发布单元：`actora-gateway`（壳层，cluster×2，`:3090`）与 `actora-u3`（MCP + 链上只读，fork×1，`:3093`）；可选 `u1/u2/g2/g3/g4/g5` 由 `P4_ENABLE_UNITS` / `P6_ENABLE_UNITS` 显式启用。

## 四、关键数据流

1. 登录：`GET /api/v1/auth/challenge` → 钱包签名 → `POST /api/v1/auth/verify` → JWT + 一次性 API Key。
2. Agent 调用：`POST /api/v1/agents/:id/call` → 鉴权 / 配额 → 链上或托管执行 → 回执与用量。
3. 订阅：链上 `subscribe` → 网关索引 `SubscriptionManager` 事件 → `subscription_plans` / 订阅状态。
4. 法币：平台自营套餐走 Stripe；Agent 订阅由发布者自备收款链接，经 `POST /publisher-webhook/...` 验签落 `fiat_subscriptions`。
5. x402：`402` challenge → 链上付款 → `POST /api/v1/payments/verify` 验证 tx → 计入余额 / 回执。
6. MCP：`/mcp*` 经 U3 处理，`initialize` / `tools/list` 匿名可用，写工具需 Bearer token。

## 五、安全边界

- 钱包登录使用 EIP-191 签名 + 5 分钟挑战 + Redis 跨 worker 存储；JWT 为 HS256。
- `hostGuard` fail-closed；伪造 Host 返回 403。
- 逐路由限流（如 auth 30/min/IP），Cluster×2 时按实例合计约 2 倍。
- tokenURI 与出站 URL 统一经 `inspectUrl` / `assertSafeSkillEndpoint` 校验，拒绝内网与危险地址。
- 法币 webhook 验签后才落库；支付写端点要求 `Idempotency-Key`，生产禁止内存幂等。
- 合约权限仅 `onlyOwner`；2026-11-01 起三链 27 合约 owner 已轮换至冷钱包。

## 六、版本与发布

- 版本：gateway `0.2.0`、web `1.0.0`、sdk `0.27.2`、mcp `0.2.3`、examples `0.1.0`。
- 制品不可变：网关 `gateway-<sha12>.tgz`、前端 `fe-<sha12>.tgz`；镜像按 `:<sha>` 标记，禁止 `latest`。
- 公开仓是私有主仓的只读镜像；官方发布与部署只在私有主仓执行。详见 [ADR 0001](../adr/0001-public-mirror-private-main.md)。
