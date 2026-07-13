# Recall Flow

## Purpose

定义新任务开局时，`super-brain` 最小如何召回相关内容。

## Minimal Flow

1. 读取 `AGENTS.md`
2. 读取 `index/registry.md`
3. 识别任务类型
4. 加载相关 case / decision / knowledge / skill
5. 在输出中优先继承已知约束与做法

## Current Trigger Examples

- “抽象独立仓库” -> `memory/cases/ai-ed-main-super-brain-origin.md`
- “WorkItem 提炼” -> `skills/workitem-to-memory/SKILL.md`
- “最小闭环” -> `memory/knowledge/minimal-closed-loop.md`
