---
doc: data-model
project: actora
owner_group: actora 组
maintainer: "@sftgroup"
updated: 2026-12-04
version: 1.0
status: active
frozen: false
---

# Actora 数据模型

> 数据库：PostgreSQL（生产 `127.0.0.1:5433/actora`）。
> 迁移目录：`actora-gateway/db/migrations/{g1,g2,g4}`；本文件只覆盖公开仓可读的核心表。
> 生产库可能包含后续迁移追加的列，以迁移文件与 `src/` 查询为准。

## 一、实体关系

```text
plans 1 ── N tenants 1 ── N tenant_api_keys
                    │
                    ├── N usage_logs
                    ├── N chat_messages
                    └── N oauth_auth_codes / oauth_refresh_tokens

agents（链上索引，主键 agentId）1 ── N subscription_plans
agents 1 ── N fiat_subscriptions（按 agent_id 关联）

x402_payments（tx_hash 幂等）── 校验后计入 x402_balances（address 主键）

skills（市场工具，publisher + name 唯一）
```

## 二、平台租户与计费

### plans（平台套餐）

| 列 | 类型 | 说明 |
|----|------|------|
| `id` | UUID PK | 套餐 ID |
| `name` | TEXT | 展示名 |
| `slug` | TEXT UNIQUE | `free` / `pro` / `enterprise` |
| `price_monthly` | NUMERIC | 月费（USD） |
| `currency` | TEXT | 默认 `USD` |
| `quota_daily` | BIGINT | 日 token 配额 |
| `quota_monthly` | BIGINT | 自然月 token 配额 |
| `platform_models` | JSONB | 平台模型清单 |
| `byok_enabled` | BOOLEAN | 是否允许 BYOK |
| `rate_limit_rpm` | INT | 每分钟请求上限 |
| `max_concurrent` | INT | 最大并发 |
| `max_agents` | INT | 托管 Agent 上限（后续迁移追加） |
| `features` | JSONB | 能力位（如 `parallel_tasks`） |
| `is_active` | BOOLEAN | 是否上架 |

### tenants（租户）

| 列 | 类型 | 说明 |
|----|------|------|
| `id` | UUID PK | 租户 ID |
| `wallet_address` | TEXT UNIQUE | 钱包地址，统一小写 |
| `name` | TEXT | 展示名 |
| `plan_id` | UUID FK → `plans.id` | 当前套餐 |
| `quota_daily` | BIGINT | 日配额 |
| `quota_used` | BIGINT | 已用配额 |
| `quota_reset_at` | TIMESTAMPTZ | 配额重置时间 |
| `rate_limit_rpm` | INT | 租户级 RPM |
| `max_concurrent` | INT | 租户级并发 |
| `status` | TEXT | `active` / `suspended` |
| `api_key` | TEXT | 历史明文 Key（只读兼容） |
| `api_key_hash` | TEXT | 新 Key 的 SHA-256（后续迁移追加） |
| `kind` | TEXT | `user` / `partner`（后续迁移追加） |
| `allow_parallel_tasks` | BOOLEAN | 租户级并行任务覆盖（后续迁移追加） |
| `created_at` / `updated_at` | TIMESTAMPTZ | 审计时间 |

### platform_api_keys（平台模型 Key 池）

| 列 | 类型 | 说明 |
|----|------|------|
| `id` | UUID PK | Key ID |
| `provider` | TEXT | 提供方 |
| `endpoint` | TEXT | 上游地址 |
| `api_key` | TEXT | 平台 Key（敏感） |
| `label` | TEXT | 标签 |
| `plan_ids` | UUID[] | 适用套餐 |
| `models` | TEXT[] | 适用模型 |
| `weight` | INT | 负载权重 |
| `is_active` | BOOLEAN | 是否启用 |

### tenant_api_keys（BYOK）

| 列 | 类型 | 说明 |
|----|------|------|
| `id` | UUID PK | Key ID |
| `tenant_id` | UUID FK → `tenants.id` | 归属租户，级联删除 |
| `provider` | TEXT | 提供方 |
| `endpoint` | TEXT | 上游地址 |
| `api_key` | TEXT | 用户 Key（敏感，落库加密由 `MASTER_ENCRYPTION_KEY` 支持） |
| `model` | TEXT | 模型 |
| `label` | TEXT | 标签 |
| `is_active` | BOOLEAN | 是否启用 |
| `last_validated` | TIMESTAMPTZ | 最近校验时间 |

### usage_logs（用量流水）

| 列 | 类型 | 说明 |
|----|------|------|
| `id` | BIGSERIAL PK | 流水号 |
| `tenant_id` | UUID FK → `tenants.id` | 租户 |
| `key_source` | TEXT | `platform` / `byok` |
| `platform_key_id` | UUID FK | 平台 Key |
| `tenant_key_id` | UUID FK | BYOK Key |
| `provider` / `model` | TEXT | 上游与模型 |
| `tokens_prompt` / `tokens_completion` / `tokens_total` | INT | token 计数 |
| `tool_calls` | INT | 工具调用次数 |
| `agent_id` | INT | 关联 Agent |
| `cost_estimated` | NUMERIC | 预估成本 |
| `created_at` | TIMESTAMPTZ | 时间 |

### chat_messages（可选云端对话）

| 列 | 类型 | 说明 |
|----|------|------|
| `id` | BIGSERIAL PK | 消息号 |
| `tenant_id` | UUID FK → `tenants.id` | 租户，级联删除 |
| `agent_id` | INT | Agent ID |
| `role` | TEXT | `user` / `assistant` / `tool` |
| `content` | TEXT | 内容 |
| `tool_name` | TEXT | 工具名 |
| `tool_input` / `tool_output` | JSONB | 工具入参 / 出参 |
| `created_at` | TIMESTAMPTZ | 时间 |

## 三、链上索引

### agents

| 列 | 类型 | 说明 |
|----|------|------|
| `id` | INTEGER PK | 链上 `agentId` |
| `owner` | VARCHAR(42) | 所有者地址 |
| `name` | VARCHAR(200) | 名称 |
| `description` | TEXT | 描述 |
| `tags` | TEXT[] | 标签（GIN 索引） |
| `capabilities` | TEXT[] | 能力 |
| `token_uri` | TEXT | 元数据 URI |
| `metadata_json` | JSONB | 元数据快照 |
| `synced_at` | TIMESTAMPTZ | 最近同步时间 |
| `created_at` / `updated_at` | TIMESTAMPTZ | 审计时间 |

### subscription_plans

| 列 | 类型 | 说明 |
|----|------|------|
| `plan_id` | INTEGER PK | 链上计划 ID |
| `agent_id` | INTEGER | 归属 Agent |
| `creator` | TEXT | 创建者 |
| `price` | TEXT | 价格十进制字符串（避免精度损失） |
| `period` | TEXT | 计费周期 |
| `pay_token` | TEXT | 支付代币，空为原生币 |
| `trial_days` | INTEGER | 试用天数 |
| `active` | BOOLEAN | 是否有效 |
| `created_at` / `updated_at` | TIMESTAMPTZ | 审计时间 |

### fiat_subscriptions（链下订阅记账）

| 列 | 类型 | 说明 |
|----|------|------|
| `id` | UUID / BIGSERIAL | 主键（以迁移为准） |
| `agent_id` | INT | Agent ID |
| `plan_id` | INT | 计划 ID |
| `subscriber` | TEXT | 订阅钱包（小写） |
| `provider` | TEXT | `publisher` / `stripe` / `x402` |
| `provider_sub_id` | TEXT | 渠道订阅 ID（敏感） |
| `status` | TEXT | `active` / `cancelled` / `expired` |
| `currency` | TEXT | 币种 |
| `amount_cents` | INT | 金额（分） |
| `period` | TEXT | 周期 |
| `starts_at` / `expires_at` | TIMESTAMPTZ | 生效 / 到期 |
| `created_at` / `updated_at` | TIMESTAMPTZ | 审计时间 |

## 四、支付与 x402

### x402_payments

| 列 | 类型 | 说明 |
|----|------|------|
| `tx_hash` | TEXT PK | 链上交易哈希，幂等键 |
| `from_address` | TEXT | 付款地址 |
| `amount_wei` | TEXT | 金额（wei 字符串） |
| `chain_id` | INTEGER | 链 ID |
| `verified_at` | TIMESTAMPTZ | 验证时间 |

### x402_balances

| 列 | 类型 | 说明 |
|----|------|------|
| `address` | TEXT PK | 地址 |
| `balance_wei` | TEXT | 余额（wei 字符串） |
| `updated_at` | TIMESTAMPTZ | 更新时间 |

## 五、OAuth 2.0（MCP 目录客户端）

| 表 | 关键列 | 说明 |
|----|--------|------|
| `oauth_clients` | `client_id`、`redirect_uris`、`token_endpoint_auth_method` | public client + PKCE |
| `oauth_auth_codes` | `code_hash`、`client_id`、`tenant_id`、`code_challenge`、`expires_at` | 60 秒有效、一次性 |
| `oauth_refresh_tokens` | `token_hash`、`family_id`、`expires_at`、`revoked_at` | 轮换 + 整族撤销 |
| `oauth_revoked_jti` | `jti`、`expires_at` | access token 提前撤销黑名单 |

## 六、技能市场

### skills

| 列 | 类型 | 说明 |
|----|------|------|
| `id` | BIGSERIAL PK | 技能 ID |
| `name` | VARCHAR(100) | 名称，与 `publisher` 唯一 |
| `description` | TEXT | 描述 |
| `category` | VARCHAR(50) | 分类 |
| `input_schema` / `output_schema` | JSONB | 入参 / 出参 schema |
| `usage_count` | INTEGER | 使用次数 |
| `status` | VARCHAR(20) | `pending` / `approved` / `rejected` |
| `publisher` | VARCHAR(42) | 发布者地址 |
| `reviewer` | VARCHAR(42) | 审核人 |
| `review_note` | TEXT | 审核备注 |
| `created_at` / `updated_at` | TIMESTAMPTZ | 审计时间 |

## 七、约束与索引要点

- `tenants.wallet_address`、`plans.slug`、`oauth_clients.client_id`、`x402_payments.tx_hash` 为唯一键。
- `agents.tags` 使用 GIN 索引；`usage_logs(tenant_id, created_at)`、`chat_messages(tenant_id, agent_id, created_at)` 为常用查询索引。
- 所有对外查询的钱包地址必须小写归一化（`fiat` 与 `auth` 已按此口径）。
- 金额一律使用字符串 / NUMERIC，禁止 JS `number` 承载 wei 或高精度金额。
