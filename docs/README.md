---
doc: index
project: actora
owner_group: actora 组
maintainer: "@sftgroup"
updated: 2026-12-04
version: 1.0
status: active
frozen: false
---

# docs/ 子索引

> 本文件是 `docs/` 目录的导航子索引；全量文档清单与按组/按读者入口以根级 [INDEX.md](../INDEX.md) 为唯一入口。新增文档须在同一提交内登记 `INDEX.md`。

## 一、产品与商业

| 文档 | 路径 | 说明 |
| --- | --- | --- |
| 统一 PRD（草案） | [prd/PRD.md](prd/PRD.md) | 11 段统一产品需求，状态 draft |
| 对外商业化介绍 | [business/commercial-overview.md](business/commercial-overview.md) | 面向客户/合作伙伴，8 段，价格只写公开口径 |

## 二、架构与数据

| 文档 | 路径 | 说明 |
| --- | --- | --- |
| 架构总览 | [architecture/overview.md](architecture/overview.md) | 模块边界与核心链路 |
| 数据模型 | [data-model.md](data-model.md) | 持久化实体与迁移约定 |

## 三、接口与集成

| 文档 | 路径 | 说明 |
| --- | --- | --- |
| 网关 API 契约 | [api/actora-gateway.openapi.yaml](api/actora-gateway.openapi.yaml) | OpenAPI 3.1 契约 |
| web→gateway | [integration/web-to-gateway.md](integration/web-to-gateway.md) | 前端与网关契约 |
| sdk→gateway | [integration/sdk-to-gateway.md](integration/sdk-to-gateway.md) | SDK 与网关契约 |
| mcp→gateway | [integration/mcp-to-gateway.md](integration/mcp-to-gateway.md) | MCP 与网关契约 |
| gateway→contracts | [integration/gateway-to-contracts.md](integration/gateway-to-contracts.md) | 网关与合约契约 |

## 四、模块部署

| 模块 | 路径 |
| --- | --- |
| contracts | [modules/contracts/DEPLOY.md](modules/contracts/DEPLOY.md) |
| gateway | [modules/gateway/DEPLOY.md](modules/gateway/DEPLOY.md) |
| web | [modules/web/DEPLOY.md](modules/web/DEPLOY.md) |
| sdk | [modules/sdk/DEPLOY.md](modules/sdk/DEPLOY.md) |
| mcp | [modules/mcp/DEPLOY.md](modules/mcp/DEPLOY.md) |
| examples | [modules/examples/DEPLOY.md](modules/examples/DEPLOY.md) |

## 五、值班与演练

| 文档 | 路径 | 说明 |
| --- | --- | --- |
| 健康异常 | [runbook/gateway-health.md](runbook/gateway-health.md) | 症状 → 判断 → 操作 → 验证 → 升级 |
| 限流 429 | [runbook/rate-limit.md](runbook/rate-limit.md) | 限流与重试 |
| 链 RPC 异常 | [runbook/chain-rpc.md](runbook/chain-rpc.md) | 链同步与 RPC 故障 |
| 发布回滚 | [runbook/deploy-rollback.md](runbook/deploy-rollback.md) | 发布与回滚入口 |
| 演练记录 2026-12-04 | [runbook/drill-2026-12-04.md](runbook/drill-2026-12-04.md) | 四场景演练与复测 |

## 六、SDK / MCP / 用户手册 / 决策

| 文档 | 路径 | 说明 |
| --- | --- | --- |
| SDK 文档 | [sdk/README.md](sdk/README.md) | SDK 使用与版本 |
| MCP 文档 | [mcp/README.md](mcp/README.md) | MCP 接入与工具面 |
| 用户手册 | [user-guide/README.md](user-guide/README.md) | 终端用户指南 |
| ADR 0001 | [adr/0001-public-mirror-private-main.md](adr/0001-public-mirror-private-main.md) | 公开镜像与私有主仓决策 |
