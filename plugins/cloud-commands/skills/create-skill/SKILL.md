---
name: create-skill
description: Create or revise a Devin SKILL.md in the correct project, plugin, or global location
argument-hint: "<skill idea or existing SKILL.md path>"
---

# Create skill

Create one focused Devin skill. Gather only missing decisions that change the artifact; otherwise proceed with the smallest correct default.

## Choose scope

- Project skill: `.devin/skills/<skill-name>/SKILL.md`; commit it when a repo or cloud session for that repo needs it.
- Plugin skill: `skills/<skill-name>/SKILL.md` under the plugin root; use this when the skill must install across repos and cloud sessions.
- Global local skill on Windows: `%APPDATA%\devin\skills\<skill-name>\SKILL.md`; local only, not cloud.

The directory name is the identifier. Use lowercase words separated by single hyphens.

## Write the file

Use the smallest useful frontmatter:

```yaml
---
name: example-skill
description: What this skill does and when to use it
argument-hint: "<input>"
---
```

Add `model`, `subagent`, `agent`, `allowed-tools`, `permissions`, or `triggers` only when needed. Remember:

- `allowed-tools` auto-approves tools; it does not restrict them.
- Use `permissions.deny` for inline hard blocks.
- Skill `allowed-tools` and `permissions` apply only inline. A skill running as a subagent uses the subagent profile's tool set.
- Use `triggers: [user]` when the model must not invoke the skill on its own.
- Plugin skills are invoked as `/<plugin>:<skill>`.

The body is an operating procedure. State the exact outcome, inputs, ordered steps, output contract, and verification. Keep durable policy in rules instead of repeating it in every skill.

## Cloud distribution

A local skill directory is not available in Devin Cloud by itself. For cloud use either:

1. commit a project skill into the target repository, or
2. ship it in a plugin installed from a Git-backed source.

## Verify

Before finishing:

- the file is exactly `SKILL.md` in its own skill directory
- frontmatter is valid YAML between `---` markers
- `name` matches the directory
- any containing plugin manifest still parses as JSON
- the invocation name is reported accurately
