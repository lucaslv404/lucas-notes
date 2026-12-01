## 简介

[GitHub Pages](https://docs.github.com/zh/pages/getting-started-with-github-pages/what-is-github-pages#about-github-pages) 是一种静态站点托管服务，它直接从存储库 GitHub获取 HTML、CSS 和 JavaScript 文件，可以选择通过生成过程运行文件并发布网站。 你可以在GitHub Pages中查看站点示例。

可以查看[GitHub Pages 文档](https://docs.github.com/zh/pages)快速入门或了解更多信息。

## 限制

需要[升级为 GitHub Pro 会员](https://github.com/account/upgrade)，或者设置为公开仓库，才可以使用 Github Pages。

更多限制请参考[官方文档](https://docs.github.com/zh/pages/getting-started-with-github-pages/github-pages-limits。

## 发布源

发布源（Source）可以选择：

- [[GitHub Actions]] - 可以自行设计脚本实现自定义流水线（[[Quartz 5]]用的就是这个）
- Deploy from a branch - 直接用特定分支的`根目录`或者`/docs`文件夹作为发布源
