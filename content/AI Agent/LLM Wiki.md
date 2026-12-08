## 简介

[LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) 是 Andrej Karpathy 于 2026 年 4 月提出的一种**用大模型维护知识库的架构模式（Idea File）**——它不是具体的软件或 CLI 工具，而是一套可以贴给 Coding Agent 直接执行的规范，也是 [[OpenWiki]] 等工具的重要思想来源。

与传统 RAG“每次提问临时切块检索、用完即弃”不同，LLM Wiki 主张**让 Agent 持续编译并维护一份互相关联的 Markdown 维基**，使知识像代码库一样不断复利沉淀：

> *“Obsidian is the IDE; the LLM is the programmer; the wiki is the codebase.”*

### 核心三层结构

1. **Raw Sources（`raw/`）**：只读的原始资料库（文章、论文、PDF、会议纪要等），作为事实源头，Agent 只读不改。
2. **The Wiki（`wiki/`）**：由 Agent 全权维护的 Markdown 知识网络（概念页、实体页、对比总结、双向链接），配合全局目录 `index.md` 和操作日志 `log.md`。
3. **The Schema（`CLAUDE.md` / `AGENTS.md`）**：主控规范文件，定义目录结构、页面格式以及 Agent 执行各类操作的工作流约定。

## 使用方法

无需安装专用 CLI，只需配合 **Obsidian + 任意 Coding Agent**（如 Claude Code、OpenCode、Antigravity、Codex）即可落地：

### 1. 初始化目录与 Schema

在知识库目录下创建 `raw/` 和 `wiki/` 文件夹，并将 Karpathy 的 [Gist 规范](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) 整理到根目录的 `AGENTS.md`（或 `CLAUDE.md`）中，作为 Agent 的长期指令。

### 2. 日常三类核心操作

直接在对话中指挥 Agent 执行：

- **Ingest（消化新资料）**：把新文章/PDF/笔记丢进 `raw/`，让 Agent 读取并更新知识库——不仅生成摘要页，还会同步更新 `index.md`、关联概念页交叉引用，并在 `log.md` 留痕。
- **Query（基于 Wiki 问答与沉淀）**：提问时让 Agent 优先遍历 `wiki/` 检索已有页面并附带引用作答；有价值的新洞察可以顺手沉淀回 Wiki 成为新页面。
- **Lint（定期健康巡检）**：隔一段时间让 Agent 扫描全库，发现并修复矛盾表述、孤立页面（无入链节点）以及高频提及但尚未建页的概念。

## 对比 [[Graphify]] / [[OpenWiki]]

| 维度 | LLM Wiki | OpenWiki | Graphify |
| --- | --- | --- | --- |
| **定位与形态** | 知识库**工作流模式**（无专用 CLI，靠 Prompt + Schema 驱动） | **CLI + MCP 工具**（内置生命周期管理与 Claims 校验） | **CLI + AST 解析 + MCP**（代码知识图谱引擎） |
| **主要输入** | 个人资料：`raw/` 下的论文、文章、笔记等 | Code 模式：仓库源码；Personal 模式：外部连接器 | 代码库（AST）+ 文档/PDF/图片/视频 |
| **核心产物** | `wiki/` 下的概念/综述 Markdown、`index.md`、`log.md` | `openwiki/` 下的关联 Markdown、`.claims/`、Mermaid 图 | `graphify-out/` 下的 `graph.json`、`GRAPH_REPORT.md`、`graph.html` |
| **与人类的关系** | **人机共读**：AI 维护的文献综述与知识草稿库，人类可在 Obsidian 中查阅改写 | **Agent 优先**：Code 模式偏给 Agent 查代码，人类按需间接消费 | **Agent 优先**：给 Agent 当结构化依赖地图，人类偶看拓扑/调用流 |

## 常见问题

### 我应该去读它吗？

**不建议像读教材一样从头通读全库，但比 Code Wiki 更适合“按需阅读 + 当作初稿”：**

1. **按需点开核对**：平时直接向 Agent 提问，让它遍历 `wiki/` 并给出引用链接；你只需点开对应概念页或 `raw/` 原文核对关键结论，省去通读大量原始资料的时间。
2. **当作亲笔笔记的初稿箱**：AI 帮你完成第一轮资料消化和交叉关联后，对于真正想内化的领域，不要止步于“AI 总结完了”，而是浏览框架后将有体感的结论提炼改写进自己的亲笔笔记，避免产生虚假的掌握感。