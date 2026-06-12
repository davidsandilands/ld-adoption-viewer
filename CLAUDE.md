# LaunchDarkly Adoption Dashboard

## What this project is

A single-file HTML dashboard (`index.html`) that calls the LaunchDarkly REST API v2 directly from the browser and visualises LD adoption across three visibility layers: Team & Area, Application, and Engineer Activity. The layer model was inspired by the LD mandate visibility approach piloted at Pandora (deck kept in repo root as `Pandora_LD_Mandate_Visibility.pptx` for reference, gitignored), but the tool itself is generic — any LD account can connect and load their data. It serves two purposes:
1. A working adoption monitoring tool for any LD-using org
2. A validated, tested reference for LD API calls with real examples

Run locally with `python3 -m http.server 8743` then open `http://localhost:8743`, or host on GitHub Pages (no build step needed).

## Files

| File | Purpose |
|---|---|
| `index.html` | The dashboard — single file, zero dependencies, LD Brand v3 styled |
| `README.md` | API documentation, cURL examples, SDK setup guide |
| `CLAUDE.md` | This file — project context for Claude Code sessions |
| `Pandora_LD_Mandate_Visibility.pptx` | Reference inspiration — original mandate visibility deck (gitignored, kept locally only) |
| `image (1).png` | Reference inspiration — screenshot of original adoption dashboard the visual style draws from (gitignored, kept locally only) |
| `.claude/launch.json` | Preview server config — `python3 -m http.server 8743` |

## Architecture

Single-file static HTML. No framework, no build, no dependencies. All API calls made client-side via `fetch()` using the user's API key entered at runtime. Pagination handled via `ldAll()` (offset-based, limit=100) for most endpoints and `ldAuditPages()` (cursor-based via `_links.next`, limit=20) for the audit log.

## Dashboard structure

1. **Config panel** — API key → Connect (fetches projects dropdown) → select project → environment auto-populates → Load Dashboard
2. **Account context strip** — account-wide counts (projects, apps, teams) clearly labelled so they're not confused with project-scoped data
3. **KPI cards** (all project-scoped) — Total Flags · Evaluated in Env · Adoption Rate · Flag Health %
4. **Layer 1: Team & Area** — flag ownership bar chart by team, ownership health stats
5. **Layer 2: Application** — flag evaluation status breakdown (active/launched/inactive/new) + per-flag status table
6. **Layer 3: Engineer Activity** — audit log rolled up by team and member (project-scoped server-side via three parallel `spec=` calls: flag/*, segment/*, project)
7. **Hygiene** — flags missing maintainer, description, archive candidates
8. **API Reference panel** — expandable, all 13 API calls with copy-ready cURL

## LD Brand v3 applied

- **Colors**: LD Black `#191919`, LD Blue `#405BFF`, LD Cyan `#3DD6F5`, LD Lime Dark `#ADD300`, LD Orange `#FF9D29`, LD Pink `#FF35A2`, Gray 01 `#F8F8F8`
- **Fonts**: Sora (headings/KPI values, loaded from Google Fonts), Inter (body)
- **70/20/10 ratio**: LD Black + Gray dominates, Blue as primary accent, other colors sparingly
- **Patterns**: dot-grid background on dashboard header (`radial-gradient` at 22px spacing)
- **Pennant**: CSS `clip-path` flag shape in LD Blue used as logo mark

---

## Confirmed API errors from the original slide deck

These were discovered by building and testing against the real LD API. Feed back to whoever authored the slides.

### 1. Applications endpoint — wrong path (Slides 5 & 7)
- **Slides showed**: `GET /api/v2/projects/{projectKey}/applications`
- **Correct**: `GET /api/v2/applications` (account-level, not project-scoped)
- The project-scoped path returns 404. Applications are global to the account.
- Same issue for versions: `/api/v2/projects/{key}/applications/{appKey}/versions` → `/api/v2/applications/{appKey}/versions`

### 2. `limit=200` causes 400 errors on multiple endpoints
- **Slides showed**: `limit=200` throughout
- **Reality**: Different endpoints have different caps:
  - Most endpoints (flags, teams, members, projects): max `limit=100`
  - Audit log: max `limit=20`
  - Anything over the cap returns `400 "limit must be less than or equal to N"`
- **Fix**: Use `limit=100` with `offset` pagination for most endpoints; `limit=20` with cursor pagination for audit log

### 3. Audit log `spec` filter — what actually works
- Originally documented (incorrectly): "no project-level spec filter exists; fetch account-wide and filter client-side". This is wrong.
- **Reality**: `spec` accepts resource-path strings with **glob wildcards on path segments**. Confirmed via curl:
  - `spec=proj/{key}:env/*:flag/*` → all flag changes in the project across envs ✓
  - `spec=proj/{key}:env/*:segment/*` → all segment changes in the project ✓
  - `spec=proj/{key}` → project entity-level changes only (settings, env edits) ✓
  - `spec=team/{teamKey}`, `spec=member/{memberId}` ✓
  - `spec=proj/{key}:*` and `spec=proj/{key}:**` → 0 results (single/double star only works on whole segments, not as suffix)
  - `spec=a,b` (multiple values) → 400
  - `POST /auditlog` with JSON body filter → 400
- **Fix**: issue one call per resource family in parallel (`Promise.all`) and merge/dedupe by entry `_id`. ~28× speedup over the old account-wide+client-filter approach (1.4 s vs 40 s for a single project on a busy account).

### 4. Audit log uses cursor pagination, not offset
- **Slides showed/implied**: standard `limit`/`offset` pagination
- **Reality**: Audit log paginates via `_links.next.href` in the response — follow the cursor link, do not use `offset`

### 5. Flag statuses response format (unconfirmed)
- Expected `items[].default.name` based on docs, but seeing all-zero counts in practice
- Code now normalises both `s.default?.name` and `s.name` (top-level) to handle either format
- Needs confirmation of actual schema against a project with known evaluated flags

### 6. Audit log entries do NOT include `member.teams[]`
- **Docs/schema imply**: each audit entry's `member` object includes `teams[]` so you can roll up activity by team directly.
- **Reality**: `member._id`, `member.email`, `member.firstName`, `member.lastName` are populated, but `member.teams` is absent or empty in every entry observed. Member counts work; team rollups silently return zero, producing confusing UI ("36 events for David" but "no team-attributed entries" for the team David belongs to).
- **Fix**: fetch `/api/v2/members` once per Connect, build a `{ memberId → [teamKey] }` map (`G.memberTeams`), and join on `entry.member._id` in the renderer instead of trusting the embedded `member.teams` field. Both the org rollup and the per-project Layer 3 do this lookup now.

### 7. There is no per-application flag-evaluation feed in the REST API
- **What's not exposed**: no endpoint joins `applicationId` → `flagKey` → timestamp. You cannot answer "which flags did app X evaluate, and when" via REST.
- **Closest signals available**:
  - **Deploy cadence** — `/applications/{key}/versions` returns one record per SDK build that pinged LD. Counting records in the activity window gives a strong "is this app being shipped" read. Each version has `version`, `creationDate` (first-seen of that version string), `sdkLibrary`, `sdkVersion`. Used in Layer 2 + Org Apps detail as the "Deploys (Nd)" column.
  - **Per-flag evaluation counts** (env-scoped, not app-scoped) — `GET /api/v2/usage/evaluations/{proj}/{env}/{flag}` returns a daily time series. Probed at drill-down; if available, fanned out via `pool(8)` capped at 200 flags. Shown as the "Evals (Nd)" column in Layer 2's per-flag table.
  - **Live SDK stream connections** — `GET /api/v2/usage/streams/{server|mobile|client}` returns active SSE connection counts. Account-wide aggregate, no per-app split. Probed and shown as a row of stat boxes above the Org Apps table.
- **Both Usage API endpoints may be Enterprise-tier only.** The dashboard probes them once per Connect and silently degrades when they return 401/403 — the deploy-cadence work in Phase A stands on its own.

---

## Known limitations of the browser-based approach

- **Audit log cursor pagination**: `_links.next.href` in the audit log response is path-relative and already includes the `/api/v2` prefix (e.g. `/api/v2/auditlog?after=…&before=…&limit=20`). The cursor follower in `ldAuditPages` must strip both the host AND `/api/v2` before re-calling `ld()` — otherwise the URL becomes `/api/v2/api/v2/auditlog?…`, which hits LD's web-app 404 handler (no CORS headers) and the browser reports `TypeError: Failed to fetch`. CORS is *not* the issue; the endpoint serves `Access-Control-Allow-Origin: *` correctly when the URL is well-formed.
- **Audit log page cap**: Each project-scoped spec stream in `ldAuditPages` is capped at 20 pages × 20 entries = 400 entries. The three streams (flag, segment, project) run in parallel via `Promise.all` and merge. Typical project: 1–2 pages per stream, ~1–2 s total. If any stream's `hitCap` is true, `G.auditError` notes older entries may be missing — shorten the time window.
- **`?access-token=` query param auth does not work** for the API key type used here — returns `401 "Invalid account ID header"`. Use `Authorization` header only.
- **Service token / MCP activity invisible**: Changes made via service tokens, CI pipelines, or MCP servers are attributed to a token not a person and won't appear in member-based audit rollups. Absence of activity in Layer 3 should be treated as inconclusive.

---

## Key JS functions

| Function | Purpose |
|---|---|
| `connectToLD()` | Fetches projects list, populates dropdown |
| `onProjectSelected()` | Fetches environments for selected project |
| `loadDashboard()` | Orchestrates all API calls, populates `G` state |
| `render()` | Dispatches to all render functions, populates KPIs and account strip |
| `ldAll(path)` | Paginated GET using limit=100 + offset |
| `ldAuditPages(path, maxPages)` | Cursor-paginated GET for audit log (limit=20, follows `_links.next`) |
| `renderLayer1()` | Team ownership chart + health stats |
| `renderLayer2()` | Flag evaluation status breakdown + per-flag table |
| `renderLayer3()` | Audit log activity by team and member |
| `renderHygiene()` | Flag health — maintainer, description, archive readiness |
| `renderApiDocs()` | Builds the expandable API reference panel |

## Global state (`G`)

```
G.apiKey          — LD API key
G.projectKey      — selected project key
G.envKey          — selected environment key
G.days            — activity window (30/60/90)
G.projects        — all projects (account-wide)
G.flags           — all flags for selected project
G.statuses        — flag evaluation statuses (project+env scoped)
G.apps            — registered applications (account-wide)
G.teams           — all teams (account-wide)
G.audit           — audit entries for selected project (server-side scoped via spec= glob; merged from flag/*, segment/*, and project entity streams)
G.auditAll        — alias for G.audit (kept for backward compat with renderer; same set since scoping is now server-side)
G.statusesError   — error message if flag statuses call failed
G.appsError       — error message if applications call failed
G.auditError      — error message if audit log call failed
```
