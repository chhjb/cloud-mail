# 本 fork 升级说明（自用）

线上：https://free.mu.xwx.me （Worker `cloud-mail`，原 D1/KV）

## 自动（已配置）

- 工作流 **Sync upstream + deploy**：每天 UTC 16:00 同步官方；有新提交则自动部署
- 也可在 Actions 里手动 **Run workflow**

## 手动

1. https://github.com/chhjb/cloud-mail → Sync fork（如有）
2. Actions → **Deploy cloud-mail to Cloudflare Workers** → Run workflow
