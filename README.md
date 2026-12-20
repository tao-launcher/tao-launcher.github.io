# tao-launcher.github.io

Tao Launcher 官方落地页，托管于 GitHub Pages：https://tao-launcher.github.io

## 首次部署步骤

1. 在 `tao-launcher` 组织下新建公开仓库 `tao-launcher.github.io`（不要勾选 README/License）。
2. 在本目录初始化并推送到 `master`：
   ```bash
   cd /Users/dong/workspace/dev_code/tao-launcher.github.io
   git init -b master
   git add .
   git commit -m "Initial Tao landing page"
   git remote add origin git@github-percy:tao-launcher/tao-launcher.github.io.git
   git push -u origin master
   ```
3. 打开仓库 **Settings → Pages**，确认 Source 为 **Deploy from a branch** → `master` / `/ (root)`。
4. 在 **Actions → sync-versions** 中可手动触发一次 **Run workflow**（之后每 6 小时自动同步 Tao Launcher 最新版 DMG 信息与 `tao-plugins` 插件版本到 `versions.json`）。
