---
doc: readme-internal
project: actora
owner_group: actora 组
maintainer: "@sftgroup"
updated: 2026-12-05
version: 1.1
status: active
frozen: false
---

# Actora 内部说明（README-INTERNAL）

> 面向 actora 组成员与协作方，补充对外 `README.md` 未覆盖的内部约定。对外材料以 `README.md` 与 `docs/` 公开文档为准。

## 1. 适用对象与用途

- 适用：actora 组成员、跨模块协作的开发/运维、需要了解仓库内部约定的值班同学。
- 用途：模块职责、本地启动、部署与值班入口、变更流程与文档规范的统一入口。
- 不适用：对外用户与客户；对外请使用 [README.md](README.md)、[用户手册](docs/user-guide/README.md) 与 [INDEX.md](INDEX.md)。

## 2. 仓库结构与模块职责

| 模块 | 职责 | 入口 |
|------|------|------|
| contracts | ERC-8004 合约、订阅管理、信誉与结算 | [CONTRACTS](actora-contracts/CONTRACTS.md) · [DEPLOY](docs/modules/contracts/DEPLOY.md) |
| gateway | REST / JSON-RPC / MCP 执行层、钱包登录、计费与限流 | [README](actora-gateway/README.md) · [DEPLOY](docs/modules/gateway/DEPLOY.md) |
| web | 开发者门户：Agent 开发、身份注册、信誉、订阅与文档 | [README](actora-web/README.md) · [DEPLOY](docs/modules/web/DEPLOY.md) |
| sdk | 链上读写与托管对话的客户端 SDK | [README](actora-sdk/README.md) · [DEPLOY](docs/modules/sdk/DEPLOY.md) |
| mcp | MCP 客户端与远程工具接入 | [README](actora-mcp/README.md) · [DEPLOY](docs/modules/mcp/DEPLOY.md) |
| examples | 可运行示例与跨仓 E2E 脚本 | [README](actora-examples/README.md) · [DEPLOY](docs/modules/examples/DEPLOY.md) |

跨模块契约见 `docs/integration/`，架构与数据见 `docs/architecture/overview.md`、`docs/data-model.md`。

## 3. 环境与本地启动

运行基线（详见 [README.md](README.md)「运行环境与依赖」）：

- Node.js 22.x / npm 10.x / TypeScript 5.5.x
- PostgreSQL（`DATABASE_URL`）/ Redis（`REDIS_URL`）
- 网关默认端口 `3090`；U3（MCP 与链上只读）默认 `127.0.0.1:3093`
- 构建环境：前端与 Docker 构建在第二构建机 `192.168.1.114`；凭据不入仓
- git 网络：局域网主机 `.45` / `.166` 已全局配置 `socks5h://127.0.0.1:1080`，`clone` / `fetch` / `push` 直连；`.45` 的 SOCKS 端口由 `1082` 调整为 `1080`，HTTP 代理 `8118` 保留

网关本地启动：

```bash
cd actora-gateway
cp .env.example .env
npm ci
for f in db/migrations/*/*.sql; do psql "$DATABASE_URL" -f "$f"; done
npm run dev
```

就绪探针：`http://127.0.0.1:3090/api/v1/health` 返回 `status: ok`。前端、SDK、MCP 与示例的启动命令见各模块 README。

## 4. 部署与值班入口

- 部署总览：[DEPLOY.md](DEPLOY.md)；各模块见 `docs/modules/<module>/DEPLOY.md`。
- 值班手册：`docs/runbook/`（[健康异常](docs/runbook/gateway-health.md)、[限流 429](docs/runbook/rate-limit.md)、[链 RPC 异常](docs/runbook/chain-rpc.md)、[发布回滚](docs/runbook/deploy-rollback.md)）。
- 演练与容量：[drill-2026-12-04](docs/runbook/drill-2026-12-04.md)、[capacity-baseline-2026-12-04](docs/runbook/capacity-baseline-2026-12-04.md)。
- 发布形态：公开镜像 + 私有主仓，见 [ADR 0001](docs/adr/0001-public-mirror-private-main.md)。

## 5. 变更流程与文档规范

- **提交**：遵循各模块 `CONTRIBUTING.md`；提交必须带 `Signed-off-by`（DCO 校验）。
- **MR**：使用 [.gitlab/merge_request_templates/default.md](.gitlab/merge_request_templates/default.md)；CI 为八阶段（见 [.gitlab-ci.yml](.gitlab-ci.yml)），需全绿后合并。
- **归属**：组织与归属见 [OWNERS.md](OWNERS.md)、[CODEOWNERS](CODEOWNERS)。
- **文档规范（v2.6）**：每个项目有且仅有一份统一 PRD `docs/prd/PRD.md`（固定 11 段，`doc: prd`，`status` 仅 `draft` / `active` / `deprecated`）；新增文档必须在同一提交内登记 [INDEX.md](INDEX.md)。
- **台账**：在办与统计以 [TASKLIST.md](TASKLIST.md) + [TASKLIST-ARCHIVE-2026.md](TASKLIST-ARCHIVE-2026.md) 为唯一来源；里程碑见 [PROGRESS.md](PROGRESS.md)。

## 6. 联系人与安全上报

- 维护组：actora 组；负责人 / 接口人：[@sftgroup](https://github.com/sftgroup)。
- 安全上报：见各模块 `SECURITY.md`（例如 [actora-gateway/SECURITY.md](actora-gateway/SECURITY.md)）。
- 问题反馈：GitHub Issue（`@sftgroup`）。
- "Actora" 名称与 Logo 不随代码许可证授权，见各仓 `TRADEMARK.md`。
