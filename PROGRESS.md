---
doc: progress
project: actora
owner_group: actora 组
maintainer: "@sftgroup"
updated: 2026-12-04
version: 2.0
status: active
frozen: false
---

# Actora 里程碑

| 里程碑 | 模块 | 负责组 | 计划 | 实际 | 状态 | 说明 |
|--------|------|--------|------|------|------|------|
| M1 文档规范切换 | — | actora 组 | 2026-12-04 | 2026-12-04 | ✅ | 6 项文档任务 + 定位/术语修正（ACTORA-WEB-105/106）已归档，见归档卷 |
| M2 网关安全收口 | gateway | actora 组 | 2026-12-23 | — | 🔄 | GW-102/103 已归档（#294 生产 `615679108`，含 g4/前端；#295 公网 openapi）；token 轮换、#185 在办 |
| M3 可观测性与值班就绪 | gateway | actora 组 | 2026-12-31 | — | 🔄 | GW-107/108 已归档（#298/#299）；生产 `99fb76cdf` 回归通过：pino JSON access log + W3C traceparent 串联、`X-Request-Id` 回显/透传、`[metrics]` 60s 窗口行；GW-109 桌面演练完成，待复测；生产健康因 BSC RPC 429 仍 degraded（既有问题） |
| M4 公开契约与发布 | — | actora 组 | 2027-01-15 | 2026-12-04 | ✅ | GW-110/113、SDK-102、MCP-102、EX-102 全部归档（PR #300/#301/#302/#303/#304/#305）；公开 15 路径 / 内部 53 路径双文档；MCP 协议协商 + 工具清单快照门禁；示例回归 `actora-examples` `d4a3557` CI typecheck 通过 |
