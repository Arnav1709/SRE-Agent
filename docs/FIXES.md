# FIXES — OpsCrew doc audit (v3.0 → v3.1)

> Everything found wrong during the audit and what was done about it. Severity: 🔴 Critical (would not run / false claim) · 🟠 High (wrong but recoverable) · 🟡 Medium · 🔵 Low.
>
> **Method:** every Coral claim was checked against the **real installed manifests** at `/home/arnav/Desktop/coral/sources/core/*/manifest.yaml` (verified June 2026), not from memory. Findings marked “verified” were confirmed by reading the manifest.
>
> **New authoritative docs created:** [`coral_integration_spec.md`](./coral_integration_spec.md), [`ARCHITECTURE_DECISIONS.md`](./ARCHITECTURE_DECISIONS.md), [`FEATURE_MANIFEST.md`](./FEATURE_MANIFEST.md), and [`../master_prompt.md`](../master_prompt.md).

---

## A. Coral correctness (the cross-source SQL would not run) — verified

| # | Sev | Found | Fix | Where |
|---|---|---|---|---|
| A1 | 🔴 | `FROM github.pull_requests` — **no such table** (verified: the table is `github.pulls`; `pull_requests` only appears as nested *column* names). | Replaced all `pull_requests` SQL with `github.pulls` (req filters `owner`+`repo`). | PRD §4, HLD §4.1, coral_integration_spec §1 |
| A2 | 🔴 | Org-wide `github.commits` / `pulls` scans. Verified: both **require `owner`+`repo`** — you cannot scan the whole org in one query. | Fan out per repo via the Service Catalog, or use `github.search_commits(q=>…)` (Search API, 30 req/min). | coral_integration_spec §1, §4; PRD §4 |
| A3 | 🔴 | Join key `pd.service__name`. Verified column is **`service_name`** (single underscore) / `service__summary`. | Corrected column name everywhere. | PRD §4, HLD §10.1 |
| A4 | 🔴 | `pd.assigned_to = g.author`. Verified: column is **`assigned_user_names`** (an *array* of PD display names); and GitHub login ≠ PD user — **no shared key**. | Added **Identity Resolver** (email-based); people-joins route through it; missing bridge → low-confidence. | coral_integration_spec §5, ADR-004, HLD §3.3 |
| A5 | 🔴 | `github.commits.committed_date` used for after-hours. Verified date column is **`commit__author__date`**; no `committed_date`. | Corrected column; after-hours computed in Python with tz. | PRD §4, coral_integration_spec §1 |
| A6 | 🟠 | `reviews_count = 0` on PRs. Verified: **not a column** on `pulls`. | Review state comes from the per-PR reviews endpoint / `requested_reviewers`; age+review derived in Python. | HLD §4.1, coral_integration_spec §1 |
| A7 | 🔴 | `datadog.events` / `datadog.metrics` queried without time filters. Verified: `events` **requires `start`+`end`**; `metrics` **requires `query`+`start`+`end`**. | Always supply required filters; `query` is a real DD metric-query string; window computed in Python. | coral_integration_spec §1–§2 |
| A8 | 🟠 | `slack.messages` used for org-wide “repeated questions”. Verified: **requires `channel`** (an ID) — no global search; only `user_id` (no name). | Scope to the service’s channel(s) from the catalog; resolve `channel name→id`, `user_id→users`. | coral_integration_spec §1, ADR-012 |
| A9 | 🟠 | `linear.issues` / `linear.cycles`. Verified: **neither exists**; issues are `linear.team_issues` (**requires `team_id`**); no story-points/blocked column. | Use `team_issues`; relabel “sprint overcommitment (story points)” → open/blocked load via `state_name`+counts. | coral_integration_spec §1, ADR-012 |
| A10 | 🟠 | StatusGator treated as a global “is Stripe down” oracle. Verified: all tables **require `board_id`**; it’s *your* board of monitors. | Catalog carries `board_id`+monitors; `statusgator.history` gives the real status timeline (✅ feasible with setup). | coral_integration_spec §1 |
| A11 | 🟠 | Notion “runbook per service” table. Verified: only `search` + `data_source_pages` (**requires `data_source_id`**), properties are JSON. | Catalog maps service→`data_source_id`; `last_edited_time` = freshness; titles via `json_get_*`. | coral_integration_spec §1 |
| A12 | 🟠 | Postgres SQL dialect (`NOW() - INTERVAL`, `EXTRACT(EPOCH/HOUR …)`) assumed. Coral is an Arrow/DataFusion-class engine — unverified. | Time windows = required filters as epoch/ISO computed in Python; all date math in the domain layer. | coral_integration_spec §2 |
| A13 | 🟡 | “Single SQL interface … no glue code” overstated. | Softened: no per-API auth/pagination glue, but correlation+identity live in a thin domain layer. | idea.md, ADR-012 |

---

## B. Demo data & runtime model — verified

| # | Sev | Found | Fix | Where |
|---|---|---|---|---|
| B1 | 🔴 | `demo_data/*.json` had **no path into Coral** — all 8 core sources are live-HTTP. The demo literally couldn’t run on demo data. | **Mock API Server** approach (ADR-005). | coral_integration_spec §6, ADR-005, implementation_plan |
| B2 | 🔴 | Implicit assumption you can point Coral at a mock via base_url. Verified: **only GitHub** exposes `base_url` as an input; Datadog partial; **Linear/Slack/Sentry/PagerDuty/Notion/StatusGator hard-code it**. | Vendor + patch the 8 manifests to add `{{input.*_API_BASE}}` (default real URL), `coral source add --file`, point all at one plain-HTTP mock. No TLS/hosts hacks. | coral_integration_spec §6 |
| B3 | 🔴 | FSM `incident_webhook` trigger, but **Coral is pull-only (no webhooks)** and no ingestion was designed. | **Incident Poller** polls `pagerduty.incidents` (new → INVESTIGATING; `resolved_at` → LEARNING). Webhook endpoint optional. Renamed trigger `incident_detected`. | coral_integration_spec §7, ADR-003 |

---

## C. Architecture & internal contradictions

| # | Sev | Found | Fix | Where |
|---|---|---|---|---|
| C1 | 🟠 | **Self-contradiction:** Evidence Verifier `≥0.85, max 2 iters` (PRD/HLD §16) vs `≥0.90 / <0.70 retry ×3` (HLD §7, flow §8, activity §2/§7). | One canonical scheme: `<0.85 → refine(), max 2`; bands `≥0.85`/`0.70-0.85`/`<0.70`. Fixed HLD §7; banners on both diagram docs. | ADR-007; HLD §7; diagrams |
| C2 | 🟠 | **Privacy claim false:** “no external data exfiltration / local-first” while sending PII to **Gemini (cloud)**; SafetyGuard redacted on *output*, after PII already hit the LLM on *input*. | Reframed as **PII-minimizing**; pseudonymize **before** the LLM call; local re-ID map; `LLMPort` allows a local model. | ADR-006; PRD §7 NFR |
| C3 | 🟡 | **Two orchestrators / 4 stateful systems:** Temporal + LangGraph; Redis + PostgresSaver + pgvector + Temporal. | Temporal → optional adapter; default `SchedulerPort` = APScheduler. One Postgres (pgvector + checkpointer + jobstore); Redis = hot cache. | ADR-002, ADR-013; PRD §10; implementation_plan |
| C4 | 🟡 | Startup gate `if missing > 4: raise` ignores *which* sources; `logger.warn` deprecated. | Per-agent capability gating; abort only if a mode has zero runnable agents; `logger.warning`. | coral_integration_spec §8; HLD §10.3 |
| C5 | 🟡 | Budget “redistribute from fast to slow parallel agents” — not feasible live across parallel tasks. | Per-agent guardrail is primary; redistribution limited to sequential phases / refinement. | ADR-011 |
| C6 | 🟡 | Recharts assigned to the live **event timeline** (it does series charts, not Gantt/event streams). | Bespoke `InvestigationTimeline` component; Recharts only for gauges/sparklines/trends. | ADR-009 |
| C7 | 🟡 | **Demo math doesn’t reconcile:** “+25”, “78→92”, “57→82” for the same step. | Canonical: **78 → +14 → 92**; **4 auth incidents/90d**; mock data seeded to match. | ADR-010; activity §9 banner |
| C8 | 🔵 | Embedding model + pgvector dimension unspecified. | Gemini `text-embedding-004` (768) → `vector(768)` cosine index. | ADR-008; PRD §10 |
| C9 | 🔵 | After-hours detection ignored timezones (UTC `EXTRACT(HOUR)`). | tz carried in the identity record; computed in Python. | ADR-004; coral_integration_spec §5 |
| C10 | 🔵 | Identity/Service-Catalog concepts entirely absent though every cross-source query needs them. | Added as first-class components (port + model + service). | HLD §3.3; ADR-001/004 |

---

## D. Doc hygiene

| # | Sev | Found | Fix |
|---|---|---|---|
| D1 | 🔵 | `architecture_improvements.md` linked to stale `…/CoralHackathon/HLD.md` (project is `SRE-Agent`). | Paths fixed to this repo. |
| D2 | 🔵 | Hard reliance on `[[wiki]]` pages + unverifiable counts (“17 concept pages / 28+ papers”). | Demoted to informational inspiration; no build step depends on them (ADR-014). |
| D3 | 🔵 | No single source of truth for Coral usage → every doc re-derived (and re-broke) the SQL. | Centralized in `coral_integration_spec.md`; other docs point to it. |
| D4 | 🔵 | `coral_full_context.md` was the **most accurate** doc (correct core-source list, MCP surface, file-backed-table option). | Left as-is; promoted as the Coral reference. |

---

## E. What was checked and found CORRECT (kept as-is)

- All **8 sources are genuinely Coral core-bundled** (verified: `github, linear, slack, datadog, sentry, pagerduty, notion, statusgator` all present in `sources/core/`). The “zero custom source authoring” claim holds.
- **Sentry** `issues` columns `last_seen` + `project` are real — that SQL was correct.
- **PagerDuty** `incidents` needs **no** required filter — listing incidents works; good basis for the poller.
- The MCP surface (`sql`, `list_tables`, discovery tools) matches reality.
- The clean-architecture / hexagonal / ports-and-adapters skeleton is sound and worth keeping.
- The *engineering ideas* (FSM supervisor, budget awareness, evaluator-optimizer, A-MEM linking, safety tiers, agent metrics) are legitimate and retained — just made buildable.

---

## F. Files touched

| File | Change |
|---|---|
| `coral_integration_spec.md` | **NEW** — ground-truth Coral usage (tables, filters, catalog, identity, mock server, poller). |
| `ARCHITECTURE_DECISIONS.md` | **NEW** — ADR-001…014. |
| `FEATURE_MANIFEST.md` | **NEW** — exhaustive Definition-of-Done checklist (anti-skip backbone). |
| `../master_prompt.md` | **NEW** — subagent orchestration + build ledger protocol. |
| `FIXES.md` | **NEW** — this file. |
| `PRD.md` | Banner; rewrote cross-source SQL §4; privacy NFR §7; tech-stack scheduler/embeddings §10. |
| `HLD.md` | Banner; §3.3 Service Catalog + Identity Resolver (new); §4.1 SQL; §7 thresholds; §10.1 SQL; §10.3 startup gating. |
| `idea.md` | Banner; softened “no glue code”. |
| `implementation_plan.md` | Banner (missing dirs); Resolved-Decisions scheduler + demo-data rows. |
| `flow_and_sequence_diagrams.md` | Banner resolving threshold/webhook/JOIN issues. |
| `activity_diagrams.md` | Banner resolving threshold/webhook/startup/demo-number issues. |
| `architecture_improvements.md` | Reframed wiki refs; fixed stale paths. |
| `coral_full_context.md` | Unchanged (accurate; now the Coral reference). |
