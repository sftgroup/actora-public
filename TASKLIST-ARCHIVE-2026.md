---
doc: tasklist-archive
project: actora
owner_group: actora 组
maintainer: "@sftgroup"
updated: 2026-12-05
version: 3.2
status: active
frozen: true
---

# Actora 已完成任务归档（2026）

只追加，不修改。ID 全局唯一，永不回收。结果仅 `done` / `dropped`。

## CONTRACTS

| Task ID | 模块 | 负责组 | 任务 | 里程碑 | 结果 | 完成日期 | 备注 |
|---------|------|--------|------|--------|------|---------|------|
| ACTORA-CTR-103 | contracts | actora 组 | 合约安全修复新部署、数据迁移与地址切换（#184） | M5 审计与安全收口 | done | 2026-12-05 | PR #329（`38048f83`）：BSC/Base 部署 SubscriptionManager/ConfigurationRegistry 付费层，Base 3 计划 + 1 订阅迁移，地址/扫描块切换，生产六单元重启验证；A2A 按 #281 修复版重新部署 BSC `0xAD03…bbDb`（block 137441173）/ Base `0x0F74…B823`（block 66124298），owner 转冷钱包 `0xFab6…EF0a`，旧实例零数据无需迁移，ETH 跳过；gateway/SDK/地址表/文档已切换，worker 游标正常推进；仓库配置/地址变更待收口 PR 合并，#184 待关 |
| ACTORA-CTR-102 | contracts | actora 组 | 合约监控与 owner 变更告警 | M5 审计与安全收口 | done | 2026-12-04 | PR #327（`67f47ec2`）：三链平台合约治理面监控（owner/admin/pause/代理升级），合并 poller（约 1 次 `eth_getLogs`/分钟）、游标 `contract-admin`、`sendAlert` 6h 去重；9 个单测通过；issue 已关闭 |
| ACTORA-CTR-101 | contracts | actora 组 | 补齐合约部署与地址轮换说明 | M1 文档规范切换 | done | 2026-12-04 | `CONTRACTS.md`、`docs/modules/contracts/DEPLOY.md` |
| ACTORA-CTR-002 | contracts | actora 组 | 公开镜像拆分、自托管 runner 加固、移除 legacy 合约 | M4 公开契约与发布 | done | 2026-11-29 | `671f925`/`3d9928c`/`4200117` |
| ACTORA-CTR-001 | contracts | actora 组 | 补齐 OSS 基础文档（NOTICE/CONTRIBUTING/TRADEMARK/CODEOWNERS/DCO） | M1 文档规范切换 | done | 2026-11-04 | `665b2d8` |

## GATEWAY

| Task ID | 模块 | 负责组 | 任务 | 里程碑 | 结果 | 完成日期 | 备注 |
|---------|------|--------|------|--------|------|---------|------|
| ACTORA-GW-136 | gateway | actora 组 | 公开镜像独立发布链路补齐 | M4 公开契约与发布 | done | 2026-12-05 | 公开仓 `sftgroup/actora-gateway`：PR #1（`3a3d727`）新增 `release-artifact.yml`（路线 a：公开构件 + 私有部署件，不部署/无 Secret）；PR #2（`281e6f5a`）修正 Summary 校验文件名。实测 run #2 全绿，产出 `gateway-281e6f5a244e.tgz`（sha256 `d783c9ca…369cc9`），`ARTIFACT.json` `commit=281e6f5a…`、`version=0.2.0`、`node=v22.23.5`；包内含 `dist/index`、`entries/u3`、`package/lock`、`ecosystem`、`db` 110 文件，无 `deploy/`、无凭据；部署仍由私有主仓 `gw_deploy.py --from-artifact` 消费 |
| ACTORA-GW-104 | gateway | actora 组 | B3 生产四口径对账（#185） | M2 网关安全收口 | done | 2026-12-05 | 生产 `agentx_conversation`：`502_money_numeric78.sql` 已于 2026-12-03 13:24:16Z 应用（ledger checksum `9ba8329a…e832` == 文件 sha256），迁移文件 111 == 台账 111、pending 0 / orphan 0。四口径：A 现网 `money-backfill-check --json` 11 项 rowCount/SUM/MIN/MAX 留档（`payment_vouchers` 表不存在，502 DO 块跳过；现存列脏值 0）；B 现存 10/10 列 `numeric` precision 78 / scale 0，第 11 项因表缺失 N/A；C `payment_intents` null 0/100、`chain_subscriptions` 0/1、`a2a_task_results` 3619/3642（非空 23×1e15=SUM），空串→NULL 自洽；D `node-postgres` 读 NUMERIC 返回字符串（实测），读写契约无需改。A/B/C/D 通过；#185 主体 B1–B6 均已交付，B3 由本项收口，issue 待审计组按台账关闭（异地副本等为 #185 后续，另计） |
| ACTORA-GW-106 | gateway | actora 组 | 解除 Keel 配额与 syncLag 阻塞（#193） | M2 网关安全收口 | done | 2026-12-05 | Keel 免费发放 chain-rpc `rpc_100`（12,000,000 次，2026-12-05 01:25 CST 生效、有效期 1 年、key 不变）；三链 `eth_blockNumber` 恢复 200、近期无 429/`QUOTA_EXCEEDED`；旧游标积压经 owner 确认「无用户操作」后一次性推至各链 head-2（2026-12-05，bsc 137419750 / ethereum 26558308 / base 66076201），索引器自链头续跑（agent-transfer/reputation/a2a 等正常推进）；触发 `POST /api/v1/agents-sync` 刷新 `agents.synced_at`（23/23、owner 对账 27/0）；生产 `/readyz` 由 degraded(`chain_sync_stale`) 恢复 200（`chain=connected`、`syncLagHours≈0`、`reasons=[]`），解除 GW-127 前置阻塞；#193 其余子项（GW-132~135）不受影响 |
| ACTORA-GW-131 | gateway | actora 组 | 匿名 task-result 自增 ID 枚举随访（#194 A3 Low） | M5 审计与安全收口 | done | 2026-12-05 | PR #324（`5457b1f9`）：匿名 `GET /task-result` 改 allowlist 投影（`task_id/agent_id/task_type/status/output_data/error_message/llm_model/tokens_used/processed_at/created_at/updated_at`），去 `input_data`/`tenant_id`/`payment_*`，新增列默认不外泄；本人（租户 UUID / 付款钱包匹配）仍返回全量 + `payments`；匿名 SSE 口径不变；回归 18/18、tsc 0、CI 16/16、生产 g3 已发版验证（2026-12-05 00:58 CST，匿名 :3092/:3090 响应已无 `tenant_id`，输出与鉴权路径不变）；残余「按 ID 盲猜 `output_data`」为 SDK a2a-daemon 匿名轮询所需（`publicReadLimiter` 120/min），接受风险；#194 已关闭（2026-12-05；审计台账 PR #325 `aad4b513`，c 压测由 GW-111 完成） |
| ACTORA-GW-105 | gateway | actora 组 | GitHub token 切换 fine-grained 只读 | M2 网关安全收口 | done | 2026-12-05 | owner 确认部署侧已完成 fine-grained 只读 token 切换并关闭；token 仅存于私有部署环境，不入库、不记录凭据 |
| ACTORA-GW-137 | gateway | actora 组 | 备份 / WAL 归档失败监控接入（#185 后续） | M5 审计与安全收口 | done | 2026-12-05 | PR #323（`1cd450b7`）：新增 `backup_health.sh`（每小时）检查最新基备存在/年龄 26h/sha256、`backup.log` 末行 FATAL、`pg_stat_archiver` 滞后 30min 与 `last_failed_time > last_archived_time`；异常推送飞书（复用 `gateway/.env`，正常→异常、持续 6h 重推、恢复通知），支持 `--dry-run`/`--test-alert`；生产已安装 `/home/ubuntu/backups/bin`（ubuntu:ubuntu 750，修正原 root:root 750 导致 ubuntu cron 无法执行）并加 cron `15 * * * *`，首跑 `OK archiver_lag=167s`、飞书签名验证 `code:0`；#185 保持 OPEN（B3 由 GW-104 跟进） |
| ACTORA-GW-138 | gateway | actora 组 | PITR 异地副本预留（PITR_OFFSITE） | M5 审计与安全收口 | done | 2026-12-05 | PR #323（`1cd450b7`）：`pg_full_backup.sh` 读取 `/home/ubuntu/backups/pitr_offsite.env` 的 `PITR_OFFSITE`（模板 `offsite.env.example`），基备 + WAL 双 rsync；生产已建空配置文件（留空=不启用，无异地目标与凭据），配置目标并为 root 配置 SSH 免密后即生效，无需改 cron |
| ACTORA-GW-129 | gateway | actora 组 | PITR 备份增强与完整恢复演练（#185 后续） | M5 审计与安全收口 | done | 2026-12-04 | PR #322（`42356354`）：WAL 归档迁出 PGDATA 到宿主机 `/home/ubuntu/backups/wal_archive`（bind mount，容器重建约 20s）；`archive_timeout` 60s→300s；新增 `pg_full_backup.sh`（`pg_basebackup -Fp -Xs` + `pg_verifybackup` + sha256，保留 2 份，按最旧基备 START WAL 调 `pg_archivecleanup`，预留 `PITR_OFFSITE`）与 `pitr_drill.py`（基备 + WAL 恢复到临时容器，目标时间/全量回放，表计数比对后清理）；WAL 1157 段/19G→4 段/17M、磁盘 57G/19G→39G/37G；时间点恢复目标 16:00:50+00 通过（`redo done 50/BC002F10`、timeline 2、计数一致），无目标模式复跑通过；异地副本与备份失败监控为遗留项 |
| ACTORA-GW-112 | gateway | actora 组 | OpenAPI 覆盖 admin 与 internal 路由 | M5 审计与安全收口 | done | 2026-12-04 | PR #320（`74ef0726`）：新增 `shared/contracts/admin-endpoints.ts`（35 条：G1×19 / G3×1 / G4×15）与 `gateway/openapi.admin.json`；`buildAdminOpenApiDocument()` 逐条声明 `adminKeyAuth`（X-Admin-Key / Bearer）；`openapi:gen` 三产物 + 快照漂移门禁；`openapi.test.ts` 锁定注册表双向一致与公开文档不含 admin；`docs/INTERNAL_API.md` §11 增管理契约口径 |
| ACTORA-GW-116 | gateway | actora 组 | 越权/SSRF/鉴权加固（#182） | M5 审计与安全收口 | done | 2026-12-04 | PR #203/#205/#206/#207/#208/#209/#215/#280，余 fiat 鉴权由 GW-102（#294）收口；生产 `dd676109` 回归：伪造 Host 403、auth 90 次 60×401+30×429、12 类危险 URL 全拒 fetch=0；issue 关闭 |
| ACTORA-GW-118 | gateway | actora 组 | 可观测性 C1/O1/O2：健康分层/系统告警/admin 审计（#186） | M3 可观测性与值班就绪 | done | 2026-12-04 | PR #197/#267；生产 `dd676109` 回归 `platform.chain_sync_stale`（lag 463h>24h）、`admin_audit_log` 落 2 行无密钥；余日志/追踪见 GW-107/108 |
| ACTORA-GW-126 | gateway | actora 组 | main 直推追溯 + PR/DCO/部署来源门禁（#284） | M5 审计与安全收口 | done | 2026-12-04 | PR #286：`main-push-guard.yml` + `deploy/verify_source.py`；token 落盘两处 `.env.deploy`（0600）；残留 `-6/-7` 清理；issue 关闭 |
| ACTORA-GW-117 | gateway | actora 组 | 迁移与数据可靠性 B1/B2/B4/B5 + PITR/PgBouncer 生产落地（#185） | M5 审计与安全收口 | done | 2026-12-03 | PR #265/#266/#274；`archive_mode=on`（WAL 33 段）、PgBouncer `:6432`、每日 03:30 备份 cron；B3 四口径对账见 GW-104（issue 未关） |
| ACTORA-GW-120 | gateway | actora 组 | 分组独立部署补口（#191） | M5 审计与安全收口 | done | 2026-12-03 | PR #229/#230：`gw_deploy.py --only <group>`、ecosystem 分组、frontend/deploy 迁移、单元边界 §14；issue 关闭 |
| ACTORA-GW-121 | gateway | actora 组 | 对外可用性加固门禁 1/2（#192） | M5 审计与安全收口 | done | 2026-12-03 | PR #231/#238/#239/#241/#242；门禁 3 `/readyz` 待 GW-106/GW-127 |
| ACTORA-GW-122 | gateway | actora 组 | 完整性验证 a/b/d/e/f + D7 集成用例入 CI（#194） | M5 审计与安全收口 | done | 2026-12-03 | PR #201/#210/#225/#221/#220/#224/#222；c 压测见 GW-111 |
| ACTORA-GW-123 | gateway | actora 组 | API 契约 C4/D6：OpenAPI 快照与显式 any 收敛（#195） | M5 审计与安全收口 | done | 2026-12-03 | PR #259：7 个 zod schema、`publicPaths()` 纳入 OpenAPI、漂移门禁、`any` 172→82；余项见 GW-128 |
| ACTORA-GW-124 | gateway | actora 组 | D7 webhook 未来时间戳边界加固 + 时钟核查（#244） | M5 审计与安全收口 | done | 2026-12-03 | PR #254（`TOLERANCE+30`）；`actora-146-1` offset −42.5ms 正常；issue 关闭 |
| ACTORA-GW-125 | gateway | actora 组 | D7 migration-chain 5s 超时 flake 修复（#262） | M5 审计与安全收口 | done | 2026-12-03 | PR #263/#269，5 用例显式 30s；issue 关闭 |
| ACTORA-GW-119 | gateway | actora 组 | 服务端依赖漏洞修复（#189） | M5 审计与安全收口 | done | 2026-11-30 | PR #196（conversation `proxy-addr` critical / `body-parser` high）；issue 关闭 |
| ACTORA-GW-109 | gateway | actora 组 | 告警阈值校准与值班演练 | M3 可观测性与值班就绪 | done | 2026-12-04 | 桌面演练+生产只读核查 + 部署后复测（生产 `99fb76cdf`），记录 `docs/runbook/drill-2026-12-04.md` v1.1；四项数值阈值不变（5xx 5%/20、60s、syncLag 24h、去重 300s）；复测通过：`/metrics` 503 可观测、requestId/traceparent 串联、`[metrics]` 窗口行；后续 GW-114（单元 `/readyz`）、GW-115（告警去重键）转 Backlog |
| ACTORA-GW-108 | gateway | actora 组 | 全入口 access-log 与 request-id 透传（#186） | M3 可观测性与值班就绪 | done | 2026-12-04 | PR #299（`a308bae6`）；生产 `99fb76cdf` 回归：`X-Request-Id` 回显/缺失生成 UUID，access log 覆盖 u0/u3，`[metrics]` 60s 窗口行含 requests/4xx/5xx/upstream_unavailable/contract_version，U3 代理失败行含 `ts_utc`/`requestId`，502/`UPSTREAM_UNAVAILABLE` 语义不变 |
| ACTORA-GW-107 | gateway | actora 组 | pino 结构化日志与 OTel 追踪（#186） | M3 可观测性与值班就绪 | done | 2026-12-04 | PR #298（`9b008d52`）；生产 `99fb76cdf` 回归：access log 为 pino JSON（service/pid/requestId/traceId/spanId/unit），入站 `traceparent` 复用 traceId 并新建 spanId，缺失时生成 trace；未配 `OTEL_EXPORTER_OTLP_ENDPOINT` 时追踪按设计静默关闭 |
| ACTORA-GW-113 | gateway | actora 组 | OpenAPI 公开口径与覆盖补齐（/internal 拆分、fiat/payments/agents） | M4 公开契约与发布 | done | 2026-12-04 | PR #301（`e82dba7c`）公开 15 路径 / 内部 53 路径双文档，`openapi.internal.json` 不对外，双提交物漂移门禁；PR #302（`63a5a815`）修正 agents 列表响应与分页参数 |
| ACTORA-GW-110 | gateway | actora 组 | 维护 OpenAPI 3.1 契约与错误码表 | M4 公开契约与发布 | done | 2026-12-04 | PR #300（`c47d4314`）；错误码注册表 + `components['x-error-codes']` + 文档/端点双向对账门禁 |
| ACTORA-GW-102 | gateway | actora 组 | fiat 订阅接口增加鉴权与归属校验（#182） | M2 网关安全收口 | done | 2026-12-04 | PR #294（`a35166af`）；生产 `615679108`（gateway+g4+前端）；无凭证/无效 token 公网 401，本人 200/他人 404 由单测覆盖 |
| ACTORA-GW-103 | gateway | actora 组 | 部署后公网 `/openapi.json` 与回归（#195） | M2 网关安全收口 | done | 2026-12-04 | PR #295；公网 200（62 路径/公开 9）；覆盖不足转 GW-113 |
| ACTORA-GW-101 | gateway | actora 组 | 补齐网关条件必选文档（OpenAPI/数据模型/runbook） | M1 文档规范切换 | done | 2026-12-04 | `docs/api/`、`docs/data-model.md`、`docs/runbook/` |
| ACTORA-GW-004 | gateway | actora 组 | 公开仓 PR 不落自托管 runner（堵 fork PR RCE） | M4 公开契约与发布 | done | 2026-11-29 | `77ebdd9` |
| ACTORA-GW-003 | gateway | actora 组 | 发布契约只读说明与 CI 门禁子集标注 | M4 公开契约与发布 | done | 2026-11-29 | `854e4e8`/`8755b31` |
| ACTORA-GW-002 | gateway | actora 组 | 公开镜像拆分：移除临时验证脚本与 monorepo 专测 | M4 公开契约与发布 | done | 2026-11-29 | `dadddc0`/`5697de1` |
| ACTORA-GW-001 | gateway | actora 组 | 补齐 OSS 基础文档与仓库指向修正 | M1 文档规范切换 | done | 2026-11-04 | `86be9a5` |
| ACTORA-GW-005 | gateway | actora 组 | 平台代收 Agent 订阅法币 | M2 网关安全收口 | dropped | — | 废弃：改为发布者自备收款链接（`payment_link_url`） |
| ACTORA-GW-115 | gateway | actora 组 | 统一链同步滞后告警去重键，消除双源重复推送 | M5 审计与安全收口 | done | 2026-12-04 | PR #306（`f179e41e0`）；health 就绪探针与 system-alerts 巡检共用 `platform:chain_sync_stale` 去重键，health 侧限定主实例；生产 `f179e41e0` 复测：同一滞后态由修复前 3 条（双 worker health ×2 + system ×1）降为 1 条，system 源首轮被共享键静默抑制，约 8min 无重复 |
| ACTORA-GW-114 | gateway | actora 组 | 拆分单元补齐 `/readyz` 探针（g2/g3/g5） | M3 可观测性与值班就绪 | done | 2026-12-04 | 源码自 #186 已含 `mountUnitProbes`（`/healthz|/livez` 存活、`/health|/readyz` 就绪）；按单元发版 g2(:3091)/g3(:3092)/g5(:3095) 到 `f179e41e0`（`gw_deploy.py --app g2/g3/g5`，源码重建）；生产复测 `/readyz` 404→200、`/healthz` 200，current 均指向 `f179e41e0`；u0 `/readyz` 503 属链同步滞后预期 |
| ACTORA-GW-111 | gateway | actora 组 | 压测与容量基线（#194） | M3 可观测性与值班就绪 | done | 2026-12-04 | owner 授权生产只读：10 并发×60s 突发尝试 1790.5 rps，97.1% 429（限流绑定）；25 rps×60s 持续 1500/1500 全 200，整体 P95 21.5ms/P99 31.7ms；DB 连接峰值 15/100，pool 20/进程未排队；pm2 无重启、无 OOM；报告 `docs/runbook/capacity-baseline-2026-12-04.md`，结论回写 #194 |

## WEB

| Task ID | 模块 | 负责组 | 任务 | 里程碑 | 结果 | 完成日期 | 备注 |
|---------|------|--------|------|--------|------|---------|------|
| ACTORA-WEB-112 | web | actora 组 | 文档规范 v2.6 整改：统一 PRD 11 段 + 内部/商务文档补齐 | M5 审计与安全收口 | done | 2026-12-05 | PR #2（`34733f66`）：`docs/prd/PRD.md` 重排为固定 11 段并删除旧里程碑段，`status` 保持 active（WEB-104 已定稿）；新增 `README-INTERNAL.md`（6 段 / 75 行）、`docs/business/commercial-overview.md`（8 段，公开价格口径）；INDEX 登记新文档；`grep '^## '` 11 行顺序一致 |
| ACTORA-WEB-104 | web | actora 组 | PRD 评审与定稿 | M5 审计与安全收口 | done | 2026-12-04 | PRD v1.0 定稿（`docs/prd/PRD.md`）：四项开放问题评审通过（指标首版基线、信誉沿用 ERC-8004 反馈模型、MCP 读写分级按 MCP-103 现状、多链 BSC 主 ETH/Base 待验证）；修正 MCP 工具数 53/44/9 与 FR-17 admin 契约指向；INDEX/README 同步解除「草案」标注 |
| ACTORA-WEB-103 | web | actora 组 | 多语言文档站同步 | M5 审计与安全收口 | done | 2026-12-04 | PR #321（`1a37d5ee`）：`/docs/sdk`、`/docs/mcp` 页头/来源说明/SDK·MCP 标签抽为客户端组件 `DocsPageHeader`（`useTranslation`），随站点语言切换 en/zh-Hant/zh-CN；正文仍服务端实时渲染仓库英文 README；typecheck/lint/build 通过 |
| ACTORA-WEB-111 | web | actora 组 | 前端钱包依赖栈预发/生产回归（#114） | M5 审计与安全收口 | done | 2026-12-04 | PR #311（`ff89315e`）：`viem ^2.58.10` 消除 ws 高危传导，audit 12→10；生产 BUILD_ID `1796387932024` 实测 viem 2.58.10、双实例 200、部署期 5xx=0；余 10 high 均为 zod 上游（`@reown/appkit-wallet` 钉 zod 3.22.4），#114 保持 OPEN 待上游升级 + 人工钱包回归 |
| ACTORA-WEB-110 | web | actora 组 | 断连/锁定登录提示三语文案（#287） | M5 审计与安全收口 | done | 2026-12-04 | PR #310（`aa52ba0b`）：方案 A 维持断连清 token、仅优化提示；`sandbox.signIn` 三语文案（未连接或已锁定→连接/解锁并登录）与测试断言；生产 BUILD_ID `1796387932024` 双实例 200、部署期 5xx=0，无头回归 en/zh 文案命中；#287 关闭 |
| ACTORA-WEB-102 | web | actora 组 | 前端错误上报与性能监控 | M3 可观测性与值班就绪 | done | 2026-12-04 | PR #307（`e7f5bcd3`）：同源 `/telemetry` 采集错误 + Web Vitals（LCP/CLS/FCP/TTFB），去查询串、同错 3 次上限、单会话 60 条、DNT 可关闭；生产前端 BUILD_ID `1796385414947`（双实例 `current-3100/3101`，部署期 5xx=0）回归：合法 204 / 坏 JSON 400 / 跨域 403、首页 200，`[web-telemetry]` 结构化日志落盘 |
| ACTORA-WEB-108 | web | actora 组 | 前端会话/密钥治理与可用性修复（#183） | M5 审计与安全收口 | done | 2026-12-03 | PR #200/#261；生产 `c14c5a2b` / release `1796300791833-*` 回归通过；issue 关闭 |
| ACTORA-WEB-109 | web | actora 组 | 前端钱包/链依赖栈安全治理（#114） | M5 审计与安全收口 | done | 2026-12-03 | audit 34→10（P0/P2/P3 修复已合入 main）；余发布回归见 WEB-111 |
| ACTORA-WEB-107 | web | actora 组 | 前端滚动部署加固：探针启动超时与摘除窗口 502 | M4 公开契约与发布 | done | 2026-12-04 | PR #296（`9943a2c5`）+ #297（`e3f241d9`）：探针改哨兵读取、实例间隔 2s→7s（覆盖 nginx fail_timeout=5s）；生产 `1796371054820` 探针 44 次 5xx=0 |
| ACTORA-WEB-106 | web | actora 组 | 模块 README 表述统一（市场→开发者/目录） | M1 文档规范切换 | done | 2026-12-04 | contracts `3a93ec2`、web `20a40cd`、sdk `80a5063`、mcp `2519821`、examples `326a527` |
| ACTORA-WEB-105 | web | actora 组 | 产品定位与文档术语修正（开发者优先/技能目录） | M1 文档规范切换 | done | 2026-12-04 | README、PRD、架构、用户手册、data-model |
| ACTORA-WEB-101 | web | actora 组 | 补齐前端部署与回滚说明 | M1 文档规范切换 | done | 2026-12-04 | `docs/modules/web/DEPLOY.md` |
| ACTORA-WEB-002 | web | actora 组 | 补 build 阶段并标注部署仅在私有主仓 | M4 公开契约与发布 | done | 2026-11-29 | `f88a306`/`b0c8856` |
| ACTORA-WEB-001 | web | actora 组 | 移除含生产路径的 pm2 ecosystem 配置 | M4 公开契约与发布 | done | 2026-11-29 | `6232031` |

## SDK

| Task ID | 模块 | 负责组 | 任务 | 里程碑 | 结果 | 完成日期 | 备注 |
|---------|------|--------|------|--------|------|---------|------|
| ACTORA-GW-128 | gateway | actora 组 | 显式 any 收敛与 lint/gitleaks 基线维护（#195 余项） | M5 审计与安全收口 | done | 2026-12-04 | PR #317（`cf22936f`）：显式 any 86→71（收敛 15 处：x402/agent-mcp/tenant/stablecoins/agent-listing-probe/schedule-daemon）；新增 `scripts/check-any-budget.mjs` 预算 ratchet 并接入 gateway CI（超预算红灯）；`TYPE_ANY_INVENTORY.md`/`AUDIT_TASKLIST.md` 同步；gitleaks 工作树 + 全历史基线（29 条）本地复核通过；CI 16/16；#195 保持 OPEN（公网 `/openapi.json` 待 #192） |
| ACTORA-GW-130 | gateway | actora 组 | 部署脚本三问题（#240） | M5 审计与安全收口 | done | 2026-12-04 | PR #316（`d46e0418`）：① git merge 输出含 `errors.ts` 等文件名不再假阳性；② 探针 paramiko 超时由 #296 修复并留档；③ 新增 `verify_instance_config()` 生产端口 fail-closed（含 `--rollback`），收尾保留 `current-<port>` 在用 release；`DEPLOYMENT.md §3.1` 同步；CI 16/16 |
| ACTORA-SDK-103 | sdk | actora 组 | 生成式 API 参考接入 CI | M5 审计与安全收口 | done | 2026-12-04 | PR #313（`83ddae9f`）：TypeDoc（typedoc-plugin-markdown）生成 `sdk/docs/api/` 26 文件（模块策略，确定性可复现）；`docs:api`/`docs:api:check` 脚本；CI sdk job build 后漂移门禁（源码改动未同步文档即失败）；`sdk/README.md`、`docs/INDEX.md` 登记入口；actora-sdk 镜像同步 `9f739c7`（含 #314 url-safety 夹具修复，公开 CI 绿） |
| ACTORA-SDK-105 | sdk | actora 组 | SDK 依赖治理余项（#188） | M5 审计与安全收口 | done | 2026-12-04 | PR #308（`f57898ef`）：devDeps wagmi 2→3、vitest 2→4、viem/overrides 升 `^2.58.8`；dev-only audit 15 high/3 critical→0（移除 465 依赖）；peer 放宽 `^2.0.0 \|\| ^3.0.0`；覆盖门禁按 vitest4 口径重设（st36/br32/fn39/ln37）；`UPGRADE.md` 记私有仓 provenance 限制；#188 关闭 |
| ACTORA-SDK-104 | sdk | actora 组 | SDK 依赖与契约治理主体（#188） | M5 审计与安全收口 | done | 2026-12-03 | PR #234/#253/#260；余项见 SDK-105 |
| ACTORA-SDK-102 | sdk | actora 组 | SDK 0.27.x 兼容与弃用公告 | M4 公开契约与发布 | done | 2026-12-04 | PR #303（`1a59fa42`）；`sdk/UPGRADE.md` 支持线 0.27.x、`<0.25.0` 弃用、旧登录格式兼容期；`docs/sdk/README.md`、`docs/integration/sdk-to-gateway.md` 同步 |
| ACTORA-SDK-101 | sdk | actora 组 | 补齐 SDK 版本矩阵与弃用策略 | M1 文档规范切换 | done | 2026-12-04 | `docs/sdk/README.md` |
| ACTORA-SDK-002 | sdk | actora 组 | 标注公开镜像与 npm 发布归属私有主仓 | M4 公开契约与发布 | done | 2026-11-29 | `e4e1be5`/`43849bf` |
| ACTORA-SDK-001 | sdk | actora 组 | 补齐 OSS 文档、CODEOWNERS 与 DCO 校验 | M1 文档规范切换 | done | 2026-11-04 | `272a6ad`/`63da38e` |

## MCP

| Task ID | 模块 | 负责组 | 任务 | 里程碑 | 结果 | 完成日期 | 备注 |
|---------|------|--------|------|--------|------|---------|------|
| ACTORA-MCP-103 | mcp | actora 组 | MCP 工具级读写标注审计 | M5 审计与安全收口 | done | 2026-12-04 | PR #318（`dae90b3e`）：53 工具 32 只读 / 21 写入 / 10 destructive 与执行层逐 handler 核对一致；`mcpToolInventory().annotations` 纳入 `gateway/mcp-tools.snapshot.json` 漂移门禁；审计矩阵 `docs/MCP_TOOL_ANNOTATIONS.md`；CI 16/16 |
| ACTORA-MCP-104 | mcp | actora 组 | MCP 契约与功能缺陷修复（#187） | M5 审计与安全收口 | done | 2026-12-03 | PR #233/#232/#236；生产 U3 `2db42f2d` 验收 200；issue 关闭 |
| ACTORA-MCP-102 | mcp | actora 组 | MCP 版本协商与工具变更登记 | M4 公开契约与发布 | done | 2026-12-04 | PR #304（`dcae812b`）；`initialize` 协商（受支持回显/否则回落 `2024-11-05`），客户端校验并暴露 `protocolVersion`；`gateway/mcp-tools.snapshot.json` + `npm run mcp:inventory` 漂移门禁，工具数 53/44/9 |
| ACTORA-MCP-101 | mcp | actora 组 | 补齐 MCP 工具清单与鉴权说明 | M1 文档规范切换 | done | 2026-12-04 | `docs/mcp/README.md` |
| ACTORA-MCP-002 | mcp | actora 组 | 标注公开镜像与 npm 发布归属私有主仓 | M4 公开契约与发布 | done | 2026-11-29 | `1740440`/`c99188a` |
| ACTORA-MCP-001 | mcp | actora 组 | 补充 Cursor/Cline 安装说明与 `ACTORA_TOKEN` | M1 文档规范切换 | done | 2026-11-05 | `cb9f010`/`dbc03fc` |

## EXAMPLES

| Task ID | 模块 | 负责组 | 任务 | 里程碑 | 结果 | 完成日期 | 备注 |
|---------|------|--------|------|--------|------|---------|------|
| ACTORA-EX-103 | examples | actora 组 | 增加自建市场最小示例 | M5 审计与安全收口 | done | 2026-12-04 | PR #319（`e313c635`）：新增 `examples/sdk-own-market.ts`（env 驱动的自建市场最小示例：公开目录 + 上架信息只读，可选 SDK 订阅），公开镜像 `actora-examples` `a71aa6b`（示例 + `example:own-market` 脚本 + README，CI typecheck 通过）；本地 mock 网关端到端验证只读分支 |
| ACTORA-EX-105 | examples | actora 组 | 文档一致性余项（#190） | M5 审计与安全收口 | done | 2026-12-04 | PR #309（`ab2bdcf0`）：清理 e2e.yml 移除后残留（`DEPLOYMENT.md`、`test-cases-consumer-journeys.md`），`docs/PROGRESS.md` 同步 #183 关闭 / #185 PITR+PgBouncer 落地；历史 changelog 不改写；#190 关闭 |
| ACTORA-EX-104 | examples | actora 组 | 一致性收尾主体：examples/e2e/env（#190） | M5 审计与安全收口 | done | 2026-12-03 | PR #211/#212/#282；余项见 EX-105 |
| ACTORA-EX-102 | examples | actora 组 | 示例随 SDK/MCP 版本回归 | M4 公开契约与发布 | done | 2026-12-04 | PR #305（`99fb76cd`）；依赖标注对齐 SDK 0.27.2 / MCP 0.2.3；公开镜像 `actora-examples` `d4a3557` 补齐 quarter 周期注释、README 工具数 53/44，`npm ci && npm run typecheck` 与 CI 通过 |
| ACTORA-EX-101 | examples | actora 组 | 建立示例索引并核对可运行脚本 | M1 文档规范切换 | done | 2026-12-04 | `examples/README.md` |
| ACTORA-EX-002 | examples | actora 组 | 升级 `@actora/sdk` 0.27.2 / `@actora/mcp` 0.2.3 | M4 公开契约与发布 | done | 2026-11-29 | `b4ad3e2` |
| ACTORA-EX-001 | examples | actora 组 | 初始化 SDK/MCP 示例与 E2E 脚本 | M4 公开契约与发布 | done | 2026-11-04 | `5c4003c` |
