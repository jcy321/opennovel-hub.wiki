# 与 Oh My OpenCode 的渊源

OpenNovel 对 Oh My OpenCode 的借鉴不是简单的"复制粘贴"，而是三个层次的深入学习和改造。

---

## 第一层：概念映射

| Oh My OpenCode | OpenNovel | 核心职责 |
|----------------|-----------|---------|
| Hephaestus（执行专家） | 执笔（唯一写入者） | 内容生成、严格按照批注执行 |
| Librarian（资料专家） | 调研者（爆点分析） | 外部资料搜索、特征提取 |
| Metis（计划顾问） | 规划者（新书规划） | 需求澄清、计划生成 |
| Momus（质量评审） | 审阅（阅读体验评估） | 质量评估、问题发现 |
| Explore（代码探索） | 知识库检索工具 | 内部信息搜索 |
| Atlas（执行编排器） | 观察者（协作枢纽） | Todo 协调、并行验证 |
| — **OpenNovel 独创** — | **天道（剧情编排器）** | 通读知识库、推演剧情走向、多维分析、伏笔管理 |
| — **OpenNovel 独创** — | **刘和平（人物塑造）** | 人物知识库维护、声音特征管理、一致性检查 |
| — **OpenNovel 独创** — | **世界观守护者** | 世界观规则执行、一致性检查、违规预警 |

> **注**：天道 **不是** Sisyphus 的对应。Sisyphus 是任务分发器（意图分析 → 任务分解 → 委派执行），而天道是剧情编排器（通读知识库 → 推演剧情 → 多维分析 → 确定走向）。天道的核心职责是创造性推演，而非任务调度。

---

## 第二层：机制继承与改造

### IntentGate（意图门控）

完整继承 4 阶段决策流程，调整分类维度：

```
Phase 0: Verbalize Intent → 口语化表达意图
Phase 1: Classify Request → 分类请求类型
Phase 2: Check Ambiguity → 检查模糊性
Phase 3: Validate → 验证可行性
```

### Delegation Protocol（委派协议）

继承 6 字段结构，扩展 CONTEXT 字段：

```rust
pub struct DelegationRequest {
    pub task: String,                    // 任务描述
    pub expected_outcome: ExpectedOutcome, // 预期输出
    pub required_tools: Vec<String>,     // 必需工具
    pub must_do: Vec<String>,            // 必须执行
    pub must_not_do: Vec<String>,        // 禁止执行
    pub context: DelegationContext,      // 上下文（扩展）
}
```

### Session Continuity（会话连续性）

通过 session_id 实现上下文传递，支持多轮对话和任务恢复。

---

## 第三层：领域适配

| 维度 | OMO | OpenNovel |
|------|-----|-----------|
| **任务性质** | 确定性任务 | 创造性任务 |
| **一致性要求** | 代码逻辑一致性 | 人物、世界观、时间线多维一致性 |
| **时间跨度** | 一次性任务 | 长期协作项目 |
| **Agent 主动性** | 被动响应 | 主动介入 |
| **冲突处理** | 编译错误 | 世界观冲突、人物 OOC |

---

## 关键创新：OMO 没有的东西

### 阶段性锁定

规划者、调研者在特定阶段锁定，防止：
- 构思阶段被干扰
- 方向漂移
- 意见发散

### 主动介入 Hook

Agent 根据内容主动加入讨论：
- 世界观守护者检测到设定冲突
- 天道检测到伏笔压力过高
- 刘和平检测到人物 OOC

### 剧情压力表

监控剧情节奏，适时注入意外因素：
- 伏笔压力追踪
- 意外事件生成
- 节奏调节

### 唯一写入者

只有执笔能输出章节内容：
- 风格统一
- 责任清晰
- 冲突可追溯