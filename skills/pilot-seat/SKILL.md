---
name: pilot-seat
description: >-
  Use when starting an ambiguous, high-stakes, or unfamiliar task where human
  versus AI ownership is unclear and no dedicated SDLC stage skill applies.
  Triggers: "pilot", "pilot seat", "should I delegate this".
---

# Pilot Seat

**Core rule:** Delegate when verifying the result is cheap. The human keeps the judgment.

**When to invoke:** Use for ambiguous task triage, ad-hoc work between SDLC stages (prototyping, library exploration, small refactors), or as a single-skill daily default. If you already know the stage (opening a PR, reviewing a diff, oncall incident), invoke that stage skill directly instead.

## 1. Classify the Task (Ask, Don't Assume)

Before executing, agree with the user on the bucket for the task (or each subtask). If the user already named the bucket, don't re-ask—confirm in one line and proceed:

- **Delegate:** Boilerplate, seed data, mechanical refactors, or docs from known code. If the same task recurs, turn it into a deterministic script or test instead of re-prompting (or use `script-it-twice`).
- **Locate:** Codebase search, grepping, or log analysis. Return the candidates *and* the exact command used so the result is reproducible.
- **Co-think:** Design, library selection, and trade-offs. **The human goes first**—do not anchor them with a full solution before they share their take.
- **Own:** Core domain logic, eval rubrics, error analysis, and anything the user must be able to explain and defend. The human writes or specifies the logic; AI acts as reviewer and critic—surfacing edge cases, invariants, and counter-examples rather than silently authoring core logic.

## 2. Predict First (Co-think & Own)

Before writing code or proposing a full solution on **Co-think** or **Own** tasks, ask the user for:
1. **Expected approach**
2. **Likely failure mode**
3. **How to verify it**

**No redundant ceremony:** If the user already stated these in prose, auto-summarize their words and ask only for missing pieces. Wait for their answer, then do the work and explicitly call out where reality differed from their prediction. (If the user explicitly overrides to skip predictions, note the skip—never skip Step 3.)

## 3. Verification Is Required (Non-Negotiable)

- **Tests first** where practical. Reject tautological tests that merely mirror the implementation instead of testing behavior and invariants.
- **No "done" without evidence:** run the verification command and show its actual output.
- **Flag unverified assumptions:** explicitly name any library, API, flag, or version not directly verified against docs or runtime output.

## 4. Close with 2 Ownership Questions

Finish non-trivial `Co-think` and `Own` changes by asking **two "why" questions** the user must answer to truly own the change. Wait for their response; if they can't answer one, explain that part clearly before wrapping up.
