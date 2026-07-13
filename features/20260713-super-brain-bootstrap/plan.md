---
workItemId: 20260713-super-brain-bootstrap
title: "从 ai-ed-main 抽象 super-brain 独立仓库"
author: codex
createdAt: 2026-07-13
updatedAt: 2026-07-13
implementationStatus: draft
owners:
  - codex
deterministicTaskKind: architecture
deterministicTaskLabels: [super-brain, extraction, architecture, workitem, memory, registry]
indexedArtifacts:
  - metadata.json
  - INDEX.md
  - plan.md
  - DESIGN.md
  - ACCEPTANCE.md
  - state.json
businessType: [agent_system, team_memory]
businessDomain: [knowledge_system, workitem_extraction, reusable_framework]
techStack: [markdown, git, repository_structure]
workType: [architecture, abstraction, bootstrap]
risk: medium
affectedPaths:
  - AGENTS.md
  - brain.yaml
  - index/registry.md
  - spec/architecture.md
  - spec/workitem-to-memory.md
  - spec/governance.md
  - templates/IMPLEMENTATION_SUMMARY.md
---

# 实施计划：super-brain bootstrap

## 目标

把 `ai-ed-main` 中适合复用的机制抽象出来，建立一个独立、可推 GitHub、可继续演进的最小仓库骨架。

## 非目标

- 本轮不实现自动化脚本
- 本轮不接入向量库、MCP、数据库
- 本轮不迁移 token-seek 业务 spec
- 本轮不完成 GitHub 发布动作

## 分步实施

### Step 1 — 建仓库最小骨架

- 创建 `AGENTS.md`、`brain.yaml`、`index/`、`memory/`、`skills/`、`spec/`、`templates/`、`features/`

### Step 2 — 明确核心抽象

- 定义 `architecture`
- 定义 `workitem -> memory`
- 定义 `governance`

### Step 3 — 建 bootstrap WorkItem

- 把这次抽象行为本身纳入 WorkItem 管理

### Step 4 — 待你确认后再继续

- 仓库命名是否最终确定
- 是否初始化 git
- 是否补 `LICENSE`
- 是否补中英文 README
- 是否开始做 `ai-ed-main` adapter
