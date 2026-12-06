# QA test scenario checklist

A generic checklist to work through per page/feature during Phase 4. Not every item applies to every
feature — use judgment, but don't skip a category just because the happy path worked.

## Navigation & rendering
- Direct load of the route (not just client-side nav to it) — does a hard refresh work?
- Browser back/forward through a multi-step flow — does state stay consistent?
- Refresh mid-flow (e.g. mid-form, mid-multi-step-wizard) — is progress lost silently or handled?
- Deep link to a sub-page/detail view directly (skipping the list/index page) — does it still resolve?
- 404 / unknown route — is there an actual not-found page, or a raw crash?
- Duplicate/rapid double-click on navigation or submit controls — does it double-fire?

## Forms & inputs
- Happy path: valid, well-formed input.
- Empty submission (all fields blank).
- Required-field-only vs. optional fields omitted.
- Boundary values: min/max length, 0, negative numbers, very large numbers, empty string vs. whitespace-only.
- Invalid types: letters in a number field, malformed email/date, wrong file type on an upload.
- Special/edge characters: unicode, emoji, very long strings, leading/trailing whitespace, `<script>`
  or `' OR 1=1` style strings (to check for naive rendering/escaping issues — report as a finding, this
  is a correctness/security check, not an exploit attempt).
- Paste vs. type — does paste bypass any client-side masking/validation?
- Submitting twice quickly (double-submit protection).
- Client-side validation message clarity — does it say what's actually wrong?
- Server-side validation — does the backend reject what the client didn't catch, or does bad data get through?

## Async / loading / error states
- Does every data-fetching view have a visible loading state, or does it flash blank/broken content?
- Does every data-fetching view have an error state (simulate by killing the backend or hitting a bad
  endpoint) — or does it hang/crash silently?
- Empty-state handling — what does a list/search look like with zero results?
- Slow network — is there a timeout, or does the UI wait forever?
- Stale data after a background tab / long idle — does returning to the tab refresh or show stale info?

## Auth & permissions (if applicable)
- Accessing a protected route while logged out — proper redirect/denial, not a broken render.
- Accessing an admin/privileged route as a non-privileged user.
- Session expiry mid-action — graceful re-auth prompt or silent failure?
- Logout — does it actually clear state (no back-button access to protected data)?

## Responsive & cross-viewport
- Mobile width (~375px), tablet (~768px), desktop (~1280px) via the agent's viewport resize. Record a break
  when `scrollWidth` is greater than the viewport width, when elements overlap, when a control is unreachable,
  or when a core control or the transcript cannot be read.
- Long content (long strings, many list items) — does layout hold up, or overflow/clip badly?

## Console & network health
- After every meaningful interaction, read console errors only — any errors or unexpected warnings?
  Also read the dev-server log for proxy and compile errors. If there is no console tool, attach a
  page-error listener before the next action so mount-time failures are not missed.
- Read network requests filtered by URL or status — any 4xx/5xx, any request that should have fired but didn't, any obviously
  slow request?
- Broken images / missing assets (check for 404s on static resources).

## Backend / API edge cases (full-stack apps)
- Hit endpoints directly with malformed JSON, missing required fields, wrong content-type.
- Wrong/missing auth token or API key on a protected endpoint.
- Extremely large payloads / pagination edge cases (page 0, negative page, page far past the last one).
- Idempotency — does repeating the same request (e.g. a POST) cause duplicate side effects it shouldn't?
- Rate limiting / concurrency — does hitting an endpoint rapidly break anything observable?

## Structural pain points (deep audit only)
- Inconsistent error-handling patterns between similar components/endpoints.
- Hardcoded values that look like they should be config (URLs, magic numbers, feature flags).
- Dead code / unused components discovered while tracing a broken feature.
- Accessibility basics: missing `alt` text, unlabeled form inputs, obviously unreachable-by-keyboard
  controls.
