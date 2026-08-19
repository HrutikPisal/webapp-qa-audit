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
5. **Report** — publishes a severity-ranked findings report (Blocker → Critical → High → Medium → Low)
   with reproduction steps and suggested fixes.
6. **Fix on approval** — stops after the report. Only fixes the findings you pick, then re-verifies each
   one live before moving on.

See [`SKILL.md`](./SKILL.md) for the full phase-by-phase instructions, and [`references/`](./references)
for the test-scenario checklist, report template, and a short list of environment gotchas
(stale dev-server processes, dev-vs-production artifacts, LLM-backed route quirks) worth knowing before
you hit them.

## Install (Claude Code / Claude Agent SDK)

Copy this folder into your skills directory, keeping the folder name:

```bash
# Global — available in every project
git clone https://github.com/HrutikPisal/webapp-qa-audit ~/.claude/skills/webapp-qa-audit

# Or project-local — available only in one repo
git clone https://github.com/HrutikPisal/webapp-qa-audit .claude/skills/webapp-qa-audit
```

Claude Code auto-discovers any folder under `.claude/skills/` (global or project) containing a
`SKILL.md`. Once installed, ask Claude to "QA audit this app" / "find bugs in this webapp" / "do a
senior QA review" — the skill's `description` frontmatter is what triggers it.

## Using it with other AI coding tools

This is written as a [Claude Skill](https://docs.claude.com/en/docs/claude-code) (`SKILL.md` with YAML
frontmatter), which is Claude-specific tooling. The actual content — the 7-phase QA methodology, the
budget-discipline rules, the test-scenario checklist — is plain instructions and works with any agent
that can browse a live app and edit code. To use it with another tool:

- **Cursor / Windsurf / Continue.dev / Cline**: paste the body of `SKILL.md` (everything after the
  frontmatter) into your tool's custom-instructions / rules file, or reference it from one. Swap the
  Claude-specific tool names in Phase 2–4 (`mcp__Claude_Browser__*`, the `Skill`/`Bash` tool calls) for
  your tool's equivalents — browser automation and a shell are all this skill actually needs.
- **GitHub Copilot Workspace / other agentic IDEs**: same approach — the phases and budget rules are the
  reusable part; the specific tool-call names are the part to adapt.
- **Anything with a generic system-prompt or custom-instructions field**: the whole file works as-is if
  you strip the frontmatter and let the model interpret the tool names loosely (most capable agents will
  map "open a browser and check the console" to whatever tools they actually have).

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
