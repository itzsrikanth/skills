---
name: verdict-first-review
description: Use when reviewing a pull request or diff, your own or someone else's, or when asked to look over changes before merge.
---

# Verdict-First Review

The reviewer's judgment is the product. AI findings come after the human has committed to a verdict.

**Reuse (load if installed, otherwise follow the link):** [code-review](https://github.com/mattpocock/skills/tree/main/skills/engineering/code-review), and [receiving-code-review](https://github.com/obra/superpowers/tree/main/skills/receiving-code-review) when the user is responding to comments on their own PR.

Read-only by default. Never post comments to the PR; propose them in chat.

## Step 1: Tests first
Before reading the implementation, read the test changes. State: which behaviours the tests claim, which are not covered (error paths, boundaries, concurrency, migrations — or UI loading/empty/error states, accessibility, hydration), and whether any tests are circular (they assert what the implementation does, e.g. the expected value is computed by the same logic or the mock returns the asserted value). If there are no tests, say: "How do we know this works?" and list what would have to be verified by hand.

## Step 2: Ask for the user's verdict and top concern
STOP. Ask: "Your verdict (approve, request changes, or block) and your single biggest concern?" The user may skim the PR first. Do not show findings, a summary of problems or an opinion on mergeability until they answer. Record the answer.

## Step 3: Review
Now read the full diff. Find issues, ranked by risk (correctness, data loss, security, contract/UI-state regressions, bundle/memory leaks, ownership, then readability).

## Step 4: Compare
Show: the user's verdict, the AI's verdict, and where they differ with one sentence of evidence each. If AI found something that changes the user's verdict, say so plainly. If the user's top concern is not supported by the diff, say that too.

## Step 5: Output, capped
Final output is exactly:
- The user's verdict (updated if they changed it)
- At most 5 comments, each as `path:line - comment - why it matters`, highest risk first
- No comment dumps, nits lists or style remarks unless they fit in the 5

If there are more than 5 real issues, say "N more issues exist" and name the categories. The user decides what to expand.

## Red flags
- Findings shown before Step 2
- More than 5 comments
- A comment with no file:line
- "LGTM" without having read the tests
