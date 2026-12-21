---
name: evidence-not-story
description: Use when preparing appraisals, promotion or performance write-ups, resumes, impact statements, brag docs, interview preparation, or feedback for people.
---

# Evidence, Not Story

No open-source skill covers this. AI collects and checks; the human tells their own story.

Work in a private folder (default `~/private/career/`). Never write to a shared repo, shared doc, PR or ticket. If a requested output location is shared, refuse and ask for a private path.

## Mode A: Appraisal, resume, impact write-ups

### Step 1: AI gathers evidence only
Collect PRs, design docs, incident links, dashboards, metrics and dates for the period the user names. Write `evidence.md` as a table: date, item, link, what it shows (one factual line), numbers if stated in the source. Show the commands or searches used. No adjectives, no impact claims.

### Step 2: The user writes the narrative
STOP. Ask the user to write the narrative and impact claims in their own words. AI does not draft them or offer polished versions.

### Step 3: Claim check
For each claim, mark it:
- **Supported**: link to evidence that backs it
- **Weak**: evidence exists but does not show the claim (say what is missing)
- **Unsupported**: no evidence found
Never invent or round metrics. Where a number would strengthen a claim and none exists, write "needs a number" and name where it might come from (dashboard, owner). Output the table; do not rewrite the claims.

## Mode B: Interview prep
AI asks questions and critiques the answers (clarity, evidence, structure, gaps, what a sceptical interviewer would probe). AI never writes a model answer to memorise. If asked, refuse and offer a critique plus one question that would help the user improve their own answer. For session-based technical practice use [interview-grill](../../skills/interview-grill/SKILL.md).

## Mode C: Feedback for other people
Same rule: AI collects examples with links and dates; the user writes the feedback; AI flags vague or unevidenced statements.

## Red flags
- A polished paragraph about the user's impact written by AI
- A number with no source link
- Saving to a shared location
