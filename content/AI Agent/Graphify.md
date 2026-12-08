## 简介

[Graphify](https://github.com/Graphify-Labs/graphify) 是一个Agent工具，用于将你的代码库变成一张可查询的知识图谱。追踪依赖关系，理解各组件如何连接，并为你的编码代理提供跨会话复用的上下文。

- [官方文档](https://docs.graphify.com/)

在你的 AI 编码助手中输入 `/graphify`，它就会把你的整个项目（代码、文档、PDF、图片、视频）映射成一张**知识图谱**，让你可以**用查询取代逐文件 grep**。

- **代码映射免费，完全在本地进行。** 代码以 tree-sitter AST 解析：具确定性、不使用 LLM、没有任何东西离开你的机器。（文档、PDF、图片与视频会使用你助手的模型，或你所配置的 API key，进行一次语义处理。）
- **每条边都有解释。** 每个连接都会被标记为 `EXTRACTED`（源代码中明确存在）或 `INFERRED`（由 graphify 推断得出），所以你能分辨哪些是直接读到的、哪些是推断出来的。
- **不是向量索引。** 没有嵌入、没有向量存储：这是一张你可以真正遍历的图。问一个问题、追踪两个事物之间的路径，或解释某一个概念。

## 使用方法

### 安装

指定安装给你常用的Coding Agent，对我来说是[[OpenCode]]：

```bash
uv tool install graphifyy # 安装CLI工具
graphify install --platform opencode # 全局安装
graphify opencode install # 安装到当前目录
```

### 建图

然后再Coding Agent里使用斜杠命令建图：

```bash
/graphify .                       # 分析当前目录，输出到 graphify-out/
/graphify <path_or_github_url>    # 分析指定本地路径或 GitHub 仓库
/graphify . --mode deep           # 深度模式，提取更丰富的 INFERRED 关系
/graphify . --update              # 增量更新（仅重新提取新增或变更文件）
/graphify . --watch               # 监听代码变更自动重建（无需 LLM）
```

建图完成后，会在 `graphify-out/` 下生成三份核心产物：`graph.json`（图谱数据本体）、`GRAPH_REPORT.md`（结构化审计报告）和 `graph.html`（交互式可视化）。

#### 中文支持

默认报告模板与节点标签为英文，可通过两种方式获得中文体验：

1. **建图时附加中文提示词**（让 Agent 用中文命名社区并总结报告）：

```bash
/graphify . 请用简体中文命名所有社区标签（community labels），完成后用中文为我总结核心节点和报告重点。
```

2. **导出中文架构调用流 HTML**（基于 Mermaid，比默认的力导向图 `graph.html` 更适合梳理调用脉络）：

```bash
graphify export callflow-html --lang zh-CN
```

### 查询/集成/导出

> 这些CLI命令不需要LLM，100% py脚本确定性运行！

**后续查询与集成（核心价值所在）：**

```bash
# 精确结构定位（直接返回 file:line，替代反复 grep）
graphify def <Name>               # 查找符号定义位置
graphify callers <Name> --depth 3 # 向上追踪多层调用方（评估改动影响面）
graphify callees <Name>           # 查看被调用方
graphify chain <From> <To>        # 追踪两节点间的调用链
graphify importers <FileOrMod>    # 查找引用该文件/模块的来源
graphify outline <File>           # 查看文件符号大纲

# 图遍历问答
graphify query "<问题>"           # 默认 BFS 广度遍历，获取周边上下文
graphify query "<问题>" --dfs     # DFS 深度遍历，追踪特定链路
graphify query "<问题>" --budget 1500  # 限制返回上下文的 token 上限
graphify path "<A>" "<B>"         # 查找两个概念间的最短路径
graphify explain "<Node>"         # 解释某个节点及其周边关系

# 导出与 Agent 集成
graphify export callflow-html --lang zh-CN  # 导出中文 Mermaid 架构/调用流 HTML
/graphify . --mcp                 # 启动 MCP 服务，让编码代理直接查图
/graphify . --wiki                # 为每个社区生成 Agent 可爬取的 Markdown 百科
/graphify . --obsidian            # 导出为 Obsidian 知识库
```

## 核心概念

### 社区

Graphify 会自动做**社区检测（Community Detection）**，把联系紧密的代码、文档自动聚成一个个“功能圈子”（例如“网络层”、“算子调度”、“训练流水线”），并给每个社区命名、计算内聚度（cohesion）。

同时，报告里会重点标出两类最有价值的节点：
- **God Nodes（核心枢纽节点）**：连线最多、被广泛依赖的关键类或函数。先看它们就能快速抓住整个项目的骨架。
- **Surprising Connections（意外关联）**：跨越不同社区的“跨界连线”，常能帮你发现隐藏的模块耦合，或把设计文档里的概念与具体代码实现对应起来。

### 双层提取

为了兼顾速度、成本与跨模态理解，Graphify 把“代码”和“非代码资料”分开处理：
- **结构提取（针对代码）**：使用 tree-sitter 在本地做 AST（抽象语法树）解析。完全不调大模型、不花 token、结果 100% 确定，专门提取类、函数、调用和导入等硬性关系。
- **语义提取（针对文档 / PDF / 图片 / 视频）**：非代码文件没有固定语法，才交给大模型提取概念和关系（视频会先转录为文本），从而把架构文档、论文、流程图和代码节点连进同一张图。

### 边置信度

图里的每一条连线（边）都会附上来源标签，方便你和 Agent 判断信息是否可靠：
- `EXTRACTED`：源码或原文里白纸黑字写明的关系（如直接函数调用、模块导入），属于确定事实。
- `INFERRED`：大模型根据上下文推断出的语义关系（如某段文档在解释某个实现类），属于合理推理。
- `AMBIGUOUS`：存在一定歧义、不够确定的关联，仅作探索提示。

### 图结构遍历

不同于常见的向量检索（RAG：把文档切块算相似度、拼凑碎片），Graphify 建的是一张真正能“顺藤摸瓜”的图：
- **BFS（广度优先）**：适合问“这个模块周边都连着什么”，优先展开近邻节点，快速建立全局上下文。
- **DFS（深度优先）**：适合追踪特定路径，比如“数据是如何从入口一路流向底层算子的”。
- 结合 `callers`、`chain` 等命令，Agent 可以直接拿到精确的 `file:line`，不用靠 `grep` 盲猜着读整个文件。

## 常见问题

### 1. 为什么分析完大型仓库（如 MNN）后，感觉除了一个 `graph.html` 没啥大用？

- **`graph.html` 只是给人看的可视化副产物**：当图超过 5,000 个节点时，HTML 会自动聚合为社区视图，在 MNN 这种大型 C++ 仓库上只看网页确实会觉得颗粒度太粗、看不出具体细节。
- **真正的用法在 `GRAPH_REPORT.md` 和查图命令**：建完图后，建议先看报告里的 **God Nodes** 和 **Surprising Connections**，再让 Coding Agent（或自己用 CLI）通过 `graphify callers`、`chain`、`query` 或 `--mcp` 去查 `graphify-out/graph.json`，把图当作代码导航地图。
- **语料类型影响**：纯代码库只走 AST 提取，图里只有静态结构关系；在“代码 + 设计文档/论文/架构图”混合的仓库里，它打通文档与代码的能力才会更突出。

### 2. 什么时候该用 Graphify，什么时候直接 `grep` 就行？

如果只是做**单次简单定位**（例如“某个函数或报错字符串在哪”），直接用 `rg` / `grep` 更快更省事。Graphify 更适合**大型或陌生仓库的架构摸底、评估改动影响面（`callers --depth`）、追踪跨文件调用链，以及多轮 Agent 编程时的上下文复用**。

### 3. 运行 `/graphify` 会消耗很多 token 吗？必须配 API Key 吗？

**纯代码仓库完全免费**，只跑本地 AST 解析，不消耗任何 token，也不需要配置 API Key。只有项目中包含文档、PDF、图片或视频时，才会触发语义提取（默认直接复用你当前的 Coding Agent 模型，或通过环境变量使用 `GEMINI_API_KEY`）。

