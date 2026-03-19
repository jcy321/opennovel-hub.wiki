# Hooks 系统对比：OMO vs OpenNovel

## OMO Hooks 概览

Oh My OpenCode 拥有 **46 个 Hooks**，分为 5 个层级：

| Tier | Hooks 数量 | 触发时机 |
|------|-----------|---------|
| Tier 1: Session | 23 | Session 创建/更新 |
| Tier 2: Tool Guard | 10 | 工具调用前 |
| Tier 3: Transform | 4 | 消息转换 |
| Tier 4: Continuation | 7 | Session Idle |
| Tier 5: Skill | 2 | Skill 加载 |

---

## OpenNovel Hooks 设计

OpenNovel 设计了 **约 12 个核心 Hooks**，专注于小说创作流程：

| Hook | 触发点 | 功能 |
|------|--------|------|
| `phase_lock_check` | before_user_message | 阶段切换时锁定/解锁 Agent |
| `consistency_check` | on_chapter_complete | 检查内容一致性 |
| `proactive_intervention` | after_user_message | 检查主动介入条件 |
| `writing_streak_warning` | after_assistant_message | 追踪写作连续性 |
| `chapter_completion_check` | after_assistant_message | 章节完成处理 |

---

## 关键差异

### 关注点不同

**OMO Hooks** 关注的是**开发流程**：
- 文件读写
- 代码编辑
- 工具调用

**OpenNovel Hooks** 关注的是**创作流程**：
- 章节完成
- 阶段切换
- 一致性违反

### 主动性不同

**OMO Hooks**：响应式，等待事件触发

**OpenNovel Hooks**：响应式 + 前瞻式，主动介入

---

## OpenNovel 独有的 Hooks

### phase-lock-check

检查当前阶段，决定 Agent 是否可用：

```rust
pub struct PhaseLockCheckHook;

impl Hook for PhaseLockCheckHook {
    fn trigger_point(&self) -> TriggerPoint {
        TriggerPoint::BeforeUserMessage
    }
    
    async fn execute(&self, context: &HookContext) -> Result<HookResult> {
        let current_stage = context.session.stage;
        let agent = context.target_agent;
        
        if !agent.is_available_in_stage(current_stage) {
            return Ok(HookResult::Block(
                format!("{} 在当前阶段不可用", agent.name())
            ));
        }
        
        Ok(HookResult::Continue)
    }
}
```

### proactive-intervention

检查是否需要主动介入：

```rust
pub struct ProactiveInterventionHook;

impl Hook for ProactiveInterventionHook {
    fn trigger_point(&self) -> TriggerPoint {
        TriggerPoint::AfterUserMessage
    }
    
    async fn execute(&self, context: &HookContext) -> Result<HookResult> {
        let message = &context.message;
        
        // 检查是否触发世界观守护者
        if contains_worldview_keywords(message) {
            return Ok(HookResult::InjectAgent(
                AgentName::WorldGuardian
            ));
        }
        
        // 检查是否触发刘和平
        if contains_character_keywords(message) {
            return Ok(HookResult::InjectAgent(
                AgentName::LiuHeping
            ));
        }
        
        Ok(HookResult::Continue)
    }
}
```

### foreshadowing-state-check

检查伏笔压力表：

```rust
pub struct ForeshadowingStateCheckHook;

impl Hook for ForeshadowingStateCheckHook {
    async fn execute(&self, context: &HookContext) -> Result<HookResult> {
        let pressure_gauge = context.foreshadowing_pool.get_pressure_gauge();
        
        if pressure_gauge.global_pressure > 80.0 {
            return Ok(HookResult::Notify(
                format!("伏笔压力过高 ({})，建议触发", pressure_gauge.global_pressure)
            ));
        }
        
        Ok(HookResult::Continue)
    }
}
```