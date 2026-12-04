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

# contracts 部署说明

## 环境与依赖

| 项 | 值 |
|----|----|
| 网络 | Sepolia `11155111`（测试）、BSC `56`、Ethereum `1`、Base `8453` |
| 编译器 | solc 0.8.24，evm `cancun`，optimizer 200 |
| 工具 | Foundry（`forge`、`cast`） |
| 地址真值 | `actora-contracts/CONTRACTS.md` 与 `deployments/addresses.json` |
| RPC | 见 `CONTRACTS.md` 的 RPC 表 |

## 部署步骤

```bash
cd actora-contracts
cp .env.example .env
forge build
forge test -vvv
DRY_RUN=1 ./script/rotate-owner.sh
forge script script/DeployA2A.s.sol --rpc-url "$RPC_URL" --private-key "$PRIVATE_KEY" --broadcast
```

部署后必须同步：

1. `actora-contracts/CONTRACTS.md` 与 `deployments/addresses.json`。
2. 网关 `.env` 的 `IDENTITY_REGISTRY*`、`SUBSCRIPTION_MANAGER*`、`A2A_PROTOCOL*`、`REPUTATION_REGISTRY*`。
3. `actora-sdk/src/config/config.ts` 的 `KNOWN_CHAINS`。
4. web 的 `NEXT_PUBLIC_*` 合约地址。

## 配置项

| Key | 说明 | 必填 | 默认 | 是否敏感 |
|-----|------|------|------|----------|
| `RPC_URL` | 目标链 RPC | 是 | — | 否 |
| `PRIVATE_KEY` | 部署者私钥 | 是 | — | 是 |
| `ETHERSCAN_API_KEY` | 合约验证 | 否 | 空 | 是 |
| `CANONICAL_IDENTITY_REGISTRY` | ERC-8004 canonical 身份单例 | 是 | `0x8004A169…a432` | 否 |
| `CANONICAL_REPUTATION_REGISTRY` | canonical 信誉单例 | 是 | `0x8004BAa1…9b63` | 否 |

## 回滚

合约不可回滚，也不可原地覆盖。撤回路径：

1. 网关 `.env` 切回旧合约地址，执行 `python3 gateway/deploy/gw_deploy.py --app gateway --rollback` 并重启。
2. 权限异常时使用 `script/RotateOwnership.s.sol` / `script/rotate-owner.sh` 轮换 owner（先 `DRY_RUN=1`）。
3. 记录旧地址与新地址到 `CONTRACTS.md` 的变更记录。

## 健康检查

```bash
cast call <SubscriptionManager> "defaultPlatformFee()(uint256)" --rpc-url "$RPC_URL"
cast call <SubscriptionManager> "platformFeeCollector()(address)" --rpc-url "$RPC_URL"
cast code <address> --rpc-url "$RPC_URL" | head -c 16
```

期望：`defaultPlatformFee` 返回 `0`；`platformFeeCollector` 为 `0x1663…bdcb`；`cast code` 非 `0x`。

## 日志与监控

- 部署回执：`broadcast/<Script>/<chainId>/run-latest.json`。
- 监控：owner 变更、`platformFeeCollector` 变更、`SettlementRegistry.writers` 变更均应告警。
- 轮换记录：`CONTRACTS.md`「Owners & 收款地址」表。

## 变更记录

| 日期 | 变更 |
|------|------|
| 2026-12-04 | 建立模块部署文档 |
| 2026-11-10 | `ConfigurationRegistry` / `MultiEndpointRegistry` 退役 |
| 2026-11-01 | 三链 27 合约 owner 轮换至冷钱包 `0xfab6…ef0a` |
