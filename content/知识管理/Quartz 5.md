---
tags:
  - 知识管理
  - 数字花园
aliases:
  - Quartz
  - quartz
created: 2026-12-01
---

# Quartz 5

> 把 Markdown（尤其 Obsidian vault）直接发布成「数字花园」网站的静态站点生成器。图谱、双链、反链、搜索全部开箱内置，无需插件拼装。

## 基本信息

| | |
|---|---|
| 作者 | Jacky Zhao（[jackyzha0](https://github.com/jackyzha0)） |
| 协议 | MIT |
| 当前版本 | v5.4.2（2026-12-01）；v5 首发 2026-11-22 |
| 技术栈 | esbuild 打包 + Preact SSR + SPA 路由 |
| 环境要求 | Node ≥ 22.22、npm ≥ 10.9.2 |
| 仓库 | [jackyzha0/quartz](https://github.com/jackyzha0/quartz)（13.6k★ / 4.2k fork，2021 年起） |

## 核心功能

**内容**
- Obsidian 原生语法：`[[双链]]` 全变体、`![[嵌入/转写]]`、callout、Canvas 文件、Bases 视图
- LaTeX、Mermaid、代码高亮、学术引用

**发现**
- 知识图谱：局部图（1 跳内）+ 全局图，节点大小∝出入链数，已读节点变色
- 反向链接面板、悬浮预览（popover）、堆叠标签页（沿链路跳转）
- 内置全文搜索（构建期生成索引，零外部依赖）
- Explorer 文件树、文件夹/标签聚合页、最近修改

**发布**
- RSS、SPA 路由 + 链路预取、自动 OG 图、Giscus 评论、Docker 部署
- i18n（30+ 语言）、单页客户端加密、`explicitPublish` / `unlisted-pages` 控制可见性

## 技术架构

`npx quartz build` → esbuild 打包 TypeScript 主程序 + 客户端 inline 脚本 → 输出单页 HTML；客户端 Preact hydration，配合 `micromorph` 局部 patch 与预取，做到近零白屏，整页体积几十 KB 级。

扩展方式从 v4 的「改源码」变成**插件化**：`quartz.config.yaml` 里声明 `source: "@quartz-community/*"`，用 `npx quartz plugin install / add` 管理。图谱、反链、搜索现在都是 community plugin（默认配置已含）。

## 上手

```bash
git clone https://github.com/jackyzha0/quartz.git
cd quartz && npm i
npx quartz create         # 选模板 / 设 baseUrl / 导入内容
npx quartz build --serve  # localhost:8080 预览
npx quartz sync           # 推送到 GitHub
```

只想发布笔记、不想维护 Quartz 副本：用官方 GitHub Action，内容仓库里不装 Quartz。

## 与 Docusaurus 对比

| 维度 | Quartz 5 | [Docusaurus](https://docusaurus.io/zh-CN/docs) 3.10 |
|---|---|---|
| 定位 | 个人笔记 / 数字花园，单作者 | 文档站框架，团队 + 多产品线 |
| 内容格式 | Markdown + Obsidian 语法 | MDX（可嵌 React 组件） |
| 知识图谱 | ✅ 原生（局部 + 全局） | ❌ 需第三方插件或自建 |
| 双链 / 反链 | ✅ 双链 + 反链 + 悬浮预览 | ❌ 需 `remark-wiki-link`，无反链 |
| 搜索 | ✅ 内置全文搜索 | 需 Algolia 或 `docusaurus-lunr-search` |
| 博客能力 | 文件夹/标签聚合 + RSS，无博客语义 | ✅ 时间线、标签、作者、分页、RSS |
| 版本化文档 | ❌ | ✅ 核心卖点 |
| 性能 | 更优（esbuild + Preact + 预取） | 较重；`@docusaurus/faster` 仍 experimental |
| 生态成熟度 | 13.6k★，但 v5 刚重构 | 66.8k★，Meta 主导，v3 稳定迭代 |

## 风险

- **v5 太新**（2026-11-22 首发）：插件系统刚重构，网上教程几乎全是 v4，配置已从 `quartz.config.ts` 换成 `quartz.config.yaml`。上生产前先在空仓库跑通构建。
- Node **22.22** 是硬要求，会和其它项目抢版本。
- 没有版本化文档、没有多人协作设施，撑不起「产品文档站」。
- 全库上千节点后全局图谱会糊成一团，需靠 `removeTags` 与力导参数（`repelForce` / `linkDistance`）收敛。

## 许可证（MIT）

| 必须做 | 可以不做 | 不要指望 |
|---|---|---|
| 分发副本或衍生作品时保留 `LICENSE` 与版权行 | 改、闭源、商用、再授权（无 copyleft） | 专利授权（需 Apache-2.0）、商标、担保与支持 |

- 只部署自己的站点 = 使用而非分发，无需任何额外动作；改源码后公开 fork 才需保留 LICENSE
- 页脚 `Created with Quartz © 2026` 法律上非强制，社区惯例建议保留
- MIT 只覆盖代码：字体、第三方主题、示例图各有独立许可，换主题时单独确认
- 笔记内容版权独立于代码许可，需另行声明

## 资源

- 官网 / 文档：https://quartz.jzhao.xyz/
- 特性总览：https://quartz.jzhao.xyz/features/
- 图谱视图：https://quartz.jzhao.xyz/features/graph-view
- Obsidian 兼容：https://quartz.jzhao.xyz/features/obsidian-compatibility
- 安装 / 写作：https://quartz.jzhao.xyz/getting-started/installation ・ https://quartz.jzhao.xyz/getting-started/authoring-content
- 架构 / 写插件：https://quartz.jzhao.xyz/advanced/architecture ・ https://quartz.jzhao.xyz/advanced/making-plugins
- 部署 / GitHub Action：https://quartz.jzhao.xyz/hosting ・ https://quartz.jzhao.xyz/github-action
- 排错 / 哲学：https://quartz.jzhao.xyz/troubleshooting ・ https://quartz.jzhao.xyz/philosophy
- 案例展示：https://quartz.jzhao.xyz/showcase
- 社区：https://discord.gg/cRFFHYye7t

## FAQ

### 本地 `build --serve` 新增页面后预览页看不到

Explorer 文件树和图谱依赖浏览器缓存的 `contentIndex.json`，新增笔记后普通刷新可能仍命中旧缓存。按住 `Shift` 点击浏览器刷新按钮（或 `Cmd + Shift + R` 强制刷新）即可显示。
