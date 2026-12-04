---
doc: mcp-guide
project: actora
owner_group: actora 组
maintainer: "@sftgroup"
updated: 2026-12-04
version: 1.0
status: active
frozen: false
---

# MCP 使用说明（`@actora/mcp`）

## 1. 端点与工具清单

| 端点 | 工具数 | 面向 |
| --- | --- | --- |
| `/mcp` | 52 | 平台全量 |
| `/mcp/platform` | 43 | 平台管理面 |
| `/mcp/tenant` | 9 | 租户面 |

## 2. 握手

| 项 | 值 |
| --- | --- |
| protocolVersion | `2024-11-05` |
| serverInfo.name | `actora-platform` |
| serverInfo.version | `0.2.0` |

## 3. 安装与配置

```bash
npm i -g @actora/mcp
export ACTORA_TOKEN=<bearer-token>
```

## 4. 鉴权

- 所有工具调用需 `ACTORA_TOKEN`（Bearer）；服务端校验租户与作用域。
- 租户面工具只能访问本租户资源。

## 5. 读写标注

- 只读工具（查询/列表）可安全重试。
- 变更/计费类工具不自动重放，需显式重试。
- 工具清单以 `tools/list` 动态发现为准，客户端不应硬编码。

## 6. 资源模板

- 长任务（Agent 运行）通过 SSE 推送进度事件。
- 调用失败返回 JSON-RPC 错误码：`-32601`（未知工具）、`-32602`（参数非法）、`-32603`（内部错误）。

## 7. 版本协商

- 升级 MCP 协议需保持 `initialize` 向后兼容。
- gateway 与 mcp 包版本对应见 `docs/modules/mcp/DEPLOY.md`。

## 8. 安全

- 令牌最小作用域；不写入日志。
- 端点契约见 `docs/integration/mcp-to-gateway.md`。
