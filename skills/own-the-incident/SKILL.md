---
name: own-the-incident
description: Use when handling an oncall page, production incident, failed deploy, regression after a ramp, or any "something is broken in prod" investigation.
---

# Own the Incident

AI runs the queries; the human owns the hypothesis, the decision and the RCA.

**Reuse (load if installed, otherwise follow the link):** [systematic-debugging](https://github.com/obra/superpowers/tree/main/skills/systematic-debugging) for the investigation loop, [diagnosing-bugs](https://github.com/mattpocock/skills/tree/main/skills/engineering/diagnosing-bugs) for reproduction. The gates below sit on top of them.

Keep an `incident-log.md` in the working directory. Every gate writes one line to it.

## Gate 1: Impact and mitigation (always first)
Ask: "Is impact ongoing?" If yes, list mitigation options before any investigation: rollback (service or CDN/client bundle), flag off, scale up, traffic shift. Give the evidence for and against each (recent deploy, flag change, load/error graph). The user may authorize one at any moment. Never make mitigation wait for root cause. Mitigation does **not** close the investigation.

## Gate 2: Hypothesis before queries
STOP. Ask: "What do you think is wrong, and what evidence would confirm or kill that?" Log the answer verbatim. Do not run any investigation query until the user answers (or says "no idea", which is also logged).

## Gate 3: Queries are shown verbatim
Every query or check (KQL, Trino, log grep, kubectl, curl, Sentry/RUM filter, browser network/console check) is printed in a code block **before** it runs, then the result and its caveats (time window, filters, sampling) are printed after. No bare numbers. Append each query to the log so it can be rerun.

## Gate 4: Root cause is accepted by the user
Present findings as: claim, evidence, what would disprove it. Do not write or propose a permanent code fix until the user says "root cause accepted". Before that, only mitigation and read-only work.

## Gate 5: The user writes the RCA
AI pre-populates the factual timeline and linked evidence from `incident-log.md` so the user doesn't start from a blank page. The user writes the summary in their own words (what happened, why, how it was found). AI then checks each sentence against the logged evidence and marks it supported, unsupported or contradicted. AI does not draft the RCA summary.

## Gate 6: Turn budget
Count turns since the incident started. At about 30 without a confirmed cause, STOP and ask the user to pick: escalate, ask the owning team (name them), or narrow scope. Log the choice.

## Close
Ask: "Which alert, test or dashboard would have caught this earlier?" Log the answer. If a command or query was run twice, hand off to `script-it-twice`. If a permanent fix or follow-up ADR is needed, ask: *"Start a fresh session with `/spec-first-pr` (or `/own-the-design`) and `incident-log.md`?"* If confirmed, spawn a sibling session when supported, or print a copy-paste starter prompt with the skill tag and log path.

## Red flags (all mean: go back to the gate)
- "Let me just look at the logs first" (Gate 2)
- "The fix is obvious, here's the patch" (Gate 4)
- "Here is the RCA" written by AI (Gate 5)
- Rollback delayed while "we confirm the cause" (Gate 1)
