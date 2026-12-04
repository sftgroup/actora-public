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

# mcp → gateway 集成契约

## 1. 范围

`actora-mcp`（`@actora/mcp 0.2.3`）以 MCP 协议对接 gateway 的三个 MCP 端点，供 IDE/Agent 客户端调用平台能力。本契约覆盖握手、工具发现、调用语义与错误处理。

## 2. 端点

| 端点 | 工具数 | 用途 |
| --- | --- | --- |
| `/mcp` | 53 | 平台全量工具 |
| `/mcp/platform` | 44 | 平台管理面工具 |
| `/mcp/tenant` | 9 | 租户面工具 |

工具增减以 `gateway/mcp-tools.snapshot.json` 登记（`npm run mcp:inventory`，CI 漂移门禁），本表与之同 MR 更新。

## 3. 握手与鉴权

| 项 | 约定 |
| --- | --- |
| 协议版本 | 客户端请求 `protocolVersion`，受支持则回显，否则回落最新 `2024-11-05` |
| 服务标识 | `serverInfo.name` 按入口为 `actora-gateway` / `actora-platform` / `actora-tenant`，`version=0.2.2` |
| 鉴权 | `ACTORA_TOKEN`（Bearer）；服务端校验租户与作用域 |
| 传输 | JSON-RPC over HTTP（Streamable HTTP） |
| 请求标识 | 透传 `X-Request-Id` |

## 4. 交互流程

1. 客户端 `initialize` 握手，校验 `protocolVersion` 与 `serverInfo`。
2. `tools/list` 拉取工具清单（返回数量应与上表一致）。
3. `tools/call` 传入工具名与参数，读取结果。
4. 长任务通过 SSE 返回进度（如 Agent 运行）。

## 5. 失败语义

| 场景 | JSON-RPC / HTTP | mcp 行为 |
| --- | --- | --- |
| 未知工具 | `-32601` | 返回错误，不重试 |
| 参数非法 | `-32602` | 返回错误，提示修正 |
| 未认证 | 401 | 提示配置 `ACTORA_TOKEN` |
| 限流 | 429 | 按 `Retry-After` 退避 |
| 上游异常 | `-32603` / 5xx | 有限重试后报错 |

## 6. 重试与幂等

- 只读工具可安全重试；计费/变更类工具不做自动重放。
- 重试上限 3 次，遵守 `Retry-After`。

## 7. 版本兼容

- `initialize` 协商：受支持版本回显；不支持时服务端回落最新版本，客户端应校验并在不支持时终止（`@actora/mcp` 抛错）。
- 工具增删以 `tools/list` 为准，客户端应动态发现而非硬编码清单。
- gateway 与 mcp 包版本对应见 `docs/modules/mcp/DEPLOY.md`。
