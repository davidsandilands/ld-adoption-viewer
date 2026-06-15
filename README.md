# LaunchDarkly Adoption Dashboard

A single-file HTML tool for tracking LaunchDarkly adoption across three visibility layers: Team & Area, Application, and Engineer Activity. The layer model was inspired by the LD mandate visibility approach piloted at a customer, but the tool is generic — any LD account can connect and load their data. Run it locally by opening `index.html` in a browser, or host it on any static site (GitHub Pages, Netlify, S3).

---

## Quick start

```bash
# Local — open directly in browser (no server needed)
open index.html

# Or serve locally for cleaner URLs
python3 -m http.server 8080
# then visit http://localhost:8080
```

**GitHub Pages**: push `index.html` to a repo and enable Pages on the `main` branch root. No build step required.

---

## Prerequisites

Before the dashboard returns useful data, these things need to be true in your LaunchDarkly account:

| # | Prerequisite | Impact if missing |
|---|---|---|
| 1 | **`applicationId` set at every SDK init** | Layer 2 (Application) shows no registered apps |
| 2 | **`applicationVersion` set at every SDK init** | Application version tracking unavailable |
| 3 | **Teams created in LD matching org chart** | Layer 1 ownership chart is empty; audit rollups won't attribute to teams |
| 4 | **Flags assigned a team maintainer** | Ownership health shows high unmaintained count |
| 5 | **API key with at least `reader` role** | Audit log calls return 403 |

---

## API key permissions

The dashboard makes read-only calls. A key with the built-in **Reader** role is sufficient for most calls. The audit log endpoint (`/api/v2/auditlog`) requires at minimum Reader on the account.

Never hardcode the API key. The tool prompts for it at runtime and never stores it beyond the browser session.

---

## What the dashboard shows

### KPI row

| Metric | Source |
|---|---|
| Active Projects | `GET /api/v2/projects` — count of all projects |
| Total Flags | `GET /api/v2/flags/{project}` — non-archived flags |
| Apps Registered | `GET /api/v2/projects/{project}/applications` |
| Adoption Rate | Flags with status `active` ÷ total active flags |

---

### Layer 1 — Team & Area

**Questions answered:**
- Which teams own flags in this project?
- What percentage of flags have no maintainer?
- How many flags are held by individuals rather than a team?

**API calls:**

```bash
# All flags — grouped client-side by maintainerTeamKey
curl "https://app.launchdarkly.com/api/v2/flags/{projectKey}?limit=200" \
  -H "Authorization: $LD_API_KEY"

# Flags scoped to one team (server-side filter, more efficient)
curl "https://app.launchdarkly.com/api/v2/flags/{projectKey}?filter=maintainerTeamKey:{teamKey}&env=production" \
  -H "Authorization: $LD_API_KEY"

# Team roster
curl "https://app.launchdarkly.com/api/v2/teams?limit=100" \
  -H "Authorization: $LD_API_KEY"

# One team with members and projects
curl "https://app.launchdarkly.com/api/v2/teams/{teamKey}?expand=members,projects" \
  -H "Authorization: $LD_API_KEY"
```

**Key response fields:**
- `items[].maintainerTeamKey` — team that owns the flag (preferred)
- `items[].maintainerId` — individual owner (use team maintainer instead)
- `items[].key`, `items[].name` — flag identity

---

### Layer 2 — Application

**Questions answered:**
- Which applications are sending `applicationId` to the SDK?
- Which flags are being actively evaluated in production?
- What SDK versions are in use per application?

**API calls:**

```bash
# Flag evaluation statuses — the primary adoption signal
curl "https://app.launchdarkly.com/api/v2/flag-statuses/{projectKey}/production" \
  -H "Authorization: $LD_API_KEY"

# Registered applications (requires applicationId in SDK init)
curl "https://app.launchdarkly.com/api/v2/projects/{projectKey}/applications" \
  -H "Authorization: $LD_API_KEY"

# Versions seen for one application (requires applicationVersion in SDK init)
curl "https://app.launchdarkly.com/api/v2/projects/{projectKey}/applications/{appKey}/versions" \
  -H "Authorization: $LD_API_KEY"
```

**Key response fields for flag statuses:**
- `items[].default.name` — `active` | `inactive` | `launched` | `new`
  - `active` = evaluated recently (flag is integrated and live)
  - `inactive` = not evaluated recently (flag exists but SDK isn't calling it)
  - `launched` = rolled out to 100%, no longer branching
  - `new` = created but never evaluated (SDK not yet integrated)
- `items[].default.lastRequested` — ISO timestamp of last evaluation

**The `active` count ÷ total flags = your runtime adoption rate.**

---

### Layer 3 — Engineer Activity

**Questions answered:**
- Which teams are actively making flag changes?
- Are any teams showing zero activity over 30/60/90 days?
- Who are the top contributors? (supporting signal, not primary metric)

**API calls:**

```bash
# Account-wide audit log — last 30 days (after = Unix ms timestamp)
AFTER=$(python3 -c "import time; print(int((time.time() - 30*86400)*1000))")
curl "https://app.launchdarkly.com/api/v2/auditlog?after=${AFTER}&limit=200" \
  -H "Authorization: $LD_API_KEY"

# Team-scoped — use for manager views
curl "https://app.launchdarkly.com/api/v2/auditlog?spec=team%2F{teamKey}&after=${AFTER}" \
  -H "Authorization: $LD_API_KEY"

# Member-scoped — individual context only
curl "https://app.launchdarkly.com/api/v2/auditlog?spec=member%2F{memberId}&after=${AFTER}" \
  -H "Authorization: $LD_API_KEY"

# Member list (to resolve IDs to names/teams)
curl "https://app.launchdarkly.com/api/v2/members?limit=100" \
  -H "Authorization: $LD_API_KEY"
```

**Key response fields:**
- `items[].date` — ISO timestamp of the change
- `items[].member._id` — member ID (cross-reference with `/members`)
- `items[].member.email` — email at time of action
- `items[].member.teams[]` — teams the member belonged to (used for rollup)
- `items[].kind` — type of action (`flag`, `environment`, `project`, etc.)
- `items[].description` — human-readable summary of the change

**Design principle:** Report at team level first. Individual data is supporting context for managers only — define which teams/roles are in scope and document legitimate non-use to make the mandate defensible.

---

### Governance Hygiene

**Questions answered:**
- How many flags have no maintainer (orphaned)?
- How many flags lack a description (discoverability gap)?
- Which flags are ready to archive or remove from code?

**API calls:**

```bash
# Full flag list — filter client-side for missing maintainer / description
curl "https://app.launchdarkly.com/api/v2/flags/{projectKey}?limit=200" \
  -H "Authorization: $LD_API_KEY"

# With archive readiness signals
curl "https://app.launchdarkly.com/api/v2/flags/{projectKey}?expand=archiveChecks&limit=200" \
  -H "Authorization: $LD_API_KEY"
```

**Key response fields:**
- `items[].maintainerTeamKey` — null = no team owner
- `items[].description` — empty string = no description
- `items[].archived` — already archived (exclude from active counts)
- `items[].deprecated` — flagged for deprecation
- `items[].readyToArchive` — (with `?expand=archiveChecks`) safe to archive
- `items[].readyForCodeRemoval` — code references have been cleaned up

---

## Pagination

All list endpoints support `limit` and `offset`. Page through large projects:

```bash
# Page 1
curl "https://app.launchdarkly.com/api/v2/flags/{projectKey}?limit=200&offset=0" \
  -H "Authorization: $LD_API_KEY"

# Page 2
curl "https://app.launchdarkly.com/api/v2/flags/{projectKey}?limit=200&offset=200" \
  -H "Authorization: $LD_API_KEY"
```

The dashboard automatically pages through all results up to 2,000 items per resource type.

---

## Setting `applicationId` in the SDK

This is the highest-leverage prerequisite. Without it, Layer 2 has no data.

**Node.js server-side SDK:**
```javascript
const ld = require('@launchdarkly/node-server-sdk');
const client = ld.init(process.env.LD_SDK_KEY, {
  application: {
    id: 'playback-svc',
    version: process.env.APP_VERSION  // e.g. git SHA or semver
  }
});
```

**Go server-side SDK:**
```go
config := ld.Config{
    Application: ldconfig.ApplicationInfo{
        ID:      "playback-svc",
        Version: os.Getenv("APP_VERSION"),
    },
}
```

**React / browser SDK:**
```javascript
const client = LDClient.initialize(process.env.REACT_APP_LD_CLIENT_KEY, context, {
  application: {
    id: 'pandora-web',
    version: process.env.REACT_APP_VERSION
  }
});
```

**Best practice:** Inject both values via the Platform team's shared SDK wrapper so every service picks them up automatically — not per-team manual work.

---

## Extending the dashboard

The tool is a single HTML file. To customise:

- **Add a project dropdown** — call `GET /api/v2/projects` on load and populate a `<select>` with the returned keys
- **Multi-project rollup** — loop the flag and status calls across projects and aggregate counts
- **Schedule as a report** — run `node fetch-ld.js > report.json` in CI and commit the output as a static data file; the HTML can load it with `fetch('./report.json')`
- **Embed in Notion / Confluence** — export rendered HTML with static data baked in

---

## Files

| File | Purpose |
|---|---|
| `index.html` | The dashboard tool — open directly or host as a static page |
| `README.md` | This file — API reference and usage guide |
| `Pandora_LD_Mandate_Visibility.pptx` | Reference inspiration — original mandate visibility deck (gitignored, kept locally only) |
