---
name: agent-builder-pilot
description: Use when building or changing an LLM agent, prompt, skill, tool-calling flow or grader, including requests to "improve the prompt" or "make the agent better".
---

# Agent Builder Pilot

Evals decide what "better" means, and the human defines them. AI builds only against failures the human has seen.

**Reuse (load if installed, otherwise follow the link):** [writing-skills](https://github.com/obra/superpowers/tree/main/skills/writing-skills) for skill authoring, [skill-creator](https://github.com/anthropics/skills/tree/main/skills/skill-creator) for packaging and iteration.

Keep state in `evals/` in the repo: `rubric.md`, `golden.jsonl`, `traces/`, `failures.md`, `changes.md`.

## Gate 1: Rubric and golden cases come first
STOP before writing any prompt, tool or code. The user writes:
- `rubric.md`: what a good output is, in their words, with pass/fail criteria
- `golden.jsonl`: 5 to 10 cases (input, expected behaviour, why it matters), including at least 2 hard ones
AI may ask questions and point out ambiguity or missing coverage; it does not write the rubric or the cases. If the user has nothing, offer a 10-minute template to fill in, not a filled one.

## Gate 2: Traces before graders
Run the system on the golden cases and on real inputs until there are 20+ raw traces in `traces/`. The user reads them and labels each: pass, or a failure with a free-text note. Do not build automated graders or LLM judges until this is done. Then AI proposes failure categories from the user's notes; the user confirms them in `failures.md`.

## Gate 3: Every change maps to a failing case
Before any prompt or code edit, name the failing case id and category it targets. Append to `changes.md`: case id, category, edit, expected score change. If no failing case exists, refuse the edit and ask for one.

## Gate 4: Break it on purpose
Once a baseline score exists, pick one component (a prompt section, a tool, a retrieval step). Ask the user to predict how each category's score will change when it is removed. Record the prediction, remove it, rerun, and show predicted vs actual. Restore the component. Ask the user to explain every miss.

## Gate 5: Report
Show scores per category before and after, the exact eval command, and its output. Name any model, version or tool not verified. Anything else is "not done".

## Red flags
- A prompt that was tweaked "to be safer" with no failing case
- Graders written before the user has labelled traces
- Aggregate score without per-category numbers
