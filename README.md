# zhuyzpro.github.io — 永久导航站

本仓库为纯静态单文件导航页（`index.html`），站点数据直接写死在页面顶部的
`SITES` 数组中，**不依赖任何自有服务器**。项目入口换域名时只需更新此文件，
访客通过 `https://zhuyzpro.github.io/` 永远能找到最新地址。

## 更新入口列表

1. 编辑 `index.html` 顶部 `SITES` 数组（项目名 / 网址 / 介绍 / 标签）；
2. 同步更新 `LAST_UPDATED` 日期；
3. `git commit` + `git push`，Pages 约 1~2 分钟自动生效，无需其它操作。

## 技术要点

- 单文件、零依赖、零构建，GitHub Pages 分支直出；
- 内置搜索、亮/暗主题切换（localStorage 记忆）、移动端自适应；
- 无后台、无 API，数据变更只走 git。
