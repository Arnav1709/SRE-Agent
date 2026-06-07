
# Architecture Decision Records — OpsCrew (v3.1 corrections)

> These ADRs resolve the design-level flaws found during the doc audit. They **supersede** any conflicting statement in the PRD/HLD/implementation_plan. Each records the original (flawed) position, the decision, and why. Builders and subagents must treat these as binding.

---

## ADR-001 — Cross-source access is Service-Catalog-driven, not free JOINs

**Context.** Coral tables are HTTP-backed with *required filters*. Org-wide JOINs (`github.pull_requests JOIN pagerduty.incidents`) cannot run.

**Decision.** Introduce a first-class **Service Catalog** (`config/service_catalog.yaml` → `ServiceCatalog` domain model) mapping each logical service to per-source identifiers. Agents resolve filters from the catalog and **correlate in the domain layer (Python)**. See [coral_integration_spec.md](./coral_integration_spec.md) §3–§4.

**Consequences.** New config + domain model + a `ServiceCatalogPort`. Prevent scans fan out per service. SQL JOINs allowed only when both sides' required filters are satisfiable.

---

## ADR-002 — Scheduler: APScheduler default behind `SchedulerPort`; Temporal optional

**Context.** The plan specified **Temporal** for scheduled scans. Temporal is a heavyweight distributed server, overlaps with LangGraph's orchestration, and is over-engineered for a single-node periodic scan + poll. Pairing two orchestrators muddies the "who orchestrates" story.

**Decision.** Keep a clean `SchedulerPort`. Default adapter = **APScheduler** (in-process, durable via a Postgres jobstore, zero extra server). Provide a **Temporal adapter as a documented, swappable alternative** for durable distributed workflows. LangGraph orchestrates *agents within a run*; the scheduler only *triggers runs and the incident poller*. Clear separation of concerns.

**Consequences.** Remove Temporal from the required stack and `docker-compose`. `temporalio` becomes an optional extra. The `SchedulerPort` abstraction is the resume-grade flex; the heavyweight server is opt-in. (Choosing the lighter correct tool *and* showing you know when Temporal is warranted is the stronger engineering signal.)

---

## ADR-003 — Trigger model is pull-based (poller), webhook is an optimization

**Context.** Docs show a "PagerDuty webhook" firing INVESTIGATE, but Coral is pull-only and there is no webhook ingestion design.

**Decision.** An **Incident Poller** (run by the scheduler) polls `pagerduty.incidents` every `POLL_INTERVAL` and diffs against Redis to fire FSM transitions for new/resolved incidents. An optional FastAPI `/webhooks/pagerduty` endpoint may reduce latency in production but is never the contract. Rename FSM trigger `incident_webhook` → `incident_detected`. See [coral_integration_spec.md](./coral_integration_spec.md) §7.

**Consequences.** Demo needs no public tunnel. Resolution detection (Learn trigger) = polling `resolved_at`/`status`.

---

## ADR-004 — Identity resolution on email, explicit and confidence-aware

**Context.** People-centric joins assumed a shared `author`/`engineer` key across GitHub/PagerDuty/Slack/Linear. None exists.

**Decision.** `IdentityResolver` builds an `email → {github_login, pd_user_id, slack_user_id, linear_email, display_name, timezone}` map from each source's email field, with a `config/identity_overrides.yaml` for mismatches. People-centric correlations route through it; missing bridges → **low-confidence**, never guessed. See [coral_integration_spec.md](./coral_integration_spec.md) §5.

**Consequences.** Burnout/Knowledge-Silo accuracy now has an honest confidence story. Timezone lives here (fixes after-hours math).

---

## ADR-005 — Demo data via a Mock API Server + patched manifests

**Context.** All 8 core sources are live-HTTP; the `demo_data/*.json` had no path into Coral. Only GitHub's base URL is overridable; 6 of 8 are hard-coded.

**Decision.** Vendor + patch the 8 manifests to add a `*_API_BASE` input (default = real URL), install via `coral source add --file`, and serve `demo_data/*.json` from one plain-HTTP `mockserver/`. `.env` points all eight `*_API_BASE` at the mock. Production unsets the overrides → identical code/SQL against real APIs. See [coral_integration_spec.md](./coral_integration_spec.md) §6.

**Consequences.** New `scripts/prepare_coral_sources.sh`, `mockserver/`, `coral_sources/`. "Coral is central" is preserved (real schemas in demo and prod).

---

## ADR-006 — Privacy stance is "PII-minimizing", redaction moves to the LLM input boundary

**Context.** Docs claimed "no external data exfiltration / local-first privacy" while using **Gemini (cloud)** for synthesis, and SafetyGuard redacted PII on *output* — after raw names/Slack quotes had already been sent to Gemini on *input*.

**Decision.** Be honest: OpsCrew is **PII-minimizing**, not air-gapped. (1) Pseudonymize/redact PII (names → stable `Engineer A/B`, raw Slack quotes → summarized/escaped) **before** any cloud LLM call, inside `_synthesize()`'s prompt construction; keep a local re-identification map (Redis) to restore display names in the UI only. (2) Only computed, minimized tabular data reaches the LLM — never raw API payloads. (3) `LLMPort` permits a **local model adapter (e.g. Ollama)** for true local-first; document it as the air-gapped option. Drop the absolute "no exfiltration" claim; state the real data-flow.

**Consequences.** `SafetyGuard` gains an input/pseudonymize step invoked pre-LLM; the post-LLM guard handles severity classification + final-output checks. Privacy NFR reworded.

---

## ADR-007 — One canonical Evidence-Verifier threshold scheme

**Context.** Docs contradicted themselves: `≥0.85, max 2 iterations` (PRD CC2 / HLD 16.2 / diagrams §11) vs `≥0.90 / 0.70–0.89 / <0.70 retry ×3` (HLD §7 / diagrams §8).

**Decision.** Canonical scheme (everywhere):
- Verifier samples 20–30% of numeric/temporal/relational claims, re-queries, compares (±5% tolerance).
- `confidence = verified / sampled`.
- **Loop trigger:** `confidence < 0.85` → emit `VerificationFeedback`, agents `refine()`, re-verify. **Max 2 refinement iterations.**
- **Final disposition:** `≥0.85` PASS · `0.70–0.85` PASS-WITH-CAVEATS (after loop) · `<0.70` FLAGGED/low-confidence (surface flagged claims, never silently drop).

**Consequences.** Delete the 0.90/0.70/×3 scheme from HLD §7 and flow diagrams §8. Single constant `VERIFY_THRESHOLD = 0.85`, `MAX_REFINE_ITERS = 2`.

---

## ADR-008 — Embeddings: Gemini `text-embedding-004`, pgvector `vector(768)`

**Context.** Embedding model and pgvector dimension were unspecified.

**Decision.** Use Gemini `text-embedding-004` (768-dim) via the embedding adapter. pgvector columns are `vector(768)` with an `ivfflat`/`hnsw` cosine index. Embedding text = `service + error_type + affected_module + symptoms` (incidents) / `pattern_type + services + evidence` (patterns). Swappable behind the port.

**Consequences.** Alembic migration pins `vector(768)`. If the model changes, dimension + index change together.

---

## ADR-009 — Investigation timeline is a custom component; Recharts is for charts only

**Context.** The "killer" live timeline was assigned to Recharts, which renders series charts (line/bar/area), not an event/Gantt stream.

**Decision.** Build a bespoke `InvestigationTimeline` React component (vertical, WebSocket-fed, animated event entries with source icons). Recharts is used only for risk gauges, trend sparklines, and burnout/drift charts.

**Consequences.** Frontend task list distinguishes "timeline component" from "charts".

---

## ADR-010 — Canonical demo numbers (reconcile the narrative)

**Context.** The demo math didn't reconcile: "+25", "78→92", "57→82" all described the same step.

**Decision.** One canonical set, used in every doc and in the seeded mock data:
- **Pre-incident Prevent:** Payments composite risk = **78 / 100 (HIGH)** from four factor scores (delivery, burnout, silo, drift).
- **Incident:** compound failure (deploy PR #1923 + Stripe degradation). Timeline anchors: `11:56` PR merged, `12:01` deploy marker, `12:03` latency spike + Sentry errors, `12:05` Slack escalation, `12:06` PagerDuty alert, `11:58` Stripe degraded (external).
- **Post-Learn:** systemic-pattern `baseline_adjustment = +14` → next scan = **92 / 100 (CRITICAL)**.
- Pattern Miner: **4 auth incidents / 90 days** (3 historical in pgvector + current). The mock `pagerduty/incidents.json` must contain exactly these 4.

**Consequences.** Replace all "+25 / 57 / 82 / other deltas" with `78 → +14 → 92`. Seed mock data to match. The Evidence Verifier re-checks these counts, so the data must be internally consistent.

---

## ADR-011 — Budget redistribution is intra-mode and cooperative (scoped down)

**Context.** "Supervisor redistributes unused budget from fast agents to slow ones" is hard across truly-parallel agents.

**Decision.** Each agent enforces its own `AgentBudget` (token/time/query) and yields a `partial=True` result at 80%. **Redistribution is limited to *sequential* phases** (e.g. extra budget granted to Root Cause Synthesizer after parallel investigators finish, or to a refinement iteration) — not live transfer between concurrently-running agents. The per-agent guardrail is the primary, verifiable mechanism.

**Consequences.** Honest, testable budgeting. The Supervisor computes leftover budget after a parallel barrier and grants it to the next sequential node.

---

## ADR-012 — Claims about capability must match queryable data

**Context.** Several "signals" assumed data Coral cannot return (Linear story points; Slack global search; StatusGator as global oracle; GitHub `reviews_count`).

**Decision.** Every advertised signal must trace to a verified table+column (coral_integration_spec §1) or be **relabelled/dropped**. Specifically: Linear "sprint overcommitment via story points" → "open/blocked issue load via `state_name` + counts"; Slack "repeated questions" → scoped to the service channel; StatusGator → board-scoped monitors; GitHub PR-review bottleneck → derived from reviews endpoint or `requested_reviewers`, not a `reviews_count` column. The "no glue code" line is softened to "one SQL interface; correlation/identity handled in a thin domain layer."

**Consequences.** PRD acceptance criteria updated to only promise what is queryable.

---

## ADR-013 — Stack & state ownership (reduce redundancy)

**Context.** Four stateful systems (Redis + PostgresSaver + pgvector + Temporal) with overlapping roles.

**Decision.** Clear ownership:
- **PostgreSQL** = pgvector (org memory) **+** LangGraph `PostgresSaver` checkpointer **+** APScheduler jobstore. One Postgres, three schemas.
- **Redis** = hot operational cache only (risk scores, identity map, mode/session state, poller dedup sets, agent-metrics rolling window).
- **Temporal** = removed from defaults (ADR-002).

**Consequences.** `docker-compose` = Postgres + Redis (+ optional Temporal profile). Simpler, still production-shaped.

---

## ADR-014 — Drop hard dependency on unverifiable research references

**Context.** `architecture_improvements.md` cited `[[wiki]]` pages and "17 concept pages / 28+ papers", and linked to a stale `…/CoralHackathon/` path.

**Decision.** Keep the *engineering ideas* (budget awareness, evaluator-optimizer, A-MEM linking, FSM, safety tiers) as first-class, self-contained design — they are sound. Demote the wiki citations to an "inspiration (informational)" footnote and fix paths to `SRE-Agent`. No builder step may depend on a `[[wiki]]` page existing.

**Consequences.** `architecture_improvements.md` reframed; counts removed.
