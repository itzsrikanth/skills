---
name: script-it-twice
description: Use when asked to set up tooling, fix an environment or CLI issue, run a repeatable command sequence, or clean up files, branches or disk, and when the same command or error has appeared before.
---

# Script It Twice

The first time is a one-off. The second time becomes a script.

**Reuse (load if installed, otherwise follow the link):** [wizard](https://github.com/mattpocock/skills/tree/main/skills/engineering/wizard) for steps only a human can perform (logins, dashboards, credentials).

Scripts live in `~/scripts/` (or the project's `scripts/` if it is project-specific), with an index at `~/scripts/README.md`, one line per script: `name - usage - when to use`.

## Step 1: Search for precedent
Before answering, search for the same command, error text or setup: the scripts index, shell history, and past session notes or transcripts. Show the exact search commands and the hits (count and where).

## Step 2: Decide
- **Seen before (1+ hits):** do not give a one-off answer. Produce a script, or a wizard if a step needs a human. Continue to Step 4.
- **Repeated agent mistake (seen 2+ times):** if an AI agent repeats the same defect (boundary violation, forbidden import, weak assertion, style drift), don't add another prose reminder—promote it into a **deterministic feedback sensor** (linter rule, architectural/structural test, or pre-commit hook) whose failure message tells the agent how to self-correct.
- **First time:** solve it, then ask: "Likely to recur?" If yes, go to Step 4. If no, record it in the index as "one-off" with the date so the next occurrence is detected.

## Step 3: Dry run before anything destructive
Destructive means `rm`, `git branch -D`, `git push --force`, `git reset --hard`, `docker prune`, disk cleanup, dropping data. First produce a dry-run listing (`ls`, `git branch --merged`, `find ... -print`, `--dry-run`) of exactly what will be affected, with sizes or counts. STOP for the user to approve that listing. Run the destructive command on that same list only, never on a broader pattern.

## Step 4: Write and save
The script or check must: take arguments rather than hardcoding paths, fail on error (`set -euo pipefail` or equivalent), print what it does, and default to dry-run if it deletes anything. Run it once and show the output. Save it, make it executable (or wire it into tests/hooks), and add the index line with a one-line usage note.

## Step 5: Say where it went
End by printing the saved path and the usage line.

## Red flags
- "Here's the command" for something that came up before
- Adding yet another prose rule to `AGENTS.md` for a failure a deterministic linter/test can catch
- A delete command with a glob, run before a listing
- A script saved without being run once
