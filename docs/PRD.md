# Product Requirements Document (PRD)

## **OpsCrew — Autonomous Engineering Command Center**

> *A continuous organizational intelligence system that detects delivery risk BEFORE outages, investigates incidents WHEN they happen, and learns organizational patterns AFTER resolution — powered by cross-source reasoning on Coral.*

> [!IMPORTANT]
> **v3.1 correctness pass.** Cross-source SQL, the demo-data path, the trigger model, identity resolution, the privacy stance, and verifier thresholds were corrected against the real Coral manifests. Two documents are now authoritative and override anything here that conflicts:
> - [`coral_integration_spec.md`](./coral_integration_spec.md) — verified tables, required filters, Service Catalog, mock-server demo path.
> - [`ARCHITECTURE_DECISIONS.md`](./ARCHITECTURE_DECISIONS.md) — ADR-001…014 for every cross-cutting fix.
> See [`FIXES.md`](./FIXES.md) for the full changelog.

---

## 1. Executive Summary

**OpsCrew** is a closed-loop, multi-agent engineering operations intelligence system built on [Coral](https://withcoral.com) and orchestrated by LangGraph. It operates in three continuous modes:

| Mode | Trigger | Purpose |
|------|---------|---------|
| **🛡️ PREVENT** | Continuous / scheduled | Detect delivery risk, burnout, knowledge silos, and reliability drift before incidents |
| **🔥 INVESTIGATE** | Incident detected | Parallel war-room investigation with temporal causality, deploy correlation, and third-party dependency checks |
| **🧠 LEARN** | Incident resolved | Generate postmortems, mine recurring patterns, coach reliability improvements, update organizational memory |

These three modes form a **closed loop**: Learn feeds preventive signals back into Prevent, which detects risk earlier, which reduces future incidents, which produces better learnings. This is not three products glued together — it is **one continuous organizational intelligence system**.

### Why Coral Is Essential

Coral is not decorative in this architecture. It is the **central nervous system**:

- **Cross-source JOINs** power every non-trivial insight (deploy → error spike → Slack escalation → incident)
- **Temporal correlation** across GitHub, PagerDuty, Sentry, and Slack creates the investigation timeline
- **Organization-wide relational reasoning** enables burnout detection, knowledge silo mapping, and pattern mining
- **Single SQL interface** over 8 live sources eliminates brittle glue code and keeps agents focused on analysis, not data wrangling

Without Coral, you'd need custom API integrations for each source, manual pagination, separate auth flows, and no cross-source JOINs. The system wouldn't exist.

---

## 2. Problem Statement

### The Reactive Trap

Engineering organizations are stuck in a reactive cycle:

```
Outage → Scramble → Fix → Postmortem (maybe) → Forget → Repeat
```

**No system connects the full loop:**

| Phase | Current Tools | What's Missing |
|-------|--------------|----------------|
| **Before** | Dashboards, sprint boards | No predictive risk, no burnout detection, no silo alerts |
| **During** | PagerDuty + war rooms | No automated investigation, no temporal correlation, no root cause synthesis |
| **After** | Google Docs postmortems | No pattern mining, no organizational memory, no feedback into prevention |

### The Gap

- **Incident tools** (PagerDuty, OpsGenie) know *that* something broke, but not *why the organization was set up to fail*
- **Project tools** (Linear, Jira) know task status, but not *which stalled work is creating systemic risk*
- **Communication tools** (Slack) contain organizational context, but it's trapped in unstructured threads
- **Code tools** (GitHub) see changes, but not *who is overloaded, siloed, or burning out*

Nobody joins these signals into **operational causality**, **organizational risk**, **delivery prediction**, and **engineering health**.

### Target Users

| Persona | Primary Mode | Key Value |
|---------|-------------|-----------|
| **Engineering Manager** | 🛡️ Prevent | Sprint risk visibility, team health monitoring |
| **SRE / On-Call Engineer** | 🔥 Investigate | Automated war-room, temporal timeline, RCA synthesis |
| **Staff/Principal Engineer** | 🧠 Learn | Pattern detection, architectural recommendations |
| **VP of Engineering** | All three | Organizational health dashboard, predictive delivery confidence |

---

## 3. Product Vision

### Vision Statement

> OpsCrew is an **Autonomous Engineering Command Center** — a closed-loop intelligence system that continuously monitors organizational health, predicts engineering risk, investigates incidents with parallel agents, and learns from every resolution to make the organization stronger over time.

### Positioning

| ❌ Not This | ✅ This |
|------------|---------|
| An incident bot | A continuous organizational intelligence system |
| An engineering dashboard | A predictive risk & causality engine |
| An AI copilot | An autonomous multi-agent operations crew |
| A postmortem tool | An organizational memory that learns and prevents |

### The Winning Pitch

> *"An autonomous engineering operations crew that continuously monitors organizational health, predicts engineering risk, investigates incidents, and recommends actions using cross-source reasoning powered by Coral."*

---

## 4. Data Sources

### 8 Sources, Deeply Integrated

| Source | Coral Status | Modes Used | Purpose |
|--------|-------------|------------|---------|
| **GitHub** | ✅ Core | 🛡️🔥🧠 | PRs, commits, ownership, review latency, deploy frequency |
| **Linear** | ✅ Core | 🛡️🧠 | Sprint health, blocked issues, velocity, scope creep |
| **Slack** | ✅ Core | 🛡️🔥🧠 | Confusion signals, escalations, after-hours activity, deployment discussions |
| **Datadog** | ✅ Core | 🛡️🔥 | Infrastructure metrics, latency spikes, deploy markers, anomalies |
| **Sentry** | ✅ Core | 🛡️🔥🧠 | Runtime errors, error trends, new vs. resolved, project mapping |
| **PagerDuty** | ✅ Core | 🛡️🔥🧠 | Incidents, response times, escalations, responder load |
| **Notion** | ✅ Core | 🛡️🧠 | Runbooks, documentation coverage, knowledge base freshness |
| **StatusGator** | ✅ Core | 🔥 | Third-party dependency health, external outage correlation |

> [!IMPORTANT]
> All 8 sources are Coral **core bundled sources** — zero custom source authoring required.

### Cross-Source Queries (corrected — verified against real Coral manifests)

> [!WARNING]
> The earlier version of this section used `github.pull_requests` (no such table — it's `github.pulls`), `pd.service__name`/`pd.assigned_to` (real columns are `service_name`/`assigned_user_names`), org-wide JOINs (impossible — tables require `owner`+`repo`/etc. filters), and Postgres date functions (`NOW() - INTERVAL`, `EXTRACT`) unverified on Coral's engine. Cross-source reasoning is **Service-Catalog-driven, with correlation in the domain layer** — see [`coral_integration_spec.md`](./coral_integration_spec.md) §1–§5.

Each source is queried with its **required filters** (resolved from the Service Catalog) and a Python-computed time window; results are correlated in the domain layer. Time math and after-hours logic run in Python, never in SQL.

```sql
-- INVESTIGATE: per-source pulls for the temporal timeline (correlated in Python)
-- deploys: github.pulls REQUIRES owner+repo (from catalog[payments].github)
SELECT number, title, merged_at, user__login
FROM github.pulls
WHERE owner = 'acme' AND repo = 'payments-service' AND state = 'closed'
LIMIT 100;                 -- filter merged_at to the incident window in Python

-- errors: sentry.issues (project filter), last_seen is a real column
SELECT short_id, title, last_seen, count
FROM sentry.issues
WHERE project = 'payments'
LIMIT 100;                 -- filter last_seen to the window in Python

-- alerts: pagerduty.incidents needs NO required filter; column is service_name (not service__name)
SELECT id, created_at, title, service_name, assigned_user_names, resolved_at, status
FROM pagerduty.incidents
LIMIT 50;                  -- filter service_name + created_at in Python

-- external: statusgator.history REQUIRES board_id (+ start_date/end_date)
SELECT monitor_id, status, started_at, ended_at, message
FROM statusgator.history
WHERE board_id = 4471 AND start_date = '2026-05-25' AND end_date = '2026-05-25'
LIMIT 100;
```

```sql
-- PREVENT / Burnout: org-wide signals fan out PER service+repo, then correlate by IDENTITY (email), not by name.
-- after-hours is computed in Python from commit__author__date using each engineer's timezone.
SELECT sha, author, commit__author__email, commit__author__date
FROM github.commits
WHERE owner = 'acme' AND repo = 'payments-service'
LIMIT 200;
-- incidents responded to: pagerduty.incidents (assigned_user_names is an ARRAY of PD display names);
-- map PD user -> email -> github_login via IdentityResolver before correlating.
```

> **Org-wide variant:** for cross-repo analysis use the GitHub Search API via table functions, e.g.
> `SELECT * FROM github.search_commits(q => 'org:acme author-date:>2026-05-06') LIMIT 100;`
> (Search API is limited to 30 req/min — budget for it.)

---

## 5. Feature Requirements by Mode

---

### 🛡️ MODE 1 — PREVENT

*Goal: Detect organizational risk before incidents happen.*

---

#### F1: Delivery Risk Agent (P0)

**Purpose**: Find aging PRs, blocked issues, dependency bottlenecks, stalled reviewers.

**Signals**:
- PRs open > 48h without review (GitHub)
- Linear issues blocked or stalled > 3 days
- Dependency chains where upstream is stalled
- Review queue imbalance (one person reviewing everything)

**Output**:
> *"Checkout service delivery risk: HIGH (78/100)*
> - *3 unresolved infra PRs (oldest: 6 days)*
> - *2 blocked Linear issues depending on auth migration*
> - *Review bottleneck: Engineer X has 12 pending reviews"*

**Acceptance Criteria**:
- [ ] Per-service delivery risk score (0–100)
- [ ] Top 3 contributing factors with specific data points
- [ ] Stalled dependency chains identified across GitHub × Linear

---

#### F2: Burnout Detection Agent (P0)

**Purpose**: Correlate signals of engineer overload across systems.

**Signals**:
- After-hours commits (GitHub — commits outside 9am–6pm)
- PagerDuty on-call overload (incident frequency per person)
- Slack after-hours activity volume
- Sprint overcommitment (Linear — assigned points vs. capacity)

**Output**:
> *"⚠️ Burnout risk detected for Engineer X:*
> - *23 after-hours commits this month (team avg: 4)*
> - *Responded to 7 of 10 team incidents (next highest: 2)*
> - *Active in Slack past midnight on 5 of last 7 days*
> - *Assigned 34 story points vs. team avg of 18"*

**Acceptance Criteria**:
- [ ] Per-engineer burnout risk score
- [ ] Signals from ≥3 sources correlated
- [ ] Recommendations generated (load redistribution, on-call rotation)

---

#### F3: Knowledge Silo Agent (P0)

**Purpose**: Find single-owner services, undocumented systems, concentrated expertise.

**Signals**:
- Commit ownership concentration (GitHub — Gini coefficient per repo)
- PR review monopolies (one person reviewing all PRs in a repo)
- Notion documentation coverage and freshness per service
- Repeated questions in Slack about the same service (onboarding signal)

**Output**:
> *"🔴 Checkout service: Bus Factor = 1*
> - *Engineer X: 82% of commits (90 days), 91% of PR reviews*
> - *Last runbook update: 4 months ago*
> - *3 Slack threads this week asking 'how does checkout auth work?'"*

**Acceptance Criteria**:
- [ ] Bus factor score (1–5) per service
- [ ] Ownership concentration with named individuals
- [ ] Documentation gap identification (Notion freshness)

---

#### F4: Reliability Drift Agent (P1)

**Purpose**: Detect slow degradation — increasing errors, growing deploy frequency, reduced test coverage, flaky CI.

**Signals**:
- Sentry error trend (new issues / week, growing vs. shrinking)
- Deploy frequency anomalies (GitHub merge rate vs. 30-day baseline)
- CI failure rate trending upward (GitHub Actions / checks)
- Datadog metric anomalies (latency, error rate baselines)

**Output**:
> *"⚠️ Payments service reliability drifting:*
> - *Sentry issues: +45% new errors vs. last week*
> - *Deploy frequency: 2.3× above 30-day baseline*
> - *Datadog p99 latency: 340ms → 520ms (7-day trend)"*

**Acceptance Criteria**:
- [ ] Trend detection across ≥2 sources
- [ ] Comparison against historical baselines
- [ ] Drift severity classification (Low / Medium / High)

---

### 🔥 MODE 2 — INVESTIGATE

*Goal: When an outage occurs, agents activate automatically and run parallel investigations.*

---

#### F5: Deploy Correlator Agent (P0)

**Purpose**: Match deploys, commits, and merged PRs to the incident start time.

**Signals**:
- GitHub merged PRs within ±4h of incident start
- GitHub commits within ±2h of incident start
- Datadog deploy events near incident timestamp

**Output**:
> *"🔍 Deploy correlation for INC-2847:*
> - *PR #1923 (auth token rotation) merged 7 minutes before incident start*
> - *3 commits by Engineer X to payments/auth module*
> - *Datadog deploy marker at 12:01 — incident at 12:03"*

**Acceptance Criteria**:
- [ ] Temporal correlation within configurable window
- [ ] Specific PRs, commits, and deploy events identified
- [ ] Confidence score for deploy-as-cause

---

#### F6: Telemetry Agent (P0)

**Purpose**: Analyze logs, metrics, and error spikes during the incident window.

**Signals**:
- Datadog metric anomalies during incident window (latency, error rate, CPU)
- Sentry error spike correlation (new errors appearing at incident time)
- Datadog log patterns (error keywords, stack traces)

**Output**:
> *"📊 Telemetry analysis for INC-2847:*
> - *Latency spike: p99 jumped 340ms → 2,100ms at 12:03*
> - *Sentry: 847 new auth_token_expired errors in 10 minutes*
> - *Datadog: CPU spike on payments-worker pods (78% → 98%)"*

**Acceptance Criteria**:
- [ ] Metric anomalies detected relative to baseline
- [ ] Error spike correlated with incident window
- [ ] Timeline of telemetry events produced

---

#### F7: Internal Context Agent (P1)

**Purpose**: Read Slack threads, Notion docs, and previous incidents for context.

**Signals**:
- Slack messages in service channels during incident window
- Notion runbooks for the affected service
- Previous PagerDuty incidents for the same service

**Output**:
> *"💬 Internal context for INC-2847:*
> - *Slack #payments: 'auth tokens are failing after the deploy' (Engineer Y, 12:05)*
> - *Previous incident INC-2201 (March): same auth module, resolved by rollback*
> - *Runbook exists but last updated 4 months ago — may be stale"*

**Acceptance Criteria**:
- [ ] Relevant Slack threads surfaced with quotes
- [ ] Previous similar incidents identified
- [ ] Runbook existence and freshness checked

---

#### F8: Third-Party Dependency Agent (P1)

**Purpose**: Check if external services are degraded and could be contributing.

**Signals**:
- StatusGator service status for dependencies (Stripe, AWS, Cloudflare, etc.)
- External incident timeline overlap with internal incident

**Output**:
> *"🌐 External dependency check:*
> - *Stripe API: DEGRADED since 11:58 (4 minutes before our incident)*
> - *AWS us-east-1: OPERATIONAL*
> - *Cloudflare: OPERATIONAL*
> - *Correlation: Stripe degradation likely contributing factor"*

**Acceptance Criteria**:
- [ ] All configured external dependencies checked
- [ ] Status timeline correlated with incident window
- [ ] Contributing vs. coincidental classification

---

#### F9: Root Cause Synthesizer Agent (P0)

**Purpose**: Combine all investigation evidence into a unified root cause analysis.

**Input**: Results from Deploy Correlator, Telemetry, Internal Context, and Third-Party Dependency agents.

**Output**: Unified RCA with confidence levels and a **Live Investigation Timeline**:

```
INVESTIGATION TIMELINE — INC-2847 (Payments Service)
─────────────────────────────────────────────────────
11:58  🌐 Stripe API degradation begins
12:01  🚀 PR #1923 (auth token rotation) deployed
12:03  📈 Latency spike: p99 → 2,100ms
12:03  🐛 Sentry: auth_token_expired errors begin (847 in 10 min)
12:05  💬 Slack #payments: "auth tokens failing after deploy"
12:06  🚨 PagerDuty alert triggered
12:08  🌐 Stripe confirms API degradation
12:10  🔄 Rollback recommended

ROOT CAUSE: Compound failure — PR #1923 changed auth token
rotation timing, which interacted with Stripe API degradation
to cause cascading auth failures. Neither alone would have
caused an outage.

CONFIDENCE: HIGH (85%) — 4/4 investigation agents converged
```

**Acceptance Criteria**:
- [ ] Temporal timeline with events from ≥3 sources
- [ ] Root cause synthesis with confidence score
- [ ] Compound vs. single-cause identification
- [ ] Rollback / mitigation recommendation

---

### 🧠 MODE 3 — LEARN

*Goal: After incident resolution, update organizational memory and prevent recurrence.*

---

#### F10: Postmortem Generator Agent (P0)

**Purpose**: Auto-generate structured postmortem from investigation results.

**Output**: Complete postmortem document with:
- Incident summary and timeline
- Root cause analysis
- Impact assessment (duration, affected services, user impact)
- Action items with owners
- What went well / what didn't

**Acceptance Criteria**:
- [ ] Postmortem generated within 60 seconds of resolution
- [ ] All timeline events included with source citations
- [ ] Action items generated with suggested owners

---

#### F11: Pattern Miner Agent (P0)

**Purpose**: Find recurring organizational patterns across incident history.

**Patterns Detected**:
- Same service breaking repeatedly (service reliability pattern)
- Same engineer as bottleneck / sole responder (people pattern)
- Same dependency causing failures (architecture pattern)
- Same time-of-day / day-of-week incidents (operational pattern)
- Similar error signatures across different services (code pattern)

**Output**:
> *"🔍 Pattern detected: Payments service has had 4 incidents in 90 days, all involving the auth module. Engineer X was sole responder for 3/4. The auth module has a bus factor of 1 and no runbook. Recommendation: This is a systemic risk, not a series of unrelated incidents."*

**Acceptance Criteria**:
- [ ] Recurring patterns identified across ≥3 incidents
- [ ] Root cause category (people / architecture / process / code)
- [ ] Pattern feeds back into Prevent mode risk scores

---

#### F12: Reliability Coach Agent (P1)

**Purpose**: Generate actionable recommendations to prevent recurrence.

**Recommendation Categories**:
- **Ownership**: Redistribute ownership, pair programming rotation
- **Documentation**: Create/update missing runbooks
- **Testing**: Add test coverage for failure scenarios
- **Architecture**: Reduce single points of failure
- **Process**: Improve deploy gates, review requirements

**Output**:
> *"📋 Reliability recommendations for Payments service:*
> 1. *Redistribute auth module ownership (currently bus factor = 1)*
> 2. *Create incident runbook for auth token failures (none exists)*
> 3. *Add integration tests for Stripe API degradation scenarios*
> 4. *Implement deploy canary for payments service*
> 5. *Reduce PR review bottleneck — rotate review duty"*

**Acceptance Criteria**:
- [ ] ≥3 actionable recommendations per incident
- [ ] Recommendations linked to specific evidence
- [ ] Priority ranking based on impact

---

## 6. The Closed Loop

This is what makes the system **autonomous** rather than reactive:

```
┌──────────────────────────────────────────────────────────┐
│                                                          │
│   🧠 LEARN                          🛡️ PREVENT           │
│   Pattern Miner discovers:          Risk scores update:  │
│   "auth module = systemic risk"  →  Payments risk +25%   │
│   Reliability Coach recommends:     Burnout Agent flags: │
│   "redistribute ownership"      →  Engineer X overloaded │
│                                                          │
│         ▲                                  │             │
│         │                                  ▼             │
│         │                                                │
│   🔥 INVESTIGATE                                         │
│   When next incident hits:                               │
│   - Historical context pre-loaded                        │
│   - Known patterns surfaced immediately                  │
│   - Resolution from past incidents suggested             │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

**Learn → Prevent**: Pattern Miner outputs feed directly into risk score computation. Known problematic services get elevated baseline risk.

**Learn → Investigate**: Organizational memory means the next incident for the same service starts with context — "this service has had 4 auth-related incidents, last resolved by rollback."

**Prevent → Investigate**: Risk alerts provide pre-incident context — "this service was already flagged as high-risk 3 days ago due to ownership concentration."

---

## 7. Non-Functional Requirements

| Category | Requirement |
|----------|-------------|
| **Latency** | Prevent mode: full analysis <60s. Investigate mode: timeline in <30s |
| **Accuracy** | All claims verified via Evaluator-Optimizer loop — zero hallucinated metrics |
| **Explainability** | Every score, prediction, and recommendation includes evidence chain |
| **Privacy** | **PII-minimizing** (not air-gapped): Coral runs locally, but synthesis uses a cloud LLM (Gemini). PII is pseudonymized **before** any LLM call (names → `Engineer A/B`, raw quotes summarized); only minimized tabular data leaves the local boundary; `LLMPort` supports a local model for true air-gapped operation. See ADR-006. |
| **Scalability** | Handle orgs with up to 50 repos, 200 engineers |
| **Resilience** | Graceful degradation if 1–2 sources unavailable; FSM prevents invalid state transitions |
| **Real-time** | WebSocket push for investigation timeline updates |
| **Budget Awareness** | Per-agent token/time/query budgets; partial results at 80% budget consumed |
| **Safety** | Input sanitization, output sensitivity classification (LOW/MEDIUM/HIGH/SENSITIVE), PII redaction |
| **Agent Reliability** | Per-agent consistency, robustness, latency, error rate tracked over 30-day rolling window |
| **Crash Recovery** | PostgresSaver durable checkpointing — graphs survive process restarts |

---

## 8. Cross-Cutting Capabilities

### CC1: Budget-Aware Agent Execution

Every agent operates within a budget (`max_tokens`, `max_duration_seconds`, `max_sql_queries`). A `BudgetTracker` wraps all LLM and SQL calls. At 80% consumption, the agent must produce a partial result. The Supervisor can redistribute unused budget from fast agents to slower ones.

### CC2: Evaluator-Optimizer Verification Loop

The Evidence Verifier is not a single pass. When `confidence_score < 0.85`, it sends structured feedback to the originating agent, which refines its claims (max 2 iterations). This transforms evidence verification from passive reporting into active quality improvement.

### CC3: FSM-Based Mode Transitions

The Supervisor operates as an explicit FSM:
```
IDLE → SCANNING → RISK_DETECTED → INVESTIGATING → RESOLVED → LEARNING → IDLE
```
Transitions are triggered by: `risk_threshold_exceeded`, `incident_webhook`, `resolution_event`, `learn_complete`. This enables **automatic mode cascading** — no manual triggers needed.

### CC4: Safety Guardrails

A `SafetyGuard` middleware wraps all agent outputs:
- **Input guard**: Sanitize Coral SQL results for injection patterns (adversarial Slack data)
- **Output guard**: Classify recommendation severity (informational / action-required / sensitive)
- **PII filter**: Redact personal information from burnout reports and Slack quotes

### CC5: A-MEM Pattern Graph

Organizational memory uses linked patterns, not flat vectors. When a new pattern is stored, the Pattern Miner searches for top-5 similar existing patterns and creates explicit links (`causal`, `co-occurring`, `escalation`). The Reliability Coach traverses this graph for deeper coaching.

### CC6: Agent Reliability Metrics

Per-agent metrics tracked automatically: `consistency_score`, `robustness_score`, `avg_latency`, `error_rate`, `token_usage`. Stored in Redis with 30-day rolling window. Supervisor uses these to weight agent outputs in synthesis.

---

## 8. Success Metrics

| Metric | Target |
|--------|--------|
| Risk score → actual incident correlation | ≥70% |
| Investigation timeline generated | <30 seconds from incident trigger |
| Postmortem auto-generated | <60 seconds from resolution |
| Recurring patterns identified | ≥1 per 5 incidents |
| Cross-source JOINs in critical insights | 100% (every non-trivial insight uses ≥2 sources) |

---

## 9. Demo Journey (End-to-End)

The demo tells **one story** across all three modes:

```
ACT 1 — PREVENT
  OpsCrew shows: "Payments service risk is 78/100"
  - aging PRs, single maintainer, rising errors
  - burnout risk for Engineer X
  "This service is set up to fail."

ACT 2 — INVESTIGATE
  Outage hits payments service.
  Agents auto-activate.
  Live investigation timeline appears:
    12:01 deploy → 12:03 latency spike → 12:05 Sentry errors → 12:06 Slack panic
  Root cause synthesized: compound failure (deploy + Stripe degradation)
  "Here's exactly what happened and why."

ACT 3 — LEARN
  Incident resolved.
  Postmortem auto-generated.
  Pattern Miner: "This is the 4th auth-related incident. Systemic risk."
  Reliability Coach: "Redistribute ownership. Create runbook. Add canary."
  Risk scores updated — next time, Prevent catches it earlier.
  "The system just got smarter."
```

---

## 10. Technology Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| **Data Plane** | Coral (Rust, MCP) | Unified SQL over 8 sources, cross-source JOINs |
| **Agent Orchestration** | LangGraph (Python) | Multi-agent: branching, parallel, shared state, retries |
| **LLM** | Gemini 2.5 Pro / Flash | Pro for analysis/synthesis, Flash for verification |
| **Runtime** | Python 3.12+ | LangGraph ecosystem |
| **State & Memory** | Redis | Agent state, organizational memory, session management |
| **Vector Search** | pgvector | Incident similarity matching, pattern retrieval |
| **Frontend** | Next.js | Engineering Command Center UI |
| **Real-time** | WebSockets | Live investigation timeline updates |
| **Charts** | Recharts | Risk dashboards, timelines, trend visualizations |
| **Background Jobs** | APScheduler (default) behind `SchedulerPort`; Temporal optional | Scheduled Prevent scans + **incident poller** (Coral is pull-only; no webhooks — see ADR-003). Temporal is a swappable adapter, not required (ADR-002). |
| **Embeddings** | Gemini `text-embedding-004` (768-dim) | Incident/pattern vectors in pgvector `vector(768)` (ADR-008) |
| **Observability** | LangSmith | Agent tracing, debugging, latency monitoring |

---

## 11. Risks & Mitigations

| Risk | Impact | Mitigation |
|------|--------|------------|
| API rate limits during demo | High | Coral rate limiting + cached results + LIMIT clauses + budget-aware query throttling |
| LLM hallucinating metrics | High | Evaluator-Optimizer loop: Evidence Verifier re-queries and sends feedback for agent refinement (max 2 iterations) |
| Insufficient demo data density | Medium | Well-populated demo org with realistic history across all 8 sources |
| Mode transitions feel disconnected | High | FSM Supervisor auto-cascades: Prevent → Investigate → Learn without manual triggers |
| Scope creep | High | One polished demo journey, infrastructure supports full vision |
| Runaway agent costs | Medium | Budget-aware execution: per-agent token/time/query limits, partial results at 80% |
| Sensitive data exposure | High | SafetyGuard middleware: PII redaction, output sensitivity classification, input sanitization |
| Agent quality degradation over time | Medium | Agent Reliability Metrics: consistency, robustness, error rate tracked per agent over 30-day window |

---

*Document Version: 3.0 — May 26, 2026*
