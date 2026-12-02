---
name: split-to-prs
description: Split current work into small reviewable PRs with a recoverable snapshot and explicit approval before any branch or PR mutation
argument-hint: "[branch, PR, or description of the work]"
---

# Split to PRs

Turn one pile of work into several narrow, reviewable PRs.

## Hard rules

- Do not create branches, commit, push, or open PRs until the user approves the split plan.
- Never discard user work. No destructive git commands, branch deletion, force-push, or history rewrite without explicit approval for that exact action.
- Save a recoverable snapshot before moving work.
- For slice commits, stage named files or hunks only. Do not use `git add .` or `git add -A`; the isolated temporary-index backup snapshot is the only exception.
- Keep tightly coupled changes together. Split at real ownership or concern boundaries, not by file count.

## Inspect

1. Compare the current state with the default branch, including committed and uncommitted work.
2. Read ownership signals such as `CODEOWNERS` or nested ownership files.
3. Use the conversation and diff to recover intent. Do not split purely by directory if behavior crosses directories.

## Propose

Present the smallest coherent set of PRs. For each slice name:

- title
- files or behavior included
- whether it is independent or stacked
- what proves it works

Prefer independent PRs from the default branch. Stack only when a dependency is real. Ask for approval and wait.

## Execute only after approval

If uncommitted work exists, create a recoverable backup ref without changing the working tree or real index. Use a temporary index so untracked files and deletions are included; `git stash create` alone omits untracked files:

```bash
BACKUP_REF="refs/backup/pre-split-$(date +%s)"
INDEX_FILE=$(mktemp)
(
  export GIT_INDEX_FILE="$INDEX_FILE"
  git read-tree HEAD
  git add -A
  TREE=$(git write-tree)
  COMMIT=$(git commit-tree "$TREE" -p HEAD -m "pre-split snapshot")
  git update-ref "$BACKUP_REF" "$COMMIT"
)
rm -f "$INDEX_FILE"
```

If there is no uncommitted work, record `HEAD` as the backup point instead.

For each approved slice:

1. Create the branch from the approved base.
2. Stage only the planned files or hunks.
3. Commit with a focused professional message.
4. Run the smallest relevant proof.
5. Push and open a draft PR unless the user asked for ready PRs and factory rules allow that lane.

## Report

Report PR titles and URLs, the backup ref, and anything intentionally left behind. Do not delete the backup ref or original branch unless the user explicitly asks.
