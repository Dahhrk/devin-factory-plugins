---
name: create-subagent
description: Create or revise a Devin custom subagent profile with explicit tool and cloud-surface constraints
argument-hint: "<subagent purpose or existing agent path>"
---

# Create subagent

Create one focused custom subagent profile. Custom subagents are experimental, so prefer built-in `subagent_explore` or `subagent_general` unless a distinct system prompt, tool restriction, nesting limit, or pinned model is materially needed.

## Choose scope

- Project flat file: `.devin/agents/<name>.md`
- Project directory file: `.devin/agents/<name>/AGENT.md`
- Plugin flat file: `agents/<name>.md`
- Plugin directory file: `agents/<name>/AGENT.md`
- Global local flat file on Windows: `%APPDATA%\devin\agents\<name>.md`; local only, not cloud
- Global local directory file on Windows: `%APPDATA%\devin\agents\<name>\AGENT.md`; local only, not cloud

Use lowercase hyphenated names. Do not use built-in names such as `subagent_explore` or `subagent_general`.

## Write the profile

```yaml
---
name: reviewer
description: Reviews code changes for correctness and style
model: swe-2-max
allowed-tools:
  - read
  - grep
  - glob
---
```

The body is the subagent system prompt. State its job, boundaries, required evidence, and report format.

Important semantics:

- On a custom subagent, `allowed-tools` is a real restriction.
- `ask_user_question` is always withheld.
- `model` pins the model when set; otherwise the default subagent router chooses.
- `max-nesting` is required if the subagent must spawn children.
- A skill can run as this subagent with `agent: <profile>`.

## Cloud limitation

Devin documents plugin-contributed subagents as local-only in CLI and Desktop. Do not promise that a plugin subagent is available in Devin Cloud. If cloud availability matters, prove it in a real cloud session before depending on it, or keep the workflow as a plugin skill instead.

## Verify

- Frontmatter parses and `name` matches the file or directory identifier.
- The tool list matches the actual job.
- The report states whether the profile is project, plugin, or global scope and whether cloud availability was proven, unproven, or not applicable.
