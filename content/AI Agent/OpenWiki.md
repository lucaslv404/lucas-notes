## 简介

[OpenWiki](https://github.com/langchain-ai/openwiki) 是一个CLI工具，用于为你的codebase编写和维护Agent文档。

OpenWiki 会把你的代码库和知识源转化为你拥有的关联 Markdown 维基。您的编码代理可以使用它来理解仓库、回答问题，并在相关项目之间寻找上下文。你可以阅读相同的页面，也可以作为交互式图表来浏览。

对于仓库维基，OpenWiki 会追溯事实与源头证据，以便更新聚焦于哪些内容发生了变化。从您的编码代理内部开始，或使用独立的 CLI 来获取仓库文档、个人知识和计划更新。

## 核心概念

OpenWiki 提供两种运行模式（不带子命令时默认为 **Code 模式**）：

### Personal模式

面向**个人知识管理**的本地“个人大脑”（`openwiki personal` / `--mode personal`）：

- **输入来源**：通过内置连接器聚合外部数据源，包括 `git-repo`（本地仓库）、Custom MCP、Notion、Gmail、X/Twitter、Slack、Web Search（Tavily）、Hacker News。
- **输出位置**：本地 `~/.openwiki/wiki`（原始抓取数据在 `~/.openwiki/connectors/`，可通过 `OPENWIKI_CONFIG_DIR` 自定义）。
- **运行方式与限制**：通过 `openwiki auth <provider>` 授权、`openwiki ingest` 拉取并综合，支持本地 `cron` 定时任务；**仅支持独立 CLI**，不支持 Antigravity / OpenCode 等宿主集成，也不使用 Grounded Claims。

### Code模式

面向**单个代码仓库**的项目文档模式（`openwiki code`，也是默认模式）：

- **输入来源**：当前仓库的源码、测试（可选通过 `.langsmith.json` 接入 LangSmith 运行时追踪）。
- **输出位置**：仓库根目录下的 `openwiki/`（随仓库版本控制，并同步维护根 `AGENTS.md` / 已存在时的 `CLAUDE.md`）。
- **事实溯源**：支持 **Grounded Claims**，将事实绑定到源码行号（如 `repo://src/server.ts#L40-L82`），更新时精准重跑受影响页面。
- **运行方式**：同时支持**宿主集成（Antigravity / OpenCode 等免 Key 对话触发）**与**独立 CLI / CI 定时更新**。

### 两种模式对比

| 维度 | Code 模式（默认） | Personal 模式 |
| --- | --- | --- |
| **定位** | 仓库级代码维基 | 本地个人知识大脑 |
| **数据源** | 当前仓库源码与测试（+ 可选 LangSmith） | 外部工具与内容连接器（Notion / Gmail / X 等） |
| **输出目录** | 仓库内 `openwiki/` | `~/.openwiki/wiki` |
| **Grounded Claims** | 支持 | 不使用 |
| **宿主集成（Antigravity/OpenCode）** | 支持 | 不支持（仅独立 CLI） |

## 使用方式

### 安装

```bash
npm install -g openwiki # 安装CLI
openwiki integrations install opencode # 集成到opencode
openwiki integrations install antigravity # 集成到agy
```

### 宿主集成用法（推荐，免 API Key）

安装集成后重启 Coding Agent（如 Antigravity 或 OpenCode），打开目标仓库后直接在对话中触发，无需额外配置模型 API Key（复用宿主当前登录的模型会话，通过 Skill + MCP 驱动）：

- **初始化仓库 Wiki**：
  ```text
  Initialize this repository's OpenWiki from the current source and tests.
  ```
- **增量更新**：
  ```text
  Update this repository's OpenWiki for changes since its last successful run.
  ```
- **检索与可视化**：对话中可直接用 `openwiki_search` / `openwiki_read` 检索，或运行 `openwiki visualize` 在本地浏览器查看交互式节点图与 Markdown。
- **跨仓库关联**：使用 `openwiki link` 将多个相关仓库编组为 Workspace，跨库检索上下文。

> 注：宿主集成模式目前仅支持**仓库代码 Wiki（code 模式）**，不支持 `personal` 模式与连接器。

### 独立 CLI 用法

适合 CI 定时更新（如 GitHub Actions）或 `personal` 个人知识库模式，需配置模型供应商：

```bash
openwiki --init            # 初始化当前仓库（写入 openwiki/）
openwiki --update          # 基于变更与失效 Claims 增量更新
openwiki personal --init   # 初始化个人知识库（写入 ~/.openwiki/wiki）
```

#### 中文支持

默认输出语言为英文，可通过以下方式生成简体中文文档（BCP-47 语言代码 `zh-CN`）：

1. **宿主集成时附带中文提示词**（让 Agent 在调用 `openwiki_begin` 时传入 `language: "zh-CN"`；若已生成过英文版需重跑，可加上 `force: true`）：

```text
请使用简体中文（zh-CN）为当前仓库初始化 OpenWiki（调用 openwiki_begin 时传入 language: "zh-CN"）。
```

2. **通过 `openwiki/INSTRUCTIONS.md` 持久化语言偏好**（该文件在 `--init` 与 `--update` 期间都会保留，适合固定仓库长期使用中文）：

```markdown
所有生成的 Wiki 页面请使用简体中文撰写。
```

3. **独立 CLI 模式使用 `--language` 参数**：

```bash
openwiki --init --language zh-CN
openwiki --update -l zh-CN
```

## 工作原理

1. **职责分离**：Agent 负责研读代码、规划结构并撰写页面；OpenWiki 负责任务队列调度、Grounded Claims 校验与落盘、变更检测与索引维护。
2. **断点续传与增量队列**：生成状态记录在 `openwiki/.run.json` 和 `openwiki/.page-manifest.json`，每完成一页即持久化，中断后可从断点恢复。
3. **Grounded Claims（事实溯源）**：每条关键事实都绑定源码证据（如 `repo://src/server.ts#L40-L82`）并保存在 `openwiki/.claims/`。更新时先校验源码是否变化，无变化则直接跳过（no-op），有变化则只重跑受影响页面。
4. **MCP 生命周期（宿主集成模式）**：宿主 Agent 依次调用 `openwiki_begin` → `openwiki_submit_plan` → `openwiki_next_page` → `openwiki_submit_page` → `openwiki_finish`，逐页完成生成与校验。
5. **标准格式与图表校验**：输出符合 Google OKF v0.2 规范的 Markdown（含 Mermaid 图表，并在完成后自动校验修复语法）。

## 与 [[Graphify]] 对比

| 维度 | OpenWiki | Graphify |
| --- | --- | --- |
| **定位** | 面向代码库与个人知识的**活体 Markdown 维基** | 面向代码与多模态资料的**可查询知识图谱** |
| **核心产物** | `openwiki/` 下的关联 Markdown、`.claims/`、Mermaid 图与交互式视图 | `graphify-out/` 下的 `graph.json`、`GRAPH_REPORT.md`、`graph.html` |
| **构建与模型依赖** | 由 Agent 研读源码并撰写文档（宿主集成复用宿主模型，CLI 需配置 Provider） | 代码层用 tree-sitter AST 本地确定性解析（免 LLM），文档/多模态调用 LLM |
| **溯源与校验** | **Grounded Claims** 精确追踪事实到源码行号，变更时精准判定需更新页面 | 边关系区分 `EXTRACTED`（确定存在）与 `INFERRED`（推断），可追溯路径 |
| **典型场景** | 团队/Agent 阅读项目文档、沉淀架构说明、CI 自动维护 Wiki | 快速梳理大型代码库依赖拓扑、用图查询替代逐文件 grep |

## 问题

### 缺少 `OPENAI_API_KEY`

执行 `openwiki --init --print` 报错 `OPENAI_API_KEY is required for non-interactive runs`：

- **原因**：`openwiki --init` 属于**独立 CLI 模式**，会启动自带的 Deep Agents 调用大模型，默认读取 `OPENAI_API_KEY`。
- **解决**：
  1. **改用宿主集成（最省心）**：在已安装 `integrations` 的 Antigravity / OpenCode 对话中直接让 Agent 初始化，无需在终端运行 `openwiki --init`，也不用配 Key。
  2. **若必须用独立 CLI**：可切换免 API Key 的 Provider，如 `OPENWIKI_PROVIDER=openai-chatgpt`（ChatGPT 订阅 OAuth）、`copilot`（复用 `gh auth login`）、`gemini-enterprise`（Google ADC），或通过 `openai-compatible` 接入本地 Ollama。
