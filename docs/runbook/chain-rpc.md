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

- `health.services.chain=error` 或 `syncLagHours` 持续增大（如 ≈463h）。
- 链上读写失败、结算延迟、`reconcile-*.ts` 报差异。

## 判断

1. 读取健康与同步指标：
   ```bash
   curl -s http://127.0.0.1:3090/api/v1/health | jq '.services | {chain,lastSyncAt,syncLagHours,syncedAgentCount}'
   ```
2. 直连 `/rpc` 测试目标链可用性与延迟。
3. 检查 `src/services/chain-config.ts` 当前链与 RPC 配置。
4. 确认是否为 RPC 限流（`429`）或网络问题。

## 操作

- RPC 异常：切换备用 RPC（更新配置后 `pm2 restart actora-gateway`）。
- 同步滞后：确认索引器任务在跑；必要时重启 jobs 进程。
- 地址/ABI 不一致：核对 `actora-contracts/deployments/addresses.json`。
- 结算差异：运行对账脚本核对。

## 验证

- `syncLagHours` 回落、`syncedAgentCount` 稳定增长。
- 抽样链上读写成功。

## 升级

- 资金相关差异或长时间无法同步 → 升级负责人并冻结相关写操作。
- 合约层问题转 contracts 模块负责人。
