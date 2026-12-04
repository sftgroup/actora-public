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

- 客户端收到 `429 Too Many Requests`，响应头含 `Retry-After`。
- 生产为 PM2 cluster×2，单 IP 实际阈值约为配置值 ×2（两实例各计）。

## 判断

1. 确认是否单来源高频：查看 `gateway/logs/out.log` 中同一 IP 的请求密度。
2. 确认是否误伤正常用户：对比限流配置与环境变量。
3. 区分网关自身限流与上游（Cloudflare/RPC）限流。

## 操作

- 正常业务突增：与调用方沟通退避，必要时临时上调阈值并记录变更。
- 恶意刷量：保持限流，必要时在反代层加封禁。
- 误配置导致：恢复默认阈值后 `pm2 restart actora-gateway`。

## 验证

```bash
for i in $(seq 1 90); do curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:3090/api/v1/agents; done | sort | uniq -c
```
预期出现 `401` 与 `429` 混合（未带令牌时 401，超阈值 429）。

## 升级

- 大面积 429 影响可用性 → 升级当班负责人并评估临时放量。
- 与安全事件相关 → 同步安全负责人。
