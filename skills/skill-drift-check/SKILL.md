---
name: Skill Drift Checker Setup
description: "Dynamically initializes a drift-checking workflow to compare local project skills against external global AI skill installations. Trigger via /check-drift"
---

# Skill Drift Checker Initialize

This skill provides the `/check-drift` command to set up a script that verifies whether the local project's skills (`docs/skills/*.md`) have drifted from globally installed AI skills (e.g., `~/.codex/skills`).

**Important:** This skill is **universal**. You (the executing Agent) must adapt the generated scripts to the user's specific tech stack (Node, Python, Bash, etc.). Do NOT assume a specific environment unless the project actively uses it.

## Commands

### `/check-drift`

When the user types `/check-drift`, act as an **Intelligent Configuration Assistant**.

#### 1. Analyze Environment & Ask for Configuration
Analyze the user's repository to determine their primary language/stack (e.g., package.json, requirements.txt, go.mod, etc.).

Then, ask the user (in Chinese):
> "我已经分析了当前项目。为了设置技能漂移检查 (Skill Drift Check)，我需要知道：
> 1. 我们将使用哪种语言来编写检查脚本？(基于环境，我推荐用 [填入你识别出的语言，如 Python/Node/Bash])
> 2. 你的本地技能文件存放在哪里？(默认推荐 `docs/skills`)
> 3. 你想将它们与哪些外部路径进行比对校验？(例如 `~/.codex/skills/` 或 `~/.gemini/skills/` 等，请列出你需要检查的具体技能名称和外部路径)"

#### 2. Wait for Confirmation
Stop execution and wait for the user to reply.

#### 3. Generate the Checking Script
Based on the user's answers, use your coding abilities to write a checking script (e.g., `scripts/check-skill-drift.py` or `scripts/check-skill-drift.js`).
The script logic MUST do the following:
1. Iterate over the user-defined list of external and local skill mappings.
2. Read the local markdown file and the external markdown file.
3. Compare their contents (ignoring minor whitespace differences if possible).
4. Print out which skills are in sync and which are drifting.
5. Exit with a non-zero status code if ANY drift is detected, so it can be used in CI/CD or pre-commit hooks.

#### 4. Update Project Configuration
If the project has a task runner (like `package.json` for Node, `Makefile` for Go, etc.), inject a command to run the checking script (e.g., `"check-drift": "python scripts/check-skill-drift.py"`).

#### 5. Run an Initial Check
Execute the script you just created to show the user the current drift status of their repository!
