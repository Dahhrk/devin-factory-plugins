---
name: migrate-to-skills
description: Convert portable Cursor commands, rules, and skills into Devin-native skills or rules without copying Cursor-only surfaces
argument-hint: "[path or scope to migrate]"
---

# Migrate to skills

Convert portable Cursor workflow surfaces into Devin-native equivalents. Preserve behavior and intent, but do not copy text or mechanics that depend on Cursor-owned tools.

## Inventory

Classify each source item before editing:

1. **Portable workflow** - shell, git, GitHub, tests, PR review, file generation, or repo-local automation.
2. **Already built into Devin** - for example `/goal` and `/rename`.
3. **Different Devin primitive** - recurring in-session loops become Devin Automations or `/goal` depending on whether the work is recurring or until-done.
4. **Cursor-only** - Canvas, Cursor-hosted repos, Cursor SDK or Agent SDK, Cursor settings, statusline, or Cursor subscription tools.

Only portable workflows and primitive mappings migrate. Built-ins get a pointer, not a duplicate. Cursor-only surfaces stay out.

## Map formats

- Cursor slash command body -> `.devin/skills/<name>/SKILL.md` or plugin `skills/<name>/SKILL.md`.
- Cursor `disable-model-invocation: true` -> `triggers: [user]`.
- Cursor always-on rules -> `AGENTS.md` or `.devin/rules/<name>.md` with `trigger: always_on`.
- Cursor model-decision rules -> `.devin/rules/<name>.md` with `trigger: model_decision`.
- Cursor glob rules -> `.devin/rules/<name>.md` with `trigger: glob` and the equivalent glob metadata when the target format requires it.

Remove or rewrite references to tools that do not exist in Devin. Do not leave a command pretending a Cursor subscription, Canvas, or editor API exists.

## Conversion rules

- Keep one skill per directory and match `name` to the directory.
- Keep prompts operational: outcome, inputs, ordered steps, output contract, verification.
- Move durable always-on policy into rules only when it truly belongs there.
- Preserve trust-boundary validation, approval gates, no-destructive-git rules, and secrets handling.
- For cloud use, commit project files or ship a Git-distributed plugin. Local user directories do not reach cloud sessions.

## Verify

For every migrated item report one of: migrated, already built in, mapped to another primitive, or intentionally skipped. Validate YAML frontmatter, plugin manifests, and JSON hook files. The migration is incomplete if any portable item is missing from the report.
