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

# mcp 发布说明

## 环境与依赖

| 项 | 值 |
|----|----|
| 包名 | `@actora/mcp` |
| 当前版本 | `0.2.3` |
| 构建 | tsup（CJS + ESM + DTS） |
| 运行时 | Node.js ≥ 18 |
| 发布点 | 私有主仓（本公开仓为镜像，不发布） |
| 服务端端点 | `/mcp`（52）、`/mcp/platform`（43）、`/mcp/tenant`（9） |

## 发布步骤

```bash
cd actora-mcp
npm ci
npm run typecheck
npm test
npm run build
npm pack --dry-run
npm publish --access public
npm view @actora/mcp version
```

发布前核对：`server.json` / `server-platform.json` / `server-tenant.json` 的工具清单与网关实际工具数一致。

## 配置项

| Key | 说明 | 必填 | 默认 | 是否敏感 |
|-----|------|------|------|----------|
| `NPM_TOKEN` | npm 发布令牌 | 是 | — | 是 |
| `ACTORA_TOKEN` | 租户工具 Bearer token | 否 | 空（只读可用） | 是 |

## 回滚

```bash
npm dist-tag add @actora/mcp@<上一个版本> latest
npm view @actora/mcp dist-tags --json
```

已发布版本不可变；客户端通过版本固定或 `latest` 切换。

## 健康检查

```bash
curl -s -X POST https://actora.codes/mcp/platform \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"probe","version":"0"}}}'
curl -s -X POST https://actora.codes/mcp/platform \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/list"}' | python3 -c 'import sys,json;print(len(json.load(sys.stdin)["result"]["tools"]))'
```

期望：握手返回 `protocolVersion=2024-11-05`；工具数为 `43`（platform）。

## 日志与监控

- 网关 `accessLog` 记录 `/mcp*` 请求。
- 工具数变化必须登记到 `docs/mcp/README.md` 与 `TASKLIST` 备注。

## 变更记录

| 日期 | 变更 |
|------|------|
| 2026-12-04 | 建立模块发布文档 |
| 2026-11-29 | 标注公开镜像与 npm 发布归属私有主仓 |
