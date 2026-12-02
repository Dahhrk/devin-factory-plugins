# cloud-commands

Devin-native workflow commands for cloud sessions. These are clean-room factory implementations of portable command behavior. They are not copies of Cursor skill text.

Installs through `dark-factory-pack`. Invoke as `/cloud-commands:<skill>`.

## Included commands

| Command | Use |
| --- | --- |
| `/cloud-commands:autopilot` | Keep a PR merge-ready by resolving conflicts, triaging comments, and fixing CI without merging it yourself. |
| `/cloud-commands:split-to-prs` | Turn a branch or dirty working tree into small reviewable PRs after an approved split plan. |
| `/cloud-commands:shell <command>` | Run the rest of the invocation as a literal shell command. |
| `/cloud-commands:loop [interval] <prompt>` | Route recurring work to Devin Automations and until-done work to Devin's built-in `/goal`. |
| `/cloud-commands:create-skill` | Author a Devin `SKILL.md` in the correct project, plugin, or global location. |
| `/cloud-commands:create-rule` | Author a concise Devin rule in the correct project, plugin, or global location. |
| `/cloud-commands:create-hook` | Author a Devin lifecycle hook using the current hooks format. |
| `/cloud-commands:create-subagent` | Author a Devin custom subagent profile, with cloud limitations made explicit. |
| `/cloud-commands:migrate-to-skills` | Convert portable Cursor commands and rules into Devin-native skills or rules. |

## Built-in replacements

Some familiar commands do not need plugin copies in Devin:

- `/goal` is built into current Devin and is the right primitive for work that continues until an objective is complete.
- `/rename` is built into Devin cloud sessions.
- `/loop` was removed from Devin. Use `/goal` for until-done work and Devin Automations for recurring cloud work. `/cloud-commands:loop` is the compatibility router.

## Cursor-only surfaces not ported

These depend on Cursor-owned surfaces rather than portable shell or git behavior: Canvas, Cursor-hosted repositories (`new-repo`, `origin`, `share`), Cursor SDK and Agent SDK scaffolding, Cursor CLI statusline and settings, and Cursor editor settings. They are intentionally absent rather than half-working in Devin Cloud.

## Cloud notes

Plugin skills load in Devin Cloud because this plugin is distributed from the GitHub-backed `dark-factory-pack` meta-plugin. Plugin subagents are currently documented as local-only, so `create-subagent` treats cloud use as unproven instead of promising it.
