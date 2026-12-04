---
doc: tasklist-archive
project: actora
owner_group: actora 组
maintainer: "@sftgroup"
updated: 2026-12-04
version: 2.2
status: active
frozen: true
---

# Actora 已完成任务归档（2026）

只追加，不修改。ID 全局唯一，永不回收。结果仅 `done` / `dropped`。

## CONTRACTS

| Task ID | 模块 | 负责组 | 任务 | 里程碑 | 结果 | 完成日期 | 备注 |
|---------|------|--------|------|--------|------|---------|------|
| ACTORA-CTR-101 | contracts | actora 组 | 补齐合约部署与地址轮换说明 | M1 文档规范切换 | done | 2026-12-04 | `CONTRACTS.md`、`docs/modules/contracts/DEPLOY.md` |
| ACTORA-CTR-002 | contracts | actora 组 | 公开镜像拆分、自托管 runner 加固、移除 legacy 合约 | M4 公开契约与发布 | done | 2026-11-29 | `671f925`/`3d9928c`/`4200117` |
| ACTORA-CTR-001 | contracts | actora 组 | 补齐 OSS 基础文档（NOTICE/CONTRIBUTING/TRADEMARK/CODEOWNERS/DCO） | M1 文档规范切换 | done | 2026-11-04 | `665b2d8` |

## GATEWAY

| Task ID | 模块 | 负责组 | 任务 | 里程碑 | 结果 | 完成日期 | 备注 |
|---------|------|--------|------|--------|------|---------|------|
| ACTORA-GW-109 | gateway | actora 组 | 告警阈值校准与值班演练 | M3 可观测性与值班就绪 | done | 2026-12-04 | 桌面演练+生产只读核查 + 部署后复测（生产 `99fb76cdf`），记录 `docs/runbook/drill-2026-12-04.md` v1.1；四项数值阈值不变（5xx 5%/20、60s、syncLag 24h、去重 300s）；复测通过：`/metrics` 503 可观测、requestId/traceparent 串联、`[metrics]` 窗口行；后续 GW-114（单元 `/readyz`）、GW-115（告警去重键）转 Backlog |
| ACTORA-GW-108 | gateway | actora 组 | 全入口 access-log 与 request-id 透传（#186） | M3 可观测性与值班就绪 | done | 2026-12-04 | PR #299（`a308bae6`）；生产 `99fb76cdf` 回归：`X-Request-Id` 回显/缺失生成 UUID，access log 覆盖 u0/u3，`[metrics]` 60s 窗口行含 requests/4xx/5xx/upstream_unavailable/contract_version，U3 代理失败行含 `ts_utc`/`requestId`，502/`UPSTREAM_UNAVAILABLE` 语义不变 |
| ACTORA-GW-107 | gateway | actora 组 | pino 结构化日志与 OTel 追踪（#186） | M3 可观测性与值班就绪 | done | 2026-12-04 | PR #298（`9b008d52`）；生产 `99fb76cdf` 回归：access log 为 pino JSON（service/pid/requestId/traceId/spanId/unit），入站 `traceparent` 复用 traceId 并新建 spanId，缺失时生成 trace；未配 `OTEL_EXPORTER_OTLP_ENDPOINT` 时追踪按设计静默关闭 |
| ACTORA-GW-113 | gateway | actora 组 | OpenAPI 公开口径与覆盖补齐（/internal 拆分、fiat/payments/agents） | M4 公开契约与发布 | done | 2026-12-04 | PR #301（`e82dba7c`）公开 15 路径 / 内部 53 路径双文档，`openapi.internal.json` 不对外，双提交物漂移门禁；PR #302（`63a5a815`）修正 agents 列表响应与分页参数 |
| ACTORA-GW-110 | gateway | actora 组 | 维护 OpenAPI 3.1 契约与错误码表 | M4 公开契约与发布 | done | 2026-12-04 | PR #300（`c47d4314`）；错误码注册表 + `components['x-error-codes']` + 文档/端点双向对账门禁 |
| ACTORA-GW-102 | gateway | actora 组 | fiat 订阅接口增加鉴权与归属校验（#182） | M2 网关安全收口 | done | 2026-12-04 | PR #294（`a35166af`）；生产 `615679108`（gateway+g4+前端）；无凭证/无效 token 公网 401，本人 200/他人 404 由单测覆盖 |
| ACTORA-GW-103 | gateway | actora 组 | 部署后公网 `/openapi.json` 与回归（#195） | M2 网关安全收口 | done | 2026-12-04 | PR #295；公网 200（62 路径/公开 9）；覆盖不足转 GW-113 |
| ACTORA-GW-101 | gateway | actora 组 | 补齐网关条件必选文档（OpenAPI/数据模型/runbook） | M1 文档规范切换 | done | 2026-12-04 | `docs/api/`、`docs/data-model.md`、`docs/runbook/` |
| ACTORA-GW-004 | gateway | actora 组 | 公开仓 PR 不落自托管 runner（堵 fork PR RCE） | M4 公开契约与发布 | done | 2026-11-29 | `77ebdd9` |
| ACTORA-GW-003 | gateway | actora 组 | 发布契约只读说明与 CI 门禁子集标注 | M4 公开契约与发布 | done | 2026-11-29 | `854e4e8`/`8755b31` |
| ACTORA-GW-002 | gateway | actora 组 | 公开镜像拆分：移除临时验证脚本与 monorepo 专测 | M4 公开契约与发布 | done | 2026-11-29 | `dadddc0`/`5697de1` |
| ACTORA-GW-001 | gateway | actora 组 | 补齐 OSS 基础文档与仓库指向修正 | M1 文档规范切换 | done | 2026-11-04 | `86be9a5` |
| ACTORA-GW-005 | gateway | actora 组 | 平台代收 Agent 订阅法币 | M2 网关安全收口 | dropped | — | 废弃：改为发布者自备收款链接（`payment_link_url`） |

## WEB

| Task ID | 模块 | 负责组 | 任务 | 里程碑 | 结果 | 完成日期 | 备注 |
|---------|------|--------|------|--------|------|---------|------|
| ACTORA-WEB-107 | web | actora 组 | 前端滚动部署加固：探针启动超时与摘除窗口 502 | M4 公开契约与发布 | done | 2026-12-04 | PR #296（`9943a2c5`）+ #297（`e3f241d9`）：探针改哨兵读取、实例间隔 2s→7s（覆盖 nginx fail_timeout=5s）；生产 `1796371054820` 探针 44 次 5xx=0 |
| ACTORA-WEB-106 | web | actora 组 | 模块 README 表述统一（市场→开发者/目录） | M1 文档规范切换 | done | 2026-12-04 | contracts `3a93ec2`、web `20a40cd`、sdk `80a5063`、mcp `2519821`、examples `326a527` |
| ACTORA-WEB-105 | web | actora 组 | 产品定位与文档术语修正（开发者优先/技能目录） | M1 文档规范切换 | done | 2026-12-04 | README、PRD、架构、用户手册、data-model |
| ACTORA-WEB-101 | web | actora 组 | 补齐前端部署与回滚说明 | M1 文档规范切换 | done | 2026-12-04 | `docs/modules/web/DEPLOY.md` |
| ACTORA-WEB-002 | web | actora 组 | 补 build 阶段并标注部署仅在私有主仓 | M4 公开契约与发布 | done | 2026-11-29 | `f88a306`/`b0c8856` |
| ACTORA-WEB-001 | web | actora 组 | 移除含生产路径的 pm2 ecosystem 配置 | M4 公开契约与发布 | done | 2026-11-29 | `6232031` |

## SDK

| Task ID | 模块 | 负责组 | 任务 | 里程碑 | 结果 | 完成日期 | 备注 |
|---------|------|--------|------|--------|------|---------|------|
| ACTORA-SDK-102 | sdk | actora 组 | SDK 0.27.x 兼容与弃用公告 | M4 公开契约与发布 | done | 2026-12-04 | PR #303（`1a59fa42`）；`sdk/UPGRADE.md` 支持线 0.27.x、`<0.25.0` 弃用、旧登录格式兼容期；`docs/sdk/README.md`、`docs/integration/sdk-to-gateway.md` 同步 |
| ACTORA-SDK-101 | sdk | actora 组 | 补齐 SDK 版本矩阵与弃用策略 | M1 文档规范切换 | done | 2026-12-04 | `docs/sdk/README.md` |
| ACTORA-SDK-002 | sdk | actora 组 | 标注公开镜像与 npm 发布归属私有主仓 | M4 公开契约与发布 | done | 2026-11-29 | `e4e1be5`/`43849bf` |
| ACTORA-SDK-001 | sdk | actora 组 | 补齐 OSS 文档、CODEOWNERS 与 DCO 校验 | M1 文档规范切换 | done | 2026-11-04 | `272a6ad`/`63da38e` |

## MCP

| Task ID | 模块 | 负责组 | 任务 | 里程碑 | 结果 | 完成日期 | 备注 |
|---------|------|--------|------|--------|------|---------|------|
| ACTORA-MCP-102 | mcp | actora 组 | MCP 版本协商与工具变更登记 | M4 公开契约与发布 | done | 2026-12-04 | PR #304（`dcae812b`）；`initialize` 协商（受支持回显/否则回落 `2024-11-05`），客户端校验并暴露 `protocolVersion`；`gateway/mcp-tools.snapshot.json` + `npm run mcp:inventory` 漂移门禁，工具数 53/44/9 |
| ACTORA-MCP-101 | mcp | actora 组 | 补齐 MCP 工具清单与鉴权说明 | M1 文档规范切换 | done | 2026-12-04 | `docs/mcp/README.md` |
| ACTORA-MCP-002 | mcp | actora 组 | 标注公开镜像与 npm 发布归属私有主仓 | M4 公开契约与发布 | done | 2026-11-29 | `1740440`/`c99188a` |
| ACTORA-MCP-001 | mcp | actora 组 | 补充 Cursor/Cline 安装说明与 `ACTORA_TOKEN` | M1 文档规范切换 | done | 2026-11-05 | `cb9f010`/`dbc03fc` |

## EXAMPLES

| Task ID | 模块 | 负责组 | 任务 | 里程碑 | 结果 | 完成日期 | 备注 |
|---------|------|--------|------|--------|------|---------|------|
| ACTORA-EX-102 | examples | actora 组 | 示例随 SDK/MCP 版本回归 | M4 公开契约与发布 | done | 2026-12-04 | PR #305（`99fb76cd`）；依赖标注对齐 SDK 0.27.2 / MCP 0.2.3；公开镜像 `actora-examples` `d4a3557` 补齐 quarter 周期注释、README 工具数 53/44，`npm ci && npm run typecheck` 与 CI 通过 |
| ACTORA-EX-101 | examples | actora 组 | 建立示例索引并核对可运行脚本 | M1 文档规范切换 | done | 2026-12-04 | `examples/README.md` |
| ACTORA-EX-002 | examples | actora 组 | 升级 `@actora/sdk` 0.27.2 / `@actora/mcp` 0.2.3 | M4 公开契约与发布 | done | 2026-11-29 | `b4ad3e2` |
| ACTORA-EX-001 | examples | actora 组 | 初始化 SDK/MCP 示例与 E2E 脚本 | M4 公开契约与发布 | done | 2026-11-04 | `5c4003c` |
