# Aegis Core Architecture & Multi-Worktree Harness

## Living Memory (Three Bullets)
• Physical directory boundary isolation via Git worktrees (`experimental/alice`, `experimental/bob`).
• AST Skeleton Prompt Caching reducing context token overhead by ~82%.
• 4-Step Atomic Merge Pipeline: Local Verify -> Upstream Rebase -> Merge -> Sibling Sync.

## 🏛️ System Architecture Specification

### 1. Multi-Worktree Isolation
Autonomous agents never write to the root repository or shared branches. Each agent operates in an isolated physical worktree (`experimental/<agent>`) backed by an independent git branch (`aegis/<agent>`).

### 2. AST Skeleton Prompt Caching
Aegis extracts structural AST skeletons (omitting function bodies while preserving types, signatures, and docstrings). This achieves ~82% token reduction, keeping prompt caches warm and eliminating context bloat.

### 3. Conflict-Free Locking Protocol
Before writing code, agents must acquire file lock tags (`lock:<filepath>`). Parallel sibling agents query active locks and skip any conflicting tasks, preventing merge collisions before code is written.

_Published to Aegis Living Memory on: 2026-10-22T20:18:18.573Z_