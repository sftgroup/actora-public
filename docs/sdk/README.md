---
doc: sdk-guide
project: actora
owner_group: actora 组
maintainer: "@sftgroup"
updated: 2026-12-04
version: 1.0
status: active
frozen: false
---

# SDK 使用说明（`@actora/sdk`）

## 1. 语言与版本矩阵

| 项 | 版本 |
| --- | --- |
| 包名 | `@actora/sdk` |
| 当前版本 | 0.27.2 |
| Node.js | 22.x |
| TypeScript | 5.5.x |
| 运行时 | Node 与浏览器（ESM/CJS 双导出） |
| 对应网关 | `/api/v1`（gateway 0.2.0） |

## 2. 安装

```bash
npm i @actora/sdk
```

## 3. 三行可跑示例

```ts
import { ActoraClient } from '@actora/sdk'
const client = new ActoraClient({ baseUrl: 'https://actora.codes' })
console.log(await client.health())
```

## 4. 能力模块

| 模块 | 说明 |
| --- | --- |
| `auth` | SIWE 登录（`X-Auth-Version: 2`） |
| `conversation` | Agent 会话与 SSE 流式 |
| `payment` | x402 报价与支付 |
| `subscription` | 订阅查询 |
| `mcp` | MCP 三个端点连接器 |
| `proofs` | 执行证明 |
| `reputation` | 声誉读写 |
| `chains` | 多链读取，地址来自 `deployments/addresses.json` |

## 5. API 参考

- 生成的 API 参考以 `docs/api/actora-gateway.openapi.yaml` 为准。
- 端点语义见 `docs/integration/sdk-to-gateway.md`。

## 6. 错误与重试

- 错误类型：`ValidationError`(400)、`AuthError`(401)、`ForbiddenError`(403)、`PaymentRequiredError`(402)。
- 仅对网络错误与 `429/5xx` 自动重试，默认 3 次，尊重 `Retry-After`。
- 计费类调用（`/call`、`/verify`）不自动重放。

## 7. 弃用策略

- 语义化版本；破坏性变更升 MAJOR。
- 弃用先在 `UPGRADE.md` 标注一个 MINOR 周期。

## 8. 示例仓库

- 可运行示例：`actora-examples/examples/`（`sdk-chain-read.ts`、`sdk-create-plan.ts`、`sdk-chat-byok.ts`、`sdk-mcp-dapp.ts`）。
- 端到端：`actora-examples/e2e/`。
