# Research: Multi-Worktree Git Locking Protocols

## Living Memory (Three Bullets)
• Grounded in 3 architectural sources via NotebookLM.
• Mode: FAST research with full citations.
• Ready for autonomous task dispatch and issue generation.

## Detailed Context
I have created an **Architectural Research Report** titled *"Multi-Worktree Git Locking Protocols"* in your Studio panel. Below is the synthesized architectural research report detailing the core patterns, trade-offs, and concrete acceptance criteria grounded in your sources.

---

### 1. Core Architectural Patterns

* **Isolated Worktree & Branch Abstraction**: Autonomous agents operate on dedicated Git worktrees housed in separate local subdirectories (e.g., `experimental/alice` and `experimental/bob`), mapping directly to isolated branches [cite: 36, 37]. Worktrees share a single `.git` repository database to avoid database duplication while maintaining independent working directories [cite: 35]. The `main` branch remains clean and restricted strictly to human control and atomic root reviews [cite: 36, 41].
* **Conflict-Free File Locking Protocol**: When an agent claims an Issue via zero-token CLI tools (`gh`), it registers file lock tags (e.g., `lock:src/Header.tsx`) on the central repository [cite: 18, 30]. Parallel sibling agents query active locks prior to picking up new tasks and automatically bypass any queued work that modifies locked files, preventing merge collisions before coding begins [cite: 18, 30].
* **Deterministic Iron Cage & Pre-Commit Hooks**: Code validation is enforced at the Git pre-commit level using local static analysis tools (e.g., `ESLint/Biome`, `Knip`, `Tree-sitter` AST scanners) [cite: 2, 8, 29]. Commits are rejected with single-line terminal error messages if complexity thresholds are violated, dead code remains, or required unit tests are missing [cite: 3, 8, 29].
* **4-Step Atomic Merge & Synchronization Pipeline**: Merging completed work into `main` follows a strict four-stage pipeline:
  1. **Local Verification**: Execute unit tests and zero-token static analysis scanners [cite: 18].
  2. **Upstream Rebase**: Rebase the agent branch onto the latest `main` (`git -C experimental/alice rebase main`) and re-verify tests [cite: 18, 30].
  3. **Atomic Merge**: Merge the validated branch into `main` (`git merge experimental/alice`) [cite: 18, 30].
  4. **Sibling Synchronization**: Synchronize sibling workspaces (`git -C experimental/bob reset --hard main` if idle, or `git -C experimental/bob merge main` if active) [cite: 18, 30].
* **Zero-Token CLI Orchestration**: Task querying, lock tagging, rebasing, merging, and sibling synchronization are handled entirely by deterministic CLI scripts (`gh`, `git`), eliminating token usage for process control [cite: 19, 30].

---

### 2. Key Architectural Trade-Offs

* **Parallel Agent Velocity vs. Lock Granularity**: File-level locking eliminates merge conflicts, but coarse-grained locks or overlapping module dependencies force sibling agents to skip tasks, resulting in temporary agent idle time or dependency blockages [cite: 18, 30, 34].
* **Autonomous Execution Speed vs. Human Review Capacity**: Accelerating multi-agent execution shifts the system bottleneck from machine speed to human review capacity, generating context-switching fatigue and review FOMO when agents await feedback [cite: 5, 31, 34, 43].
* **In-Project Worktree Hygiene vs. Configuration Overhead**: Nesting worktrees inside the primary repository directory (`.experimental/alice`) keeps workspace structures unified, but demands mandatory configuration entries in `.gitignore`, IDE workspace settings, and static analyzer exclusion lists to prevent project pollution [cite: 32, 33, 39].
* **Strict Pre-Commit Enforcement vs. Infinite Loop / Stall Hazards**: Hard pre-commit gates prevent broken code from landing in `main`, but risk trapping agents in infinite repair loops unless constrained by hard execution timeouts (15–45s) and strict task retry budgets [cite: 4, 30, 49].

---

### 3. Concrete Acceptance Criteria

* **AC1 (Conflict-Free Task Allocation)**: Before starting work, an agent must publish file lock metadata (`lock:<filepath>`); sibling agents must parse active locks during task self-dispatch and automatically skip any task that targets a locked path [cite: 18, 30].
* **AC2 (Deterministic Pre-Commit Gate)**: Git `pre-commit` hooks must reject commits if code complexity limits are exceeded (e.g., function length >40 lines, file length >300 lines, cyclomatic complexity >10), if dead code or unused exports are detected, or if TDD unit tests fail [cite: 2, 8, 29].
* **AC3 (Atomic Merge & Sibling Synchronization)**: Branch integration into `main` must strictly execute the four-stage pipeline (local verification → rebase against `main` → atomic merge → sibling sync via `reset --hard` or `merge`), aborting automatically if rebase conflicts or test failures occur [cite: 18, 30].
* **AC4 (Anti-Stall & Token Circuit Breaker)**: Test executions and Git hook checks must enforce a hard time limit (15–45 seconds) and a maximum attempt cap (2–3 retries); upon breach, the watchdog must kill the process, mark the GitHub Issue as `Blocked` with crash telemetry, preserve WIP state, and release file locks [cite: 3, 4, 30].
* **AC5 (Directory Boundary Isolation)**: Worktree directories (`experimental/alice`, `experimental/bob`) must be excluded from version tracking, IDE indexing, and static analysis scans via `.gitignore` and tool configuration rules [cite: 33, 38, 39].

---

💡 *Would you like me to create an interactive flow diagram or sequence chart showing the 4-step atomic merge and sibling sync pipeline?*

### Recommended Acceptance Criteria
- [ ] Implement core patterns identified in Multi-Worktree Git Locking Protocols research.
- [ ] Ensure strict compliance with Demir Kafes (<40 lines/function, <300 lines/file).
- [ ] Verify zero-regression test suite execution across monorepo.

### Citations & Sources

_Published to GitHub Wiki on: 2026-10-22T20:04:02.858Z_