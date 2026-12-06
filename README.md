# webapp-qa-audit

A reusable AI agent skill that behaves like a senior QA engineer for any webapp project: it reads the
project's docs and codebase to understand the system, actually launches it, drives every page and
feature through a browser with common-case and edge-case scenarios, and produces a prioritized,
severity-ranked bug report with proposed fixes — then only touches code once you approve which findings
to fix.

It's generic by design. It doesn't assume a stack, a framework, or a port — it derives all of that from
whatever project it's pointed at, by reading the `README.md`, manifest files (`package.json`,
`requirements.txt`, etc.), and `.env.example`.

## What it actually does

1. **Understand** — reads the project's README/docs/manifests to build a feature inventory (pages,
   forms, flows, API endpoints) before touching anything.
2. **Launch** — starts the app for real (frontend + backend + any required services), verifying it's
   actually serving rather than assuming.
3. **Map** — confirms every route renders before the detailed pass.
4. **Test** — works through a checklist of common and edge-case user behavior per feature: form
   validation, boundary/injection-style inputs, async/loading/error states, auth, responsive breakpoints,
   console/network health, and direct backend API edge cases.
5. **Report** — writes `qa-audit-report.md` in the target project: a severity-ranked findings report
   (Blocker → Critical → High → Medium → Low) with reproduction steps and suggested fixes.
6. **Fix on approval** — stops after the report. Only fixes the findings you pick, then re-verifies each
   one live before moving on.

See [`SKILL.md`](./SKILL.md) for the full phase-by-phase instructions, and [`references/`](./references)
for the test-scenario checklist, report template, and a short list of environment gotchas
(stale dev-server processes, dev-vs-production artifacts, LLM-backed route quirks) worth knowing before
you hit them.

## Requirements

The skill runs in whichever agent loads it. It needs:

- A shell on the machine that contains the target project, so the agent can start and stop that project's dev server.
- A browser the agent can already drive: open a URL, click, type, read page text, read console errors, read network requests, resize the viewport, and take a screenshot. With no browser, the UI pass is recorded as a blocker and API routes are still checked over HTTP.
- The target app's own runtime and environment variables, discovered from its README and `.env.example`. If that README's install step has not been run, run it once. This skill does not install Node, Python, Docker, or API keys, and it does not overwrite an existing `.env`.

Network access is only to the app under test, on localhost or a URL the user names. The skill does not call an external QA service.

## Install

Copy this folder to wherever your agent loads skills, and keep the folder name `webapp-qa-audit`. `SKILL.md` stays at the root of that folder, with `references/` beside it. Ask for a "QA audit", "find bugs in this webapp", or a "senior QA review". The `description` in `SKILL.md` is what triggers it.

To share it as a zip, put `SKILL.md` at the archive root, with `README.md`, `LICENSE`, and `references/` beside it. A ready archive is at `dist/webapp-qa-audit.zip`.

## Why "budget discipline" is its own section

This skill was built and hardened against a real multi-hour audit session, including live fixes and
re-verification against an LLM-backed app. The first version had no caps and burned real API spend
chasing exhaustive reproduction of stochastic bugs, re-pulling full unfiltered page dumps to check small
deltas, and looping on async waits instead of calibrating them. The **Budget discipline** section in
`SKILL.md` exists because vague "be efficient" instructions don't change agent behavior — concrete
numeric caps and explicit stop-conditions do. If you fork this for your own use, keep that section; it's
the difference between a QA pass that costs what it should and one that runs away.

## License

MIT — see [LICENSE](./LICENSE). Free to use, modify, and redistribute for any project or tool.
