# BRAIN-ARCH-001

## Purpose

定义 `super-brain` 的最小可闭环架构。

## Minimal Layers

1. `entry`
   - `AGENTS.md`
   - `brain.yaml`
   - 负责启动、加载、路由

2. `navigation`
   - `index/registry.md`
   - 负责告诉 AI 去哪里找当前有效知识

3. `memory`
   - `memory/knowledge/`
   - `memory/cases/`
   - `memory/decisions/`
   - 负责保存正式沉淀的记忆

4. `capability`
   - `skills/`
   - 负责保存已被证明可复用的做法

5. `evolution`
   - `features/`
   - `templates/`
   - `spec/workitem-to-memory.md`
   - 负责从真实任务中持续长出新记忆

## Design Principle

- 不先追求“大而全”的知识系统
- 先保证 `任务 -> 提炼 -> 注册 -> 召回` 闭环成立
- WorkItem 是高质量事实源，但不是全部内容
- 项目私有信息必须与可迁移机制分离
