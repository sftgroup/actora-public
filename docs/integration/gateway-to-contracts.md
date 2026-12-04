---
doc: integration-contract
project: actora
owner_group: actora 组
maintainer: "@sftgroup"
updated: 2026-12-04
version: 1.0
status: active
frozen: false
---

# gateway → contracts 集成契约

## 1. 范围

`actora-gateway` 读取链上状态并向 `actora-contracts` 发起交易（订阅、结算、声誉、证明等）。本契约覆盖地址来源、ABI、读写语义、失败与重试。

## 2. 地址与网络

| 项 | 约定 |
| --- | --- |
| 地址来源 | 单一事实源 `actora-contracts/deployments/addresses.json` |
| 支持链 | Sepolia 等已部署网络（以 CONTRACTS.md 为准） |
| 网关 RPC | 通过 `/rpc` 代理与 `src/services/chain-config.ts` 选择链 |
| Owner/Collector/Writer | 2026-11-01 已完成轮换，费率 0 |

## 3. 主要交互

| 场景 | 合约 | 读/写 | 说明 |
| --- | --- | --- | --- |
| 订阅状态 | SubscriptionManager | 读 | 订阅有效性 |
| 身份 | IdentityRegistry | 读/写 | Agent 身份注册 |
| 声誉 | Reputation | 读/写 | 结算后写入 |
| x402 结算 | 支付相关合约 | 写 | 支付落链 |
| 平台费率 | 平台费合约 | 读 | 当前费率 0 |

## 4. 失败语义

| 场景 | 表现 | 处理 |
| --- | --- | --- |
| RPC 限流 | `429` / 超时 | 切换备用 RPC，退避重试 |
| 交易回滚 | `revert` | 记录原因，不重发 |
| nonce 冲突 | 替换失败 | 重新取 nonce 后重建交易 |
| 地址缺失 | 配置错误 | 启动即失败，拒绝提供服务 |
| 链确认延迟 | `syncLagHours` 增大 | 告警，见 runbook |

## 5. 重试与幂等

- 读调用可重试；写交易以链上 nonce/交易哈希去重，禁止盲目重放。
- 结算类写操作以业务幂等键（订单号/回执号）保证不重复入账。
- 对账脚本 `scripts/reconcile-*.ts` 用于兜底核对。

## 6. 版本兼容

- 合约升级以新地址发布并同步 `addresses.json`，网关按配置切换，不硬编码地址。
- ABI 变更同步更新 `src/shared/contracts`；破坏性变更走 ADR 记录。
- 上线顺序：contracts 先于 gateway（见根级 `DEPLOY.md`）。
