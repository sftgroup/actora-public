---
doc: deploy
project: actora
owner_group: actora 组
maintainer: "@sftgroup"
updated: 2026-12-04
version: 1.0
status: active
frozen: false
---

# examples 使用与发布说明

## 环境与依赖

| 项 | 值 |
|----|----|
| 包名 | `@actora/examples`（`private: true`） |
| 当前版本 | `0.1.0` |
| 依赖 | `@actora/sdk` 0.27.2、`@actora/mcp` 0.2.3、viem |
| 运行时 | Node.js ≥ 20 |

## 使用步骤

```bash
cd actora-examples
npm install
npm run typecheck
npm run example:chain-read
PRIVATE_KEY=0x... npm run example:create-plan
npm run example:chat-byok
```

`e2e/` 依赖已部署的网关与前端：

```bash
cd e2e
npm ci
cp .env.example .env
npm run ui-audit
npm run chat
```

## 配置项

| Key | 说明 | 必填 | 默认 | 是否敏感 |
|-----|------|------|------|----------|
| `PRIVATE_KEY` | 创建套餐 / 订阅签名 | 否 | — | 是 |
| `GATEWAY_URL` | 网关地址 | 否 | `https://actora.codes` | 否 |
| `RPC_URL` | 读链 RPC | 否 | BSC 公共节点 | 否 |
| `LLM_API_KEY` | BYOK 对话 | 否 | — | 是 |

## 回滚

本仓不部署，只随版本更新。回滚到上一版：

```bash
cd actora-examples
git fetch --tags
git checkout <上一个 tag>
npm ci
npm run typecheck
```

## 健康检查

```bash
npm run typecheck
npm run example:chain-read
```

期望：类型检查通过；只读示例输出 Agent 列表与套餐，无链上写操作。

## 日志与监控

- CI 对全部示例执行 `tsc --noEmit`，防止随 SDK / MCP 演进失效。
- E2E 失败时按 `e2e/.env` 中的目标地址排查网关与前端。

## 变更记录

| 日期 | 变更 |
|------|------|
| 2026-12-04 | 建立模块使用文档 |
| 2026-11-29 | 升级 SDK 0.27.2 / MCP 0.2.3 |
