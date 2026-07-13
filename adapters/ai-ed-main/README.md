# AI-ED-MAIN Adapter

## Purpose

把 `ai-ed-main` 作为 `super-brain` 的第一个验证项目。

这个 adapter 不复制整个项目，而是定义：

- `ai-ed-main` 里的哪些内容是 source
- 哪些内容可以被提炼进 `super-brain`
- 新任务开始时如何从 `super-brain` 反向召回

## In Scope

- `AGENTS.md` 里的四门禁思想
- `spec/registry.md` 的导航方式
- `spec/workitem-extraction.md` 的提炼思路
- 已完成 WorkItem 作为事实源

## Out of Scope

- token-seek 业务 spec 全量迁移
- 项目私有路径硬编码到 core
- 自动化脚本和双向同步

## Mapping

| ai-ed-main | super-brain |
|------------|-------------|
| `features/...` | `source workitems` |
| `spec/registry.md` | `index/registry.md` 设计参考 |
| `spec/workitem-extraction.md` | `spec/workitem-to-memory.md` |
| `AGENTS.md` 四门禁 | `AGENTS.md` 的最小 gates |

## First Validation Path

1. 从 `ai-ed-main` 选择 3 个已完成 WorkItem
2. 各提炼 1 条 case / decision / skill 候选
3. 注册到 `super-brain`
4. 在一个新任务开局时验证 recall 是否有帮助
