# Universal MCP & Skills Synchronization Engine

## Living Memory (Three Bullets)
• Single-command cross-IDE toolchain synchronization via `aegis ide:sync`.
• Deterministic MCP Security Manager enforcing allowlists, rate limiting, and blocking destructive calls.
• Agent role orchestration binding specialized skills (QA Hunter, Issue Solver, UI Specialist, Doc Architect).

## 🔌 MCP Servers & Skills Ecosystem

### 1. Cross-IDE MCP Synchronization
Executing `aegis ide:sync` discovers active MCP servers in the environment (including `notebooklm-mcp-server` and `godot-mcp`) and synchronizes their definitions across all supported IDE configuration files.

### 2. MCP Security Manager
- **Allowlist Enforcement:** Agents can only invoke explicitly approved MCP tools.
- **Destructive Tool Denial:** System commands that modify unreserved files or branch states are blocked.
- **Adaptive Rate Limiting:** Prevents API throttling against GitHub and external model providers.

### 3. Agent Specialization Matrix
- **`alice` (Issue Solver):** Worktree development, test execution, Demir Kafes compliance.
- **`bob` (QA Hunter / Telemetry):** Zero-token bounding box layout inspection and regression hunting.
- **`contributor` (Doc Architect):** Living wiki documentation, RFC triage, and GitHub Discussions synchronization.

_Published to Aegis Living Memory on: 2026-10-22T20:18:18.574Z_