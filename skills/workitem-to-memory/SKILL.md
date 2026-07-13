# WorkItem To Memory

## Purpose

把一个已完成的 WorkItem 提炼成少量高价值 memory。

## When to use

当一个 WorkItem 满足以下任意一条时：

- 重复出现
- 代价高
- 决策难
- 复用价值高

## Input

- 一个已完成或接近完成的 WorkItem
- 对应的验收、状态、证据、关键决策

## Output

优先只产出 1 到 3 条：

- 一个 case
- 一个 decision
- 一个 skill 候选

## Rules

1. 不复制整份 WorkItem
2. 优先提炼高价值最小事实
3. 没有明确来源的内容标记为 proposal
4. 重复出现的稳定套路，才升级为正式 skill
