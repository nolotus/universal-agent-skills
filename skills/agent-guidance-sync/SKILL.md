---
name: Agent Guidance Sync Setup
description: "Dynamically initializes a cross-agent instruction synchronization workflow for ANY tech stack. Trigger via /sync-skill"
---

# Agent Guidance Sync Initialize

This skill provides the `/sync-skill` command to set up an instruction synchronization workflow in the current repository. It prevents instruction drift across multiple AI agents (e.g., Codex, Claude, Gemini, Copilot).

**Important:** This skill is **universal**. You (the executing Agent) must adapt the generated scripts to the user's specific tech stack (Node, Python, Bash, etc.). Do NOT assume a specific environment (like `bun` or `node:fs`) unless the project actively uses it.

## Commands

### `/sync-skill`

When the user types `/sync-skill`, you must act as an **Intelligent Configuration Assistant**.

#### 1. Analyze Environment & Ask for Configuration
Before generating code, first analyze the user's repository to determine their primary language/stack (e.g., package.json for Node, requirements.txt for Python, go.mod for Go).

Then, ask the user (in Chinese):
> "我已经分析了当前项目。为了设置 Agent 引导同步，我需要知道：
> 1. 你需要支持哪些平台的 Agent？(如 Codex, Claude, Gemini, Copilot，默认全部支持)
> 2. 我们将使用哪种语言来编写同步脚本？(基于环境，我推荐用 [填入你识别出的语言，如 Python/Node/Bash])
> 3. 你希望将源引导文件存放在哪里？(默认推荐 `docs/agent-guidance`)"

#### 2. Wait for Confirmation
Stop execution and wait for the user to reply.

#### 3. Generate Configuration & Scripts
Based on the user's answers, dynamically create the directory structure and scripts.

**Action A: Create Source Documents**
Create the base source files in the user-specified directory (e.g., `docs/agent-guidance/`):
- `README.md`: Explaining that this folder is the single source of truth for agent instructions.
- `workflow.md`: A basic cross-agent workflow template.

**Action B: Write the Sync Script**
Use your coding abilities to write a sync script in the user's chosen language (e.g., `scripts/sync-guidance.py` or `scripts/sync-guidance.js`).
The script logic MUST do the following:
1. Define a list of targets (e.g., `AGENTS.md`, `CLAUDE.md`) based on the user's requested platforms.
2. Define the content for each target as a thin wrapper pointing back to `docs/agent-guidance/workflow.md`.
3. Check if the targets match the expected content.
4. If not matching, overwrite them (unless a `--check` flag is provided, in which case it should exit with an error code).

**Action C: Update Project Configuration**
If the project has a task runner (like `package.json` for Node, `Makefile` for Go/C, or just a shell script), inject a command to easily run the sync script (e.g., `"sync-guidance": "python scripts/sync-guidance.py"`).

#### 4. Run the Sync Script
Execute the script you just created to automatically generate the markdown entry files for the user.

#### 5. Inform the User
Inform the user that initialization is complete. Remind them that moving forward, they should only modify the source documents (e.g., `docs/agent-guidance/workflow.md`) and run the sync script, rather than editing the entry files directly.
