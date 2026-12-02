---
name: create-hook
description: Create or revise a Devin lifecycle hook using the current hooks.json or hooks.v1.json format
argument-hint: "<hook intent or existing hook path>"
---

# Create hook

Create the smallest hook that implements the requested automation. Gather missing requirements only when they change the event, scope, or safety behavior.

## Decide first

1. Scope: project, plugin, or user-local.
2. Event: `PreToolUse`, `PostToolUse`, `PermissionRequest`, `UserPromptSubmit`, `Stop`, `PostCompaction`, `SessionStart`, or `SessionEnd`.
3. Behavior: audit, approve, block, rewrite input, inject context, or run a side effect.
4. Implementation: command hook or prompt hook.
5. Matcher: the narrowest regex needed. Tool events match `tool_name`; non-tool events use an empty matcher.
6. Failure mode: whether a hook error can fail open or whether the protected action must fail closed through an explicit block decision.

## Locations

- Project: `.devin/hooks.v1.json`; the hooks object is the whole file.
- Project config: the `hooks` key in `.devin/config.json` or `.devin/config.local.json`.
- Plugin: `hooks.json` at the plugin root.
- User-local config is not available as a cloud distribution path.

For cloud sessions, prefer project hooks or plugin hooks. Cloud sessions do not fire `SessionEnd`. Plugin hooks are currently best effort and fail open, so do not make them the only enforcement for a critical control.

## Shape

A command hook receives JSON on stdin and may print JSON on stdout:

```json
{
  "PreToolUse": [
    {
      "matcher": "^exec$",
      "hooks": [
        {
          "type": "command",
          "command": "./scripts/check-command.sh",
          "timeout": 10
        }
      ]
    }
  ]
}
```

Useful output:

```json
{
  "decision": "block",
  "reason": "Explain why the action was blocked"
}
```

or injected context:

```json
{
  "hookSpecificOutput": {
    "hookEventName": "UserPromptSubmit",
    "additionalContext": "Context for the agent"
  }
}
```

For `PreToolUse`, `hookSpecificOutput.updatedInput` can rewrite selected tool arguments.

## Implementation rules

- Use scripts for deterministic policy. Use prompt hooks only when judgment is required.
- Verify every executable dependency exists in the target environment.
- Treat hook input as untrusted JSON.
- Exit `0` for success and `2` for a block. Other nonzero exits are errors.
- Do not write secrets or sensitive payloads to hook logs.

## Verify

Run the hook script with a representative stdin payload, validate the JSON file, then report how to confirm it in a new session with `/hooks`.
