# Contributing

欢迎贡献，但请先保持这个仓库的核心目标不漂移：

`super-brain` 的目标不是堆文档，而是建立一个可闭环的任务经验沉淀系统。

## 贡献原则

1. 优先补可迁移机制
   - 例如 registry、memory model、提炼规则、治理规则

2. 避免把项目私货直接塞进 core
   - 项目专属内容应进入 `adapters/`、`examples/` 或 source WorkItem

3. 所有新规则都要可追溯
   - 指向 source WorkItem、源文档、或者明确标记为 proposal

4. 小步提交
   - 优先让一个闭环更清楚，而不是一次塞很多概念

## 建议流程

1. 在 `features/` 新建一个 WorkItem
2. 写清楚目标、范围、非目标、验收
3. 更新 `spec/`、`templates/`、`memory/` 或 `skills/`
4. 同步更新 `index/registry.md`

## 适合贡献的方向

- 新的提炼模板
- 可迁移的 decision / case 示例
- adapter 骨架
- recall 规则
- schema 和轻量校验
