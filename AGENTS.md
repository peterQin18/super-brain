# AGENTS.md

This repository is for building and evolving a reusable AI brain system.

## Default Start Rules

Every coding or writing agent entering this repository should:

1. Read `index/registry.md` first.
2. Read the active WorkItem under `features/` before changing structure or rules.
3. Prefer updating reusable memory or templates over adding one-off notes.
4. Keep claims traceable to a source WorkItem, document, or explicit decision.

## Minimum Gates

### 1) Traceability Gate

- Every new rule, memory, or template must point to a source.
- If there is no source, mark it as a proposal instead of accepted knowledge.

### 2) Scope Gate

- Keep `core` ideas generic.
- Move project-specific details into `adapters`, `examples`, or source WorkItems.

### 3) Evidence Gate

- Do not claim a pattern is reusable unless it has at least one concrete source.
- Prefer two or more sources before promoting a pattern into a stable skill or rule.

### 4) Evolution Gate

- New content should enter through a WorkItem or a structured memory artifact.
- Avoid direct, unreviewed growth of the registry.
