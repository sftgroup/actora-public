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

# Runbook：限流（429）

## 症状

- 客户端收到 `429 Too Many Requests`，响应头含 `Retry-After` / `RateLimit-*`。
- 响应体 `limit_type='route'` 时表示命中逐路由限额；无 `limit_type` 时多为进程级总限流。
- 生产为 PM2 cluster×2，同一 IP 的进程级额度实际约为配置值 ×2（两实例各计）。

## 判断

1. 先看响应体与头，区分三类限额（均按客户端 IP、60s 固定窗口）：

   | 限额 | 作用范围 | 默认值 |
   |---|---|---|
   | 进程级总限流 | 每个 entry 进程 | 1000 次/分钟 |
   | `auth` | `/api/v1/auth/*`、OAuth 注册/授权/换令牌/撤销 | 30 次/分钟 |
   | `public-read` | a2a events/task-result、traces 查询 | 120 次/分钟 |
   | `agent-mcp` | Agent MCP 工具调用 | 120 次/分钟 |

2. 确认是否单来源高频：查看 `gateway/logs/out.log` 同一 IP 的请求密度，或 `/metrics` 中对应 `route`/`status="429"` 计数。
3. 确认是否误伤正常用户：对比限流配置、`X-Forwarded-For` 与 `trust proxy` 设置。
4. 区分网关自身限流与上游（Cloudflare / RPC）限流。

## 操作

- 正常业务突增：与调用方沟通退避，必要时临时上调阈值并记录变更。
- 恶意刷量：保持限流，必要时在反代层加封禁。
- 误配置导致：恢复默认阈值后 `pm2 restart actora-gateway`。

## 验证

用最低额度的 `auth` 路由验证（35 次 > 30 次/分钟）：

```bash
for i in $(seq 1 35); do
  curl -s -o /dev/null -w '%{http_code}\n' \
    -X POST -H 'content-type: application/json' \
    -d '{"walletAddress":"0x0000000000000000000000000000000000000000"}' \
    http://127.0.0.1:3090/api/v1/auth/challenge
done | sort | uniq -c
```

预期出现 `400/401` 与 `429` 混合（未带合法体时 4xx，超阈值后 429）。不要用 `seq 1 90` 打 `public-read` 路径——其限额为 120 次/分钟，90 次不会触发。

## 升级

- 大面积 429 影响可用性 → 升级当班负责人并评估临时放量。
- 与安全事件相关 → 同步安全负责人。
