---
doc: deploy
project: actora
owner_group: actora 组
maintainer: "@sftgroup"
updated: 2026-12-05
version: 1.1
status: active
frozen: false
---

# Actora 部署总览

> 本文件只写整体上线顺序、公共配置与回滚入口；各模块细节见 `docs/modules/<module>/DEPLOY.md`。
> 官方发布与部署只在私有主仓执行；本公开镜像仓可用于审计与自建。

## 一、环境清单

| 环境 | 地址 | 端口 / 域名 | 账号来源 |
|------|------|-------------|----------|
| dev | `127.0.0.1` | 网关 `3090`；web `3100` | 本机 `.env` / `.env.local` |
| build | `192.168.1.114`（第二构建机） | 前端与 Docker 构建 | 本机凭据，不入仓 |
| staging | 未独立部署 | — | 以生产同构临时实例验证 |
| prod | `pocketx-prod`（`43.159.60.46`） | 网关 `3090`、U3 `3093`、web `3100`、站点 `https://actora.codes` | 私钥与凭据仅存私有主仓与本机 `.env.deploy`（`0600`） |

生产仓库：`/home/ubuntu/Actora`（`main`）。运行制品：
`gateway/.deploy/gateway/current` 与 `gateway/.deploy/u3/current` 为软链，指向不可变 release 目录。

## 二、依赖与版本

| 依赖 | 版本 | 用途 |
|------|------|------|
| Node.js | 22.x | 网关、前端、SDK、MCP、示例 |
| npm | 10.x | 依赖与构建 |
| PostgreSQL | 生产 `127.0.0.1:5433/actora` | 业务库（网关与 conversation 共用） |
| Redis | `REDIS_URL` | 限流、会话、支付幂等 |
| pm2 | 生产宿主机 | 进程守护（`actora-gateway` cluster×2、`actora-u3` fork×1） |
| solc / Foundry | 0.8.24 / 当前 CI 镜像 | 合约编译与部署脚本 |
| Next.js | 16.4.6 | web 构建 |
| Stripe API | `https://api.stripe.com/v1` | 平台自营套餐法币 |

## 三、整体上线顺序

1. contracts：仅在需要新链 / 新合约时部署，更新地址表与网关 `.env`。
2. gateway：构建不可变制品 `gateway-<sha12>.tgz` → `gw_deploy.py --from-artifact` → 健康检查。
3. web：复用 CI 产出的 `fe-<sha12>.tgz` → `fe_deploy.py --from-artifact` → 首页与 API 冒烟。
4. sdk / mcp：私有主仓触发 npm 发布，版本不可变。
5. examples：升级依赖并跑 `npm run typecheck` 与只读示例。

模块步骤与回滚：[contracts](docs/modules/contracts/DEPLOY.md)、[gateway](docs/modules/gateway/DEPLOY.md)、[web](docs/modules/web/DEPLOY.md)、[sdk](docs/modules/sdk/DEPLOY.md)、[mcp](docs/modules/mcp/DEPLOY.md)、[examples](docs/modules/examples/DEPLOY.md)。

## 四、公共配置项

| Key | 说明 | 必填 | 默认 | 是否敏感 |
|-----|------|------|------|----------|
| `PORT` | 网关监听端口 | 是 | `3090` | 否 |
| `NODE_ENV` | 运行环境 | 是 | `production` | 否 |
| `DATABASE_URL` | PostgreSQL 连接串 | 是 | — | 是 |
| `REDIS_URL` | Redis 连接串 | 是 | `redis://localhost:6379` | 是 |
| `JWT_SECRET` | 会话 JWT 签名密钥 | 是 | — | 是 |
| `ADMIN_KEY` | 管理接口密钥 | 是 | — | 是 |
| `MASTER_ENCRYPTION_KEY` | 租户 API Key 落库加密 | 是 | — | 是 |
| `PAYLOAD_KEY_KEK` | 托管 payload 私钥主密钥 | 否 | 空（能力禁用） | 是 |
| `PUBLIC_GATEWAY_URL` | 对外网关地址 | 是 | `https://actora.codes` | 否 |
| `CORS_ORIGIN` | 允许来源（逗号分隔） | 是 | `http://localhost:3100` | 否 |
| `IDENTITY_REGISTRY` / `SUBSCRIPTION_MANAGER` | Sepolia 合约地址 | 是 | 见 `.env.example` | 否 |
| `IDENTITY_REGISTRY_BSC` / `_ETHEREUM` / `_BASE` | 三链合约地址 | 是 | 见 `.env.example` | 否 |
| `STRIPE_SECRET_KEY` | 平台自营套餐法币 | 否 | 空（端点 503） | 是 |
| `STRIPE_WEBHOOK_SECRET` | Stripe webhook 验签 | 否 | 空（webhook 503） | 是 |
| `KEEL_WALLET_API_KEY` | Keel WaaS 凭证 | 否 | 空 | 是 |
| `ALERT_FEISHU_WEBHOOK_URL` | 告警通道 | 否 | 空 | 是 |

完整变量以 `actora-gateway/.env.example` 与 `actora-gateway/src/config.ts` 为准。

## 五、可执行回滚

### 5.1 gateway

```bash
cd /home/ubuntu/Actora
readlink gateway/.deploy/gateway/current
python3 gateway/deploy/gw_deploy.py --app gateway --rollback
readlink gateway/.deploy/gateway/current
pm2 restart actora-gateway --update-env
curl -fsS http://127.0.0.1:3090/api/v1/health
```

期望：`current` 软链指向上一个 release；`/api/v1/health` 返回 HTTP 200 且 `services.database=connected`。

### 5.2 web

```bash
cd /home/ubuntu/Actora
python3 web/deploy/fe_deploy.py --rollback
pm2 restart actora-frontend --update-env
curl -fsS -o /dev/null -w '%{http_code}\n' http://127.0.0.1:3100/
```

期望：上一不可变前端制品被重新指向，首页返回 `200`。

### 5.3 sdk / mcp

```bash
npm dist-tag add @actora/sdk@<上一个版本> latest
npm dist-tag add @actora/mcp@<上一个版本> latest
npm view @actora/sdk dist-tags --json
npm view @actora/mcp dist-tags --json
```

已发布版本不可变，只能新增版本或切换 `latest` 标签；禁止覆盖已发布版本。

### 5.4 contracts

合约不可回滚。需要撤回时，把网关 `.env` 中的对应地址切回旧实例并重启网关：

```bash
cd /home/ubuntu/Actora
python3 gateway/deploy/gw_deploy.py --app gateway --rollback
pm2 restart actora-gateway --update-env
```

权限类变更使用 `actora-contracts/script/RotateOwnership.s.sol` 与 `rotate-owner.sh`（先 `DRY_RUN=1` 预演）。

## 六、健康检查

| 对象 | 命令 | 期望输出 |
|------|------|----------|
| gateway | `curl -fsS http://127.0.0.1:3090/api/v1/health` | HTTP 200；`status=ok`；`services.database=connected` |
| gateway（降级） | 同上 | HTTP 503；`services.reasons` 含 `chain_disconnected` / `database_disconnected` / `chain_sync_stale` |
| U3 / MCP | `curl -fsS -X POST http://127.0.0.1:3093/mcp -H 'Content-Type: application/json' -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'` | `result.tools` 长度为 52 |
| web | `curl -fsS -o /dev/null -w '%{http_code}' http://127.0.0.1:3100/` | `200` |
| contracts | `cast call <SubscriptionManager> "defaultPlatformFee()(uint256)" --rpc-url <RPC>` | `0` |
| pm2 | `pm2 jlist` | `actora-gateway` 2 实例 online；`actora-u3` 1 实例 online |

## 七、日志与监控

| 项 | 位置 / 方式 | 说明 |
|----|-------------|------|
| 网关日志 | `gateway/logs/out.log`、`gateway/logs/err.log` | pm2 `merge_logs: true` |
| U3 日志 | `gateway/logs/u3-out.log`、`u3-err.log` | 独立进程 |
| 实时查看 | `pm2 logs actora-gateway`、`pm2 logs actora-u3` | 排障入口 |
| 访问日志 | 网关 `accessLog` 中间件 | 含 request-id，供跨进程串联 |
| 指标 | `startMetricsReporter`（`METRICS_INTERVAL_SEC`） | 每 worker 独立计数 |
| 告警 | `ALERT_FEISHU_WEBHOOK_URL` / `ALERT_WEBHOOK_URL` | x402、入金、Keel RPC、订单对账 |
| 健康降级 | `/api/v1/health` 返回 503 | 触发 runbook |

## 八、变更记录

| 日期 | 变更 | 影响 |
|------|------|------|
| 2026-12-05 | 环境清单补充第二构建机 `192.168.1.114`（前端与 Docker 构建） | 文档 |
| 2026-12-05 | 补充 `.45` / `.166` git SOCKS5 代理口径 | 文档 |
| 2026-12-04 | 建立 v2.4 部署文档与模块级 DEPLOY | 文档 |
| 2026-11-29 | 公开镜像拆分、发布契约与 CI 子集 | 发布流程 |
| 2026-11-08 | AA 自动续订 / 按次代扣下线 | 网关配置 |
| 2026-11-01 | 三链 27 合约 owner 轮换至冷钱包 | 合约权限 |
