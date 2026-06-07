# Coral Integration Spec — Ground Truth

> **Status: AUTHORITATIVE.** This document is the single source of truth for *how OpsCrew talks to Coral*. It is written against the **real, installed** Coral source manifests at `/home/arnav/Desktop/coral/sources/core/` (verified June 2026). Where the PRD / HLD / diagrams contain SQL that disagrees with this document, **this document wins** and the other docs are being corrected to match.
>
> **Rule for every agent/subagent that writes a Coral query:** never invent a table or column name. Verify it first against the manifest:
> ```bash
> grep -nE "^\s+- name: <table>$" /home/arnav/Desktop/coral/sources/core/<source>/manifest.yaml
> ```
> or at runtime via `describe_table` / `list_columns`.

---

## 0. Why this document exists

The original PRD/HLD assumed Coral behaves like a Postgres database you can run arbitrary cross-source JOINs against. It does not. Coral is a **SQL-over-HTTP translation runtime**: every table maps to one or more REST endpoints, and **most tables have *required filters*** that become path/query parameters. You cannot "scan the whole org" in one query — you must supply the filters the underlying API requires.

This changes three things fundamentally:

1. **You need a Service Catalog** (§3) — a config object that maps each *logical service* (e.g. `payments`) to its per-source identifiers (`owner/repo`, `pagerduty service_id`, `slack channel id`, `sentry project`, `datadog tag`, `linear team id`, `notion data source id`, `statusgator monitor`). Agents read the catalog to know *which filters to pass to which source*.
2. **Cross-source correlation happens in the agent, not (only) in one SQL JOIN** (§4). Each source is queried with its required filters + a time window; results are correlated in Python (or in a bounded SQL JOIN where both sides' filters are satisfiable).
3. **Identity must be resolved explicitly** (§5). GitHub login ≠ PagerDuty user ≠ Slack `user_id` ≠ Linear assignee. There is no shared key in the data. We resolve on **email** where available, with a config override map.

---

## 1. Verified table reference (the tables OpsCrew actually uses)

Legend: **Req** = required filters (must appear in `WHERE`). ✅ = verified present. Names are exact.

### GitHub (`github`) — 369 tables, HTTP, base overridable via `GITHUB_API_BASE`

| Logical need | ✅ Real table / function | Req filters | Key columns (verified) | Notes |
|---|---|---|---|---|
| Pull requests | `github.pulls` | `owner`, `repo` | `state`, `created_at`, `updated_at`, `merged_at`, `user__login`, `title`, `number`, `draft` | **There is NO `github.pull_requests` table.** PRD/HLD used a non-existent name. |
| Commits | `github.commits` | `owner`, `repo` | `sha`, `author` (login), `commit__author__date`, `commit__author__email`, `commit__message` | **Requires owner+repo — no org-wide scan.** Date is `commit__author__date`, *not* `committed_date`. |
| PR reviews | reviews endpoint (separate) | `owner`,`repo`,`pull_number` | — | Review count is **not** a column on `pulls`. `reviews_count = 0` (PRD) is invalid; fetch reviews per-PR or infer from `requested_reviewers`. |
| Repo list | `github.user_repos` (no filter), `github.org_repos` (`org`) | none / `org` | `name`, `owner__login` | Use to enumerate repos for per-repo fan-out. |
| Org-wide search | `github.search_commits(q=>…)`, `github.search_issues(q=>…)`, `github.search_repositories(q=>…)` | function arg `q` | varies | **This is the correct org-wide primitive.** GitHub Search API, **30 req/min** limit — budget for it. e.g. `SELECT * FROM github.search_commits(q => 'org:acme author-date:>2026-05-01') LIMIT 100`. |

### PagerDuty (`pagerduty`) — 112 tables, HTTP, base hard-coded (see §6)

| Logical need | ✅ Real table | Req filters | Key columns (verified) | Notes |
|---|---|---|---|---|
| Incidents (list/search) | `pagerduty.incidents` | **none required** | `id`, `created_at`, `status`, `urgency`, `title`, `service_id`, `service_name`, `service__summary`, `assigned_user_ids`, `assigned_user_names`, `resolved_at`, `resolved_by_user_name` | Optional filters: `service_ids[]`, `statuses[]`, `date_range`, `team_ids[]`, `user_ids[]`. Column is `service_name` (single underscore) / `service__summary` — **not `service__name`**. |
| Assignee | column `assigned_user_names` (array) | — | — | PRD's `assigned_to` does not exist; it's `assigned_user_names` and it's an **array of PD display names**, not a GitHub login. |
| Services | `pagerduty.services` | none | `id`, `name` | Map `service_name` ↔ logical service via the catalog. |
| Users | `pagerduty.users` | none | `id`, `name`, `email` | **`email` is the identity bridge.** |
| Resolution detection | `pagerduty.incidents` + `resolved_at`/`status` | none | — | Poll this for Learn-mode triggering (§7). |

### Sentry (`sentry`) — HTTP, base hard-coded, requires `SENTRY_ORG` input

| Logical need | ✅ Real table | Req filters | Key columns (verified) | Notes |
|---|---|---|---|---|
| Issues / error trend | `sentry.issues` | `project` (optional), `query` (optional) | `id`, `short_id`, `title`, `status`, `level`, `count`, `user_count`, `first_seen`, `last_seen`, `project` | **This part of the PRD was correct** — `last_seen` and `project` exist. Use `query` for `is:unresolved`, time windows. |
| Error events | `sentry.events` | `issue_id` | `id`, `event_id`, `title`, `timestamp`, `environment`, `release`, `issue_id` | Per-issue drill-down. |
| Members (identity) | `sentry.members` | — | `id`, `email`, `name` | email bridge. |

### Datadog (`datadog`) — HTTP, base = `api.{{input.DD_SITE}}` (domain overridable only)

| Logical need | ✅ Real table | Req filters | Key columns (verified) | Notes |
|---|---|---|---|---|
| Events / deploy markers | `datadog.events` | **`start`, `end`** (epoch) | `id`, `title`, `text`, `date_happened`, `host`, `source`, `priority`, `tags` | Deploy markers are `events` filtered by `tags`/`source`. **`start`+`end` are required** — the PRD SQL omitted them and would fail. |
| Metrics (latency/CPU) | `datadog.metrics` | **`query`, `start`, `end`** | `metric`, `scope`, `timestamp`, `value` | `query` is a **Datadog metric query string** (e.g. `avg:trace.http.request.duration{service:payments}`). Agent must construct valid DD query syntax. |
| Logs | `datadog.logs` | `start`, `end` (+`query`) | `message`, `service`, `host`, `status`, `timestamp` | |

### Slack (`slack`) — HTTP, base hard-coded

| Logical need | ✅ Real table | Req filters | Key columns (verified) | Notes |
|---|---|---|---|---|
| Channel messages | `slack.messages` | **`channel`** (id) + optional `oldest`/`latest` (epoch) | `user_id`, `text`, `ts`, `thread_ts`, `reply_count`, `subtype` | **`channel` required and it's an ID, not `#payments`.** Resolve name→id via `slack.channels`. **No author name** — only `user_id`; join `slack.users`. |
| Thread replies | `slack.thread_replies` | `channel`, `thread_ts` | same | |
| Channels | `slack.channels` | none | `id`, `name`, `topic`, `num_members` | name→id resolution. |
| Users (identity) | `slack.users` | none | `id`, `name`, `real_name`, `email` | email bridge. |

> **Consequence:** "repeated questions in Slack about service X" (Knowledge Silo) **cannot** be a global full-text search — `messages` is per-channel. Scope it to each service's channel(s) from the catalog.

### Linear (`linear`) — HTTP, base hard-coded

| Logical need | ✅ Real table | Req filters | Key columns (verified) | Notes |
|---|---|---|---|---|
| Issues | `linear.team_issues` | **`team_id`** | `id`, `identifier`, `title`, `priority`, `state_name`, `assignee_name`, `assignee_email`, `project_id`, `created_at`, `updated_at` | **There is NO `linear.issues` and NO `linear.cycles` table.** Issues are per-team. `assignee_email` is the identity bridge. |
| Project updates / health | `linear.project_updates` | `project_id` | `health`, `body`, `created_at` | Use for delivery-health signal. |
| Teams / Users | `linear.teams`, `linear.users` | none | `id`,`name`,`email` | |

> **Consequence:** "sprint overcommitment (assigned story points vs capacity)" has **no verified points/estimate column** in `team_issues`, and "blocked" is not a boolean — it's encoded in `state_name`/relations. The Delivery Risk + Burnout agents must derive these from `state_name`, issue counts, and `priority`, or the signal must be dropped/relabelled. **Do not claim story-point data we cannot query.**

### Notion (`notion`) — HTTP, base hard-coded

| Logical need | ✅ Real table | Req filters | Key columns (verified) | Notes |
|---|---|---|---|---|
| Find pages/databases | `notion.search` | none | `id`, `object`, `url` | |
| DB schema | `notion.data_source_properties` | `data_source_id` | `name`, `id`, `type` | |
| Runbook pages | `notion.data_source_pages` | `data_source_id` | `id`, `url`, `created_time`, `last_edited_time`, `properties` (JSON) | **No "runbook per service" table.** Map service→`data_source_id` in the catalog; `last_edited_time` gives freshness. Title/owner live inside `properties` JSON (use `json_get_*`). |

### StatusGator (`statusgator`) — HTTP, base hard-coded

| Logical need | ✅ Real table | Req filters | Key columns (verified) | Notes |
|---|---|---|---|---|
| Monitored services (current) | `statusgator.monitors` | **`board_id`** | `service_name`, `service_slug`, `filtered_status`, `unfiltered_status`, `last_message`, `checked_at` | **Not a global "is Stripe down" oracle** — it's *your* board of monitored services. Requires a configured board. |
| Status history (timeline) | `statusgator.history` | **`board_id`**, `start_date`, `end_date` | `monitor_id`, `status`, `started_at`, `ended_at`, `duration`, `message` | ✅ Historical timeline *is* available (refutes a feared gap) — "Stripe DEGRADED since 11:58" is queryable **if** Stripe is a monitor on the board. |
| External incidents | `statusgator.incidents` | **`board_id`** | `name`, `phase`, `severity`, `started_at`, `resolved_at` | |

---

## 2. SQL dialect & time handling

Coral's query surface is an **Apache-Arrow / DataFusion-class engine**, *not* PostgreSQL. **Do not assume** `NOW() - INTERVAL '30 days'`, `EXTRACT(EPOCH FROM …)`, or `EXTRACT(HOUR FROM …)` work — they are unverified on this engine and several are Postgres-specific.

**Correct patterns:**

- **Time windows** are passed as the source's required `start`/`end`/`oldest`/`latest`/`date_range` filters, as **epoch seconds or ISO-8601 strings** the underlying API expects. Compute the boundaries in **Python** (`datetime`, `timedelta`) and inject literal values into the SQL.
- For "last 30 days" use a Python-computed epoch literal, or the spec value-source `now_epoch_minus_seconds` where a manifest exposes it — **not** SQL `INTERVAL`.
- **After-hours / hour-of-day / day-of-week math:** do it in Python on the returned timestamps, applying the engineer's timezone (see §5), **never** with `EXTRACT(HOUR …)` in SQL.
- JSON columns (`Json` type, e.g. Notion `properties`, PagerDuty nested) use Coral's `json_get_str / json_get_int / json_get_*` functions — verified available.
- Always add `LIMIT` and the table's required filters. A query missing a required filter is a hard error, not an empty result.

**Rule of thumb:** SQL is for *selection + projection + cheap aggregation per source*; **correlation, scoring, and temporal math live in the domain layer (Python).**

---

## 3. The Service Catalog (new, required abstraction)

This is the keystone fix. Without it, no cross-source query knows which filters to use.

`config/service_catalog.yaml`:

```yaml
services:
  payments:
    github:      { owner: acme, repo: payments-service }
    pagerduty:   { service_id: PSVC123, service_name: "Payments" }
    sentry:      { project: payments }
    datadog:     { service_tag: "service:payments" }
    slack:       { channel_id: C0PAYMENTS, channel_name: "#payments" }
    linear:      { team_id: TEAM_PAY }
    notion:      { data_source_id: "abc-123" }       # runbook DB
    statusgator: { board_id: 4471, monitors: ["Stripe", "AWS us-east-1"] }
    dependencies: [stripe, aws-us-east-1]            # external deps to check
  checkout:
    github:      { owner: acme, repo: checkout-service }
    # ...
```

- Loaded as a typed domain model `ServiceCatalog` (Pydantic).
- Every agent takes `service: str`, looks up `catalog[service]`, and pulls the per-source filter values from it.
- For demo, this is a static YAML matching the mock data. In production it can be generated from a discovery pass (repos, PD services, Slack channels) + human confirmation.
- **Org-wide Prevent scans** iterate over `catalog.services` and fan out per service (respecting budget + rate limits), rather than attempting a single org-wide JOIN.

---

## 4. Cross-source correlation pattern (replaces the naive JOIN)

The PRD's `FROM github.pull_requests g JOIN pagerduty.incidents pd ON g.repo = pd.service__name` is invalid (wrong table, wrong column, both sides need filters, no shared key). The correct pattern:

```python
def correlate(service, window):
    cat = catalog[service]
    # 1. Per-source pulls, each with its REQUIRED filters from the catalog + time window
    prs       = coral.sql(f"SELECT number,title,merged_at,user__login FROM github.pulls "
                          f"WHERE owner='{cat.github.owner}' AND repo='{cat.github.repo}' "
                          f"AND state='closed' LIMIT 100")           # filter merged_at in Python
    incidents = coral.sql(f"SELECT id,created_at,service_name,assigned_user_names "
                          f"FROM pagerduty.incidents WHERE statuses[]='triggered' LIMIT 100")  # filter service+time in Python
    errors    = coral.sql(f"SELECT title,last_seen,count FROM sentry.issues "
                          f"WHERE project='{cat.sentry.project}' LIMIT 100")
    # 2. Correlate temporally in Python (this is the 'JOIN')
    return TimelineBuilder.merge(prs, incidents, errors, window)
```

**Where a real SQL JOIN is valid:** only when *both* tables' required filters are satisfiable from the catalog in a single statement (e.g. two no-filter tables, or two tables both keyed on the same `service_id` you already hold). Treat SQL JOIN as an optimization, the Python correlation as the contract. Document which agents use which.

---

## 5. Identity resolution (new, required component)

No shared key exists across sources. `IdentityResolver` builds a person graph keyed on **email**:

| Source | Person fields available |
|---|---|
| GitHub | `commit__author__email` (commits), `user__login` (PRs) |
| PagerDuty | `pagerduty.users.email`, `assigned_user_names` |
| Slack | `slack.users.email`, `user_id` |
| Linear | `assignee_email` |
| Sentry | `sentry.members.email` |

- Build `email → {github_login, pd_user_id, slack_user_id, linear_email, display_name, timezone}` once at scan start, cache in Redis (`identity:{email}`).
- A config override (`config/identity_overrides.yaml`) handles people whose emails differ across systems.
- Burnout, Knowledge Silo, and any people-centric cross-source signal **must** go through the resolver. Where an email bridge is missing for a person, mark that correlation **low-confidence** rather than guessing.
- `timezone` (from config/overrides) is required for correct after-hours computation.

---

## 6. Demo data → Coral via a Mock API Server (verified approach)

**Constraint discovered:** only GitHub exposes `base_url` as an input. Datadog is partial (`api.{{DD_SITE}}`). **Linear, Slack, Sentry, PagerDuty, Notion, StatusGator hard-code `base_url`.** So you *cannot* simply override base URLs.

**Chosen approach — vendor + patch the 8 manifests, then point all at one mock:**

1. **`scripts/prepare_coral_sources.sh`** copies the 8 core manifests into `coral_sources/` and patches `base_url:` to a templated input, defaulting to the real URL (so production is unchanged):
   ```yaml
   # before:  base_url: https://api.pagerduty.com
   # after:   base_url: "{{input.PAGERDUTY_API_BASE}}"
   #          inputs.PAGERDUTY_API_BASE: { kind: variable, default: https://api.pagerduty.com }
   ```
   GitHub already has `GITHUB_API_BASE`; Datadog gets a full `DD_API_BASE` override added.
2. **Install the patched sources:** `coral source add --file coral_sources/<src>.yaml` (overrides the bundled schema with identical table/column names).
3. **`mockserver/`** — a single FastAPI app serving `demo_data/*.json`, routed by path prefix per source (`/github/*`, `/pagerduty/*`, …). It implements **only the endpoints the agents call** (the bounded surface in §1), with correct response envelopes, `rows_path`, and pagination headers/params each manifest expects. Auth headers are accepted and ignored.
4. **`.env`** sets all eight `*_API_BASE` to `http://localhost:8900/<src>`. Plain HTTP — **no TLS, no `/etc/hosts`, no MITM certs.**
5. Production: unset the `*_API_BASE` overrides (defaults = real URLs) and provide real credentials. Same agent code, same SQL, zero changes.

**Why not jsonl sources:** that renames schemas (`github_demo.*`) and forces the agents' SQL to diverge from production. The mock-server approach keeps `github.pulls`, `pagerduty.incidents`, etc. **identical** in demo and prod — "Coral is central" stays true and the demo exercises the real query paths.

**Mock surface checklist (must implement):** github `pulls`, `commits`, `search_commits`, `user_repos`; pagerduty `incidents`, `services`, `users`; sentry `issues`, `events`, `members`; datadog `events`, `metrics`; slack `messages`, `channels`, `users`; linear `team_issues`, `teams`, `users`; notion `search`, `data_source_pages`, `data_source_properties`; statusgator `monitors`, `history`, `incidents`. Each must return shapes matching the manifest's `rows_path` + columns.

---

## 7. Trigger model — Coral is PULL-only (no webhooks)

Coral has **no push/webhook capability**. The FSM's `incident_webhook` trigger has no native source. Corrected model:

- **Incident Poller** (the scheduler, ADR-002): every `POLL_INTERVAL` (e.g. 30s) runs
  `SELECT id, status, created_at, resolved_at, service_name FROM pagerduty.incidents WHERE statuses[]='triggered' LIMIT 50`
  Diff against last-seen set in Redis → a **new** incident fires `IDLE/RISK_DETECTED → INVESTIGATING`; a newly **`resolved_at`** incident fires `INVESTIGATING → RESOLVED → LEARNING`.
- **Optional production webhook:** a FastAPI `/webhooks/pagerduty` endpoint can short-circuit the poll latency when a public URL/tunnel exists. It is an *optimization*, not the contract. The poller is always the fallback and is what the demo uses.
- Rename `trigger_type` `"incident_webhook"` → `"incident_detected"` to reflect that detection may come from poll or webhook.

---

## 8. MCP surface (verified)

Coral exposes MCP tools: **`sql`**, **`list_tables`**, **`feedback`**, plus discovery **`search_tables`**, **`describe_table`**, **`list_columns`**. The `CoralAdapter` (implements `DataSourcePort`) wraps `sql`; `CoralSchemaAdapter` (implements `SchemaDiscoveryPort`) wraps the discovery tools. Startup discovery uses `list_tables` then per-required-source a `SELECT … LIMIT 1` health probe.

**Startup gating (corrected):** the original `if len(missing) > 4: raise` is too crude (it ignores *which* sources are missing). Replace with **per-agent capability gating**: each agent declares `required_sources`; at startup, compute `available_sources`, and disable agents whose required sources are absent. Abort only if a mode has **zero** runnable agents. Log `logger.warning` (not deprecated `logger.warn`).

---

## 9. Quick-verify cheatsheet for builders

```bash
CORE=/home/arnav/Desktop/coral/sources/core
# Does a table exist?
grep -nE "^\s+- name: pulls$" $CORE/github/manifest.yaml
# What are its required filters?
sed -n '/- name: pulls$/,/columns:/p' $CORE/github/manifest.yaml | grep -nE "name:|required:"
# What columns does it expose?
sed -n '/- name: incidents$/,/^\s+- name: [a-z]/p' $CORE/pagerduty/manifest.yaml | grep "name:"
# Or at runtime:
coral sql "SELECT column_name,is_required_filter,is_virtual,description
           FROM coral.columns WHERE schema_name='github' AND table_name='pulls'"
```

**If a builder/agent cannot verify a table or column, it must STOP and record the gap in the build ledger — it must not invent a name.**
