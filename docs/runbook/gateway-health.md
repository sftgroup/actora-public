---
doc: runbook
project: actora
owner_group: actora 组
maintainer: "@sftgroup"
updated: 2026-12-04
version: 1.0
status: active
frozen: false
---

# Runbook：网关健康检查异常

## 症状

- `GET /api/v1/health` 返回 `503`，`status=degraded`。
- `services.reasons` 出现 `keel unavailable`、`sync lag high`、`database`、`chain` 等。
- 监控或巡检告警。

## 判断

1. 拉取健康详情：
   ```bash
   curl -s http://127.0.0.1:3090/api/v1/health | jq .
   ```
2. 逐项判读 `services`：
   - `database`=error：数据库连接/迁移问题。
   - `chain`=error 或 `syncLagHours` 增大：RPC 或索引器异常，转 `chain-rpc.md`。
   - `keel`=`null`：Keel 依赖不可用。
   - `idemStore`=error：幂等存储异常。
3. 结合 `pm2 jlist` 确认进程状态与重启次数。

## 操作

- 数据库：检查 `DATABASE_URL`、连接池、最近迁移；必要时 `pm2 restart actora-gateway`。
- 链：按 `chain-rpc.md` 切换 RPC。
- Keel：确认外部依赖可用；无法恢复时按仓库已知问题（#192/#240）记录并升级。
- 幂等存储：检查 Redis 连接；恢复后重启。

## 验证

```bash
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:3090/api/v1/health
```
期望 `200` 且 `status=ok`。

## 升级

- 15 分钟内无法恢复 → 升级至当班负责人。
- 涉及链上资金/结算 → 同步升级并启动对账脚本。
