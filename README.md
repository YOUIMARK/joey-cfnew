# byJoey/cfnew 每日同步镜像

本仓库每日自动同步上游 [byJoey/cfnew](https://github.com/byJoey/cfnew)，始终保持最新版本。

## 分支说明

- `core-only`（默认分支）：同步上游精简内核 `byJoey/cfnew@core-only`，对应 `_worker.js` 约 37 KB。
- `main`：同步上游完整版 `byJoey/cfnew@main`，并生成混淆后的 `_worker.js`。

两个分支都只保留核心文件：`.github/workflows/`、`README.md`、`_worker.js`、`wrangler.toml`、`明文源吗`。均由 GitHub Actions 每日自动同步，也可在 Actions 中手动触发 `Sync Upstream`。

## 使用方法

Fork 本仓库，即可获得一个会自动跟进上游更新的副本，无需手动维护。

> [!IMPORTANT]
> Fork 后请务必前往你仓库的 **Actions** 选项卡，手动启用 GitHub Actions，否则不会自动同步上游更新！

## 项目说明

请参阅上游仓库 [byJoey/cfnew](https://github.com/byJoey/cfnew) 获取完整的部署教程、环境变量说明及使用文档。
