# Adoption Model & API Map

This document explains how the dashboard thinks about LaunchDarkly adoption — the layered model it surfaces, and the specific LD REST API calls that feed each layer. It's intended as a reference both for users of the tool and as a working example of what the LD API can and cannot tell you about adoption.

The structure is borrowed from a "mandate visibility" framework piloted at Pandora; the tool itself is generic and works against any LD account.

---

## Why layers?

There is no single signal that answers "is LaunchDarkly being adopted across the org." Each of the following is partial on its own:

- **Audit log activity** tells you which *humans* are interacting with LD, but ignores everything done by service tokens, CI, or MCP servers.
- **Flag evaluation status** (`active` / `launched` / `inactive` / `new`) tells you whether an SDK is actually requesting a flag at runtime, but not who owns it.
- **Application registry** tells you which apps have called `LDClient.init(applicationId=…)`, but the REST API exposes no join from "this app" to "evaluated this flag at this time."
- **Team / maintainer assignment** tells you who is on the hook, but not whether they're doing the work.

Reading these together — and being explicit about what each does and does not show — is the only honest read of "adoption."

---

## The model — three layers + hygiene

### Layer 1 · Team & Area — *who owns it and where is it scoped*

Answers questions like:
- Which projects have active evaluations?
- Which teams own which flags?
- Which flags have no team maintainer at all (ownership gap)?

**Primary signals:** flag list per project (`maintainerTeamKey`, `maintainerId`), team roster, environment list.

### Layer 2 · Application — *where flags actually evaluate at runtime*

Answers questions like:
- Which apps have registered SDK builds in the activity window?
- Which apps have stopped reporting (absence signal)?
- For a given environment, which flags are being evaluated vs sitting idle?

**Primary signals:** the application registry (`/applications`), per-app SDK version history (`/applications/{key}/versions`), per-flag evaluation status (`/flag-statuses/{proj}/{env}`).

**Important honest limitation:** LD's REST API does not expose a per-application flag-evaluation feed. There is no endpoint that joins `applicationId → flagKey → timestamp`. The tool surfaces three proxies in their order of strength: **deploy cadence** per app (always available), **per-flag evaluation counts** per env (Usage API, probed), and **live SDK stream connections** by source kind (Usage API, probed).

### Layer 3 · Engineer — *who is doing the work*

Answers questions like:
- Which teams have changed flags in the last 30 / 60 / 90 days?
- Which teams have zero activity (absence at team level)?
- Individual activity as supporting context only, never as the primary metric.

**Primary signals:** the audit log scoped to the project (`/auditlog?spec=proj/{key}:env/*:flag/*`), joined to the member roster (`/members`) so that team attribution actually works.

**Caveat the tool is explicit about:** anything done through a service token, CI pipeline, or MCP server is attributed to the token, not a person, and does not appear in the per-member rollup. Absence here is inconclusive, not "inactive."

### Governance hygiene — *are flags well-managed once they exist*

Cuts across all three layers:
- Flags missing a team maintainer.
- Flags missing a description or other metadata.
- Flags ready for archive / code removal (the `expand=archiveChecks` signal).

---

## Prerequisites the model depends on

These are operational, not API issues. Without them the dashboard renders but the numbers are not defensible:

1. **`applicationId` set at every SDK init.** Without it, the application registry is empty, and Layer 2 has nothing to filter on. Best injected through a shared platform library so individual teams don't each have to remember.
2. **Project structure that reflects reporting boundaries.** Multiple teams can share a project, but the project itself is the smallest unit of "adoption" the API will scope to cleanly.
3. **A canonical list of applications** outside LD (service catalog, etc.) so the dashboard can be reconciled against ground truth. Start with Tier-1 apps if the full catalog is incomplete.
4. **LD Teams mapped to the org chart.** Manager-level rollups in Layer 3 are only meaningful when LD Teams are kept current — and as the tool found the hard way, the audit log relies on `/members.teams[]` for attribution rather than embedding teams on each audit entry.

---

## How the layers map to the dashboard

The dashboard has two top-level views:

1. **Org rollup** — the default landing view after Connect. One row per project across the account, four clickable stat boxes (Projects · Active flags · Applications · Teams) that drill into category-specific detail panels. This view answers Layer 1 + Layer 2 + Layer 3 *at a glance* across the org.
2. **Per-project drill-down** — clicked from any project row in the rollup, or selected manually from the dropdown. Renders all three layers + the hygiene section for a single project + environment.

Both views are backed by the same global state on `G`, populated once per Connect and reused.

---

## The API map

Each endpoint below is one the dashboard actually calls. Where the LD docs or the original deck were wrong about the shape, this section flags it — `CLAUDE.md` has the full "Confirmed API errors" section with the gritty detail.

### Account-wide (fetched once per Connect)

| Endpoint | Purpose | Tool function | Layer |
|---|---|---|---|
| `GET /api/v2/projects?limit=200` | Project roster — drives both the dropdown and the per-project fan-out of the rollup. | `connectToLD()` | All |
| `GET /api/v2/applications` | Registered application registry. **Account-scoped, not project-scoped** (the deck showed `/projects/{key}/applications` which 404s). | `loadAccountWide()` | Layer 2 |
| `GET /api/v2/applications/{key}/versions` | SDK build history per app. Fetched in parallel via `Promise.allSettled`. One call per registered app. | `loadAccountWide()` | Layer 2 |
| `GET /api/v2/teams` | Team roster — provides `name`, `key`, `memberCount`, `description`. | `loadAccountWide()` | Layer 1, 3 |
| `GET /api/v2/members` | Member roster including each member's `teams[]`. **Required** because the audit log's embedded member snapshot does not include teams in practice. | `loadAccountWide()` | Layer 3 |
| `GET /api/v2/usage/streams/{server\|mobile\|client}` | Live SSE stream connection counts per SDK source kind. **Probed** — may be Enterprise-tier only. Fail-soft. | `loadAccountWide()` | Layer 2 |

### Per-project (fanned out across all projects for the org rollup, pool-size 8)

| Endpoint | Purpose | Tool function | Layer |
|---|---|---|---|
| `GET /api/v2/flags/{key}` | Full flag inventory for a project. Used for flag count, maintainer hygiene, archive candidates. Paginated via `ldAll` (limit=100, max 50 pages). | `loadOrgView()`, `loadDashboard()` | Layer 1, Hygiene |
| `GET /api/v2/flag-statuses/{key}/production` | Per-flag evaluation status in production. 404 expected on projects with no production env — handled as "no prod env" badge. | `loadOrgView()` | Layer 2 |
| `GET /api/v2/auditlog?after={ms}&limit=20&spec=proj/{key}:env/*:flag/*` | Project-scoped flag-change audit stream, used for "last change" + per-team activity rollup. **Server-side `spec=` glob** — the deck claimed this didn't filter; it does, see below. | `loadOrgView()`, `loadDashboard()` | Layer 3 |
| `GET /api/v2/auditlog?…&spec=proj/{key}:env/*:segment/*` | Segment changes (drill-down only). | `loadDashboard()` | Layer 3 |
| `GET /api/v2/auditlog?…&spec=proj/{key}` | Project entity-level changes — env edits, settings (drill-down only). | `loadDashboard()` | Layer 3 |

### Per-project + per-env (drill-down only)

| Endpoint | Purpose | Tool function | Layer |
|---|---|---|---|
| `GET /api/v2/flag-statuses/{proj}/{envKey}` | Per-flag evaluation status in whichever env the user selected. | `loadDashboard()` | Layer 2 |
| `GET /api/v2/projects/{key}/environments?limit=50` | Environment dropdown population when a project is selected. | `onProjectSelected()` | UI |
| `GET /api/v2/usage/evaluations/{proj}/{env}/{flagKey}` | Daily evaluation count time-series per flag. **Probed** — capped at 200 flags per drill-down via `pool(8)`. Fail-soft. | `loadDashboard()` | Layer 2 |

### Hygiene

| Endpoint | Purpose | Tool function | Layer |
|---|---|---|---|
| `GET /api/v2/flags/{key}?expand=archiveChecks` | Per-flag `readyToArchive` and `readyForCodeRemoval` signals. Currently surfaced by enriching the flag inventory call. | `loadDashboard()` | Hygiene |

---

## Things the deck got wrong (and this tool validated against the real API)

The full incident log lives in `CLAUDE.md` § "Confirmed API errors." Headlines:

- **Applications endpoint** is account-level, not project-scoped — `/api/v2/applications` works, `/api/v2/projects/{key}/applications` returns 404.
- **`limit=` caps vary per endpoint** — `/flags`, `/teams`, `/members`, `/projects` cap at 100; the audit log caps at 20. The deck showed `limit=200` throughout, which returns `400 "limit must be less than or equal to N"`.
- **Audit log uses cursor pagination, not offset.** The `_links.next.href` cursor is path-relative and already includes `/api/v2`; missing that detail produced `…/api/v2/api/v2/auditlog?…` which the browser reports as `Failed to fetch` (a misleading symptom — there is no CORS issue, it's a URL-construction bug).
- **Audit log `spec=` accepts resource-path glob wildcards.** `proj/{key}:env/*:flag/*` returns all flag changes in the project across envs (~28× faster than fetching account-wide and filtering client-side, which is what the deck implied was necessary).
- **`audit_entry.member.teams[]` is NOT populated** in practice, even though the schema implies it is. The tool falls back to joining `audit_entry.member._id` against `/members` to make team rollups work.
- **No per-application flag-evaluation feed** is exposed by the REST API. The tool surfaces deploy cadence, per-flag evaluation counts, and live stream connections as the strongest available proxies — never as the missing join.

---

## Sequencing — how an org gets value from this in stages

Mirrors the rollout pattern from the deck:

**Wave 1 — Foundation.** Clean project structure for the highest-priority product areas. Standardise `applicationId` and `applicationVersion` in the SDK init for Tier-1 apps. Validate the service catalog against the same Tier-1 scope. Without these, Layer 2 is empty.

**Wave 2 — Visibility.** Add LD Teams with maintainer-as-team defaults. Introduce Views inside shared projects for reporting. Stand up this dashboard against the Tier-1 scope so the data flow is real, not theoretical.

**Wave 3 — Enforcement.** Require team maintainer + view association + linked issue metadata on new flags. Expand `applicationId` coverage beyond Tier-1. Add code-reference-based cleanup reporting where the LD code references integration is enabled.

The dashboard supports Wave 2 directly. Wave 1 is operational. Wave 3 needs policy + workflow on top of the visibility this tool provides.

---

## What's in this repo

- `index.html` — the dashboard itself, single file, no build step.
- `README.md` — quickstart + API quick-reference.
- `CLAUDE.md` — engineering notes for Claude Code sessions, including the full "Confirmed API errors" log.
- `ADOPTION_MODEL.md` — this file. Reader-facing explainer.
