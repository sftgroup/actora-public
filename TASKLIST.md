---
doc: tasklist
project: actora
owner_group: actora 组
maintainer: "@sftgroup"
updated: 2026-12-04
version: 2.3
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

## M5 审计与安全收口

| Task ID | 模块 | 负责组 | 任务 | 状态 | 优先级 | 依赖 | 计划完成 | 备注 |
|---------|------|--------|------|------|--------|------|---------|------|
| ACTORA-CTR-103 | contracts | actora 组 | 合约安全修复新部署、数据迁移与地址切换（#184） | ⏸ | 🔼 | — | — | 代码修复 #255/#281 已合；需新部署 + 迁移 + gateway 地址/扫描起始块切换 + 回滚 runbook；待 G8 方案与 owner 授权，验证走生产正式网 |
| ACTORA-GW-127 | gateway | actora 组 | LB `/readyz` 探针切回复测（#240 ①） | ⏳ | 🔼 | ACTORA-GW-106 | — | nginx 探针已指向 `/readyz`；② `.next` 滚动零 5xx 已由 WEB-107 归档 |
| ACTORA-GW-132 | gateway | actora 组 | D11 独立收款地址灰度恢复（#193） | ⏸ | 🔼 | — | — | D1–D10 代码完成，`DEPOSIT_ADDRESSES_ENABLED` 默认关；待 D0 Keel WaaS 书面答复与 ERC-20 归集 gas 方案 |
| ACTORA-GW-133 | gateway | actora 组 | 真实链上小额付款冒烟（#193） | ⏸ | 🔼 | — | — | BSC/ETH/Base 测试钱包余额 0；订阅/订单核销与扣费链路未验 |
| ACTORA-GW-134 | gateway | actora 组 | Stripe 凭据与账单文案配置（#193） | ⏸ | 🔼 | — | — | 平台 Stripe 凭证未配置；B 端套餐当前走线下申请 + 后台审批 |
| ACTORA-GW-135 | gateway | actora 组 | OPENAI 独立 key 切换（#193） | ⏸ | 🔼 | — | — | 当前仍为 onv 共享 key；需换发 Actora 专用 |
| ACTORA-SDK-105 | sdk | actora 组 | SDK 依赖治理余项（#188） | ⏳ | 🔽 | — | — | devDeps 15 high/3 critical（dev-only）处置、私有仓 `--provenance` 可行性、wagmi 2→3 / vitest 升级排期 |
| ACTORA-EX-105 | examples | actora 组 | 文档一致性余项（#190） | ⏳ | 🔽 | — | — | PROGRESS 同步 #183 关闭 / #185 PITR+PgBouncer；e2e.yml 移除后残留（`docs/PROGRESS.md`、`test-cases-consumer-journeys.md`、`DEPLOYMENT.md`） |
| ACTORA-WEB-110 | web | actora 组 | 断连/锁定登录提示三语文案（#287） | ⏳ | 🔽 | — | — | owner 2026-12-04 定方案 A：维持断连清 token，仅优化提示；不改 `AuthProvider` |
| ACTORA-WEB-111 | web | actora 组 | 前端钱包依赖栈预发/生产回归（#114） | ⏸ | 🔽 | — | — | 需 owner 授权下发；10 high 为上游 zod4，跟踪升级 |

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
| ACTORA-GW-128 | gateway | actora 组 | 显式 any 收敛与 lint/gitleaks 基线维护（#195 余项） | ⬜ | 🔽 | — | — | 余 82 处 any；lint/gitleaks 基线维护 |
| ACTORA-GW-129 | gateway | actora 组 | PITR 备份增强与完整恢复演练（#185 后续） | ⬜ | 🔽 | — | — | WAL 迁独立卷/对象存储 + 异地副本 + 保留清理；完整时间点恢复演练 |
| ACTORA-GW-130 | gateway | actora 组 | 部署脚本三问题（#240） | ⬜ | 🔽 | — | — | errors.ts 假阳性、探针后台进程致 paramiko 超时、缺双实例变量误删 release |
| ACTORA-GW-131 | gateway | actora 组 | 匿名 task-result 自增 ID 枚举随访（#194 A3 Low） | ⬜ | 🔽 | — | — | 仅剩盲猜自增 ID |
| ACTORA-MCP-105 | mcp | actora 组 | MCP 客户端目录上架跟进 | ⬜ | 🔽 | — | — | 官方 Registry / Smithery / mcp.so / Glama / PulseMCP；材料就绪，待组织权限与站点账号 |
| ACTORA-GW-136 | gateway | actora 组 | 公开镜像独立发布链路补齐 | ⬜ | 🔽 | — | — | 见 `PUBLISH_UNIT_PLAN.md` §11：公开仓仅只读镜像，独立发布未闭环，需产品级决策（产物+部署契约 / 上游回流） |

## ID 迁移映射

| 旧 ID | 新 ID |
|-------|-------|
| — | — |

本仓库首次建立 v2.4 台账，无历史旧 ID 需迁移；上表为迁移期固定占位。存量已完成事项以 `ACTORA-<模块>-0xx` 登记于 `TASKLIST-ARCHIVE-2026.md`。
