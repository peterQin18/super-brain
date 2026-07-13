# super-brain

`super-brain` 是一个把真实任务经验沉淀为可召回、可复用记忆的最小骨架仓库。

它不是传统知识库，也不是单纯文档归档。它更像一个轻量的 AI 记忆操作系统，目标是让团队把已经付出过成本得到的经验，在下一次任务里真正用起来。

## 它解决什么问题

- 新开一个 AI 对话时，总要重复讲项目背景、规范、历史决策
- 相似任务会重复分析、重复试错、重复踩坑
- WorkItem、复盘、文档明明很多，但很难在下一次任务中被稳定复用
- 经验停留在个人或单个项目里，难以迁移到别的团队

## 最小闭环

`super-brain` 先只追求一个闭环成立：

`任务 -> 提炼 -> 注册 -> 召回`

也就是：

1. 从真实任务中拿到高质量事实
2. 提炼出少量高价值记忆
3. 注册到统一入口
4. 在下次相似任务开始时优先召回

## 当前仓库内容

- `AGENTS.md`
  - AI 进入仓库后的默认规则
- `brain.yaml`
  - 机器可读加载配置
- `index/`
  - 全局导航入口
- `memory/`
  - 正式记忆区
- `skills/`
  - 可执行套路
- `templates/`
  - WorkItem 提炼和记忆模板
- `spec/`
  - 核心架构、提炼、治理规范
- `features/`
  - 按 WorkItem 方式管理仓库自身演进

## 当前状态

第一版是 bootstrap 版本，重点是把从 `ai-ed-main` 抽象出的核心机制独立出来：

- 入口规则
- registry 机制
- WorkItem 到 memory 的提炼机制
- 最小治理规则

首个 WorkItem：

- `features/20260713-super-brain-bootstrap/`

## 仓库导览

- `AGENTS.md`
  - 仓库内 AI 的默认行为规则
- `brain.yaml`
  - 最小机器配置
- `index/registry.md`
  - 全局入口与激活内容导航
- `spec/`
  - 核心架构、提炼、治理规则
- `templates/`
  - 提炼和沉淀模板
- `memory/`
  - 正式记忆区
- `skills/`
  - 可执行套路区
- `features/`
  - 仓库自身演进的 WorkItem 区

## 从哪里开始

如果你是第一次看这个仓库，建议按这个顺序读：

1. `README.md`
2. `index/registry.md`
3. `spec/architecture.md`
4. `spec/workitem-to-memory.md`
5. `features/20260713-super-brain-bootstrap/`

## 演进方向

当前仓库还处在“先把最小闭环跑通”的阶段。接下来会逐步补：

- `ai-ed-main` adapter
- 示例 case / decision / skill
- 更明确的 recall 规则
- 轻量校验和自动化

## 适用场景

适合：

- 已经在用 AI 辅助研发或文档协作的团队
- 已有 WorkItem、任务记录、复盘、规范，但复用效率不高的团队
- 希望把经验从单项目抽象成跨团队能力的团队

不适合：

- 完全一次性的临时任务
- 完全没有结构化任务输入的团队
- 想一上来就做复杂自动化记忆平台的场景
