---
doc: progress
project: actora
owner_group: actora 组
maintainer: "@sftgroup"
updated: 2026-12-05
version: 2.9
status: active
frozen: false
---

# Actora 里程碑

| 里程碑 | 模块 | 负责组 | 计划 | 实际 | 状态 | 说明 |
|--------|------|--------|------|------|------|------|
| M1 文档规范切换 | — | actora 组 | 2026-12-04 | 2026-12-04 | ✅ | 6 项文档任务 + 定位/术语修正（ACTORA-WEB-105/106）已归档，见归档卷 |
| M2 网关安全收口 | gateway | actora 组 | 2026-12-23 | — | 🔄 | GW-102/103、GW-106 已归档（#294 生产 `615679108`，含 g4/前端；#295 公网 openapi；GW-106 Keel 配额补充 + syncLag 解除：三链 RPC 恢复 200、旧游标经 owner 确认无用户操作后推至 head-2、`/readyz` 由 degraded 恢复 200，2026-12-05）；token 轮换、#185（GW-104 B3）在办 |
| M3 可观测性与值班就绪 | gateway | actora 组 | 2026-12-31 | 2026-12-04 | ✅ | GW-107/108/109 全部归档（#298/#299 + 演练记录 v1.1）；生产 `99fb76cdf` 回归与复测通过：pino JSON access log + W3C traceparent 串联、`X-Request-Id` 回显/透传、`[metrics]` 窗口行与 `/metrics` 503 可观测；阈值四项保持不变；后续 GW-114（单元 `/readyz`）已归档（`gw_deploy.py --app g2/g3/g5` 发版 `f179e41e0`，生产复测 `/readyz` 均 200）、GW-111（压测/容量基线）已归档（25 rps 持续 P95 21.5ms、DB 15/100，限流为绑定约束）、GW-115（告警去重键）已归档（M5，PR #306）；生产健康 degraded 属既有 BSC RPC 429；WEB-102（前端错误 + Web Vitals 上报）已归档（PR #307，生产前端 BUILD_ID `1796385414947`，`/telemetry` 回归 204/400/403） |
| M4 公开契约与发布 | — | actora 组 | 2027-01-15 | 2026-12-04 | ✅ | GW-110/113、SDK-102、MCP-102、EX-102 全部归档（PR #300/#301/#302/#303/#304/#305）；公开 15 路径 / 内部 53 路径双文档；MCP 协议协商 + 工具清单快照门禁；示例回归 `actora-examples` `d4a3557` CI typecheck 通过 |
| M5 审计与安全收口 | — | actora 组 | 2026-12-31 | — | 🔄 | 承接主干审计（#182–#195、#240、#244、#262、#284）遗留：补录 16 项已完成归档（#186 C1/O1/O2 归 M3；其余 15 项归 M5：#185 主体 / #182 / #183 / #187 / #188 主体 / #189 / #190 主体 / #191 / #192 门禁1-2 / #194 主体 / #195 C4-D6 / #244 / #262 / #284 / #114 治理）；在办 CTR-103、GW-127、GW-132~135；新增归档 SDK-105（PR #308，wagmi3/vitest4，dev audit 清零，#188 关闭）、EX-105（PR #309，e2e.yml 残留清理与 PROGRESS 同步，#190 关闭）、WEB-110（PR #310，登录提示三语文案，#287 关闭）、WEB-111（PR #311，viem 2.58.10 消除 ws 传导，audit 12→10，#114 保持 OPEN 待上游 zod 升级与人工钱包回归）；SDK-103（PR #313，`83ddae9f`，TypeDoc 生成 `sdk/docs/api` 26 文件并接入 CI 漂移门禁；公开镜像 actora-sdk `9f739c7`，含 #314 夹具修复，公开 CI 绿）；GW-130（PR #316，`d46e0418`，部署脚本三问题收口）；GW-128（PR #317，`cf22936f`，显式 any 86→71 + CI 预算 ratchet + gitleaks 基线复核）；MCP-103（PR #318，`dae90b3e`，53 工具读写标注审计 + annotations 纳入快照漂移门禁）；四 PR 随前端生产发布 BUILD_ID `1796387932024`（双实例 200、部署期 5xx=0）；EX-103（PR #319，`e313c635`，自建市场最小示例 `examples/sdk-own-market.ts`，公开镜像 `actora-examples` `a71aa6b`）；GW-112（PR #320，`74ef0726`，admin 管理面 OpenAPI 契约 `gateway/openapi.admin.json`，35 条注册表驱动 + adminKeyAuth 门禁）；WEB-103（PR #321，`1a37d5ee`，`/docs/sdk`、`/docs/mcp` 页头与标签抽为 `DocsPageHeader` 客户端组件，随站点语言切换 en/zh-Hant/zh-CN，正文仍为服务端实时渲染的英文 README）；WEB-104（PRD 定稿 v1.0：四项开放问题评审通过——指标首版基线、信誉沿用 ERC-8004、MCP 分级按 MCP-103、多链 BSC 主/ETH·Base 待验证；INDEX/README 解除草案标注）；GW-115（链同步告警去重键）已归档（PR #306，生产 `f179e41e0` 去重复测通过）；GW-129（PR #322，`42356354`，PITR 备份增强 + 完整恢复演练：WAL 归档迁出 PGDATA 并 bind mount、`archive_timeout=300`、新增每日物理基备与 `pitr_drill.py`；WAL 1157 段/19G→4 段/17M，演练目标 16:00:50+00 回放至 `50/BC002F10`/timeline 2/表计数一致，异地副本与备份失败监控为遗留）；GW-137（PR #323，`1cd450b7`，`backup_health.sh` 每小时检查基备年龄 26h/sha256、`backup.log` FATAL、`pg_stat_archiver` 滞后 30min 与失败晚于成功，飞书告警去重/6h 重推/恢复通知；生产 `/home/ubuntu/backups/bin` 安装并加 cron `15 * * * *`，首跑 `OK archiver_lag=167s`、飞书 `code:0`）、GW-138（PR #323，异地副本 `PITR_OFFSITE` 预留：读取 `/home/ubuntu/backups/pitr_offsite.env`，生产留空未启用，目标与凭据就绪后填写即生效）；GW-131（PR #324，`5457b1f9`，#194 A3 收口：匿名 task-result 改 allowlist 投影，去 `input_data`/`tenant_id`/`payment_*`、新增列默认不外泄，本人仍全量 + `payments`；回归 18/18、CI 16/16、生产 g3 已发版验证（2026-12-05 00:58 CST，匿名 :3092/:3090 响应已无 `tenant_id`）；残余按 ID 盲猜 `output_data` 为 SDK daemon 匿名轮询所需，接受风险）；#194 已关闭（2026-12-05，审计台账 PR #325 `aad4b513`：A3=GW-131、c 压测=GW-111）；M2 项（GW-104 已归档）不重复计入 |
