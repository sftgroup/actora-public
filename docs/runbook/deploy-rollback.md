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

# Runbook：部署与回滚

## 症状

- 发布后健康检查失败、错误率上升或功能回归。
- 需要回到上一个稳定制品。

## 判断

1. 确认当前制品版本：
   ```bash
   readlink gateway/.deploy/gateway/current
   ```
2. 查看健康与日志：`/api/v1/health`、`gateway/logs/{out,err}.log`。
3. 判断是制品问题还是配置/数据问题。

## 操作

### gateway 回滚

```bash
python3 gw_deploy.py --app gateway --rollback
pm2 restart actora-gateway
```

### web 回滚

```bash
python3 fe_deploy.py --rollback
```

### sdk / mcp 回滚

```bash
npm dist-tag add @actora/sdk@<prev> latest
npm dist-tag add @actora/mcp@<prev> latest
```

### contracts 回滚

- 合约不可变：通过切换 `addresses.json` 指向旧地址并轮换脚本处理，禁止原地改写。

## 验证

```bash
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:3090/api/v1/health   # 200
curl -s -o /dev/null -w '%{http_code}\n' https://actora.codes/                 # 200
```

- MCP：`tools/list` 数量符合预期（52/43/9）。
- 合约：`cast call <platformFee>` 为 0。

## 升级

- 回滚仍失败 → 升级负责人并保留 `current` 软链与日志现场。
- 涉及数据迁移 → 评估回滚对数据的影响，必要时走 ADR。
