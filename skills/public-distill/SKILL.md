---
name: public-distill
description: >-
  Isolate proprietary learnings, problems, or architectural decisions from
  office work into a sanitized, generic engineering problem, expand it with
  Staff-level depth (why it matters, alternatives considered, solution
  architecture, trade-offs), and adapt it for public platforms (LinkedIn,
  technical blog, X thread, or conference CFP). Use when the user asks to
  "public distill", "sanitize this for public", "turn my work learning into a
  post", "write publicly about what I learned at work", or "extract a generic
  pattern from office work".
---

# Public Distill

Turn raw, confidential day-job learnings into high-signal, Staff-level public engineering content—**without leaking a single proprietary detail**.

## Core Rules

1. **Confidentiality first, content second.** Never carry company names, internal tools, schemas, exact business metrics, unreleased features, or identifiable incidents into the public draft.
2. **Isolate before expanding.** Distill the raw input into a clean, generic engineering problem first—and confirm the framing—before writing the full breakdown or social posts.
3. **Staff-level substance over engagement bait.** Lead with real constraints, trade-offs, failure modes, and measurable verification. Skip generic AI filler, humble-brags, and shallow listicles.
4. **Never invent fake war stories.** If the raw notes are missing real constraints, alternatives, or verification signals, ask 2–3 sharp clarifying questions rather than fabricating details.

---

## Phase 1: Intake & Sanitization Audit

When the user shares raw office notes, a debugging story, an architecture decision, or a technical takeaway, run a **De-Identification Sweep** before drafting anything public:

| Proprietary Signal | How to Sanitize |
| :--- | :--- |
| Company, org, team, or product names | Replace with a generic archetype (e.g., *"a multi-tenant SaaS platform"*, *"an enterprise RAG pipeline"*) |
| Internal tools, services, flags, repos, RPCs, schemas | Swap to standard industry equivalents or abstract interfaces |
| Exact business metrics, revenue, user counts, SLAs | Convert to relative deltas or order-of-magnitude ranges (e.g., *"~40% lower p95 latency"*, *"10x token volume"*) |
| Customer names, incident dates, colleague identities | Remove completely |
| Unreleased features, roadmap bets, internal politics | Omit completely—keep only the durable technical pattern |

### Reverse-Engineering Check
Ask: *"Could a coworker or competitor identify the exact internal product, unreleased feature, or incident from the combination of constraints?"*
- If **yes**, swap the surface domain to an analogous public domain (e.g., e-commerce catalog, developer docs search, support ticket routing) while preserving the exact technical mechanism.

---

## Phase 2: Core Problem Isolation

Present a compact **Generic Problem Card** before writing the full piece:

- **Generic Problem Statement:** 1–2 crisp sentences defining the transferable engineering or AI problem.
- **Domain & Audience:** e.g., Applied AI Systems, LLM Inference, Distributed Systems, Frontend Architecture.
- **Key Constraints:** Latency, cost, correctness/evals, scale, security/ACLs, operational complexity.
- **Sanitization Log:** Bullet list of what was stripped, generalized, or domain-swapped.

Ask the user to confirm the Problem Card and pick their target format(s) from Phase 4. *(If the user already said "just write it" or specified a format up front, show the Problem Card briefly and proceed directly to Phase 3.)*

---

## Phase 3: Staff-Level Engineering Expansion

Build the canonical technical core around five pillars:

1. **Why Solving This Matters**
   - What breaks at scale or in production, who hits this problem, and why the obvious/naive approach fails.
2. **Constraints & Failure Modes**
   - The real-world boundaries that make the problem non-trivial (e.g., tail latency, token cost, stale caches, permission leaks, partial failures).
3. **Alternatives Considered & Trade-offs**
   - Always compare at least **2–3 realistic approaches** in a structured table:

   | Approach | Mechanism | Strengths | Failure Mode / Cost | When It Wins |
   | :--- | :--- | :--- | :--- | :--- |
   | Option A (Naive / Baseline) | ... | ... | ... | ... |
   | Option B (Alternative) | ... | ... | ... | ... |
   | Option C (Chosen Pattern) | ... | ... | ... | ... |

4. **Solution Architecture & Verification**
   - Generic mental model + clean Mermaid or ASCII architecture diagram.
   - The core design invariant or mechanism that resolves the bottleneck.
   - How you verify it works (offline/online evals, p50/p95/p99 latency, cost per 1k requests, error rate).
5. **Honest Limitations & What I'd Revisit**
   - Name 1–2 edge cases, scaling ceilings, or costs this design still carries. Credible Staff writing is honest about trade-offs.

---

## Phase 4: Platform Adaptation

Adapt the canonical core into the format(s) the user requests:

- **LinkedIn Post (~180–300 words):**
  - Concrete 1–2 line hook naming the real failure mode or trade-off (no cringe/clickbait).
  - Short, scannable paragraphs covering: problem → why naive fails → chosen pattern & key trade-off → measurable lesson.
  - Close with one grounded question that invites peer engineers to compare approaches.
- **Technical Blog / Substack / Medium (~900–1,500 words):**
  - 3 strong title options (specific, non-clickbait).
  - Full structured deep-dive: Problem → Constraints → Alternatives Table → Architecture Diagram → Verification & Metrics → Limitations.
- **X / Twitter Thread (6–8 posts):**
  - One crisp idea per post; hook + architecture summary upfront; trade-offs and takeaway at the end.
- **Meetup Lightning Talk / Conference CFP:**
  - Talk title, 150-word abstract, 3 concrete audience takeaways, and a 10–15 min outline.

---

## Phase 5: Pre-Publish Confidentiality Gate

End every final draft with a quick 5-point safety check for the user before publishing:

- [ ] **Zero internal identifiers:** No company, team, project, service, flag, repo, or customer names.
- [ ] **Zero proprietary numbers:** Only relative deltas or synthetic/order-of-magnitude figures.
- [ ] **Zero unreleased context:** No roadmap hints, internal benchmarks, or proprietary schemas.
- [ ] **Reverse-engineering safe:** A peer learns the general pattern; a competitor learns nothing private.
- [ ] **Manager & legal test:** You would be completely comfortable if your manager and legal team read this publicly.
