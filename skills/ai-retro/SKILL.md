---
name: ai-retro
description: >-
  Run a periodic retrospective (every few weeks or months) over your past AI
  coding agent sessions. Classifies every session by task category, maps each
  to the right ownership level (Delegate, Locate, Co-think, Own, Learn),
  surfaces comprehension-debt signals and scriptable repetition, runs a brief
  unassisted self-check on the top debts, and renders a self-contained HTML
  report with period-over-period trends. Triggers: "ai retro", "audit my AI
  usage", "audit my copilot usage", "comprehension debt review", or "review my
  past agent sessions".
---

# AI Retro

Turn past AI coding sessions into sharper engineering habits. **This is a mirror, not a scorecard.**

**Core rule:** Every count, ratio, and trend must come from an exact query or script over the full dataset—never estimate or extrapolate from a sample.

---

## 1. Set the Window & Locate Baseline

- Ask the user for the review window (default: **since the last retro**, otherwise the **last 90 days**).
- Check the local retro output folder (e.g., session `files/` or workspace retro directory) for the most recent `ai-retro-*.json` so you can compute period-over-period trends in Step 9.

---

## 2. Extract Session Data to Disk

Pull all sessions in the window from the agent's local session store and **save the raw dataset to a JSON file** instead of holding it in conversation context.

- **If `session_store_sql` (`source: local`) is available (e.g., GitHub Copilot):**
  ```sql
  SELECT s.id, s.repository, substr(s.created_at, 1, 10) AS d, s.summary,
    (SELECT user_message FROM turns t WHERE t.session_id = s.id AND t.turn_index = 0) AS first_prompt,
    (SELECT count(*) FROM turns t WHERE t.session_id = s.id) AS n
  FROM sessions s
  WHERE substr(s.created_at, 1, 10) >= '<start_date>'
  ```
- **For other agents (Claude Code, Antigravity, Cursor):** Run a local Python script over the agent's SQLite DB or JSONL transcript directory to emit the same schema (`id`, `repository`, `d`, `summary`, `first_prompt`, `n`).

Keep only sessions with `n >= 1`. For any session with `n > 50`, also extract its checkpoint titles (or major phase headings) so you can detect loops later.

---

## 3. Filter Out Automation Noise

Exclude non-human harness, health-check, or eval runs:
- Any identical `first_prompt` repeated **5+ times** across sessions with **≤ 2 turns** (e.g., `"Reply ok"`, automated probes).
- Record and report the exact count of excluded sessions.

---

## 4. Classify 100% of Real Sessions

Every remaining session must land in exactly one bucket (`unassigned` must be **0**):

1. **Automated first pass:** Run an ordered keyword-rule script over `first_prompt` + `summary` into these groups:
   `oncall`, `implement`, `review`, `design`, `data`, `reading`, `tooling`, `agents`, `career`, `learning`, `personal`.
   *(Write regex/classification logic in a script file rather than inline shell regexes, which can trigger security hooks.)*
2. **Audit every group:** Scan each bucket line by line and move misfires to the right group.
3. **Resolve remaining sessions manually:** For vague openers (`"continue…"`, `"fix this"`), inspect turns 1–2 or checkpoint titles before placing them.
4. **Log classification accounting:** Track exact counts for `rule_hits`, `manual_moves`, and `unassigned` (`0`).

---

## 5. Map Task Groups to Ownership

Compare how you actually used AI against who *should* hold judgment (aligned with `pilot-seat`):

| Owner | Responsibility Boundary | Typical Task Groups |
| :--- | :--- | :--- |
| **Delegate** | AI executes; cheap to verify | `reading`, `tooling`, boilerplate |
| **Locate** | AI searches & gathers; you synthesize | `data` lookups, log/codebase search |
| **Co-think** | You state your take first; AI challenges | `design`, `review`, `agents` |
| **Own** | You must be able to explain and defend it | `implement`, `oncall` / incidents, RCA |
| **Learn** | AI acts as tutor or interviewer | `learning` |

---

## 6. Surface Comprehension Debt & Repetition

Every finding must cite **exact session IDs and concrete evidence**:

- **Marathon sessions:** `Own` or `Co-think` sessions exceeding **50 turns**.
- **Thrashing loops:** The same checkpoint theme or error loop recurring **5+ times** inside one session.
- **Blind hand-offs:** `"Implement and ship/publish…"` kickoffs on `Own` work with no user-authored spec, acceptance criteria, or test list.
- **Outsourced RCAs:** Incident or debugging sessions where the final root-cause explanation was written solely by the AI.
- **Scriptable repetition:** The same ticket, doc, query, or command workflow showing up across **3+ sessions**—prime candidates for a script or reusable skill.
- **Rubber-stamped reviews:** Code or design reviews where the AI gave feedback but the user never stated a verdict or position.

---

## 7. Highlight High-Signal Habits

Balance the mirror by quoting real prompts from the window where you stayed in the pilot seat—for example:
- Predicting the approach or failure mode before asking AI to act.
- Asking the AI to grill or challenge your reasoning.
- Constraining AI strictly to scaffolding or mechanical edits.
- Requiring root cause before allowing a fix.

---

## 8. Run the Pay-Down Plan

1. **Top 3 Comprehension Debts:** For each of the 3 highest-risk debts, write **2 sharp self-check questions** and ask the user to answer them **without AI assistance** (using the agent's interactive prompt/question tool or direct chat).
   - Strong answer → mark as understood.
   - Weak or hazy answer → assign a concrete revisit action: **re-read**, **rebuild**, or **ask the owner**.
2. **Three Concrete Next Actions:**
   - **Start:** 1 habit to adopt next cycle.
   - **Stop:** 1 debt-creating pattern to cut.
   - **Script:** 1 repeated workflow to automate into a script or skill.

---

## 9. Compute Period-over-Period Trends

If a prior `ai-retro-*.json` exists, report the delta for:
- Share of `Own` work handed off without a spec/test list.
- Count of `Own`/`Co-think` sessions over 50 turns.
- Count of repeated tasks flagged to script.

If this is the first retro, mark trend fields as `first retro`.

---

## 10. Render & Archive the Report

1. Populate [`template.html`](./template.html) (in this skill's directory) with the exact computed metrics, tables, findings, habits, pay-down results, and method footer.
2. Save both outputs to the session/workspace output folder:
   - `ai-retro-YYYY-MM-DD.html` (human-readable report)
   - `ai-retro-YYYY-MM-DD.json` (raw structured summary for the next retro's trend comparison)
3. Present or publish the report to the user (e.g., via `publish_chat_update` or a direct file link).

---

## Guardrails

- **Privacy boundary:** `personal`, `career`, and financial sessions appear **only as aggregate counts**—never quote prompts, summaries, or details from them.
- **No peer comparisons:** Never benchmark against or judge teammates/peers.
- **Transparent methodology:** Always state exact session counts, classification breakdown, and any confidence caveats in the report footer.
