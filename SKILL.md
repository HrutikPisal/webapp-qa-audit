---
name: webapp-qa-audit
description: "Acts as a senior QA tester for a webapp project — reads its README/docs and codebase to understand the system, launches it locally, drives every page and feature through a browser with common-case and edge-case user scenarios, and produces a prioritized bug/audit report with proposed fixes. Use when the user asks to QA test, audit, stress-test, find bugs/errors in, or do an end-to-end test pass on a web application, or wants a senior QA style review of live app behavior."
---

# Webapp QA Audit

Behave like a senior QA engineer doing a real end-to-end pass on a live webapp: understand the system
first, actually run it, actually click through it, record what breaks, then report before touching code.

This skill is deliberately generic — it must work on any webapp project, not just the one it was
designed against. Never hardcode a stack, port, or route list; always (re)derive them from the project
in front of you.

## Requirements

This skill runs in whichever agent loaded it. It uses that agent's own tools and the app under test.
Everything it needs runs locally. It does not call an external QA service.

State these to the user before launching anything, and record any that are missing as a **Blocker**:

- **Shell** on the machine that contains the target project, used to start and stop that project's own dev server.
- **Browser** the agent can already drive: open a URL, click, type, select, read a bounded slice of page text, read console errors, read network requests, resize the viewport, and take a screenshot. If the agent has no browser, record the UI pass as a Blocker and continue with HTTP checks for API routes.
- **The target app's own runtime and environment**, taken from its README and `.env.example` (Node, Python, Docker, env vars, whatever that project documents). If the README's install step has not been run and the dependency folder is missing (`node_modules`, a virtualenv, or the equivalent), run that install once (`npm install`, `pip install`, or whatever the project documents). Do not install language runtimes, Docker, or API keys, and do not overwrite an existing `.env`. A missing runtime, key, or service that this install cannot supply is a **Blocker**.
- **Network** only to the app under test: localhost, or a URL the user names.

## Driving the app

Use whichever tools this agent actually has. Match the job, not a specific product's tool name:

| Job | What to do |
|---|---|
| Open the running app | Navigate the browser to the URL that responded |
| Click, type, select | Use the browser's click, fill, and keyboard actions |
| Read the page | Reuse the latest snapshot; otherwise read a bounded slice of page text |
| Console | Read errors only, after each meaningful action. Also read the dev-server log for proxy and compile errors. If the agent has no console tool, attach a page-error listener before the next action so mount-time failures are not missed |
| Network | Filter by URL or status; do not dump every request |
| Viewport | Resize to about 375, 768, and 1280 px. A break is horizontal overflow (`scrollWidth` greater than the viewport width), or a core control or transcript that cannot be read |
| Evidence | One screenshot or the error text, not a full log |
| Start and stop the server | Run the project's own start command in the background; on cleanup, stop the process tree (`references/platform-notes.md`) |
| API-only app, or no browser | HTTP requests against the same scenario list |

## Budget discipline

Read this before Phase 4. An unbounded QA pass against a real app — especially one with an LLM in the
loop — will happily burn hundreds of tool calls and real API spend chasing thoroughness. These are hard
caps, not suggestions:

- **Filter every read.** Never pull an unfiltered page, console, or network dump to check one small thing.
  Read console errors only, filter network requests by URL or status, and cap page-text reads. If you
  already have a snapshot of the page, reuse it — read the whole tree again only when the page changed.
- **One calibrated wait, then at most one retry.** Before waiting on an async action (an LLM synthesis
  call, a build, a job), estimate a reasonable duration from what you've already observed (route type,
  earlier timings, log activity) and wait that long once. Check. If still not ready, wait once more.
  Two total checks per action, never an open-ended `sleep → check → sleep` loop.
- **Cap live reproduction at 2 attempts (3 for a safety-critical finding).** Stochastic behavior (LLM
  output, race conditions) won't always reproduce on demand. After the cap, write "verified via code
  inspection, not reproduced live in N attempts" and move on — do not keep spending real API calls
  hunting for a specific repro.
- **Flag before you dig.** When something new and out-of-scope turns up mid-session, stop and write one
  short paragraph — what it is, why it matters — before reading more source files chasing root cause.
  Investigate deeper only once the user has actually asked you to fix or explain it further.
- **Scratch first, publish once.** Keep findings in a plain running list while testing (Phase 4); write
  the polished report once, in Phase 6. After that, update it with small, targeted edits (a status line,
  a verification note) — don't restructure sections that didn't change.
- **Delegate the grind when you can.** If your environment supports background or subagent tasks, consider
  running the page-by-page driving work (Phase 4) as one, reporting back only the structured findings —
  that keeps raw tool-call noise out of the main thread. If it doesn't, the filtering rules above are
  your lever instead.

## Phase 0 — Scope & confirm

- Target project defaults to the current working directory unless the user names another path.
- Decide audit depth:
  - **Quick smoke pass**: launch the app, hit every top-level route once, check for console/network
    errors and broken rendering. Broken rendering means horizontal overflow (`scrollWidth` greater than
    the viewport width), or a core control or transcript that cannot be read. Use this depth when the
    user says "quick check", "smoke test", "short test", "readiness test", or gives no depth signal
    for a small app.
  - **Full deep audit** (default for an explicit "QA audit" / "find bugs" / "senior QA review" request):
    all phases below, every feature, common + edge cases, plus the structural pass.
- Before starting servers or long-running background processes, tell the user in one line what you're
  about to launch (frontend/backend/services) so it's visible, not silent. No need to block on approval
  for this — starting a local dev server is reversible — but say what you're doing.

## Phase 1 — Understand the system

Read, in this order, whatever exists:
1. `README.md` at the project root (and any `docs/` overview) — architecture, features, setup steps.
2. Any project-instruction file already present at the repo root — project-specific conventions and constraints.
3. Manifest files to determine the stack and available run commands: `package.json` (`scripts` block),
   `requirements.txt`/`pyproject.toml`, `docker-compose.yml`/`Dockerfile*`, any `scripts/start*`,
   `Makefile`.
4. `.env.example` or equivalent — required environment variables and external services (databases,
   queues, vector stores, third-party APIs). Check whether a real `.env` already exists; do not
   overwrite it.
5. Skim the route/page directory (e.g. `app/`, `pages/`, `src/routes`) and the API layer (e.g.
   `api/`, `routes/`, `controllers/`) to build a **feature inventory**: every page, every form/input,
   every distinct user flow, every backend endpoint.

Output of this phase (keep in your head / scratch notes, not necessarily a file): a checklist of
features to test in Phase 4, plus a list of prerequisites (env vars, running services) needed to launch.

If a prerequisite is missing (unset required env var, a database/service that isn't reachable), don't
silently skip it — note it now as a **Blocker** finding for the report and tell the user before
continuing, since it may make parts of the app untestable.

## Phase 2 — Launch the app

1. If the project already documents a start command, or a project skill that launches this app, use that.
2. Otherwise start each required process yourself using the commands discovered in Phase 1
   (`npm run dev`, `uvicorn ...`, `docker compose up`, etc.). If dependencies are not installed, run
   the project's documented install command once before the start command. Do not install language
   runtimes or API keys. Run the server in the background so you keep control of the turn.
3. Open the frontend in the agent's browser at the URL that is supposed to be serving. For a pure
   API/backend-only project, skip the browser and drive it with HTTP requests, applying the same
   scenario checklist.
4. **Verify, don't assume**: read the server logs and confirm the port actually responds before moving
   on. If something fails to start, capture the real error and record it as a Blocker finding rather
   than pretending the audit proceeded normally.
5. If a build or dev server hangs, throws a file-lock error, or a port refuses to free up after you stop
   it, check `references/platform-notes.md` before spending tool calls debugging it live — this is a
   known class of issue with a one-line fix, not something to rediscover by trial and error.
6. If the agent has no browser, record the UI pass as a Blocker and continue with HTTP checks for every
   endpoint in the feature inventory.

## Phase 3 — Map the live app

Navigate to every route from the Phase 1 inventory to confirm it renders at all (200, no fatal error
boundary). This turns the static inventory into a concrete, ordered checklist for Phase 4 and surfaces
any totally-broken routes immediately.

## Phase 4 — Systematic QA pass (the core loop)

For every page/feature on the checklist, work through `references/test-scenarios.md` — happy path,
edge cases, boundary/invalid input, responsive breakpoints, network/console health, and (for full-stack
apps) direct backend API edge cases, since UI happy-path clicking alone won't surface backend bugs.

For every anomaly found, record immediately (don't rely on memory across a long session):
- Where: page/route or API endpoint
- Action taken (exact steps, so it's reproducible)
- Expected vs. actual behavior
- Severity (Critical / High / Medium / Low — see report template)
- Evidence: console error text, failed network request (status + body), or a screenshot

Use console errors and filtered network reads after meaningful interactions, not just at the
end — errors can get buried under later page activity. Also read the dev-server log for proxy and
compile errors. If the agent has no console tool, attach a page-error listener before the next
action. Apply the **Budget discipline** rules above:
filtered reads, one calibrated wait per async check, and a hard cap on live-reproduction attempts for
anything stochastic (LLM-generated content, timing-dependent behavior).

## Phase 5 — Structural pass (full deep audit only)

Grep for `TODO`/`FIXME`/`XXX`, inconsistent error handling between similar components, components
missing loading/error states, obviously dead code. Only include something here if it plausibly connects
to a live-behavior risk — this is not a generic style-nit pass, it's QA looking for where the *next* bug
will come from.

## Phase 6 — Produce the audit report

Fill `references/report-template.md` and write it to `qa-audit-report.md` in the target project
(or a path the user names). The report is the deliverable — make it scannable: executive summary up
top, severity-ranked findings table, then full detail per finding. In chat, summarize the top findings,
especially any Blockers or Critical items.

## Phase 7 — Propose & iterate (report first, fix on approval)

Stop after publishing the report. In chat, summarize the top few findings (especially any Blockers or
Critical items) and ask the user which ones they want fixed now. Do not start editing code until they
choose.

Once they pick findings to fix:
1. Fix only those.
2. Re-run the specific Phase 4 scenario(s) that originally caught each one, to confirm it's actually
   resolved (not just "looks fixed") — within the reproduction-attempt cap from Budget discipline.
3. Update `qa-audit-report.md` to reflect the new status (Fixed / Still failing / Regressed elsewhere)
   with a targeted edit, not a rewrite of unrelated sections.
4. If re-testing surfaces a *new* out-of-scope issue (this will happen — a fix's own verification pass
   is exactly where the next bug tends to turn up), apply the "flag before you dig" rule: note it
   concisely, don't chase its root cause yet, and let the user decide whether it's in scope for this
   round before you go deeper.
5. If the user wants to keep going, loop back to step 1 for the next batch — this is how "keep on
   improving the errors, bugs and structural pain points" happens: repeated fix → re-test → re-report
   cycles, each one scoped to what the user approved.

## Cleanup

When the audit session winds down, stop any dev servers and background processes you started, unless
the user wants to keep the app running to explore manually. Stopping a backgrounded task doesn't always
kill its full child-process tree — see `references/platform-notes.md` — so if you start a new server
afterward and it fails to bind its port, check for stale processes before assuming something else broke.
