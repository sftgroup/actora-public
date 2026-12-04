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
- `services.reasons` 出现 `keel unavailable`、`chain_sync_stale`、`database_disconnected`、`chain_disconnected` 等。
- 监控或巡检告警（`/readyz` 503、外部探测失败）。

## 判断

1. 先确认访问的是哪个入口（探针路径按进程不同）：

   | 入口 | 端口 | 存活 | 就绪 |
   |---|---|---|---|
   | 主站壳 U0 | 3090 | `/healthz` `/livez` | `/readyz` `/api/v1/health` |
   | 拆分单元 | 3091–3095 | `/healthz` `/health` | `/readyz`（仅新版本）；`/api/v1/health` 不存在 |

   > 现网 g2(3091)/g3(3092)/g5(3095) 制品早于探针分层，`/readyz` 返回 404，下次单元发版补齐；值班以 `/health` 判定就绪。

2. 拉取主站健康详情：
   ```bash
   curl -s http://127.0.0.1:3090/api/v1/health | jq .
   ```
3. 逐项判读 `services`：
   - `database`=disconnected：数据库连接/迁移问题。
   - `chain`=disconnected 或 `syncLagHours` 增大：RPC 或索引器异常，转 `chain-rpc.md`。
   - `keel`=`null`：Keel 依赖不可用。
   - `idemStore`=error：幂等存储异常。
4. 结合 `pm2 jlist` 确认进程状态与重启次数；结合 `/metrics` 看 `actora_http_request_duration_seconds_count{status="503"}` 与 DB 池水位。

## 操作

- 数据库：检查 `DATABASE_URL`、连接池、最近迁移；必要时 `pm2 restart actora-gateway`。
- 链：按 `chain-rpc.md` 切换 RPC。
- Keel：确认外部依赖可用；无法恢复时按仓库已知问题（#192/#240）记录并升级。
- 幂等存储：检查 Redis 连接；恢复后重启。
- 注意：`/healthz` 恒 200，**不要**把就绪检查配到 `/healthz`，否则 DB 抖动也会摘实例。

## 验证

```bash
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:3090/api/v1/health
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:3090/healthz
```
期望就绪 `200`（`status=ok`）、存活恒 `200`。

## 升级

- 15 分钟内无法恢复 → 升级至当班负责人。
- 涉及链上资金/结算 → 同步升级并启动对账脚本。
