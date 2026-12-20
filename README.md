<p align="center">
  <img src="assets/tao-icon.png" alt="Tao Launcher 图标" width="96" height="96">
</p>

# Tao Launcher 官网

[Tao Launcher](https://github.com/tao-launcher/tao-launcher) 官方落地页，托管于 GitHub Pages：

- 在线访问：<https://tao-launcher.github.io>
- 主应用仓库：<https://github.com/tao-launcher/tao-launcher>
- 官方插件仓库：<https://github.com/tao-launcher/tao-plugins>

## 页面特性

- 单文件零构建静态站点，支持深色 / 浅色外观切换（默认跟随系统）与中 / EN 双语切换。
- 内嵌可交互的仿主面板预览，演示应用宫格、拼音检索、智能插件意图推断、命令与文件检索。
- 动态展示最新发布的 macOS 安装包版本、体积、下载链接，以及 `tao-plugins` 商店插件列表与版本号。

## 目录结构

```text
.
├── .github/workflows/
│   └── sync-versions.yml   # 定时同步最新版本与插件元数据
├── .nojekyll               # 跳过 Jekyll 构建，直接托管静态资源
├── assets/
│   ├── icons/              # 预览区使用的 macOS 应用图标（128×128 PNG）
│   └── tao-icon.png        # 站点图标与品牌 Logo
├── index.html              # 落地页主文件
├── versions.json           # 自动同步生成的版本与插件快照
└── README.md
```

## 自动版本同步

[sync-versions.yml](.github/workflows/sync-versions.yml) 每 6 小时自动运行一次（也可在仓库 **Actions → sync-versions** 手动触发 **Run workflow**），通过内置 `GITHUB_TOKEN` 拉取：

- `tao-launcher/tao-launcher` 最新 Release 的版本号、发布页、Universal `.dmg` 下载地址与体积。
- `tao-launcher/tao-plugins` 最新 Release 标签及其 `registry.json` 中的插件名称、版本与简介。

更新结果写回 `versions.json`，由页面前端同源加载，避免访客浏览器直接请求 GitHub REST API 触发未认证限流。

## 本地预览

如需同时验证 `versions.json` 动态加载，建议启动一个本地静态服务：

```bash
python3 -m http.server 8000
# 访问 http://localhost:8000
```

也可以直接用浏览器打开 `index.html`，此时会自动回退到页面内置的默认版本文案。

## 部署说明

仓库通过 GitHub Pages 从 `master` 分支根目录（`/ (root)`）自动发布。推送到 `master` 后稍等片刻即可在 <https://tao-launcher.github.io> 生效。

## 说明

- 主程序及源码遵循 [Apache License 2.0](https://github.com/tao-launcher/tao-launcher/blob/master/LICENSE)。
- `assets/icons/` 下的第三方应用图标仅用于启动器界面效果演示，其商标与版权归各自权利人所有。
