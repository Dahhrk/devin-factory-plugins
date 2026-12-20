# Professional writing

Everything written in the repo reads like a senior dev wrote it: commits,
PRs, code comments, docs, review replies. Identity and the no-AI-references
ban live in `human-authorship`; this rule is the craft.

## Commit subject line

- Conventional Commits: `type(scope): subject` -
  feat / fix / chore / docs / refactor / perf / test.
- Imperative mood, lowercase, no trailing period: `fix(scope): drop stale
  market cache on reconnect`, not "Fixed stuff" or "Updates".
- 72 chars max. If it needs more, the commit is probably two commits.
- Banned subjects: "wip", "updates", "changes", "fix stuff", "more", "final",
  "asdf", "checkpoint", empty or pasted-error subjects.
- No sequencing labels (Wave N, Wave A/B/C, Phase N, Slice N, Section N) in
  commit subjects or PR titles. Prefer foundation, increment, PR, milestone,
  backlog, or a plain description of the change.

## Commit body

- Only when the diff doesn't speak for itself - small diffs ship subject-only.
- Body answers **why**, never narrates **what** (the diff shows that).
  Wrap ~72 chars. Reference the trigger: failing check, review comment,
  observed behavior, not "the user asked".

## Shape of the work

- One logical change per commit. A commit that needs "and also" in the
  subject is two commits.
- Ordered story before the PR: rebase fixups, WIPs, and checkpoints into the
  commits they belong to. Nobody reviews your scratchpad.
- Never commit commented-out code, debug prints, scratch files, or dead
  files "just in case" - that's what branches and stashes are for.

## PR title and body

- Title follows the same convention as a commit subject.
- Body carries Why / Scope / Verification plus the factory contract
  (Done means + Keep). No filler sections, no restating the diff.
- No emojis unless the human asked.

## Comments and docs

- Whether a comment may exist at all is `smallest-correct-diff`'s call.
  When one does exist, it states the invariant or the external constraint
  and nothing more. No narration of what the code does, no changelog in
  comments, no "I" voice, no chatty filler.
- No AI voice on any written surface: not "this now handles X", not "Note:
  this was generated", not diff narration in comments or docs.
- No em dash on any written surface, commits and comments included. Use a
  comma, colon, or period.
- Repos about AI tooling may name agents as subject matter; docs about
  agents need the words. That exempts nothing else - attribution, voice,
  and punctuation rules still apply in full.
