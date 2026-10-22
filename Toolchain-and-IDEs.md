# Multi-IDE & Application Runtime Compatibility Matrix

## Living Memory (Three Bullets)
• Simultaneous multi-agent support across Antigravity (MultiGravity), Cursor, Windsurf, Zed, and VS Code.
• Native application runtime compatibility with Godot 4.x Game Engine via godot-mcp & godot-mcp-runtime.
• Automated settings isolation preventing IDE indexers from scanning active agent worktrees.

## 💻 Multi-IDE & Runtime Compatibility Matrix

### 1. Supported Environments
| Environment | Capabilities | Config Path | Multi-Agent Mode |
|---|---|---|---|
| **Google Antigravity** | ✅ MCP, ✅ Skills, ✅ Subagents | `.gemini/config/mcp_config.json` | MultiGravity Native |
| **Cursor AI** | ✅ MCP, ✅ Skills, ❌ Subagents | `.cursor/mcp.json` | Isolated Worktree |
| **Codeium Windsurf** | ✅ MCP, ✅ Skills, ❌ Subagents | `.codeium/windsurf/mcp_config.json` | Isolated Worktree |
| **Zed Editor** | ✅ MCP, ❌ Skills, ❌ Subagents | `.zed/settings.json` | Single-Agent Focus |
| **Visual Studio Code** | ✅ MCP, ❌ Skills, ❌ Subagents | `.vscode/mcp.json` | Single-Agent Focus |

### 2. Application Runtime Compatibility: Godot 4.x
Aegis provides native game runtime integration with Godot 4.x using both `godot-mcp-runtime` (live process simulation, screenshots, profiling) and `godot-mcp` (deep scene node management and GDScript validation).

_Published to Aegis Living Memory on: 2026-10-22T20:18:18.573Z_