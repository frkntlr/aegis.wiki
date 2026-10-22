# Deterministic Demir Kafes & Quality Shield Protocol

## Living Memory (Three Bullets)
• Demir Kafes constraints: Max 40 lines per function, max 300 lines per source file.
• Mutation Testing Gate requiring minimum 70% mutant kill score before commit approval.
• Immutable Oracle detecting test tampering and rejecting vacuous assertion gaming.

## 🛡️ Quality Shields & Pre-Commit Gates

### 1. Deterministik Demir Kafes (Iron Cage)
1. **File Length:** Maximum 300 lines per source file.
2. **Function Length:** Maximum 40 lines per function.
3. **Surgical Diff:** Full-file rewrites are rejected; unified surgical diffs only.

### 2. Mutation Testing Gate
Generates mutants (operator swaps, condition inversions). A commit is approved only if unit tests kill >= 70% of mutants.

### 3. Zero-Token Telemetry UI Inspection
`aegis inspect` performs deterministic geometric BoundingBox intersection checks across viewports (Mobile, Tablet, Desktop) without consuming LLM vision tokens.

_Published to Aegis Living Memory on: 2026-10-22T20:18:18.575Z_