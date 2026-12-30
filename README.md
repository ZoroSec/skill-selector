# Skill Selector

Make your coding agent ask which skills to use before it starts a new task.

Skills are small instruction packs. For example, a skill can:

- Build a website
- Write tests
- Create images

Skill Selector shows relevant choices first and gives one short reason for each choice. Before work starts, you can keep a choice, remove a choice, or add another skill.

## What you get

- A short list of skills that match your request
- One short reason for every suggested skill
- Locked display for required skills that you cannot disable
- A way to keep, remove, or add skills before work starts
- A selection menu in agents that support question tools
- A text fallback in other agents

## Install

Open or download this folder:

**https://github.com/ZoroSec/skill-selector/tree/main/skills/skill-selector**

### Codex

On macOS or Linux, run this command:

```sh
python "${CODEX_HOME:-$HOME/.codex}/skills/.system/skill-installer/scripts/install-skill-from-github.py" --url https://github.com/ZoroSec/skill-selector/tree/main/skills/skill-selector
```

On Windows PowerShell, set `$codexHome` if `CODEX_HOME` is unset, then run the installer:

```powershell
$codexHome = if ($env:CODEX_HOME) { $env:CODEX_HOME } else { "$HOME\.codex" }
python "$codexHome\skills\.system\skill-installer\scripts\install-skill-from-github.py" --url https://github.com/ZoroSec/skill-selector/tree/main/skills/skill-selector
```

### Claude web or Claude Desktop

1. Download [skill-selector-v1.3.0.zip](https://github.com/ZoroSec/skill-selector/releases/download/v1.3.0/skill-selector-v1.3.0.zip).
2. In Claude, open **Customize** (or **Plugins**) > **Skills**.
3. Click **+** > **Create skill** > **Upload a skill**.
4. Select `skill-selector-v1.3.0.zip` and enable it.

Do not upload the ZIP in a normal chat or ask Claude to install it. You must use the Skills page. If you do not see Skills, enable **Code execution and file creation** in **Settings > Capabilities** first.

NOTE: Chat cannot change your account settings.

NOTE: The uploaded skill syncs to Claude Code when you sign in to the same Claude account with `/login` (not API-key-only auth).

After you upload the skill, start a new Claude Code session.

Open **Settings > Your Claude > Instructions** (or **Settings > Account > Instructions for Claude**) and add:

```text
Before starting a new substantive task, use the skill-selector skill. Suggest relevant available skills with one short reason for each, and wait for me to keep, remove, or add skills before starting work. Do not repeat the selection for follow-up messages in the same task.
```

NOTE: Installing a skill alone does not make it run on every prompt.

Start a new chat and send this prompt:

> Use skill-selector and show an interactive skill selection menu before creating a portfolio website.

NOTE: Claude decides when to load skills and display custom visuals. The selection menu does not always appear.

If the custom visual cannot submit choices, copy the output into chat. If custom visuals are unavailable, reply using the text fallback commands below.

To add a skill that is not installed, ask Skill Selector to find it. When Claude can create files, it reviews the source and prepares a ZIP for download. Enable the uploaded skill in Skills settings before you use it.

NOTE: A copy in Claude's task sandbox is not a permanent installation in your account.

### Claude Code, OpenCode, Antigravity, or another terminal agent

First, clone the repository:

```sh
git clone https://github.com/ZoroSec/skill-selector.git
```

Copy the entire `skills/skill-selector` folder (including `assets/` and `references/`) into the target folder below. Make sure the final file is `skill-selector/SKILL.md`.

| Agent | Global skills folder |
| --- | --- |
| Claude Code | `~/.claude/skills/` |
| OpenCode | `~/.config/opencode/skills/` |
| Antigravity (app, IDE, or CLI) | `~/.gemini/config/skills/` |
| Codex | `~/.codex/skills/` |

Example for Claude Code on macOS or Linux (removes any older copy first):

```sh
mkdir -p ~/.claude/skills
rm -rf ~/.claude/skills/skill-selector
cp -R skill-selector/skills/skill-selector ~/.claude/skills/
```

Example for Claude Code in Windows PowerShell (removes any older copy first):

```powershell
$dest = "$HOME\.claude\skills"
New-Item -ItemType Directory -Force $dest | Out-Null
Remove-Item -Recurse -Force "$dest\skill-selector" -ErrorAction SilentlyContinue
Copy-Item -Recurse "skill-selector\skills\skill-selector" "$dest\"
```

For another agent, replace the target folder with the one from the table. Restart the agent after you install or update the skill. You can delete the cloned `skill-selector` folder after copying.

## Use it once

Send this prompt to your agent:

> Use skill-selector before building my portfolio website.

The agent suggests relevant skills, gives one short reason for each, and waits for your choice. You can then:

- Keep the skills you want
- Remove the skills you do not want
- Add another available skill

If the agent has no selection menu, reply in chat with one or more commands (comma- or newline-separated):

```text
on frontend-design
off imagegen
add ui-styling
continue
```

Supported commands:

- `on <skill>` — enable a skill for this task
- `off <skill>` — remove a suggested skill for this task
- `add <skill>` — add another skill by name
- `none` — remove all optional skills (required skills remain active)
- `skip` — bypass selection and start with no optional skills
- `continue` — accept the current choices (or suggested defaults if sent alone) and start

## Make it ask every time

To make the selection menu appear before each new substantive task, add this text to your agent's global instructions file:

```md
Before starting a new substantive task, use the `skill-selector` skill. Suggest relevant available skills with one short reason for each, and wait for me to keep, remove, or add skills before starting work. Do not repeat the selection for follow-up messages in the same task.
```

| Agent | Global instructions file |
| --- | --- |
| Codex | `~/.codex/AGENTS.md` |
| OpenCode | `~/.config/opencode/AGENTS.md` |
| Claude Code | `~/.claude/CLAUDE.md` |
| Antigravity | `~/.gemini/AGENTS.md` |

To get a selection menu, tell the agent to use its built-in question tool when available.

| Agent | Selection tool or method |
| --- | --- |
| Codex | `visualize:visualize` |
| Claude web or desktop | Custom visual (`assets/claude-selector.html`) or question tool |
| Claude Code | `AskUserQuestion` |
| OpenCode | `question` |
| Antigravity | `ask_question` |

## Limits

NOTE: This skill does not control an agent by itself. It provides instructions for offering skill choices. Your agent must support Agent Skills and follow its global instructions for the menu to appear automatically.

## Official docs

- [Codex skills](https://developers.openai.com/codex/skills/)
- [Claude Code skills](https://code.claude.com/docs/en/skills)
- [OpenCode skills](https://opencode.ai/docs/skills)
- [Antigravity skills](https://antigravity.google/docs/skills)
