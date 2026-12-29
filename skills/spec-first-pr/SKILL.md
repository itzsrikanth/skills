---
name: spec-first-pr
description: Use when asked to implement a feature or fix and open a PR, especially phrased as "implement and publish", "build this and raise a PR", or "just do it".
---

# Spec-First PR

AI writes code that is cheap to verify; the human owns the spec, the tests' meaning and the "why".

**Reuse (load if installed, otherwise follow the link):** [test-driven-development](https://github.com/obra/superpowers/tree/main/skills/test-driven-development), [tdd](https://github.com/mattpocock/skills/tree/main/skills/engineering/tdd), [verification-before-completion](https://github.com/obra/superpowers/tree/main/skills/verification-before-completion). The gates below sit on top of them.

## Gate 1: User-written spec (refuse without it)
If the request has no spec, pre-fill `Context / Target seam` from any handoff artifact or ADR if present (so the user doesn't re-type known facts), reply with this, and stop:
```
Context / Target seam: <pre-filled from ADR/handoff if available>
Goal (rough bullets are fine):
Non-goals:
Acceptance criteria (observable, testable):
Explanation depth (optional — minimal / concise [default] / deep):
```
Do not infer the goal or acceptance criteria from a ticket and carry on. If the user already explained them in prose in the thread, auto-populate the block strictly from their words, mark any missing field `[still needed]`, and ask them to confirm—never make them re-type answers they already gave. "Implement and publish" never skips this gate.

## Gate 2: Predict the diff & cap blast radius
Ask: "Which files will change?" Record the list. If the predicted change crosses ~5–7 files or ~400 lines across unrelated layers, STOP and split it into stackable, independently testable vertical slices before writing tests. After implementation, show predicted vs actual (extra files, missing files) and ask the user to explain every surprise.

## Gate 3: Tests first, then stop
Write failing tests from the acceptance criteria only (for bug fixes, prove the test fails on the unpatched code). Run them and show the failure output. STOP and wait for the user to approve the tests. Reject tests that restate the implementation (mirror branches, assert on mocks that return what the code asked for, or check only presence/non-null). **Never delete, skip (`skip`/`xfail`), or weaken an existing test** to make code pass without explicit user approval.

## Gate 4: Implement, verify, and disclose deviations
Implement the minimum to pass. Run the full relevant test command and paste its output. No "done" without it.
- **Prove tests verify, not just execute:** run scoped mutation testing on changed files if configured; otherwise run **1 live fault-injection spot-check** on core logic (temporarily invert one new branch/boundary, confirm a test fails, restore). Coverage alone is not verification.
- **Deviation disclosure (mandatory):** before Gate 5, list anything skipped or left partial, done differently from the spec, changed/added unrequested, or decided on an open point (or state `Deviations: none`), plus any unverified library, API, or version.
- **Walkthrough** at the Gate 1 depth (default `concise`) before Gate 5:
  - **`minimal`:** diff summary + test output only.
  - **`concise` (default):** 1-screen walkthrough of key functions/data flow (`file:line`), non-obvious branches, and trade-offs.
  - **`deep`:** step-by-step trace of each changed file (`file:line`), edge-case handling, and why each non-trivial block is written that way.

## Gate 5: Three "why" questions before the PR
Show the diff summary, then ask three "why" questions about it (design choices, a rejected alternative, a failure mode). Ask one at a time. Raise the PR only if the user answers well. If an answer is weak, explain that part and re-ask a variant. Do not open the PR on "skip" without logging "skipped by user" in the PR body.

## Gate 6: PR description & fresh-eyes handoff
Draft the full PR description:
- **Why:** synthesize strictly from the user's own Gate 1 goal and Gate 5 "why" answers (no invented rationale; if Gate 5 was skipped, leave **Why** blank for the user to write).
- **What & Invariants:** changes, tests, how to verify, and key assumptions/constraints future humans and agents must keep.
Show the draft and ask the user to approve or tweak before opening the PR—never make them re-type reasoning they already gave in Gate 5. After opening the PR, ask: *"Start a fresh session with `/verdict-first-review` on this PR (zero author bias)?"* If confirmed, spawn a sibling session when supported, or print a copy-paste starter prompt with `/verdict-first-review` and the PR link/branch.

## Red flags
- Writing code before Gate 1 and 3 are passed, or weakening/skipping existing tests without approval
- Shipping a 15-file PR instead of splitting into vertical slices
- Trusting line coverage without verifying tests kill a fault, or omitting the Gate 4 deviation disclosure
- PR body with an AI-invented "Why" (not grounded in Gate 1 / Gate 5 user answers) or unapproved by the user
