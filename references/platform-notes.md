# Platform gotchas

Known environment issues worth knowing upfront instead of rediscovering via trial and error mid-audit.
Check this before spending tool calls debugging a hung build or a port that won't free up.

## Stopping a dev server doesn't always stop its child processes

`npm run dev` (and similar) typically spawns a process tree: the npm wrapper → the framework's CLI →
the actual server process. Stopping the top-level shell task (however your environment tracks
backgrounded commands) sometimes only kills the wrapper, leaving the real server process — and its
lock on the port and build directory — still running.

Symptoms:
- A subsequent `next build`/`vite build`/etc. hangs indefinitely or throws a file-lock error
  (`EPERM`/`EBUSY` on Windows, "text file busy" on Linux) touching the same build output directory.
- A new dev server fails to bind because the port is already in use, even though you're sure you
  stopped it.

Fix: list processes and confirm before assuming a port is free.

- **Windows (PowerShell)**: `Get-CimInstance Win32_Process -Filter "Name='node.exe'" | Select-Object ProcessId, CommandLine`
  — inspect the command line to confirm which PIDs actually belong to the stale server (don't kill
  blind), then `Stop-Process -Id <id> -Force`.
- **macOS/Linux**: `lsof -i :<port>` to find what's bound to the port, or `pgrep -af next` /
  `pgrep -af vite` etc. to find the process tree by name; `kill <pid>` (or `kill -9` if it won't die).

Do this once, proactively, whenever a build/start command hangs or errors right after you stopped a
dev server — don't treat it as a novel problem each time.

## Production-build checks need an actual production build

Dev-mode-only artifacts (duplicate effect firing under React 18 Strict Mode being the classic one) are
easy to mistake for real bugs if you only ever test against the dev server. Before flagging a
dev-observed duplication/timing quirk as a bug, do a real build-and-serve (`next build && next start`,
or the project's equivalent) and re-check — it takes one build cycle and settles the question with
evidence instead of a guess. If it doesn't reproduce in production, say so plainly and don't "fix" the
dev-only behavior; adding workaround code to suppress a framework's intentional dev tooling is a net
negative for no real benefit.

## LLM-backed routes are slow, stochastic, and provider-dependent

If the app calls out to an LLM (synthesis, summarization, classification), expect:
- Wide, unpredictable latency — a "corrective retrieval" or multi-provider-fallback route can take
  10–60s+ depending on how many retries/fallbacks it needs. Calibrate waits from what you observe in
  logs (if available) rather than a fixed short guess.
- Output that varies call to call for the same input. A flag or behavior that fired once may not fire
  again on retry, and vice versa. This is exactly what the reproduction-attempt cap in the main
  SKILL.md's Budget discipline section is for — don't keep spending real API calls chasing a specific
  repro past that cap.
- Provider failures (missing keys, exhausted quota) that are environment configuration, not application
  bugs. Report them plainly as a blocker/observation, but don't attempt to "fix" someone else's API
  billing or key configuration — that's not yours to solve.
