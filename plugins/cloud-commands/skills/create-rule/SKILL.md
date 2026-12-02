---
name: create-rule
description: Create or revise a concise Devin rule in the correct project, plugin, or global location
argument-hint: "<rule intent or existing rule path>"
---

# Create rule

Create the smallest persistent rule that carries the desired behavior. Prefer a skill when the guidance is workflow-shaped and only sometimes relevant. Rules are always-on or trigger-loaded context, so keep them short.

## Choose scope

- Project always-on contract: `AGENTS.md` at the repo root.
- Project rule files: `.devin/rules/<name>.md` with `trigger` frontmatter.
- Project personal rule: `AGENTS.local.md`, gitignored.
- Plugin rule: `rules/<name>.md` inside the plugin, or plugin-root `AGENTS.md` when truly always-on.
- Global local rule on Windows: `%APPDATA%\devin\AGENTS.md`, or `~/.devin/rules/<name>.md` for one-file-per-rule global rules; both are local only, not cloud.

For cloud sessions, use committed project rules or Git-distributed plugin rules. Local user rules do not exist in the cloud VM.

## Write the rule

Use direct, testable statements. Include the trigger only when needed:

```yaml
---
description: Short activation summary
trigger: model_decision
---
```

Valid trigger values are `always_on`, `manual`, `model_decision`, `agent`, and `glob`. Keep always-on text especially small.

## Verify

- The rule is in the intended scope.
- Frontmatter parses if present.
- The rule does not duplicate a stronger mechanism such as lint, CI, a type, or a hook.
- The report names whether the rule reaches Devin Cloud through the repo, through a plugin, or not at all.
