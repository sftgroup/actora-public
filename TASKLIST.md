---
doc: tasklist
project: actora
owner_group: actora 组
maintainer: "@sftgroup"
updated: 2026-12-05
version: 3.3
status: active
frozen: false
---

# Actora 任务清单（在办）

> 统计口径：本文件与根级 `TASKLIST-ARCHIVE-<YYYY>.md` 为唯一在办/统计源；`## Backlog` 不计入完成度。
> 状态仅使用 🔄 / ⏳ / ⛔ / ⏸ / ⬜，本文件禁止出现完成态勾选符号。

## M5 审计与安全收口

| Task ID | 模块 | 负责组 | 任务 | 状态 | 优先级 | 依赖 | 计划完成 | 备注 |
|---------|------|--------|------|------|--------|------|---------|------|
| ACTORA-GW-127 | gateway | actora 组 | LB `/readyz` 探针切回复测（#240 ①） | ⏳ | 🔼 | ACTORA-GW-106 | — | nginx 探针已指向 `/readyz`；② `.next` 滚动零 5xx 已由 WEB-107 归档 |
| ACTORA-GW-132 | gateway | actora 组 | D11 独立收款地址灰度恢复（#193） | ⏸ | 🔼 | — | — | D1–D10 代码完成，`DEPOSIT_ADDRESSES_ENABLED` 默认关；待 D0 Keel WaaS 书面答复与 ERC-20 归集 gas 方案 |
| ACTORA-GW-133 | gateway | actora 组 | 真实链上小额付款冒烟（#193） | ⏸ | 🔼 | — | — | BSC/ETH/Base 测试钱包余额 0；订阅/订单核销与扣费链路未验 |
| ACTORA-GW-134 | gateway | actora 组 | Stripe 凭据与账单文案配置（#193） | ⏸ | 🔼 | — | — | 平台 Stripe 凭证未配置；B 端套餐当前走线下申请 + 后台审批 |
| ACTORA-GW-135 | gateway | actora 组 | OPENAI 独立 key 切换（#193） | ⏸ | 🔼 | — | — | 当前仍为 onv 共享 key；需换发 Actora 专用 |
| ACTORA-WEB-112 | web | actora 组 | 文档规范 v2.6 整改：统一 PRD 11 段 + 内部/商务文档补齐 | 🔄 | 🔼 | ACTORA-WEB-104 | — | 按 SPEC v2.6 §4.7：`docs/prd/PRD.md` 固定 11 段并删除「里程碑映射」；新增 `README-INTERNAL.md`、`docs/business/commercial-overview.md` 并登记 INDEX；承接 WEB-104 定稿 |

## Backlog

| Task ID | 模块 | 负责组 | 任务 | 状态 | 优先级 | 依赖 | 计划完成 | 备注 |
|---------|------|--------|------|------|--------|------|---------|------|
| ACTORA-MCP-105 | mcp | actora 组 | MCP 客户端目录上架跟进 | ⬜ | 🔽 | — | — | 官方 Registry / Smithery / mcp.so / Glama / PulseMCP；材料就绪，待组织权限与站点账号 |
| ACTORA-GW-136 | gateway | actora 组 | 公开镜像独立发布链路补齐 | 🔄 | 🔽 | — | — | 定案路线 a（公开构件 + 私有部署件）：公开仓新增 `release-artifact.yml` 产出同规格 `gateway-<sha12>.tgz`（校验 ARTIFACT.json，不部署/无 Secret），部署件与凭据留私有主仓；见 `PUBLISH_UNIT_PLAN.md` §13 |

## ID 迁移映射

| 旧 ID | 新 ID |
|-------|-------|
| — | — |

本仓库首次建立 v2.4 台账，无历史旧 ID 需迁移；上表为迁移期固定占位。存量已完成事项以 `ACTORA-<模块>-0xx` 登记于 `TASKLIST-ARCHIVE-2026.md`。
