# Audit report structure

Use this as the outline for the Phase 6 Artifact (Markdown or HTML — pick per `artifact-design`
guidance). Fill every section; omit a section only if it's genuinely empty (e.g. no structural findings
in a quick smoke pass) and say so rather than deleting the heading silently.

---

## 1. Executive summary
- One paragraph: what was tested, how (depth/scope), and the headline result.
- Counts by severity: Blockers / Critical / High / Medium / Low.
- The single most important thing to fix first, in one sentence.

## 2. Scope
- Project name/path, stack detected (frontend/backend/services), commit or branch tested.
- What was launched and how (ports, services).
- What was explicitly *not* covered (e.g. "payment flow skipped — no test API key available") — be
  honest about gaps rather than implying full coverage.

## 3. Findings table
Sorted by severity, most severe first.

| # | Severity | Area | Summary |
|---|----------|------|---------|
| 1 | Critical | Trial search form | Submitting empty query returns unhandled 500, blank page |
| ... | | | |

Severity definitions:
- **Blocker** — couldn't test at all (app won't start, missing prerequisite).
- **Critical** — crashes, data loss, security-relevant issue (e.g. injection reflected unescaped),
  core flow completely broken.
- **High** — a real feature doesn't work as intended, but app doesn't crash; clear user-facing impact.
- **Medium** — degraded experience (bad error message, layout break, slow but working) — annoying but
  workable.
- **Low** — cosmetic, edge-case-only, or structural/code-quality observation with no direct live impact
  yet.

## 4. Detailed findings
One subsection per finding, in the same order as the table:

### [#] Severity — short title
- **Where**: page/route or API endpoint
- **Steps to reproduce**: numbered, exact
- **Expected**: what should happen
- **Actual**: what happened
- **Evidence**: one representative excerpt or screenshot reference — enough to prove the bug, not a full
  log dump. If you reproduced it more than once, cite the count ("reproduced 2/2") rather than pasting
  every attempt.
- **Suggested fix**: concrete, scoped — not "refactor this area", but what would actually resolve it

## 5. Recommendations
- Prioritized list of what to fix first and why (usually: Blockers → Critical → High, grouped by
  effort where a cheap fix clears multiple findings).
- Any structural/process suggestion that would prevent this class of bug going forward (e.g. "no
  loading state pattern is used consistently — worth a shared component"), only if it's grounded in
  what was actually observed, not generic advice.

## 6. Status (updated during Phase 7 iteration)
Track fix/re-test outcomes here across iteration cycles so the report stays a living record instead of
a one-shot snapshot:

| # | Status | Notes |
|---|--------|-------|
| 1 | Fixed & verified | Re-tested 2026-08-19, empty query now shows validation message |
| 2 | Still open | Not selected for this round |
