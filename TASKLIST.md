---
doc: tasklist
project: actora
owner_group: actora 组
maintainer: "@sftgroup"
updated: 2026-12-04
version: 1.0
status: active
frozen: false
---

# Actora 任务清单（在办）

> 统计口径：本文件与根级 `TASKLIST-ARCHIVE-<YYYY>.md` 为唯一在办/统计源；`## Backlog` 不计入完成度。
> 状态仅使用 🔄 / ⏳ / ⛔ / ⏸ / ⬜，本文件禁止出现完成态勾选符号。

## M1 文档规范切换

| Task ID | 模块 | 负责组 | 任务 | 状态 | 优先级 | 依赖 | 计划完成 | 备注 |
|---------|------|--------|------|------|--------|------|---------|------|
| ACTORA-GW-101 | gateway | actora 组 | 补齐网关条件必选文档（OpenAPI/数据模型/runbook） | 🔄 | 🔺 | — | 📅 2026-12-04 | 见 `docs/api/`、`docs/data-model.md`、`docs/runbook/` |
| ACTORA-CTR-101 | contracts | actora 组 | 补齐合约部署与地址轮换说明 | ⏳ | 🔼 | — | 📅 2026-12-05 | 依据 `actora-contracts/CONTRACTS.md` |
| ACTORA-SDK-101 | sdk | actora 组 | 补齐 SDK 版本矩阵与弃用策略 | ⏳ | 🔼 | — | 📅 2026-12-05 | 见 `docs/sdk/` |
| ACTORA-MCP-101 | mcp | actora 组 | 补齐 MCP 工具清单与鉴权说明 | ⏳ | 🔼 | — | 📅 2026-12-05 | 见 `docs/mcp/` |
| ACTORA-EX-101 | examples | actora 组 | 建立示例索引并核对可运行脚本 | ⏳ | 🔽 | — | 📅 2026-12-05 | 见 `examples/README.md` |
| ACTORA-WEB-101 | web | actora 组 | 补齐前端部署与回滚说明 | ⏳ | 🔽 | — | 📅 2026-12-05 | 见 `docs/modules/web/DEPLOY.md` |

## M2 网关安全收口

| Task ID | 模块 | 负责组 | 任务 | 状态 | 优先级 | 依赖 | 计划完成 | 备注 |
|---------|------|--------|------|------|--------|------|---------|------|
| ACTORA-GW-102 | gateway | actora 组 | fiat 订阅接口增加鉴权与归属校验（#182） | 🔄 | 🔺 | — | 📅 2026-12-10 | G4 交付 `fix/182-g4-fiat-auth` |
| ACTORA-GW-103 | gateway | actora 组 | 部署后公网 `/openapi.json` 与回归（#195） | ⏳ | 🔼 | ACTORA-GW-101 | 📅 2026-12-12 | — |
| ACTORA-GW-104 | gateway | actora 组 | B3 生产四口径对账（#185） | ⏳ | 🔼 | — | 📅 2026-12-12 | 台账 111，含 202/301/302/401/601 |
| ACTORA-GW-105 | gateway | actora 组 | GitHub token 切换 fine-grained 只读 | ⏳ | 🔺 | — | 📅 2026-12-23 | 到期前完成，写入两处 `.env.deploy` |
| ACTORA-GW-106 | gateway | actora 组 | 解除 Keel 配额与 syncLag 阻塞（#193） | ⛔ | 🔼 | — | 📅 2026-12-20 | 外部依赖 #192/#240 |

## M3 可观测性与值班就绪

| Task ID | 模块 | 负责组 | 任务 | 状态 | 优先级 | 依赖 | 计划完成 | 备注 |
|---------|------|--------|------|------|--------|------|---------|------|
| ACTORA-GW-107 | gateway | actora 组 | pino 结构化日志与 OTel 追踪（#186） | ⏳ | 🔼 | — | 📅 2026-12-20 | — |
| ACTORA-GW-108 | gateway | actora 组 | 全入口 access-log 与 request-id 透传（#186） | ⏳ | 🔼 | ACTORA-GW-107 | 📅 2026-12-20 | — |
| ACTORA-GW-109 | gateway | actora 组 | 告警阈值校准与值班演练 | ⏳ | 🔽 | ACTORA-GW-107 | 📅 2026-12-31 | 按 `docs/runbook/` 四场景演练 |

## M4 公开契约与发布

| Task ID | 模块 | 负责组 | 任务 | 状态 | 优先级 | 依赖 | 计划完成 | 备注 |
|---------|------|--------|------|------|--------|------|---------|------|
| ACTORA-GW-110 | gateway | actora 组 | 维护 OpenAPI 3.1 契约与错误码表 | ⏳ | 🔼 | ACTORA-GW-101 | 📅 2027-01-10 | 新增端点同 MR 更新 |
| ACTORA-SDK-102 | sdk | actora 组 | SDK 0.27.x 兼容与弃用公告 | ⏳ | 🔽 | — | 📅 2027-01-15 | npm 版本不可变 |
| ACTORA-MCP-102 | mcp | actora 组 | MCP 版本协商与工具变更登记 | ⏳ | 🔽 | — | 📅 2027-01-15 | 52/43/9 工具数变更需登记 |
| ACTORA-EX-102 | examples | actora 组 | 示例随 SDK/MCP 版本回归 | ⏳ | 🔽 | ACTORA-SDK-102 | 📅 2027-01-15 | CI 执行 `tsc --noEmit` |

## Backlog

| Task ID | 模块 | 负责组 | 任务 | 状态 | 优先级 | 依赖 | 计划完成 | 备注 |
|---------|------|--------|------|------|--------|------|---------|------|
| ACTORA-GW-111 | gateway | actora 组 | 压测与容量基线（#194） | ⬜ | 🔽 | — | — | 待 owner 授权 |
| ACTORA-WEB-102 | web | actora 组 | 前端错误上报与性能监控 | ⬜ | 🔽 | — | — | 待排期 |
| ACTORA-CTR-102 | contracts | actora 组 | 合约监控与 owner 变更告警 | ⬜ | 🔽 | — | — | 待排期 |
| ACTORA-SDK-103 | sdk | actora 组 | 生成式 API 参考接入 CI | ⬜ | 🔽 | — | — | 待排期 |
| ACTORA-MCP-103 | mcp | actora 组 | MCP 工具级读写标注审计 | ⬜ | 🔽 | — | — | 待排期 |
| ACTORA-EX-103 | examples | actora 组 | 增加自建市场最小示例 | ⬜ | 🔽 | — | — | 待排期 |
| ACTORA-GW-112 | gateway | actora 组 | OpenAPI 覆盖 admin 与 internal 路由 | ⬜ | 🔽 | — | — | 待排期 |
| ACTORA-WEB-103 | web | actora 组 | 多语言文档站同步 | ⬜ | 🔽 | — | — | 待排期 |

## ID 迁移映射

| 旧 ID | 新 ID |
|-------|-------|
| — | — |

本仓库首次建立 v2.4 台账，无历史旧 ID 需迁移；上表为迁移期固定占位。存量已完成事项以 `ACTORA-<模块>-0xx` 登记于 `TASKLIST-ARCHIVE-2026.md`。
