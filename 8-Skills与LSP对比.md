# Skills 与 LSP/MCP 对比

## Skills 系统对比

### OMO Skills 概览

- **SKILL.md 文件格式**：YAML frontmatter + Markdown body
- **Skill-Embedded MCP**：每个 Skill 可以携带自己的 MCP servers
- **Category 映射**：Skill 与 Category（模型）关联

### OpenNovel Skills 设计

| 方面 | OMO Skills | OpenNovel Skills |
|------|-----------|------------------|
| **Category 映射** | Skill → Category → Model | Skill → Agent |
| **约束系统** | 通用开发约束 | 小说创作专用约束 |
| **知识注入** | 代码上下文 | 知识库内容 |

**目录隔离**：
```
# OpenNovel Skills
/opennovelv2/packages/agents/skills/

# OMO Skills（系统级）
/root/.config/opencode/skills/
```

---

## LSP：代码理解 vs 知识库检索

### OMO 的 LSP 使用

```typescript
lsp_goto_definition   // 跳转到定义
lsp_find_references   // 查找引用
lsp_symbols           // 获取符号
lsp_diagnostics       // 获取诊断信息
```

### OpenNovel 的替代方案

```rust
knowledge_search      // 知识库检索
character_lookup      // 人物查询
worldview_check       // 世界观检查
timeline_query        // 时间线查询
```

### 核心差异

| 维度 | OMO LSP | OpenNovel Knowledge |
|------|---------|---------------------|
| **数据结构** | AST | Knowledge Graph |
| **查询方式** | 结构化查询 | 向量检索 + 关键词匹配 |
| **精确性** | 高 | 中 |
| **动态性** | 静态 | 动态 |

---

## MCP 层面对比

| 方面 | Oh My OpenCode | OpenNovel |
|------|---------------|-----------|
| **集成状态** | 已集成 | 规划中 |
| **MCP Servers** | websearch, context7, grep_app | 待规划 |
| **Skill-Embedded** | 支持 | 暂不支持 |

---

## 为什么 OpenNovel 不用 LSP？

LSP（Language Server Protocol）是为代码设计的，它的核心能力是：

- **AST 解析**：将代码解析为抽象语法树
- **符号解析**：跳转到定义、查找引用
- **诊断**：语法错误、类型错误

但小说创作不需要这些能力。小说需要的是：

- **知识检索**：查找相关设定
- **一致性检查**：人物是否 OOC、世界观是否冲突
- **时间线追踪**：事件发生顺序

因此，OpenNovel 使用**知识图谱**和**向量检索**替代 LSP。