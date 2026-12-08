## 简介

[Wiki](https://zh.wikipedia.org/wiki/Wiki) 是一种可通过浏览器或编辑器访问、并由用户协同编辑与互联内容的超文本知识系统。

词源来自夏威夷语 **"wiki-wiki"**（意为“快”）。1995 年由软件工程先驱 Ward Cunningham 创建世界上第一个 Wiki 系统 **WikiWikiWeb** 时提出，核心理念是：**低门槛创作、以概念为中心网状互链、保留完整修订历史**。

## 核心概念

### wikilink

Wiki 不依赖死板的文件夹层级，而是通过 [[wikilink]]（`[[页面名]]`）直接按“概念名称”建立页面间的双向关联，让知识形成可生长的网状结构。

## 案例

### 人类协同

- **公共百科**：[Wikipedia（维基百科）](https://zh.wikipedia.org/) 是最著名的全球协作 Wiki。
- **开源自部署 Wiki**：
  - **MediaWiki**：PHP，维基百科同款引擎，功能与插件生态极强但偏重型。
  - **DokuWiki**：PHP，纯文本文件存储、无需数据库，轻量稳定。
  - **Wiki.js**：Node.js，界面现代、原生 Markdown 且支持 Git 双向同步。
  - **BookStack**：PHP (Laravel)，按“书架 → 书 → 章节 → 页面”组织，适合企业内部手册。
  - **Outline**：React + Node.js，体验接近 Notion，支持多人实时协作。
- **商业与现代演变**：Atlassian **Confluence**（传统企业代表），以及现代化的 **Notion / [[Obsidian]] / [[Quartz 5]]**。

### AI Agent协同

在 AI 时代，由于纯文本 Markdown + Git 仓库天然对大模型友好，且 Agent 接管了“整理目录、更新过时内容、修复死链”的枯燥维护工作，Wiki 形态再次成为人机共享记忆的重要载体：

- [[LLM Wiki]]：Karpathy 提出的个人/研究知识库工作流模式（`raw/` + `wiki/` + `AGENTS.md`）。
- [[OpenWiki]]：面向代码库与个人知识的 CLI + MCP 工具，通过 Grounded Claims 将文档事实绑定到源码行号。

## 常见问题

### 相对于飞书文档、腾讯文档，Wiki 过时了吗？

**传统 Wiki 语法与笨重后台确实过时了，但“网状真相源”的理念没有过时：**

- **飞书/腾讯文档**：强在实时多人协作、讨论对齐、对接组织架构，但长期容易堆成按时间散落的“文档坟墓”。
- **Wiki 形态**：强调以概念/系统为中心的长期真相源（Single Source of Truth）与交叉链接。在 AI Agent 时代，本地 Markdown Wiki 反而比云端私有富文本更容易被 Agent 检索、校验与持续维护。

### 为什么企业常用的 Confluence 总觉得很重？

1. **架构与编辑器重**：Java 企业级套件加上富文本编辑器与各种宏插件，页面加载和搜索容易卡顿。
2. **目录树退化**：实际使用常退化为“在线 Word + 深层文件夹”，找文档成本高。
3. **与代码/AI 割裂**：内容锁在私有富文本存储中，难以用 Git 版本管理，也不方便本地工具或 Coding Agent 直接读写。