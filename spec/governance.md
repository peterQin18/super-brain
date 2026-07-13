# BRAIN-GOV-001

## Purpose

约束 `super-brain` 如何增长，避免越堆越乱。

## States

- `proposal`：还未审核，只是候选
- `approved`：已确认，可进入正式记忆
- `superseded`：已被新记忆替代
- `archived`：过时保留，不再主动召回

## Promotion Rule

- 从 WorkItem 提炼出的内容默认先是 `proposal`
- 至少有一个明确来源
- 被确认后才能写入正式 `memory/`
- 重复验证后的稳定套路，才升级进 `skills/`

## Recall Rule

- 新任务先从 `index/registry.md` 找入口
- 按任务类型召回相应 case、decision、skill
- 召回优先级高于自由发挥
