---
doc: index
project: actora
owner_group: actora 组
maintainer: "@sftgroup"
updated: 2026-12-05
version: 1.4
status: active
frozen: false
---

# Actora 文档索引

> 新增文档必须在同一 MR / 同一提交内登记本表；归档卷逐卷登记并标注「只追加」。

## 一、全量文档清单

| 文档 | 路径 | 读者 | 维护组 | 更新频率 | 最后更新 |
|------|------|------|--------|----------|----------|
| 项目门面 | [README.md](README.md) | 所有人 | actora 组 | 低 | 2026-12-04 |
| 文档索引 | [INDEX.md](INDEX.md) | 所有人 | actora 组 | 每次新增文档 | 2026-12-04 |
| 组织与归属 | [OWNERS.md](OWNERS.md) | 项目内 | actora 组 | 组织变更时 | 2026-12-04 |
| 代码归属 | [CODEOWNERS](CODEOWNERS) | 项目内 | actora 组 | 组织变更时 | 2026-12-04 |
| 任务清单（在办） | [TASKLIST.md](TASKLIST.md) | 项目内 | actora 组 | 每日 | 2026-12-04 |
| 归档卷 2026（只追加） | [TASKLIST-ARCHIVE-2026.md](TASKLIST-ARCHIVE-2026.md) | 追溯 / 统计 | actora 组 | 每次归档 | 2026-12-04 |
| 里程碑 | [PROGRESS.md](PROGRESS.md) | 管理层 / 项目内 | actora 组 | 每周 | 2026-12-04 |
| 部署总览 | [DEPLOY.md](DEPLOY.md) | 运维 / 值班 | actora 组 | 每次上线变更 | 2026-12-04 |
| CI 八阶段 | [.gitlab-ci.yml](.gitlab-ci.yml) | 开发 / 运维 | actora 组 | 随变更 | 2026-12-04 |
| MR 模板 | [.gitlab/merge_request_templates/default.md](.gitlab/merge_request_templates/default.md) | 开发 | actora 组 | 随变更 | 2026-12-04 |
| contracts 部署 | [docs/modules/contracts/DEPLOY.md](docs/modules/contracts/DEPLOY.md) | 运维 / 合约开发 | actora 组 | 每次部署 | 2026-12-04 |
| gateway 部署 | [docs/modules/gateway/DEPLOY.md](docs/modules/gateway/DEPLOY.md) | 运维 / 值班 | actora 组 | 每次上线变更 | 2026-12-04 |
| web 部署 | [docs/modules/web/DEPLOY.md](docs/modules/web/DEPLOY.md) | 运维 / 前端 | actora 组 | 每次上线变更 | 2026-12-04 |
| sdk 部署 | [docs/modules/sdk/DEPLOY.md](docs/modules/sdk/DEPLOY.md) | 运维 / SDK 维护 | actora 组 | 每次发布 | 2026-12-04 |
| mcp 部署 | [docs/modules/mcp/DEPLOY.md](docs/modules/mcp/DEPLOY.md) | 运维 / MCP 维护 | actora 组 | 每次发布 | 2026-12-04 |
| examples 部署 | [docs/modules/examples/DEPLOY.md](docs/modules/examples/DEPLOY.md) | 开发 | actora 组 | 随版本 | 2026-12-04 |
| 网关 API 契约 | [docs/api/actora-gateway.openapi.yaml](docs/api/actora-gateway.openapi.yaml) | 开发 / 外部调用 | actora 组 | 随接口变更 | 2026-12-04 |
| web→gateway 契约 | [docs/integration/web-to-gateway.md](docs/integration/web-to-gateway.md) | 前端 / 网关 | actora 组 | 随接口变更 | 2026-12-04 |
| sdk→gateway 契约 | [docs/integration/sdk-to-gateway.md](docs/integration/sdk-to-gateway.md) | SDK / 网关 | actora 组 | 随接口变更 | 2026-12-04 |
| mcp→gateway 契约 | [docs/integration/mcp-to-gateway.md](docs/integration/mcp-to-gateway.md) | MCP / 网关 | actora 组 | 随协议变更 | 2026-12-04 |
| gateway→contracts 契约 | [docs/integration/gateway-to-contracts.md](docs/integration/gateway-to-contracts.md) | 网关 / 合约 | actora 组 | 随合约变更 | 2026-12-04 |
| 数据模型 | [docs/data-model.md](docs/data-model.md) | 开发 / 运维 | actora 组 | 随迁移变更 | 2026-12-04 |
| 架构总览 | [docs/architecture/overview.md](docs/architecture/overview.md) | 所有人 | actora 组 | 随架构变更 | 2026-12-04 |
| 产品需求（统一 PRD v1.1，11 段） | [docs/prd/PRD.md](docs/prd/PRD.md) | 产品 / 开发 | actora 组 | 随需求变更 | 2026-12-05 |
| 商业概览（对外销售） | [docs/business/commercial-overview.md](docs/business/commercial-overview.md) | 销售 / BD | actora 组 | 随定价策略变更 | 2026-12-05 |
| 值班：健康异常 | [docs/runbook/gateway-health.md](docs/runbook/gateway-health.md) | 运维 / 值班 | actora 组 | 随服务变更 | 2026-12-04 |
| 值班：限流 429 | [docs/runbook/rate-limit.md](docs/runbook/rate-limit.md) | 运维 / 值班 | actora 组 | 随策略变更 | 2026-12-04 |
| 值班：链 RPC 异常 | [docs/runbook/chain-rpc.md](docs/runbook/chain-rpc.md) | 运维 / 值班 | actora 组 | 随链路变更 | 2026-12-04 |
| 值班：发布回滚 | [docs/runbook/deploy-rollback.md](docs/runbook/deploy-rollback.md) | 运维 / 值班 | actora 组 | 随部署变更 | 2026-12-04 |
| 值班：演练记录 2026-12-04 | [docs/runbook/drill-2026-12-04.md](docs/runbook/drill-2026-12-04.md) | 运维 / 值班 | actora 组 | 每次演练 | 2026-12-04 |
| SDK 文档 | [docs/sdk/README.md](docs/sdk/README.md) | 外部调用 / SDK 维护 | actora 组 | 随版本 | 2026-12-04 |
| MCP 文档 | [docs/mcp/README.md](docs/mcp/README.md) | 外部调用 / MCP 维护 | actora 组 | 随版本 | 2026-12-04 |
| ADR 0001 公开镜像 | [docs/adr/0001-public-mirror-private-main.md](docs/adr/0001-public-mirror-private-main.md) | 所有人 | actora 组 | 冻结 | 2026-12-04 |
| 用户手册 | [docs/user-guide/README.md](docs/user-guide/README.md) | 终端用户 | actora 组 | 随功能变更 | 2026-12-04 |
| 示例索引 | [examples/README.md](examples/README.md) | 开发 / 外部调用 | actora 组 | 随版本 | 2026-12-04 |

## 二、按组索引

| 组 | 模块 | 入口文档 | 部署说明 | 接口契约 |
|----|------|----------|----------|----------|
| actora 组 | contracts | [CONTRACTS](actora-contracts/CONTRACTS.md) | [DEPLOY](docs/modules/contracts/DEPLOY.md) | [gateway→contracts](docs/integration/gateway-to-contracts.md) |
| actora 组 | gateway | [README](actora-gateway/README.md) | [DEPLOY](docs/modules/gateway/DEPLOY.md) | [OpenAPI](docs/api/actora-gateway.openapi.yaml) |
| actora 组 | web | [README](actora-web/README.md) | [DEPLOY](docs/modules/web/DEPLOY.md) | [web→gateway](docs/integration/web-to-gateway.md) |
| actora 组 | sdk | [README](actora-sdk/README.md) | [DEPLOY](docs/modules/sdk/DEPLOY.md) | [sdk→gateway](docs/integration/sdk-to-gateway.md) |
| actora 组 | mcp | [README](actora-mcp/README.md) | [DEPLOY](docs/modules/mcp/DEPLOY.md) | [mcp→gateway](docs/integration/mcp-to-gateway.md) |
| actora 组 | examples | [README](actora-examples/README.md) | [DEPLOY](docs/modules/examples/DEPLOY.md) | [示例索引](examples/README.md) |

## 三、按读者索引

| 读者 | 建议入口 |
|------|----------|
| 开发 | [README](README.md) → [架构总览](docs/architecture/overview.md) → [API 契约](docs/api/actora-gateway.openapi.yaml) → [数据模型](docs/data-model.md) → [SDK](docs/sdk/README.md) / [MCP](docs/mcp/README.md) |
| 运维 / 值班 | [DEPLOY](DEPLOY.md) → [gateway 部署](docs/modules/gateway/DEPLOY.md) → [值班手册](docs/runbook/gateway-health.md) → [发布回滚](docs/runbook/deploy-rollback.md) |
| 外部调用 | [README](README.md) → [API 契约](docs/api/actora-gateway.openapi.yaml) → [SDK](docs/sdk/README.md) → [MCP](docs/mcp/README.md) → [示例索引](examples/README.md) |
| 产品 / 管理 | [PROGRESS](PROGRESS.md) → [TASKLIST](TASKLIST.md) → [归档卷](TASKLIST-ARCHIVE-2026.md) → [OWNERS](OWNERS.md) |
| 项目内部 | [README-INTERNAL](README-INTERNAL.md) → [OWNERS](OWNERS.md) → [DEPLOY](DEPLOY.md) → [TASKLIST](TASKLIST.md) |
| 销售 / BD | [商业概览](docs/business/commercial-overview.md) → [PRD](docs/prd/PRD.md) → [用户手册](docs/user-guide/README.md) |

## 四、归档卷登记

| 归档卷 | 范围 | 规则 | 最后更新 |
|--------|------|------|----------|
| [TASKLIST-ARCHIVE-2026.md](TASKLIST-ARCHIVE-2026.md) | 2026 年完成 / 废弃任务 | 只追加，不回改；结果仅 `done` / `dropped` | 2026-12-04 |
