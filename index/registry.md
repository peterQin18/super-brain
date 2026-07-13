# Registry

本文件是 `super-brain` 的统一导航入口。

## Active WorkItems

| ID | Path | Status | Purpose |
|----|------|--------|---------|
| `20260713-super-brain-bootstrap` | `features/20260713-super-brain-bootstrap/` | `draft` | 从 `ai-ed-main` 抽象出可迁移的 super-brain 核心骨架 |

## Core Specs

| ID | Path | Status | Purpose |
|----|------|--------|---------|
| `BRAIN-ARCH-001` | `spec/architecture.md` | `draft` | 超级大脑最小架构与层级职责 |
| `BRAIN-EXTRACT-001` | `spec/workitem-to-memory.md` | `draft` | WorkItem 到 memory 的提炼规则 |
| `BRAIN-GOV-001` | `spec/governance.md` | `draft` | 提炼、审核、升级、归档治理规则 |

## Adapters

| ID | Path | Status | Purpose |
|----|------|--------|---------|
| `ADAPTER-AI-ED-MAIN-001` | `adapters/ai-ed-main/README.md` | `draft` | 把 `ai-ed-main` 作为 `super-brain` 的首个验证接入项目 |

## Memory Areas

| Area | Path | Purpose |
|------|------|---------|
| Knowledge | `memory/knowledge/` | 稳定通用知识 |
| Cases | `memory/cases/` | 高价值案例 |
| Decisions | `memory/decisions/` | 关键决策记录 |

## Seed Memory

| Type | Path | Status | Trigger |
|------|------|--------|---------|
| `case` | `memory/cases/ai-ed-main-super-brain-origin.md` | `proposal` | 抽象独立仓库、从项目提炼方法论 |
| `decision` | `memory/decisions/workitem-is-source-not-brain.md` | `proposal` | WorkItem、事实源、提炼边界 |
| `knowledge` | `memory/knowledge/minimal-closed-loop.md` | `proposal` | 最小闭环、任务到召回 |
| `skill` | `skills/workitem-to-memory/SKILL.md` | `proposal` | 提炼 WorkItem 为 memory |

## Templates

| Template | Path | Purpose |
|----------|------|---------|
| Implementation Summary | `templates/IMPLEMENTATION_SUMMARY.md` | 从任务过程提炼摘要 |
| Memory Case | `templates/case.md` | 沉淀案例 |
| Decision | `templates/decision.md` | 沉淀决策 |
