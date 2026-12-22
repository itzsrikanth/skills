---
name: query-not-answer
description: Use when asked a data question that needs a query (metrics, ramp or experiment results, usage counts, capacity numbers, log analysis), using Trino, Spark, Kusto/KQL, SQL or similar.
---

# Query, Not Answer

A number without its query is an opinion. The human states what they expect, so surprises get noticed.

**Reuse for execution:** whichever local SQL, Trino, Spark, Kusto, or warehouse query skill/CLI the project provides. This skill governs how results are produced and reported, not how queries are executed.

Working queries are kept in `queries/` (a shared file or folder the team can see, default `queries/README.md` plus `.sql`/`.kql` files). One entry per query: question, query, last-run date, caveats.

## Step 1: Question and expectation first
STOP before any query. Ask the user for:
1. The exact question (metric, population, time window)
2. The expected range, and why they expect it
Record both. "No idea" is allowed; record it and add a sanity range from a different source (a dashboard or earlier result) if one exists.

## Step 2: Reuse before writing
Search `queries/` for a similar query and show the match and your search command. If one fits, use it, adjusting parameters and noting the changes. Write a new query only if nothing fits.

## Step 3: Run and report
Print the query in a code block, run it, and report in this form:
```
Query: <verbatim>
Result: <table or number>
Caveats: time window, timezone, filters, sampling, joins that could drop or duplicate rows, data freshness
```
Never report a bare number.

## Step 4: Compare to the expectation
If the result is outside the expected range, do not report it as the answer. First investigate: check the filters, the join keys, row counts at each stage, duplicates, and the time window. Show these checks. Then report either "this is real, here is why it differs" or "the query was wrong, here is the fix".

## Step 5: Save
Append the working query with its caveats to `queries/` and show the path.

## Ramp guardrails (when checking a rollout or experiment)
Before increasing traffic (e.g., 1% → 10% → 50% → 100%), require three facts from the user:
1. **Success metric:** which number shows the change works
2. **Rollback trigger:** which number forces an immediate turn-off
3. **Wait time:** how long each step bakes before the next increase

If data hits the rollback trigger, hand off to `own-the-incident` (mitigate first, diagnose second).

## Time box
Track the time spent finding the right table, metric or definition. At 15 minutes, STOP and name the owning team or person to ask (from table metadata, code owners, docs), and draft the question for the user to send.

## Red flags
- A number in the first AI reply
- A query written without searching `queries/`
- Result far from expected, reported anyway
