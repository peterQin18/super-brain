# CASE — ai-ed-main super-brain origin

## Title

从 `ai-ed-main` 抽象出独立 `super-brain` 仓库

## Context

`ai-ed-main` 已经积累了 WorkItem、registry、agent harness、feedback loop 等真实实践，但这些能力仍与项目本身耦合。

## Problem

团队需要一个可迁移、可推 GitHub、可用于其他团队复用的最小超级大脑骨架，而不是继续把能力埋在单一业务项目里。

## Approach

- 先抽机制，不搬业务 spec
- 先保留最小闭环：任务 -> 提炼 -> 注册 -> 召回
- 以 `ai-ed-main` 作为首个 adapter，而不是 core 本身

## Verification

- 已建立独立公开仓库
- 已有最小结构、核心 spec、bootstrap WorkItem

## Reusable Learnings

- 从真实项目抽象时，应该先分离 `core` 和 `adapter`
- WorkItem 是优质事实源，但不等于完整大脑

## Source

- `features/20260713-super-brain-bootstrap/`
- `/Users/xiaopengqin/ai-ed-main/AGENTS.md`
- `/Users/xiaopengqin/ai-ed-main/spec/registry.md`
