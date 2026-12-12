---
description: Where am I in the Claude Code learning plan? Next step, percent, open items.
argument-hint: [optional focus, e.g. "housekeeping"]
allowed-tools: Read, Bash(git status:*), Bash(git log:*)
---

Read `PROGRESS.md` (the resume pointer near the top and the Finish-line plan) and the
repo's git state below. Report, extremely concisely:

1. Current percent complete (as written in the tracker; do not re-estimate).
2. The single next working step, with its time estimate.
3. Open items (housekeeping, parked questions), one line each.
4. Whether the repo is clean and in sync with origin.

Do not edit anything. Focus, if given: $ARGUMENTS

Git state:
- Status: !`git status -sb | head -5`
- Recent: !`git log --oneline -3`
