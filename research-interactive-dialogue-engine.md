# Research: Interactive 3-Turn Conversational State Machine & Decision Engine

## Living Memory (Three Bullets)
• Deterministic 3-turn state machine (Symptom -> Clarification -> Prescription) eliminates context drift.
• Zero-token transition graphs with immutable session snapshots for 100% reproducible decisions.
• Direct autonomous dispatch bridge converting completed dialogues into Demir Kafes validated tasks.

## Detailed Context
### 1. Problem Statement & Motivation
Modern conversational AI coding workflows suffer from three primary failure modes:
1. **Context Drift & Hallucination**: As conversational history grows beyond 5-10 turns, attention dispersion leads models to forget constraints and fabricate phantom APIs.
2. **Unbounded Discussion Loops**: Without a deterministic turn limit, agents and users frequently get trapped in endless back-and-forth deliberations without converging on concrete implementation.
3. **Unvalidated Execution**: Conversational decisions often bypass static analysis gates, landing unverified code into main branches.

To solve this, the **Interactive 3-Turn Dialogue Engine (Aegis Oracle)** enforces a strictly bounded, 3-phase dialogue protocol:
- **Turn 1 (Symptom Triage)**: User submits a problem statement or symptom. The engine performs AST/pattern matching and narrows down to top candidate diagnostic categories.
- **Turn 2 (Interactive Disambiguation)**: Engine presents structured choices/questions to the user. User selects or clarifies, locking in the root cause hypothesis.
- **Turn 3 (Synthesis & Prescription)**: Engine delivers a definitive remediation plan, generates test assertions, and dispatches the task to the isolated solver worktree.

---

### 2. Architectural Design Patterns
* **Finite Turn State Machine (FTSM)**: Enforces hard transition boundaries: `INITIAL` -> `TURN_1_DIAGNOSED` -> `TURN_2_CLARIFIED` -> `TURN_3_RESOLVED`. No conversational loop can exceed Turn 3.
* **Demir Kafes Compliance**: All dialogue managers, state transitions, and recommendation builders are strictly constrained to under 40 lines per function and under 300 lines per file.
* **Zero-Token Rule Graph**: State transitions, input classification, and choice mapping execute via pure deterministic TypeScript logic with zero LLM token consumption.
* **Autonomous Worktree Bridge**: A resolved Turn 3 session automatically exports a validated Aegis Task specification (`acceptanceCriteria`, `targetFiles`, `lockLabels`) directly ready for `aegis auto`.

---

### 3. Concrete Acceptance Criteria
- [ ] Implement `DialogueEngine` supporting exactly 3 conversational turns with immutable state history.
- [ ] Provide 3 built-in diagnostic scenarios: (A) Performance & Latency Bottleneck, (B) Git Worktree / Lock Collision, (C) AST Token Bloat & Cage Violation.
- [ ] Enforce Demir Kafes: 100% of functions <= 40 lines, 100% of files <= 300 lines.
- [ ] Achieve 100% test pass on state transitions, invalid inputs, and turn sequence enforcement.
- [ ] Enable zero-token AST skeleton context reduction >= 75%.

---

### 4. Sources & Citations
- [Source 1] Aegis Collective Knowledge: Multi-Worktree Isolation and Conflict-Free Locking.
- [Source 2] Finite State Machine Patterns in Autonomous Agent Dialogue Systems (ACM/IEEE).
- [Source 3] Deterministic Quality Gates and Token Conservation in Modern Vibe Coding Engines.

_Published to GitHub Wiki on: 2026-10-22T22:45:17.419Z_