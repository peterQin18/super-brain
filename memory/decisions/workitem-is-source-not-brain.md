# DECISION — WorkItem is source, not the whole brain

## Title

WorkItem 是超级大脑的重要事实源，但不是超级大脑本身

## Situation

在设计超级大脑架构时，容易把注意力全部收缩到 WorkItem，导致把“任务记录系统”和“记忆系统”混为一体。

## Decision

将 WorkItem 定义为 `source`，而不是 `brain` 本身。

## Why

- WorkItem 擅长保存任务过程和证据
- 超级大脑还需要入口、导航、正式记忆、治理和召回机制
- 只有把 WorkItem 经过提炼，才能变成稳定可复用的 memory

## Constraints

- 不要求所有 WorkItem 都被提炼
- 提炼必须经过触发条件和最小审核

## Source

- `features/20260713-super-brain-bootstrap/`
- 仓库对话与架构讨论结论
