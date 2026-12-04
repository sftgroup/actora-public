---
doc: deploy
project: actora
owner_group: actora 组
maintainer: "@sftgroup"
updated: 2026-12-04
version: 1.1
status: active
frozen: false
---

# web 部署说明

## 环境与依赖

| 项 | 值 |
|----|----|
| 框架 | Next.js 16.4.6 App Router、React 19.3.1 |
| 构建产物 | `.next/` |
| 制品 | `build-cache/actora/fe-<sha12>.tgz`（首层 `.next/`），不可变 |
| 进程 | `actora-frontend`（pm2） |
| 默认端口 | `3100`（与 `FRONTEND_URL` / `CORS_ORIGIN` 一致） |

## 部署步骤

```bash
cd /home/ubuntu/Actora
git fetch --all && git checkout main && git pull --ff-only
python3 web/deploy/fe_deploy.py --from-artifact
pm2 startOrReload ecosystem.config.js --only actora-frontend
curl -fsS -o /dev/null -w '%{http_code}\n' http://127.0.0.1:3100/
```

公开镜像仓只构建 `.next/`；官方发布与部署只在私有主仓执行。

## 配置项

| Key | 说明 | 必填 | 默认 | 是否敏感 |
|-----|------|------|------|----------|
| `NEXT_PUBLIC_GATEWAY_URL` | 网关地址 | 是 | `https://actora.codes` | 否 |
| `NEXT_PUBLIC_WALLETCONNECT_PROJECT_ID` | WalletConnect | 是 | — | 否 |
| `NEXT_PUBLIC_*_RPC_URL` | 链 RPC | 是 | 公共节点 | 否 |
| `NEXT_PUBLIC_SUBSCRIPTION_MANAGER_ADDRESS` | 订阅合约 | 是 | 见 `.env.example` | 否 |
| `PINATA_JWT` | 服务端 IPFS 上传 | 否 | 空 | 是 |

只有 `NEXT_PUBLIC_*` 会内联进浏览器包；服务端密钥由部署平台注入，不得提交。

## 回滚

```bash
cd /home/ubuntu/Actora
python3 web/deploy/fe_deploy.py --rollback
pm2 restart actora-frontend --update-env
curl -fsS -o /dev/null -w '%{http_code}\n' http://127.0.0.1:3100/
```

回滚指向上一不可变 `fe-<sha12>` 制品，不重新构建。

## 健康检查

| 检查 | 命令 | 期望 |
|------|------|------|
| 首页 | `curl -fsS -o /dev/null -w '%{http_code}' http://127.0.0.1:3100/` | `200` |
| 网关连通 | 浏览器打开门户首页 | Agent 列表正常加载 |
| 静态资源 | `curl -I http://127.0.0.1:3100/_next/static/` | 非 5xx |

## 日志与监控

- `pm2 logs actora-frontend`。
- 前端构建失败以 CI `build` 阶段为准，不进入部署。
- 网关 5xx 会反映为页面数据加载失败，按 `docs/runbook/gateway-health.md` 处理。

## 变更记录

| 日期 | 变更 |
|------|------|
| 2026-12-04 | 建立模块部署文档 |
| 2026-11-29 | 移除生产路径 ecosystem，部署仅在私有主仓 |
