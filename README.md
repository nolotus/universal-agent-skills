# Universal Agent Skills

A collection of generalized, highly-adaptable AI agent skills designed to solve common multi-agent development workflows across any tech stack (Node, Python, Go, Rust, etc.).

## Available Skills

### 1. `agent-guidance-sync`
**Goal:** Prevent "Multi-Agent Instruction Drift" by establishing a single source of truth for agent instructions.
- Provides a `/sync-skill` interactive setup command.
- Dynamically generates sync scripts tailored to the user's specific language environment (e.g., Python, Node, Bash).
- Auto-generates thin entry files (e.g., `AGENTS.md`, `CLAUDE.md`) that point to shared documentation.

### 2. `skill-drift-check`
**Goal:** Periodically verify that your local project skills haven't drifted from globally installed AI skills (e.g., `~/.codex/skills`).
- Provides a `/check-drift` interactive setup command.
- Adapts to the user's tech stack and external skill paths to generate customized checking logic.

## How to Use
1. Copy the `SKILL.md` from the desired skill folder.
2. Provide it to your AI agent (Claude Code, Cursor, Codex, etc.).
3. Execute the corresponding trigger command (e.g., `/sync-skill`) and the AI will adapt to your environment and initialize the workflow!
