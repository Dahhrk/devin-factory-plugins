---
name: shell
description: Run the rest of an explicit shell invocation as a literal shell command
argument-hint: "<command>"
triggers:
  - user
---

# Shell

Use this only because the user explicitly invoked the shell command surface.

1. Treat all text after the invocation as the literal command.
2. Run it exactly as written with the shell tool.
3. Do not rewrite, improve, validate away, or prepend repository inspection.
4. If no command was provided, ask which command to run.

After it finishes, report the exit status and the important stdout or stderr. Do not turn the result into a broader task unless the user asks.
