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

# Runbook：链 RPC 异常与同步滞后

## 症状

- `health.services.chain=disconnected` 或 `syncLagHours` 持续增大（如 ≈466h）。
- 链上读写失败、结算延迟、`reconcile-*.ts` 报差异。
- 告警通道收到 `platform.chain_sync_stale`；恢复时收到 `platform.chain_sync_recovered`。

## 判断

1. 读取健康与同步指标：
   ```bash
   curl -s http://127.0.0.1:3090/api/v1/health | jq '.services | {chain,lastSyncAt,syncLagHours,syncedAgentCount,reasons}'
   ```
2. 直连 `/rpc` 测试目标链可用性与延迟。
3. 检查 `src/services/chain-config.ts` 当前链与 RPC 配置。
4. 确认是否为 RPC 限流（`429`）或网络问题；`/metrics` 查看 `actora_http_request_duration_seconds_count{status="5"}`。
5. 告警口径：`SYNC_LAG_ALERT_HOURS`（默认 24h），巡检每 `SYSTEM_ALERT_INTERVAL_MS`（默认 60s）评估，仅在状态迁移时推送；`dedupeKey=system:chain_sync_stale`。健康路由另有 `health:chain_sync_stale` 告警源，两源可能同时推送。

## 操作

- RPC 异常：切换备用 RPC（更新配置后 `pm2 restart actora-gateway`）。
- 同步滞后：确认索引器任务在跑；必要时重启 jobs 进程。
- 地址/ABI 不一致：核对 `actora-contracts/deployments/addresses.json`。
- 结算差异：运行对账脚本核对。
- 阈值不要为了「消警」而上调：长期滞后属于真实故障（如 #193 外部依赖），应修复根因或按 §升级 处理。

## 验证

- `syncLagHours` 回落、`syncedAgentCount` 稳定增长。
- 抽样链上读写成功。
- 告警侧确认收到 `platform.chain_sync_recovered`。

## 升级

- 资金相关差异或长时间无法同步 → 升级负责人并冻结相关写操作。
- 合约层问题转 contracts 模块负责人。
