# 本 fork 升级说明（自用）

线上 Worker：`cloud-mail`（https://free.mu.xwx.me）  
数据：沿用原 D1 / KV，升级不覆盖邮件。

## 手动升级（推荐）

1. 打开 https://github.com/chhjb/cloud-mail
2. 若提示 Sync fork，先同步官方 `maillab/cloud-mail`
3. Actions → **Deploy cloud-mail to Cloudflare Workers** → **Run workflow**

## 自动同步（可选）

当前 GitHub Token 若无 `workflow` 权限，无法自动写入 `.github/workflows`。  
需要自动时：给 Token 勾选 **workflow**，把 `sync-upstream.yml`（每日同步官方并触发部署）加进 `.github/workflows/`。

## 已配置 Secrets

`CLOUDFLARE_*` / `DOMAIN` / `ADMIN` / `JWT_SECRET` / `D1_DATABASE_ID` / `KV_NAMESPACE_ID` / `NAME` 等已写入本仓库 Actions Secrets。
