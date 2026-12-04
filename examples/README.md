---
doc: examples-index
project: actora
owner_group: actora 组
maintainer: "@sftgroup"
updated: 2026-12-04
version: 1.0
status: active
frozen: false
---

# 示例索引

可运行示例位于 `actora-examples` 模块（`@actora/examples 0.1.0`）。

## 示例一览

| 文件 | 说明 |
| --- | --- |
| `examples/sdk-chain-read.ts` | 通过 SDK 读取链上状态 |
| `examples/sdk-create-plan.ts` | 创建订阅计划 |
| `examples/sdk-chat-byok.ts` | 自带密钥（BYOK）发起会话 |
| `examples/sdk-mcp-dapp.ts` | 通过 MCP 连接 dApp 能力 |
| `e2e/` | 端到端脚本（`ui-audit`、`studio-flow`、`chat`） |

## 运行

```bash
cd actora-examples
npm ci
npm run typecheck
```

具体环境变量与参数见各文件头注释与 `actora-examples/README.md`。

## 约定

- 示例代码随 SDK 版本更新；破坏性变更在 SDK `UPGRADE.md` 记录。
- 示例不得包含真实密钥或生产凭据。
