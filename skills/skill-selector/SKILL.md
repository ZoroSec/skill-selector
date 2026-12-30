---
name: skill-selector
description: >
  Preview, recommend, and select available agent skills before a substantive
  task, with short relevance reasons and an option to add or skip skills. Use
  when the user asks which skills to use, wants to review or choose skills
  before work starts, or sets up global pre-task skill selection. Do not use
  for creating new skills, changing global settings, or follow-up turns in the
  same task.
---

# Skill selector

Use this skill to offer relevant agent skills before a substantive task starts.

## Precedence and when to skip

Follow this order of precedence:

1. System and higher-priority instructions
2. Explicit user instructions in the current message
3. Skill selector defaults

Skip the selection menu in any of these cases:

- The user explicitly asks to skip selection (for example, `skip`, `no menu`, `just do it`, or `use defaults`).
- The message is a follow-up in the same task and the task scope has not shifted to a new domain.
- The user already gave exact skill selections with the task. Apply those choices directly.
- The task is trivial or non-substantive during automatic invocation, unless the user explicitly invokes `skill-selector`.

If the user asks for a preview only, show the suggestions and wait. Do not execute the underlying task.

## Workflow

### 1. Discover and suggest from metadata

Check available skills using the session catalog or supported discovery tools.

- Read only catalog metadata (`name` and `description`) during selection. Do not read full `SKILL.md` files until a skill is chosen or needed to remove ambiguity.
- If the catalog is incomplete, state only the skills you can see. Never invent skill names.
- Suggest at most 3 to 6 strongly relevant optional skills. Do not pad the list with weak matches.
- If other catalog skills exist, state how many others are available and note that the user can ask to list or add them.
- If two skills share a name, label each with its source, plugin, or path (for example, `plugin-name:skill-name`).
- Separate required skills from optional suggestions. Mark required skills as locked and state the rule that requires each one.
- If no skills are relevant, state that clearly. Offer **Continue without skills** plus a way to add a skill by name.

NOTE: Suggestions are proposed choices, not a guaranteed execution plan.

### 2. Show the selection menu

Before the underlying task starts, show the selection menu and wait for the user to submit choices.

Include these items in the menu:

- Each required skill marked as locked with its reason (do not show it as removable)
- Each suggested optional skill with one short relevance reason
- A way to keep or remove optional skills
- A write-in option to add another skill by name
- A **Continue without skills** option when no optional skills are required

Follow these interaction rules:

- Do not open a browser or start a server only to show the selection menu.
- Prefer multi-select when a question tool supports it. Never use single-select to pick from individual skills.
- If only single-select is available, offer **Use all suggested**, **Customize in chat**, and **Continue without skills**.
- If a question tool cannot pre-check items, ask the user to select the skills to enable.
- If the user cancels or dismisses the menu, treat the task as not approved. Pause and ask briefly how to proceed.

### 3. Use the agent's selection tool

Use the matching tool for the current agent:

| Agent | Selection tool or method |
| --- | --- |
| Codex | When `visualize:visualize` is available, read and follow it. Show an interactive selection menu that submits choices as a follow-up. |
| Claude web or desktop | Use an available question tool or custom visual. For a custom visual, read `assets/claude-selector.html`, populate `availableSkills` safely as JSON data (escape `</script>` as `\u003c/script\u003e`), and show it with the visual tool. Use only supported interaction APIs. Never assume clicks reach chat automatically. If the visual cannot submit choices, show copyable directives and wait for the user's message. |
| Claude Code | When `AskUserQuestion` is available, use it. |
| OpenCode | When `question` is available, use it. |
| Antigravity | When `ask_question` is available, use it. |
| Other agents | When a documented question or selection tool is available, use it. |

If the listed tool is unavailable or fails, use the text fallback below.

### 4. Verify and apply choices

Follow these rules after the user submits choices:

1. Check every added skill name against the session catalog.
2. If an added skill is available, unambiguous, and safe, state its relevance in one short sentence and proceed.
3. If an added skill is ambiguous, list the matching scoped names and ask the user to clarify.
4. If an added skill is unavailable, follow `references/unavailable-skills.md` to help the user find, review, or install it.
5. When higher-priority instructions permit, follow the selected choices for this task.
6. If a required skill cannot be disabled, explain why. Never pretend that you disabled it.

## Text fallback

If the agent has no selection menu, list the required skills, suggested skills, and short reasons in chat. Ask the user to reply using one or more directives, separated by commas or new lines:

- `on <skill>` — enable a skill for this task
- `off <skill>` — remove a suggested skill for this task
- `add <skill>` — add another skill by name (verify availability first)
- `none` — disable all optional skills (required skills remain active)
- `skip` — bypass selection and start with no optional skills
- `continue` — accept the current choices (or suggested defaults if sent alone) and start

Wait for the user's reply before starting the underlying task.

## Mid-task additions

If another skill becomes necessary during the task:

- If the skill is optional and confirmation is permitted, tell the user why it helps and offer a choice before loading it.
- If higher-priority instructions require the skill, state why you must load it and continue.

## Limits

Unless the user specifies otherwise, apply choices only to the current task. Do not change global settings.

NOTE: This skill does not guarantee automatic invocation on every prompt or control the agent's skill system.
