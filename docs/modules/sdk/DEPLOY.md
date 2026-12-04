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

# sdk 发布说明

## 环境与依赖

| 项 | 值 |
|----|----|
| 包名 | `@actora/sdk` |
| 当前版本 | `0.27.2` |
| 构建 | tsup（CJS + ESM + DTS） |
| 运行时 | Node.js ≥ 20；浏览器可用 |
| 发布点 | 私有主仓（本公开仓为镜像，不发布） |

## 发布步骤

```bash
cd actora-sdk
npm ci
npm run typecheck
npm test
npm run build
npm pack --dry-run
npm publish --access public
npm view @actora/sdk version
```

发布前核对：`package.json` 版本号、`UPGRADE.md` 迁移说明、`examples/` 可运行性、peerDependencies 未误改。

## 配置项

| Key | 说明 | 必填 | 默认 | 是否敏感 |
|-----|------|------|------|----------|
| `NPM_TOKEN` | npm 发布令牌 | 是 | — | 是 |
| `NODE_AUTH_TOKEN` | CI npm 认证 | 是 | — | 是 |

## 回滚

已发布版本不可变。回滚只切换 `latest` 标签：

```bash
npm dist-tag add @actora/sdk@<上一个版本> latest
npm view @actora/sdk dist-tags --json
```

消费方固定版本时不受 `latest` 影响；需要修复时发布新的 patch 版本。

## 健康检查

```bash
node -e "const s=require('@actora/sdk');console.log(Object.keys(s).length)"
npx tsx actora-sdk/examples/sdk-chain-read.ts
```

期望：模块可加载；只读示例能列出 Agent 与套餐。

## 日志与监控

- npm 发布记录与版本列表：`npm view @actora/sdk versions --json`。
- CI：typecheck + 单测 + build；本公开仓不执行 npm 发布。

## 变更记录

| 日期 | 变更 |
|------|------|
| 2026-12-04 | 建立模块发布文档 |
| 2026-11-29 | 标注公开镜像与 npm 发布归属私有主仓 |
