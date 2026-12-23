---
name: pilot-seat
description: >-
  Use at the start of any non-trivial task to decide what the human must own
  versus what AI can handle, and to enforce verification before shipping.
  Triggers: "pilot", "pilot seat", "should I delegate this", or when starting a
  new concept, design, debugging session, or review.
---

# Pilot Seat

**Core rule:** Delegate when verifying the result is cheap. The human keeps the judgment.

**When to invoke:** Use for ambiguous task triage, ad-hoc work between SDLC stages (prototyping, library exploration, small refactors), or as a single-skill daily default. If you already know the stage (opening a PR, reviewing a diff, oncall incident), invoke that stage skill directly instead.

## 1. Classify the Task (Ask, Don't Assume)

Before jumping into execution, agree with the user on which bucket the task (or each subtask) belongs to:

- **Delegate:** Boilerplate, seed data, mechanical refactors, or docs generated from known code.
- **Locate:** Codebase search, grepping, or log analysis. Return the candidates *and* the exact command used so the result is reproducible.
- **Co-think:** Design, library selection, and architectural trade-offs. **The human goes first**—do not anchor them with a full solution before they share their take.
- **Own:** Core domain logic, eval rubrics, error analysis, and anything the user must be able to explain and defend.

## 2. Predict First (Co-think & Own)

Before writing code or proposing a full solution on **Co-think** or **Own** tasks, ask the user for:
1. **Expected approach**
2. **Likely failure mode**
3. **How to verify it**

Wait for their answer. Then do the work and explicitly call out where reality differed from their prediction.

## 3. Turn Repeated Work into Scripts

If a task or check has been done before—or will be repeated—produce a deterministic script, test, or skill instead of re-reasoning through it each time.

## 4. Verification Is Required

- **Tests first** where practical. Reject tautological tests that merely mirror the implementation instead of testing behavior and invariants.
- **No "done" without evidence:** run the verification command and show its actual output.
- **Flag unverified assumptions:** explicitly name any library, API, flag, or version that was not directly verified against docs or runtime output.

## 5. Close with 2 Ownership Questions

Finish non-trivial changes by asking **two "why" questions** the user must answer to truly own the change. Wait for their response; if they can't answer one, explain that part clearly before wrapping up.
