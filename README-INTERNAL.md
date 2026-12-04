---
doc: readme-internal
project: actora
owner_group: actora 组
maintainer: "@sftgroup"
updated: 2026-12-04
version: 1.0
status: active
frozen: false
---

# Actora 内部说明（README-INTERNAL）

> 读者：项目组、模块负责人、值班与维护者。对外门面见 [README.md](README.md)，全量文档入口见 [INDEX.md](INDEX.md)。

## 一、内部定位与边界

Actora 是面向开发者的 Agent 开发与链上信任基础设施，核心链路：**开发 Agent → 注册链上身份（NFT）→ 积累链上信誉 → 被调用与变现**。产品定位与需求以 [统一 PRD](docs/prd/PRD.md) 为唯一事实源。

- **系统边界**：6 个模块协作为主链路：`contracts`（链上身份/订阅/信誉/结算）、`gateway`（REST/JSON-RPC/MCP 执行层与计费限流）、`web`（开发者门户）、`sdk`（客户端封装）、`mcp`（MCP 客户端接入）、`examples`（可运行示例与 E2E）。
- **核心链路**：门户/SDK/MCP → gateway 鉴权与计费 → 链上合约读写 → 信誉与执行证明回写。
- **Out of scope**：admin/internal 路由不纳入对外契约；平台不代收法币（发布者自备收款链接）；市场/浏览仅作展示与触达渠道。

## 二、仓库结构

| 顶层目录 | 一句话职责 |
| --- | --- |
| `actora-contracts/` | ERC-8004 身份、订阅管理、信誉与结算合约及部署脚本 |
| `actora-gateway/` | REST / JSON-RPC / MCP 执行层，钱包登录、计费、限流与链上读写 |
| `actora-web/` | 开发者门户（Agent 开发、身份注册、信誉、订阅与文档） |
| `actora-sdk/` | 客户端 SDK（认证、会话、支付、订阅、MCP） |
| `actora-mcp/` | MCP 客户端与远程工具接入 |
| `actora-examples/` | 可运行示例与跨仓 E2E 脚本 |
| `docs/` | 架构、接口契约、集成、数据模型、值班手册、PRD 等文档 |
| `.gitlab/` | MR 模板；`.gitlab-ci.yml` 为八阶段流水线定义 |

各模块内另有 `README.md` / `DEPLOY` / `SECURITY` / `CONTRIBUTING` 等；全量文档清单与按组入口以 `INDEX.md` 为准，此处不重复罗列。

## 三、本地开发与内部依赖

| 依赖 | 获取方式（只写名称，不写值） |
| --- | --- |
| Node.js / npm | 22.x / 10.x；各模块 `npm ci` |
| PostgreSQL | 连接串取自各模块 `.env.example` 的 `DATABASE_URL`（生产库经内网） |
| Redis | 连接串取自 `REDIS_URL`，用于限流、会话与幂等 |
| 链 RPC | BSC / ETH / Base 等节点地址取自环境变量与 `addresses.json` |
| Stripe（法币，可选） | 测试/生产凭据由负责人从密钥管理获取，仅本地 `.env` 使用 |
| 部署凭据 | 见 `gateway/deploy/.env.deploy`（仅名称与获取方式；权限 0600，不入库） |

注意：任何密钥、口令、证书**只写在本地/服务器环境变量**，禁止提交到仓库或日志。

## 四、交付流程

- **分支模型**：`main` 受保护；功能/修复走独立分支，经 MR 合并；提交须带 `Signed-off-by`（DCO 校验）。
- **合并门槛**：CI 八阶段通过（lint / build / unit / docs / integration / security / package / deploy），`docs` 阶段校验必选文档存在与索引链接。
- **发布与回滚**：统一入口见 [DEPLOY.md](DEPLOY.md)，各模块见 `docs/modules/<module>/DEPLOY.md`；回滚命令与演练见 `docs/runbook/deploy-rollback.md`。
- **文档变更**：新增文档须在同一 MR 登记 `INDEX.md`；任务在 `TASKLIST.md` 验收通过即剪切归档到 `TASKLIST-ARCHIVE-<YYYY>.md`。

## 五、值班与升级路径

- **健康与指标入口**：`/healthz`、`/livez`、`/readyz`、`/api/v1/health`、`/metrics`；就绪探针 503 表示 degraded。
- **告警渠道**：系统巡检按阈值推送（5xx 比例、链同步滞后等），去重窗口内同键仅推一次。
- **值班手册**：`docs/runbook/gateway-health.md`（健康异常）、`rate-limit.md`（限流 429）、`chain-rpc.md`（链 RPC 异常）、`deploy-rollback.md`（发布回滚）。
- **升级路径**：一线值班按手册处置；无法恢复时升级至模块负责人与项目接口人，联系人以 [OWNERS.md](OWNERS.md) 为准（此处不重复组表）。

## 六、常见问题

1. **依赖版本不一致**：统一使用 Node.js 22.x + `npm ci`；避免混用全局依赖导致构建差异。
2. **启动即失败**：多为环境变量缺失；对照模块 `.env.example` 补齐 `DATABASE_URL`、`REDIS_URL`、链 RPC 等。
3. **数据库未就绪**：需按顺序执行 `db/migrations/*/*.sql`，再启动服务。
4. **cluster 下重复告警/巡检**：定时巡检与告警仅在主实例运行（`isPrimaryInstance`），排查时勿误判为缺实例。
5. **文档 CI 失败**：新增文档未登记 `INDEX.md` 或链接失效；TASKLIST 出现已完成行会被归档检查拦截。
