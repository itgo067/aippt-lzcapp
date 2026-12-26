# aippt-lzcapp

AIPPT 的**懒猫微服打包仓**。源码与移植补丁在 fork 里：

- 源码 fork（分支 `lazycat`）：https://github.com/itgo067/AIPPT
- 镜像来源：`ghcr.io/itgo067/aippt`，由 fork 的 CI 在推 `v*` tag 时构建并推 GHCR

上游 `Cherzing/AIPPT` 无 semver release tag，fork 的 `auto-update` 按上游 `main` 新提交自动合并并递增 patch 版本号打 `v*` tag 触发 `build-image`。

## 工作流

```
上游 main 有新提交
        ↓  auto-update.yml 每周六自动 merge 到 lazycat、打 v* tag
itgo067/AIPPT CI 构建 lazycat/Dockerfile.lzc → ghcr.io/itgo067/aippt:<version>
        ↓  本仓 Action 按 image 版本源跟版
自动 bump package.yml.version → 打包 → 复制镜像到懒猫仓 → 提交审核
```

触发方式：

- 定时：每周二 06:23 UTC 检查 ghcr 是否有新 semver tag
- 手动：`gh workflow run lazycat.yml -f operation=check`（或 `auto`）
- tag：在本仓推 `v*` tag 也会触发

## 必需 Secret

| Secret | 用途 |
|---|---|
| `LZC_API_TOKEN` | 开发者中心 PAT，用于自动建应用、上传 LPK、提交审核 |

> `secrets: inherit` 对跨仓库 reusable workflow 无效，必须显式映射 `LZC_API_TOKEN`；已过审应用省略 `stores.official.application` 块。

## 首次全链路状态（2026-12-26）

- fork `itgo067/AIPPT`：`lazycat` 分支已同步上游 `6290292` + 移植补丁，`v1.0.1` 已打 tag
- `build-image` 成功，公开镜像 `ghcr.io/itgo067/aippt:1.0.1` 可用
- `lzc-cli appstore copy-image --arch amd64 ghcr.io/itgo067/aippt:1.0.1` 成功 → `registry.lazycat.cloud/u34886459/itgo067/aippt:1c72262d90c6ec5f`
- 真机 dev 验证通过：`lzc-cli project deploy` / `start` / `log` 无报错，健康端点 `/api/v1/auth/status` 返回 200，已 `lpk uninstall cloud.lazycat.app.aippt`
- 已补配 `LZC_API_TOKEN`，`gh workflow run lazycat.yml -f operation=check`（run 51884776336）全链路通过：镜像 copy 成功，`cloud.lazycat.app.aippt` v1.0.1 已提交官方商店审核（published=true, onlineVersion=1.0.0）
