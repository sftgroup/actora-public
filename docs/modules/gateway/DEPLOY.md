---
doc: deploy
project: actora
owner_group: actora 组
maintainer: "@sftgroup"
updated: 2026-12-04
version: 1.0
status: active
frozen: false
---

# gateway 部署说明

## 环境与依赖

| 项 | 值 |
|----|----|
| 生产主机 | `pocketx-prod`（`43.159.60.46`） |
| 代码目录 | `/home/ubuntu/Actora`（`main`） |
| 进程 | `actora-gateway`（cluster×2，`:3090`）、`actora-u3`（fork×1，`:3093`） |
| 制品 | `gateway-<sha12>.tgz`，不可变 |
| 运行目录 | `gateway/.deploy/<app>/current` 软链 |
| 依赖 | Node.js 22、PostgreSQL、Redis、pm2 |

## 部署步骤

```bash
ssh -o BatchMode=yes pocketx-prod
cd /home/ubuntu/Actora
git fetch --all && git checkout main && git pull --ff-only
npm ci
python3 gateway/deploy/gw_deploy.py --app gateway --from-artifact
readlink gateway/.deploy/gateway/current
pm2 startOrReload gateway/ecosystem.config.js --only actora-gateway
pm2 startOrReload gateway/ecosystem.config.js --only actora-u3
curl -fsS http://127.0.0.1:3090/api/v1/health
```

数据库迁移由部署脚本按 `gateway/db/migrations/{g1,g2,g4}` 顺序执行；迁移入口缺失时脚本应停止，不得跳过。

## 配置项

| Key | 说明 | 必填 | 默认 | 是否敏感 |
|-----|------|------|------|----------|
| `DATABASE_URL` | 生产库 `127.0.0.1:5433/actora` | 是 | — | 是 |
| `REDIS_URL` | 限流 / 会话 / 幂等 | 是 | — | 是 |
| `JWT_SECRET` | 会话签名 | 是 | — | 是 |
| `ADMIN_KEY` | 管理接口 | 是 | — | 是 |
| `PAYLOAD_KEY_KEK` | 托管 payload 私钥 | 否 | 空 | 是 |
| `U3_PROXY_URL` | U3 地址 | 是 | `http://127.0.0.1:3093` | 否 |
| `GATEWAY_INTERNAL_URL` | U3 回环到主站 | 是 | `http://127.0.0.1:3090` | 否 |
| `STRIPE_SECRET_KEY` | 平台自营套餐法币 | 否 | 空 | 是 |
| `ALERT_FEISHU_WEBHOOK_URL` | 告警 | 否 | 空 | 是 |
| `INTERNAL_IDEM_ALLOW_MEMORY` | 生产必须为空 | 否 | 空 | 否 |

## 回滚

```bash
cd /home/ubuntu/Actora
readlink gateway/.deploy/gateway/current
python3 gateway/deploy/gw_deploy.py --app gateway --rollback
readlink gateway/.deploy/gateway/current
pm2 restart actora-gateway --update-env
curl -fsS http://127.0.0.1:3090/api/v1/health
```

回滚只切 `current` 软链并重启，不重建、不重新编译；数据库迁移不自动回退，涉及破坏性迁移时按 runbook 人工处理。

## 健康检查

| 检查 | 命令 | 期望 |
|------|------|------|
| 主健康 | `curl -fsS http://127.0.0.1:3090/api/v1/health` | 200，`status=ok` |
| 数据库 | 同上 | `services.database=connected` |
| 链同步 | 同上 | `syncLagHours ≤ 24` |
| 限流 | 连续请求 `/api/v1/auth/challenge` | 超出阈值返回 429 与 `Retry-After` |
| Host 校验 | `curl -H 'Host: evil.example.com' http://127.0.0.1:3090/api/v1/health` | 403 `Host not allowed` |

## 日志与监控

- `gateway/logs/out.log`、`gateway/logs/err.log`（`merge_logs: true`）。
- `gateway/logs/u3-out.log`、`u3-err.log`。
- `pm2 logs actora-gateway` / `pm2 logs actora-u3`。
- 告警：入金、x402 容量、Keel RPC 配额、订单对账差异推送到飞书 / 通用 webhook。

## 变更记录

| 日期 | 变更 |
|------|------|
| 2026-12-04 | 建立模块部署文档 |
| 2026-11-29 | 发布契约只读说明、CI 门禁子集 |
| 2026-11-08 | AA 自动续订下线，保留 `/bundler` |
