---
doc: tasklist-archive
project: actora
owner_group: actora 组
maintainer: "@sftgroup"
updated: 2026-12-04
version: 1.0
status: active
frozen: true
---

# Actora 已完成任务归档（2026）

只追加，不修改。ID 全局唯一，永不回收。结果仅 `done` / `dropped`。

## CONTRACTS

| Task ID | 模块 | 负责组 | 任务 | 里程碑 | 结果 | 完成日期 | 备注 |
|---------|------|--------|------|--------|------|---------|------|
| ACTORA-CTR-002 | contracts | actora 组 | 公开镜像拆分、自托管 runner 加固、移除 legacy 合约 | M4 公开契约与发布 | done | 2026-11-29 | `671f925`/`3d9928c`/`4200117` |
| ACTORA-CTR-001 | contracts | actora 组 | 补齐 OSS 基础文档（NOTICE/CONTRIBUTING/TRADEMARK/CODEOWNERS/DCO） | M1 文档规范切换 | done | 2026-11-04 | `665b2d8` |

## GATEWAY

| Task ID | 模块 | 负责组 | 任务 | 里程碑 | 结果 | 完成日期 | 备注 |
|---------|------|--------|------|--------|------|---------|------|
| ACTORA-GW-004 | gateway | actora 组 | 公开仓 PR 不落自托管 runner（堵 fork PR RCE） | M4 公开契约与发布 | done | 2026-11-29 | `77ebdd9` |
| ACTORA-GW-003 | gateway | actora 组 | 发布契约只读说明与 CI 门禁子集标注 | M4 公开契约与发布 | done | 2026-11-29 | `854e4e8`/`8755b31` |
| ACTORA-GW-002 | gateway | actora 组 | 公开镜像拆分：移除临时验证脚本与 monorepo 专测 | M4 公开契约与发布 | done | 2026-11-29 | `dadddc0`/`5697de1` |
| ACTORA-GW-001 | gateway | actora 组 | 补齐 OSS 基础文档与仓库指向修正 | M1 文档规范切换 | done | 2026-11-04 | `86be9a5` |
| ACTORA-GW-005 | gateway | actora 组 | 平台代收 Agent 订阅法币 | M2 网关安全收口 | dropped | — | 废弃：改为发布者自备收款链接（`payment_link_url`） |

## WEB

| Task ID | 模块 | 负责组 | 任务 | 里程碑 | 结果 | 完成日期 | 备注 |
|---------|------|--------|------|--------|------|---------|------|
| ACTORA-WEB-002 | web | actora 组 | 补 build 阶段并标注部署仅在私有主仓 | M4 公开契约与发布 | done | 2026-11-29 | `f88a306`/`b0c8856` |
| ACTORA-WEB-001 | web | actora 组 | 移除含生产路径的 pm2 ecosystem 配置 | M4 公开契约与发布 | done | 2026-11-29 | `6232031` |

## SDK

| Task ID | 模块 | 负责组 | 任务 | 里程碑 | 结果 | 完成日期 | 备注 |
|---------|------|--------|------|--------|------|---------|------|
| ACTORA-SDK-002 | sdk | actora 组 | 标注公开镜像与 npm 发布归属私有主仓 | M4 公开契约与发布 | done | 2026-11-29 | `e4e1be5`/`43849bf` |
| ACTORA-SDK-001 | sdk | actora 组 | 补齐 OSS 文档、CODEOWNERS 与 DCO 校验 | M1 文档规范切换 | done | 2026-11-04 | `272a6ad`/`63da38e` |

## MCP

| Task ID | 模块 | 负责组 | 任务 | 里程碑 | 结果 | 完成日期 | 备注 |
|---------|------|--------|------|--------|------|---------|------|
| ACTORA-MCP-002 | mcp | actora 组 | 标注公开镜像与 npm 发布归属私有主仓 | M4 公开契约与发布 | done | 2026-11-29 | `1740440`/`c99188a` |
| ACTORA-MCP-001 | mcp | actora 组 | 补充 Cursor/Cline 安装说明与 `ACTORA_TOKEN` | M1 文档规范切换 | done | 2026-11-05 | `cb9f010`/`dbc03fc` |

## EXAMPLES

| Task ID | 模块 | 负责组 | 任务 | 里程碑 | 结果 | 完成日期 | 备注 |
|---------|------|--------|------|--------|------|---------|------|
| ACTORA-EX-002 | examples | actora 组 | 升级 `@actora/sdk` 0.27.2 / `@actora/mcp` 0.2.3 | M4 公开契约与发布 | done | 2026-11-29 | `b4ad3e2` |
| ACTORA-EX-001 | examples | actora 组 | 初始化 SDK/MCP 示例与 E2E 脚本 | M4 公开契约与发布 | done | 2026-11-04 | `5c4003c` |
