---
doc: owners
project: actora
owner_group: actora 组
maintainer: "@sftgroup"
updated: 2026-12-04
version: 1.0
status: active
frozen: false
---

# Actora 组织与模块归属

> 组织变更先改本文件与 `CODEOWNERS`，再改 `TASKLIST.md`。未登记的新目录，需项目负责人指派 Owner 后才能合并。

## 一、负责组

| 组 | 负责模块 | 模块缩写 | 负责人 | 接口人 | 对接渠道 | 交付节奏 |
|----|----------|----------|--------|--------|----------|----------|
| actora 组 | contracts | CTR | @sftgroup | @sftgroup | GitHub Issue / Pull Request | 按里程碑交付 |
| actora 组 | gateway | GW | @sftgroup | @sftgroup | GitHub Issue / Pull Request | 按里程碑交付 |
| actora 组 | web | WEB | @sftgroup | @sftgroup | GitHub Issue / Pull Request | 按里程碑交付 |
| actora 组 | sdk | SDK | @sftgroup | @sftgroup | GitHub Issue / Pull Request | 按版本发布 |
| actora 组 | mcp | MCP | @sftgroup | @sftgroup | GitHub Issue / Pull Request | 按版本发布 |
| actora 组 | examples | EX | @sftgroup | @sftgroup | GitHub Issue / Pull Request | 随 SDK/MCP 版本 |

## 二、模块目录与唯一负责组

| 模块 | 目录 | 模块缩写 | 唯一负责组 | Task ID 前缀 |
|------|------|----------|------------|--------------|
| contracts | `actora-contracts/` | CTR | actora 组 | `ACTORA-CTR-` |
| gateway | `actora-gateway/` | GW | actora 组 | `ACTORA-GW-` |
| web | `actora-web/` | WEB | actora 组 | `ACTORA-WEB-` |
| sdk | `actora-sdk/` | SDK | actora 组 | `ACTORA-SDK-` |
| mcp | `actora-mcp/` | MCP | actora 组 | `ACTORA-MCP-` |
| examples | `actora-examples/` | EX | actora 组 | `ACTORA-EX-` |

## 三、RACI 约定

| 职责 | 项目负责人 | 模块负责人 | 各组开发 | 文档维护 | 运维 / 值班 |
|------|------------|------------|----------|----------|-------------|
| PROGRESS | A/R | C | I | C | I |
| TASKLIST 在办行 | A | C | R | I | I |
| 归档卷与 ID 台账 | A | C | R | C | I |
| README / INDEX | A | C | I | R | I |
| OWNERS / CODEOWNERS | A/R | C | I | C | I |
| DEPLOY / runbook | A | C | C | I | R |
| API / 集成契约 | A | R | C | C | I |
| CI / 制品 / 镜像 | A | R | C | I | C |
