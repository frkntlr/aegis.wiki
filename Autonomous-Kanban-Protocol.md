# GitHub Projects v2 & Autonomous Task Protocol

## Living Memory (Three Bullets)
• Real-time GraphQL integration with GitHub Projects v2 (Project 4: Aegis Autonomous Roadmap).
• Bi-directional status mapping: Todo (`ready`), In Progress (`in_progress`), Done (`done`).
• Anti-Stall Loop Breaker redirecting agents after 3 repeated failures and releasing locks.

## 📋 Autonomous Kanban & GitHub Projects v2 Protocol

### 1. Live GitHub Projects v2 Sync
Tasks created in the CLI or Web Dashboard immediately synchronize with GitHub Projects v2 via GraphQL mutations (`addProjectV2ItemById`, `updateProjectV2ItemFieldValue`).

### 2. Task Lifecycle States
1. **`ready`:** Unclaimed tasks in `Todo` column with defined acceptance criteria.
2. **`in_progress`:** Claimed by an agent; target files locked via `lock:<filepath>`.
3. **`review`:** TDD tests pass locally; ready for atomic merge.
4. **`done`:** 4-step merge completed; closed on GitHub and moved to `Done` column.
5. **`blocked`:** Loop breaker triggered; locks released, telemetry logged to GitHub Issue.

_Published to Aegis Living Memory on: 2026-10-22T20:18:18.575Z_