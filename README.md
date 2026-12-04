---
doc: readme
project: actora
owner_group: actora 组
maintainer: "@sftgroup"
updated: 2026-12-04
version: 1.3
status: active
frozen: false
---

# Actora

## 一、定位

Actora 是面向开发者的 Agent 开发与链上信任基础设施：提供 SDK、MCP、REST / JSON-RPC 等工具链，帮助开发者开发 Agent、注册链上身份、积累链上信誉，并完成订阅与按次结算。

## 二、模块速览

| 模块 | 负责组 | 职责一句话 | 文档入口 |
|------|--------|------------|----------|
| contracts | actora 组 | ERC-8004 合约、订阅管理、信誉与结算 | [部署说明](docs/modules/contracts/DEPLOY.md) · [CONTRACTS](actora-contracts/CONTRACTS.md) |
| gateway | actora 组 | REST / JSON-RPC / MCP 执行层、钱包登录、计费与限流 | [部署说明](docs/modules/gateway/DEPLOY.md) · [API 契约](docs/api/actora-gateway.openapi.yaml) |
| web | actora 组 | 开发者门户：Agent 开发、身份注册、信誉、订阅与文档 | [部署说明](docs/modules/web/DEPLOY.md) · [README](actora-web/README.md) |
| sdk | actora 组 | 链上读写与托管对话的客户端 SDK | [SDK 文档](docs/sdk/README.md) · [README](actora-sdk/README.md) |
| mcp | actora 组 | MCP 客户端与远程工具接入 | [MCP 文档](docs/mcp/README.md) · [README](actora-mcp/README.md) |
| examples | actora 组 | 可运行示例与跨仓 E2E 脚本 | [示例索引](examples/README.md) · [README](actora-examples/README.md) |

## 三、快速开始

以下命令以网关本地启动为例，复制即可跑通：

```bash
cd actora-gateway
cp .env.example .env
npm ci
for f in db/migrations/*/*.sql; do psql "$DATABASE_URL" -f "$f"; done
npm run dev
```

启动后访问 `http://127.0.0.1:3090/api/v1/health`，返回 `status: ok` 即就绪。前端、SDK 与示例的启动命令见各自模块文档。

## 四、运行环境与依赖

| 依赖 | 版本 | 说明 |
|------|------|------|
| Node.js | 22.x | gateway / web / sdk / mcp / examples |
| npm | 10.x | 与 Node.js 22 配套 |
| TypeScript | 5.5.x | gateway / sdk 编译基线 |
| Next.js | 16.4.6 | web 前台 |
| React | 19.3.1 | web 前台 |
| solc | 0.8.24 | contracts 编译器；evm `cancun`、optimizer 200 |
| PostgreSQL | 连接串见 `DATABASE_URL` | 生产库 `127.0.0.1:5433/actora` |
| Redis | 连接串见 `REDIS_URL` | 限流、会话与幂等 |

网关默认端口 `3090`；U3（MCP 与链上只读）默认 `127.0.0.1:3093`。

## 五、文档地图

完整文档清单、按组索引与按读者索引见 [INDEX.md](INDEX.md)。常用入口：

- 任务与里程碑：[TASKLIST.md](TASKLIST.md)、[PROGRESS.md](PROGRESS.md)、[归档卷](TASKLIST-ARCHIVE-2026.md)
- 组织与归属：[OWNERS.md](OWNERS.md)、[CODEOWNERS](CODEOWNERS)
- 部署与回滚：[DEPLOY.md](DEPLOY.md) 与 `docs/modules/<module>/DEPLOY.md`
- 架构与数据：[架构总览](docs/architecture/overview.md)、[数据模型](docs/data-model.md)
- 产品定位与需求：[PRD（草案）](docs/prd/PRD.md)
- 跨模块契约：[web→gateway](docs/integration/web-to-gateway.md)、[sdk→gateway](docs/integration/sdk-to-gateway.md)、[mcp→gateway](docs/integration/mcp-to-gateway.md)、[gateway→contracts](docs/integration/gateway-to-contracts.md)
- 值班手册：[健康异常](docs/runbook/gateway-health.md)、[限流 429](docs/runbook/rate-limit.md)、[链 RPC 异常](docs/runbook/chain-rpc.md)、[发布回滚](docs/runbook/deploy-rollback.md)
- 决策记录：[ADR 0001 公开镜像与私有主仓](docs/adr/0001-public-mirror-private-main.md)
- 用户手册：[docs/user-guide/](docs/user-guide/README.md)

## 六、许可证与联系人

| 模块 | 许可证 |
|------|--------|
| contracts | MIT |
| web | MIT |
| examples | MIT |
| gateway | Apache-2.0 |
| sdk | Apache-2.0 |
| mcp | Apache-2.0 |

"Actora" 名称与 Logo 不随代码许可证授权，见各仓 `TRADEMARK.md`。

- 维护组：actora 组
- 负责人 / 接口人：[@sftgroup](https://github.com/sftgroup)
- 安全上报：见各模块 `SECURITY.md`（例如 [actora-gateway/SECURITY.md](actora-gateway/SECURITY.md)）
- 贡献方式：各仓 `CONTRIBUTING.md`；提交需带 `Signed-off-by`（DCO 校验）
