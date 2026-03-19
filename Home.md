# OpenNovel

> **像AI编程一样AI协作写小说**

一个由 8 个专业 Agent 组成的多智能体小说创作系统，通过群聊协作模式，让 AI 像真人创作团队一样共同编织精彩的故事。

---

## 快速导航

| Wiki 页面 | 内容 |
|-----------|------|
| [1-项目起源](1-项目起源) | OpenNovel 的诞生故事与设计思考 |
| [2-设计哲学](2-设计哲学) | 核心设计理念：小说是一个小世界 |
| [3-与OMO的渊源](3-与OMO的渊源) | 与 Oh My OpenCode 的架构借鉴关系 |
| [4-八大Agent设计](4-八大Agent设计) | 天道、执笔、刘和平等 Agent 详细设计 |
| [5-Agent协作流程](5-Agent协作流程) | 三阶段创作流程详解 |
| [6-技术架构](6-技术架构) | 系统架构与核心设计模式 |
| [7-Hooks系统对比](7-Hooks系统对比) | OpenNovel vs OMO Hooks 对比 |
| [8-Skills与LSP对比](8-Skills与LSP对比) | Skills、LSP、MCP 层面对比 |
| [9-设计决策](9-设计决策) | 为什么用 Rust、为什么群聊模式等 |
| [10-项目进度](10-项目进度) | Phase 0-10 开发进度 |

---

## 核心特性

### 群聊协作模式

每本书 = 一个群聊，所有交互在群内完成：
- **透明性**：所有 Agent 的思考过程对用户可见
- **实时性**：SSE 流式输出，用户能看到 Agent "正在思考"
- **可追溯**：完整的对话历史，方便回顾和调试

### 阶段性锁定

创作分为三个阶段，某些 Agent 只在特定阶段可用：
- **阶段一（构思）**：规划者与用户私密对话
- **阶段二（知识库建立）**：调研者分析爆点，观察者建立知识库
- **阶段三（撰写）**：天道编排剧情，执笔撰写内容

### 唯一写入者

只有一个 Agent（执笔）能输出章节内容，其他 Agent 只能提供批注，确保：
- 风格统一
- 责任清晰
- 冲突可追溯

### 主动介入 Hook

Agent 可以根据内容主动加入讨论，例如：
- 世界观守护者检测到设定冲突时主动预警
- 天道检测到伏笔压力过高时建议触发
- 刘和平检测到人物 OOC 时提出修正建议

---

## 八大 Agent

| Agent | 职责 | 可用阶段 |
|-------|------|---------|
| **规划者** | 新书规划、头脑风暴 | 构思中 |
| **天道** | 剧情推演、伏笔管理 | 撰写中 |
| **刘和平** | 人物塑造、一致性维护 | 撰写中 |
| **世界观守护者** | 规则检查、一致性验证 | 撰写中 |
| **执笔** | 内容撰写、批注执行 | 撰写中 |
| **审阅** | 质量评估、阅读体验 | 撰写中 |
| **观察者** | 知识库管理、Agent协调 | 全阶段 |
| **调研者** | 市场研究、爆点分析 | 知识库建立 |

---

## 仓库结构

| 仓库 | 说明 | 语言/框架 |
|------|------|----------|
| [opennovel-core](https://github.com/jcy321/opennovel-core) | 后端服务（私有） | Rust + Axum |
| [opennovel-web](https://github.com/jcy321/opennovel-web) | Web 前端 | SvelteKit |
| [opennovel-ide](https://github.com/jcy321/opennovel-ide) | 桌面客户端 | VS Code (Electron) |
| [opennovel-hub](https://github.com/jcy321/opennovel-hub) | 项目主页（本仓库） | - |

---

## 致谢

本项目的架构设计和实现思路深受以下开源项目的启发：

- **[@OpenCode](https://github.com/opencode-ai/opencode)**：Multi-Agent 协作模式和 Delegation Protocol
- **[@Oh My OpenCode](https://github.com/code-yeongyu/oh-my-openagent)**：Hooks 系统、Skills 架构、Intent Gate 决策流程

---

## 许可证

本项目采用 **AGPL-3.0** 许可证开源。