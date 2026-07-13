# DESIGN — 20260713-super-brain-bootstrap

## 设计目标

把 `ai-ed-main` 中“能迁移的机制”抽离出来，而不是复制业务内容。

## 抽象原则

### 带走的内容

- 入口规则
- registry 机制
- WorkItem 提炼机制
- 记忆对象模型
- 治理和升级规则

### 不带走的内容

- token-seek 业务 spec
- 项目专属路径
- 个人 agent spec
- 特定业务术语

## 第一版目录策略

- `core` 能力先平铺到根目录附近
- 后续如果体量增长，再拆成 `packs/`、`adapters/`、`examples/`

## 为什么先不做复杂化

- 先证明结构和闭环成立
- 再决定要不要加自动发现、自动提炼、自动评估
