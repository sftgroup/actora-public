---
doc: tasklist
project: actora
owner_group: actora 组
maintainer: "@sftgroup"
updated: 2026-12-04
version: 2.2
status: active
frozen: false
---

# Actora 任务清单（在办）

> 统计口径：本文件与根级 `TASKLIST-ARCHIVE-<YYYY>.md` 为唯一在办/统计源；`## Backlog` 不计入完成度。
> 状态仅使用 🔄 / ⏳ / ⛔ / ⏸ / ⬜，本文件禁止出现完成态勾选符号。

## M2 网关安全收口

| Task ID | 模块 | 负责组 | 任务 | 状态 | 优先级 | 依赖 | 计划完成 | 备注 |
|---------|------|--------|------|------|--------|------|---------|------|
| ACTORA-GW-104 | gateway | actora 组 | B3 生产四口径对账（#185） | ⏳ | 🔼 | — | 📅 2026-12-12 | 台账 111，含 202/301/302/401/601 |
| ACTORA-GW-105 | gateway | actora 组 | GitHub token 切换 fine-grained 只读 | ⏳ | 🔺 | — | 📅 2026-12-23 | 到期前完成，写入两处 `.env.deploy` |
| ACTORA-GW-106 | gateway | actora 组 | 解除 Keel 配额与 syncLag 阻塞（#193） | ⛔ | 🔼 | — | 📅 2026-12-20 | 外部依赖 #192/#240 |

## Backlog

| Task ID | 模块 | 负责组 | 任务 | 状态 | 优先级 | 依赖 | 计划完成 | 备注 |
|---------|------|--------|------|------|--------|------|---------|------|
| ACTORA-GW-114 | gateway | actora 组 | 拆分单元补齐 `/readyz` 探针（g2/g3/g5） | ⬜ | 🔽 | — | — | 来自 GW-109 演练后续动作 #2；现网旧制品 404 |
| ACTORA-GW-115 | gateway | actora 组 | 统一 `chain_sync_stale` 告警去重键 | ⬜ | 🔽 | — | — | 来自 GW-109 演练后续动作 #3；health/system 双源重复推送 |
| ACTORA-GW-111 | gateway | actora 组 | 压测与容量基线（#194） | ⬜ | 🔽 | — | — | 待 owner 授权 |
| ACTORA-WEB-102 | web | actora 组 | 前端错误上报与性能监控 | ⬜ | 🔽 | — | — | 待排期 |
| ACTORA-CTR-102 | contracts | actora 组 | 合约监控与 owner 变更告警 | ⬜ | 🔽 | — | — | 待排期 |
| ACTORA-SDK-103 | sdk | actora 组 | 生成式 API 参考接入 CI | ⬜ | 🔽 | — | — | 待排期 |
| ACTORA-MCP-103 | mcp | actora 组 | MCP 工具级读写标注审计 | ⬜ | 🔽 | — | — | 待排期 |
| ACTORA-EX-103 | examples | actora 组 | 增加自建市场最小示例 | ⬜ | 🔽 | — | — | 待排期 |
| ACTORA-GW-112 | gateway | actora 组 | OpenAPI 覆盖 admin 与 internal 路由 | ⬜ | 🔽 | — | — | 待排期 |
| ACTORA-WEB-103 | web | actora 组 | 多语言文档站同步 | ⬜ | 🔽 | — | — | 待排期 |
| ACTORA-WEB-104 | web | actora 组 | PRD 评审与定稿 | ⬜ | 🔼 | — | — | PRD v0.2（开发者优先定位）待评审；见 `docs/prd/PRD.md` |

## ID 迁移映射

| 旧 ID | 新 ID |
|-------|-------|
| — | — |

本仓库首次建立 v2.4 台账，无历史旧 ID 需迁移；上表为迁移期固定占位。存量已完成事项以 `ACTORA-<模块>-0xx` 登记于 `TASKLIST-ARCHIVE-2026.md`。
