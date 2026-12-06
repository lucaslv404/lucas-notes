# Lucas的知识库

[![Code License: MIT](https://img.shields.io/badge/Code%20License-MIT-blue.svg)](./LICENSE.txt)
[![Content License: CC BY-NC-SA 4.0](https://img.shields.io/badge/Content%20License-CC%20BY--NC--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc-sa/4.0/)

基于 [Quartz v5](https://quartz.jzhao.xyz/) 构建的个人数字花园与技术笔记库。

- **在线访问**：[https://lucaslv404.github.io/lucas-notes](https://lucaslv404.github.io/lucas-notes)

## 目录结构

- `content/`：个人笔记与文档内容（Markdown）
- `quartz/`：Quartz 构建引擎源码
- `quartz.config.yaml`：站点配置、主题样式与插件编排
- `.github/workflows/deploy.yml`：推送至 `master` 分支时自动构建并部署到 GitHub Pages

## 本地预览

环境要求：Node.js `>= 22.22`

```bash
# 安装依赖与 Quartz 插件
npm ci
npx quartz plugin install

# 启动本地预览服务器
npx quartz build --serve
```

## 开源协议（License）

本仓库采用**代码与内容分离**的双协议：

- **程序代码与构建框架**（`quartz/` 等）：沿用原项目 [MIT License](./LICENSE.txt)（Copyright © 2021 jackyzha0）。
- **笔记与文章内容**（`content/` 目录下所有原创文本与资料）：采用 [**CC BY-NC-SA 4.0（知识共享 署名-非商业性使用-相同方式共享 4.0 国际许可协议）**](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.zh-hans)。
  - 你可以自由复制、转发或二次整理本知识库中的笔记内容，但须**保留作者署名**、**不得用于商业用途**，且衍生作品须**采用相同的许可协议**。
