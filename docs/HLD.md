# High-Level Design (HLD)

## **OpsCrew — Autonomous Engineering Command Center**

> *Architecture, component design, data flow, and technology decisions for a 3-mode closed-loop engineering intelligence system powered by Coral and LangGraph.*

> [!IMPORTANT]
> **v3.1 corrections apply.** Two new components are mandatory and were missing here: a **Service Catalog** (maps each service to per-source filters) and an **Identity Resolver** (email-based person graph) — without them the cross-source SQL in this doc cannot run. The scheduler is **APScheduler behind `SchedulerPort`** (not Temporal), triggers are **pull/poller-based** (Coral has no webhooks), and the single verifier threshold is **0.85 / max 2 iters**. Authoritative: [`coral_integration_spec.md`](./coral_integration_spec.md) and [`ARCHITECTURE_DECISIONS.md`](./ARCHITECTURE_DECISIONS.md). Inline SQL below is illustrative; use real table names (`github.pulls`, not `github.pull_requests`; `pagerduty.incidents.service_name`, not `service__name`).

---

## 1. System Overview

OpsCrew is a **closed-loop, multi-agent engineering intelligence system** with three operating modes that share a unified data plane (Coral), a shared organizational memory, and a common orchestration framework (LangGraph).

```
                    ┌─────────────────────────┐
                    │     PREVENT             │
                    │  Continuous risk        │──── feeds into ────┐
                    │  detection              │                    │
                    └──────────┬──────────────┘                    │
                               │                                    │
         ┌─────────────────────▼─────────────────────┐              │
         │              INVESTIGATE                  │              │
         │  Parallel war-room agents                 │              │
         │  Temporal causality timeline              │              │
         └─────────────────────┬─────────────────────┘              │
                               │                                    │
                    ┌──────────▼───────────────┐                    │
                    │     LEARN                │                    │
                    │  Postmortem, patterns,   │──── feeds back ────┘
                    │  reliability coaching     │
                    └──────────────────────────┘
```

### Architectural Principles

| Principle | Rationale |
|-----------|-----------|
| **Coral as the single data plane** | All source access via Coral SQL — no direct API calls |
| **Closed-loop intelligence** | Learn outputs feed Prevent inputs; system improves over time |
| **FSM-driven mode transitions** | Explicit state machine enables automatic cascading: Prevent → Investigate → Learn |
| **Genuine multi-agent specialization** | Each agent owns a distinct domain with specific SQL patterns |
| **Evidence-first verification** | Evaluator-Optimizer loop: claims verified and refined before reaching user |
| **Budget-aware execution** | Per-agent token/time/query budgets prevent runaway costs |
| **Temporal-first investigation** | Investigation mode builds timeline, not just summary |
| **Safety co-designed with capability** | Input sanitization, output classification, PII redaction built in |
| **Local-first privacy** | Coral runs locally; data stays on the machine |
| **Mode-aware orchestration** | LangGraph state graph adapts behavior based on FSM state |

---

## 2. High-Level Architecture

```
┌──────────────────────────────────────────────────────────────────────────┐
│                         PRESENTATION LAYER                              │
│                                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │               Next.js — Engineering Command Center              │    │
│  │                                                                 │    │
│  │  ┌──────────────┐  ┌────────────────┐  ┌───────────────────┐  │    │
│  │  │  🛡️ Prevent   │  │  🔥 Investigate │  │  🧠 Learn          │  │    │
│  │  │  Dashboard   │  │  War Room      │  │  Insights Board   │  │    │
│  │  │              │  │                │  │                   │  │    │
│  │  │ Risk Scores  │  │ Live Timeline  │  │ Postmortems       │  │    │
│  │  │ Bus Factors  │  │ Root Cause     │  │ Patterns          │  │    │
│  │  │ Burnout Alerts│ │ Dependencies  │  │ Recommendations   │  │    │
│  │  └──────────────┘  └────────────────┘  └───────────────────┘  │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                           │ WebSocket + REST                            │
└───────────────────────────┼──────────────────────────────────────────────┘
                            │
┌───────────────────────────┼──────────────────────────────────────────────┐
│                           ▼     ORCHESTRATION LAYER                     │
│                                                                          │
│  ┌──────────────────────────────────────────────────────────────────┐   │
│  │                    LangGraph State Machine                       │   │
│  │                                                                  │   │
│  │  ┌────────────────────────────────────────────────────────────┐  │   │
│  │  │                   SUPERVISOR AGENT                         │  │   │
│  │  │  • Mode detection (Prevent / Investigate / Learn)          │  │   │
│  │  │  • Agent selection & dispatch                              │  │   │
│  │  │  • Result aggregation                                      │  │   │
│  │  └──────────────────────┬─────────────────────────────────────┘  │   │
│  │                         │                                        │   │
│  │         ┌───────────────┼───────────────┐                       │   │
│  │         ▼               ▼               ▼                       │   │
│  │  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐              │   │
│  │  │ 🛡️ PREVENT   │ │ 🔥 INVESTIGATE│ │ 🧠 LEARN     │              │   │
│  │  │ AGENTS      │ │ AGENTS      │ │ AGENTS      │              │   │
│  │  │             │ │             │ │             │              │   │
│  │  │ Delivery    │ │ Deploy      │ │ Postmortem  │              │   │
│  │  │ Risk        │ │ Correlator  │ │ Generator   │              │   │
│  │  │             │ │             │ │             │              │   │
│  │  │ Burnout     │ │ Telemetry   │ │ Pattern     │              │   │
│  │  │ Detection   │ │             │ │ Miner       │              │   │
│  │  │             │ │ Internal    │ │             │              │   │
│  │  │ Knowledge   │ │ Context     │ │ Reliability │              │   │
│  │  │ Silo        │ │             │ │ Coach       │              │   │
│  │  │             │ │ Third-Party │ │             │              │   │
│  │  │ Reliability │ │ Dependency  │ └─────────────┘              │   │
│  │  │ Drift       │ │             │                              │   │
│  │  └─────────────┘ │ Root Cause  │                              │   │
│  │                   │ Synthesizer │                              │   │
│  │                   └─────────────┘                              │   │
│  │                         │                                        │   │
│  │                         ▼                                        │   │
│  │              ┌──────────────────────┐                           │   │
│  │              │  EVIDENCE VERIFIER   │                           │   │
│  │              └──────────────────────┘                           │   │
│  └──────────────────────────────────────────────────────────────────┘   │
│                                                                          │
│  ┌────────────────────┐  ┌────────────────────┐                         │
│  │  Temporal Workers   │  │  LangSmith          │                         │
│  │  (Scheduled scans)  │  │  (Observability)    │                         │
│  └────────────────────┘  └────────────────────┘                         │
│                                                                          │
└───────────────────────────┼──────────────────────────────────────────────┘
                            │
┌───────────────────────────┼──────────────────────────────────────────────┐
│                           ▼     MEMORY & STATE LAYER                    │
│                                                                          │
│  ┌────────────────────┐  ┌────────────────────┐                         │
│  │      Redis          │  │     pgvector        │                         │
│  │                     │  │                     │                         │
│  │  • Agent state      │  │  • Incident         │                         │
│  │  • Session mgmt     │  │    embeddings       │                         │
│  │  • Risk score cache │  │  • Similarity        │                         │
│  │  • Mode transitions │  │    search           │                         │
│  │  • Org memory       │  │  • Pattern           │                         │
│  │                     │  │    retrieval         │                         │
│  └────────────────────┘  └────────────────────┘                         │
│                                                                          │
└───────────────────────────┼──────────────────────────────────────────────┘
                            │
┌───────────────────────────┼──────────────────────────────────────────────┐
│                           ▼     DATA LAYER                              │
│                                                                          │
│              ┌────────────────────────────┐                              │
│              │          CORAL              │                              │
│              │    Local SQL Runtime        │                              │
│              │    (MCP stdio transport)    │                              │
│              └────────────┬───────────────┘                              │
│                           │                                              │
│  ┌────────┬────────┬──────┴──────┬────────┬─────────┬────────┬────────┐ │
│  ▼        ▼        ▼            ▼        ▼         ▼        ▼        ▼ │
│ GitHub  Linear   Slack      Datadog   Sentry  PagerDuty  Notion  StatusGator │
│                                                                          │
└──────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Component Design — Orchestration

### 3.1 Supervisor Agent (FSM-Driven)

The Supervisor is the **brain** of the system. It operates as an explicit **Finite State Machine** handling mode detection, agent selection, automatic cascading, and result orchestration.

#### FSM States

```
IDLE → SCANNING → RISK_DETECTED → INVESTIGATING → RESOLVED → LEARNING → IDLE
```

| State | Entry Trigger | Agents Active | Exit Condition |
|-------|--------------|---------------|----------------|
| `IDLE` | System start / learn complete | None | User query, webhook, or scheduled scan |
| `SCANNING` | Prevent scan triggered | Delivery Risk, Burnout, Knowledge Silo, Reliability Drift | Scan complete |
| `RISK_DETECTED` | Risk score ≥ threshold | Same as SCANNING + alert generation | Incident webhook (auto-cascade) or timeout |
| `INVESTIGATING` | Incident webhook or manual trigger | Deploy Correlator, Telemetry, Internal Context, Third-Party, Root Cause | Resolution event |
| `RESOLVED` | Resolution event received | None (transition state) | Auto-trigger Learn |
| `LEARNING` | Resolution + investigation data available | Postmortem Generator, Pattern Miner, Reliability Coach | Learn pipeline complete |

#### Mode Detection (Deterministic Classifier)

| Trigger | Detected Mode | FSM Transition |
|---------|--------------|----------------|
| User asks about risk, health, burnout | 🛡️ PREVENT | IDLE → SCANNING |
| PagerDuty incident webhook or user reports incident | 🔥 INVESTIGATE | * → INVESTIGATING |
| Incident resolved or user asks for learnings | 🧠 LEARN | RESOLVED → LEARNING |
| "Full briefing" or "command center status" | ALL | Read current state, no transition |

#### Automatic Mode Cascading

The FSM enables transitions that would otherwise require manual triggers:
- **Prevent → Investigate**: When `risk_score ≥ threshold` AND incident webhook arrives, Prevent context is carried forward
- **Investigate → Learn**: When `resolution_event` fires, investigation data is automatically fed into Learn pipeline
- **Learn → Prevent**: When Learn completes, updated risk baselines are immediately available for next Prevent scan

### 3.2 LangGraph State Schema

```python
from typing import TypedDict, Literal

class OpsCrewState(TypedDict):
    # Input
    query: str
    trigger_type: Literal["user_query", "incident_webhook", "scheduled_scan", "resolution_event"]

    # Mode
    active_mode: Literal["prevent", "investigate", "learn", "all"]
    active_agents: list[str]

    # Context
    target_service: str | None          # Service under analysis
    incident_id: str | None             # For investigate/learn modes
    time_window: dict                   # start, end timestamps

    # Agent Results (keyed by agent name)
    agent_results: dict[str, dict]

    # Verification
    verified_results: dict[str, dict]
    flagged_claims: list[dict]
    confidence_score: float

    # Memory
    historical_patterns: list[dict]     # Retrieved from pgvector
    previous_incidents: list[dict]      # Similar past incidents
    org_memory_updates: list[dict]      # New learnings to persist

    # Output
    final_output: dict                  # Mode-specific structured output
    timeline: list[dict]               # For investigate mode

    # Meta
    source_availability: dict[str, bool]
    latencies: dict[str, float]
    errors: list[str]
```

---

## 3.3 Service Catalog & Identity Resolver (mandatory foundation)

These two components were missing from v3.0 and are prerequisites for **every** cross-source query. See [`coral_integration_spec.md`](./coral_integration_spec.md) §3 & §5 and ADR-001/ADR-004.

**Service Catalog** — maps each logical service to its per-source identifiers, because Coral tables require source-specific filters (`owner`/`repo`, `service_id`, `project`, `channel_id`, `team_id`, `data_source_id`, `board_id`). Loaded from `config/service_catalog.yaml` into a `ServiceCatalog` model behind a `ServiceCatalogPort`. Agents call `catalog.for_service(name).github.repo` etc. to build queries. Prevent scans iterate `catalog.services` and fan out per service.

**Identity Resolver** — there is no shared person key across sources (GitHub login ≠ PagerDuty user ≠ Slack `user_id` ≠ Linear assignee). `IdentityResolver` builds an `email → {github_login, pd_user_id, slack_user_id, linear_email, display_name, timezone}` graph from each source's email field (`commit__author__email`, `pagerduty.users.email`, `slack.users.email`, `linear …assignee_email`, `sentry.members.email`), cached in Redis (`identity:{email}`), with `config/identity_overrides.yaml` for mismatches. Burnout, Knowledge-Silo, and any people-centric correlation route through it; a missing email bridge yields a **low-confidence** correlation, never a guess. `timezone` here drives correct after-hours computation (done in Python, not SQL `EXTRACT`).

---

## 4. Component Design — Prevent Mode Agents

### 4.1 Delivery Risk Agent

```
┌────────────────────────────────────────────────────┐
│              DELIVERY RISK AGENT                   │
│                                                    │
│  Sources: GitHub, Linear                           │
│                                                    │
│  Queries:                                          │
│  1. Aging PRs (open > 48h, no review)              │
│  2. Stalled Linear issues (no update > 3d)         │
│  3. Dependency chains (blocked → blocking)         │
│  4. Review queue imbalance                         │
│                                                    │
│  Output: DeliveryRisk {                            │
│    score: 0-100,                                   │
│    aging_prs: [{pr, age_hours, author}],           │
│    stalled_issues: [{issue, days_stalled}],        │
│    blocked_chains: [{root, downstream_count}],     │
│    review_bottlenecks: [{reviewer, queue_size}],   │
│    top_factors: [str]                              │
│  }                                                 │
└────────────────────────────────────────────────────┘
```

**Key SQL** (corrected — `github.pulls`, not `pull_requests`; `reviews_count` is not a column; age computed in Python):
```sql
-- Aging open PRs (owner+repo are REQUIRED filters, from the Service Catalog)
SELECT number, title, user__login, created_at, updated_at, draft
FROM github.pulls
WHERE owner = 'acme' AND repo = 'payments-service'
  AND state = 'open'
ORDER BY created_at ASC
LIMIT 100;
-- "hours open" and ">48h without review" are derived in Python:
--   age = now - created_at ; review state from the per-PR reviews endpoint
--   (there is NO reviews_count column on pulls). See coral_integration_spec.md §1.
```

### 4.2 Burnout Detection Agent

```
┌────────────────────────────────────────────────────┐
│            BURNOUT DETECTION AGENT                 │
│                                                    │
│  Sources: GitHub, PagerDuty, Slack, Linear         │
│                                                    │
│  Queries:                                          │
│  1. After-hours commits (GitHub)                   │
│  2. Incident response load (PagerDuty)             │
│  3. Late-night Slack activity                      │
│  4. Sprint overcommitment (Linear)                 │
│                                                    │
│  Cross-Source JOIN:                                 │
│  GitHub commits × PagerDuty incidents              │
│  × Slack messages — correlated by engineer         │
│                                                    │
│  Output: BurnoutAnalysis {                         │
│    at_risk_engineers: [{                           │
│      name, burnout_score,                          │
│      after_hours_commits, incident_responses,      │
│      late_slack_messages, sprint_load              │
│    }],                                             │
│    team_avg_comparison: dict,                      │
│    recommendations: [str]                          │
│  }                                                 │
└────────────────────────────────────────────────────┘
```

### 4.3 Knowledge Silo Agent

```
┌────────────────────────────────────────────────────┐
│            KNOWLEDGE SILO AGENT                    │
│                                                    │
│  Sources: GitHub, Notion, Slack, PagerDuty         │
│                                                    │
│  Queries:                                          │
│  1. Commit ownership concentration (GitHub)        │
│  2. PR review monopolies (GitHub)                  │
│  3. Documentation coverage (Notion)                │
│  4. Repeated questions (Slack)                     │
│  5. Incident responder diversity (PagerDuty)       │
│                                                    │
│  Output: SiloAnalysis {                            │
│    bus_factors: [{service, score, dominant_person}],│
│    undocumented: [{service, doc_coverage_pct}],    │
│    knowledge_gaps: [{service, gap_type, evidence}],│
│    recommendations: [str]                          │
│  }                                                 │
└────────────────────────────────────────────────────┘
```

### 4.4 Reliability Drift Agent

```
┌────────────────────────────────────────────────────┐
│           RELIABILITY DRIFT AGENT                  │
│                                                    │
│  Sources: Sentry, GitHub, Datadog                  │
│                                                    │
│  Queries:                                          │
│  1. Error trend (Sentry new/resolved ratio)        │
│  2. Deploy frequency anomaly (GitHub merge rate)   │
│  3. Metric drift (Datadog latency/error baselines) │
│                                                    │
│  Output: DriftAnalysis {                           │
│    services: [{                                    │
│      name, drift_score,                            │
│      error_trend, deploy_anomaly,                  │
│      latency_trend                                 │
│    }],                                             │
│    severity: "low" | "medium" | "high"             │
│  }                                                 │
└────────────────────────────────────────────────────┘
```

---

## 5. Component Design — Investigate Mode Agents

### 5.1 Deploy Correlator Agent

**Purpose**: Temporal matching of deploys to incident start.

```
Input:  incident_id, service, incident_start_time
Query:  GitHub PRs merged ±4h, commits ±2h, Datadog deploy events
Output: DeployCorrelation {
          correlated_deploys: [{pr, merge_time, delta_minutes, author, changes}],
          correlated_commits: [{sha, message, author, time}],
          deploy_events: [{source, timestamp, metadata}],
          confidence: float
        }
```

### 5.2 Telemetry Agent

**Purpose**: Analyze metrics, errors, and anomalies during incident window.

```
Input:  service, time_window
Query:  Datadog metrics (latency, error_rate, CPU), Sentry error spikes
Output: TelemetryAnalysis {
          metric_anomalies: [{metric, baseline, incident_value, delta_pct}],
          error_spikes: [{error, count, first_seen}],
          timeline_events: [{timestamp, type, detail}]
        }
```

### 5.3 Internal Context Agent

**Purpose**: Gather human context from Slack, Notion, and past incidents.

```
Input:  service, time_window, incident_id
Query:  Slack messages in service channel, Notion runbooks, PagerDuty history
Output: InternalContext {
          slack_threads: [{message, author, timestamp, channel}],
          runbooks: [{title, last_updated, url}],
          similar_incidents: [{id, title, date, resolution}]
        }
```

### 5.4 Third-Party Dependency Agent

**Purpose**: Check external service health.

```
Input:  service dependencies list, time_window
Query:  StatusGator service statuses
Output: DependencyHealth {
          statuses: [{service, status, since, overlap_with_incident: bool}],
          contributing_deps: [str]
        }
```

### 5.5 Root Cause Synthesizer Agent

**Purpose**: Combine all investigation evidence into unified RCA with temporal timeline.

```
Input:  All investigate agent outputs
Process:
  1. Sort all events chronologically
  2. Build temporal timeline
  3. Identify causal chains (deploy → error → alert)
  4. Determine compound vs. single cause
  5. Generate RCA narrative with confidence

Output: RootCauseAnalysis {
          timeline: [{timestamp, event_type, source, detail}],
          root_cause: str,
          contributing_factors: [str],
          confidence: float,
          is_compound: bool,
          recommended_action: str
        }
```

---

## 6. Component Design — Learn Mode Agents

### 6.1 Postmortem Generator Agent

```
Input:  RootCauseAnalysis, InternalContext, all investigation data
Output: Postmortem {
          summary, timeline, root_cause, impact,
          what_went_well, what_went_wrong,
          action_items: [{action, owner, priority}]
        }
```

### 6.2 Pattern Miner Agent

```
Input:  Current incident data + historical incidents from pgvector
Process:
  1. Embed current incident (service, error type, cause, responders)
  2. Similarity search against past incidents
  3. Identify recurring patterns (same service, same module, same person)
  4. Classify pattern type (people / architecture / process / code)

Output: PatternAnalysis {
          recurring_patterns: [{pattern, frequency, category, evidence}],
          org_memory_updates: [{key, value, confidence}],
          risk_score_adjustments: [{service, adjustment, reason}]
        }
```

### 6.3 Reliability Coach Agent

```
Input:  PatternAnalysis, SiloAnalysis (from Prevent), Postmortem
Output: ReliabilityRecommendations {
          recommendations: [{
            category: "ownership" | "documentation" | "testing" | "architecture" | "process",
            action: str,
            evidence: str,
            priority: "critical" | "high" | "medium",
            suggested_owner: str
          }]
        }
```

---

## 7. Evidence Verifier

The Evidence Verifier is a **cross-cutting** component used by all three modes.

```
┌────────────────────────────────────────────────────┐
│              EVIDENCE VERIFIER                     │
│                                                    │
│  Strategy:                                         │
│  1. Parse all numeric claims from agent outputs    │
│  2. Sample 20-30% of claims                        │
│  3. Re-execute underlying SQL queries              │
│  4. Compare reported vs. actual values             │
│  5. Flag discrepancies (>5% tolerance)             │
│                                                    │
│  Input:  Combined agent results                    │
│  Output: VerifiedResults {                         │
│    verified: [{claim, original, verified_value}],  │
│    flagged: [{claim, discrepancy, severity}],      │
│    confidence: float (0.0 - 1.0)                   │
│  }                                                 │
│                                                    │
│  Actions (canonical — ADR-007):                    │
│  • confidence >= 0.85 → PASS                        │
│  • confidence < 0.85 → refine() loop, max 2 iters  │
│  • after loop: 0.70-0.85 PASS w/ caveats,           │
│                <0.70 FLAGGED (surface flagged claims)│
└────────────────────────────────────────────────────┘
```

---

## 8. Memory Architecture

### 8.1 Redis — Operational State

| Key Pattern | Purpose | TTL |
|-------------|---------|-----|
| `risk:{service}` | Cached risk scores | 15 min |
| `session:{id}` | Active analysis session state | 1 hour |
| `mode:{session}` | Current operating mode | Session |
| `org:burnout:{engineer}` | Burnout signals | 24 hours |
| `org:silo:{service}` | Knowledge silo scores | 1 hour |
| `incident:{id}:state` | Investigation state machine | 7 days |
| `pattern:{service}` | Learned patterns (from Learn mode) | Permanent |

### 8.2 pgvector — Organizational Memory

| Table | Purpose | Schema |
|-------|---------|--------|
| `incident_embeddings` | Incident similarity search | `id, embedding, service, root_cause, timestamp, resolution` |
| `pattern_embeddings` | Recurring pattern matching | `id, embedding, pattern_type, frequency, services, evidence` |
| `postmortems` | Full postmortem storage | `id, incident_id, content, action_items, created_at` |

**Similarity Search Flow**:
```
New Incident → Embed(service + error_type + affected_module + symptoms)
            → pgvector similarity search (cosine, top 5)
            → Return similar past incidents with resolutions
```

---

## 9. Cross-Source Join Strategy

### 9.1 Join Patterns by Mode

#### 🛡️ PREVENT Mode Joins

| Join | Purpose | Join Key |
|------|---------|----------|
| GitHub × Linear | Link PRs to sprint tasks | Branch name / issue reference |
| GitHub × PagerDuty | Link ownership to incident response | Engineer name |
| GitHub × Slack | Link commit activity to communication patterns | Engineer / channel |
| Sentry × Datadog | Link errors to infrastructure metrics | Service / project |

#### 🔥 INVESTIGATE Mode Joins

| Join | Purpose | Join Key |
|------|---------|----------|
| GitHub × PagerDuty | Deploy → incident temporal correlation | Service + time window |
| Sentry × PagerDuty | Error spike → incident correlation | Service + time window |
| Slack × PagerDuty | Discussion → incident context | Channel + time window |
| StatusGator × PagerDuty | External dep → internal incident | Time overlap |

#### 🧠 LEARN Mode Joins

| Join | Purpose | Join Key |
|------|---------|----------|
| PagerDuty (historical) × GitHub | Recurring cause analysis | Service + root cause similarity |
| PagerDuty × Notion | Runbook gap detection | Service name |
| GitHub × PagerDuty × Slack | Engineer overload patterns | Engineer name |

---

## 10. Coral Integration

### 10.1 MCP Communication

All agent ↔ Coral communication uses MCP stdio transport:

```python
# Agent queries Coral via MCP tool. Column is service_name (single underscore).
# 30-day window is computed in Python and injected; do NOT use SQL NOW()/INTERVAL.
result = await coral_mcp.sql("""
    SELECT service_name, COUNT(*) as incident_count
    FROM pagerduty.incidents
    GROUP BY service_name
    ORDER BY incident_count DESC
    LIMIT 100
""")
# Filter to the last 30 days in Python on created_at (epoch/ISO), then aggregate/sort.
```

### 10.2 MCP Tools Used

| Tool | Usage | Mode |
|------|-------|------|
| `sql` | All analytical queries | All |
| `list_tables` | Schema discovery at startup | All |
| `describe_table` | Required filter discovery | All |
| `list_columns` | Column-level schema inspection | All |
| `search_tables` | Find relevant tables by keyword | All |

### 10.3 Source Discovery at Startup

```python
# Startup sequence — per-agent capability gating (not a blunt "missing > 4" count)
tables = await coral_mcp.list_tables()
available_sources = {t.schema_name for t in tables}

# Each agent declares required_sources. Disable agents whose sources are absent;
# abort only if a whole MODE has zero runnable agents.
for mode in ("prevent", "investigate", "learn"):
    runnable = [a for a in registry.get_agents_for_mode(mode)
                if set(a.required_sources) <= available_sources]
    if not runnable:
        raise SystemError(f"Mode '{mode}' has no runnable agents; available={available_sources}")
    disabled = [a.name for a in registry.get_agents_for_mode(mode) if a not in runnable]
    if disabled:
        logger.warning("Degraded mode=%s: disabled agents %s (missing sources)", mode, disabled)
```

---

## 11. API & WebSocket Design

### 11.1 REST API

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/api/prevent/scan` | POST | Trigger a Prevent mode analysis |
| `/api/prevent/risk-scores` | GET | Get cached risk scores |
| `/api/investigate/start` | POST | Start an investigation (incident_id) |
| `/api/investigate/timeline` | GET | Get investigation timeline |
| `/api/learn/postmortem/{id}` | GET | Get generated postmortem |
| `/api/learn/patterns` | GET | Get discovered patterns |
| `/api/status` | GET | System health + source availability |

### 11.2 WebSocket Events

| Event | Direction | Purpose |
|-------|-----------|---------|
| `investigation:started` | Server → Client | Investigation kicked off |
| `timeline:event` | Server → Client | New event added to investigation timeline |
| `agent:completed` | Server → Client | Individual agent finished |
| `rca:ready` | Server → Client | Root cause analysis complete |
| `risk:updated` | Server → Client | Risk scores recalculated |

---

## 12. Deployment Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                     Single Machine Deployment                │
│                                                              │
│  ┌──────────────────┐        ┌──────────────────────┐       │
│  │   Next.js App    │◄──────▶│   Python Backend      │       │
│  │   (Port 3000)    │  WS+   │   (LangGraph)         │       │
│  │                  │  REST  │   (Port 8000)          │       │
│  │  • Risk Dashboard│        │                        │       │
│  │  • War Room UI   │        │  ┌──────────────────┐ │       │
│  │  • Learn Insights│        │  │  Temporal Worker  │ │       │
│  └──────────────────┘        │  │  (Scheduled scans)│ │       │
│                              │  └──────────────────┘ │       │
│                              │                        │       │
│                              │  ┌──────────────────┐ │       │
│                              │  │  LangSmith        │ │       │
│                              │  │  (Observability)  │ │       │
│                              │  └──────────────────┘ │       │
│                              └───────────┬────────────┘       │
│                                          │ MCP stdio          │
│                              ┌───────────▼────────────┐       │
│                              │       CORAL             │       │
│                              │   (Local SQL Runtime)   │       │
│                              └───────────┬────────────┘       │
│                                          │ HTTPS              │
│  ┌───────────────────┐       ┌───────────▼────────────┐       │
│  │  Redis             │       │   8 External APIs      │       │
│  │  (Port 6379)       │       │   (GitHub, Linear,     │       │
│  └───────────────────┘       │    Slack, Datadog...)   │       │
│                              └────────────────────────┘       │
│  ┌───────────────────┐                                        │
│  │  PostgreSQL +     │                                        │
│  │  pgvector         │                                        │
│  │  (Port 5432)      │                                        │
│  └───────────────────┘                                        │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

---

## 13. Performance Budget

| Operation | Target | Strategy |
|-----------|--------|----------|
| Source discovery | <3s | Cached at startup |
| Single-source SQL query | <5s | LIMIT + required filters + bounded time |
| Cross-source JOIN | <10s | Filter both sides before joining |
| Prevent mode full scan | <60s | Parallel agents, cached schema |
| Investigate timeline | <30s | Parallel agents, time-bounded queries |
| Evidence verification | <15s | Sample-based (20–30% of claims) |
| Learn mode pipeline | <90s | Sequential but after resolution (not time-critical) |
| WebSocket event delivery | <100ms | Redis pub/sub |

---

## 14. Error Handling

| Scenario | Strategy |
|----------|----------|
| Source unavailable | Skip dependent agents; generate partial report with disclaimer |
| API rate limit (429) | Coral handles backoff automatically; agent retries with broader filters |
| Agent timeout (>30s) | Budget-aware: agent produces partial result at 80% budget; Supervisor proceeds |
| LLM hallucination | Evaluator-Optimizer loop: Evidence Verifier sends feedback, agent refines (max 2 iterations) |
| SQL query error | Agent uses `describe_table` for schema discovery, reformulates |
| pgvector similarity miss | Corrective retrieval: broaden time window, then decompose into sub-patterns |
| Redis connection failure | Fall back to in-memory state; lose caching, not functionality |
| FSM invalid transition | State machine rejects; log warning; remain in current state |
| Sensitive data in output | SafetyGuard middleware classifies and redacts before delivery |

---

## 15. Security & Safety

| Concern | Mitigation |
|---------|-----------|
| API credentials | Coral secret store (`kind: secret`); never in query results or logs |
| Data in transit | Local Coral + HTTPS to source APIs only |
| LLM exposure | Only tabular query results reach LLM; raw API responses stay in Coral |
| Persistent storage | pgvector data encrypted at rest; Redis data ephemeral |
| Access control | Inherits source API permissions; no privilege escalation |
| **Prompt injection** | SafetyGuard input sanitization on all Coral SQL results (adversarial Slack/Notion data) |
| **Sensitive output** | Output sensitivity classification (LOW/MEDIUM/HIGH/SENSITIVE) on all recommendations |
| **PII exposure** | Automatic PII redaction in burnout reports, Slack quotes, and named individuals |
| **Recommendation severity** | Action items tagged with severity; SENSITIVE items require human approval |

---

## 16. Cross-Cutting Architectural Innovations

### 16.1 Budget-Aware Agent Execution

```python
class AgentBudget(BaseModel):
    max_tokens: int = 8000
    max_duration_seconds: float = 25.0
    max_sql_queries: int = 10
    
class BudgetTracker:
    """Wraps _query() and _llm.generate() calls, tracking cumulative usage."""
    consumed_tokens: int = 0
    consumed_queries: int = 0
    elapsed_seconds: float = 0.0
    
    def is_at_limit(self, threshold: float = 0.8) -> bool:
        return (self.consumed_tokens / self.budget.max_tokens >= threshold or
                self.elapsed_seconds / self.budget.max_duration_seconds >= threshold)
```

When `is_at_limit()`, the agent must produce a partial `AgentResult` with `partial=True`. The Supervisor can redistribute unused budget from fast agents to slower ones within the same mode.

### 16.2 Evaluator-Optimizer Verification Loop

```
Agents → Evidence Verifier → [confidence < 0.85?] → Feedback → Agents → Evidence Verifier
                                                              (max 2 iterations)
```

The Evidence Verifier generates structured `VerificationFeedback` identifying specific unsupported claims. The originating agent's `refine(feedback)` method re-analyzes with additional context. This transforms verification from passive reporting into active quality improvement.

### 16.3 Three-Phase Agent Decomposition

Every agent internally separates:
1. **`_gather()`** — SQL execution, raw data collection (pure function, cacheable)
2. **`_compute()`** — domain logic, scoring, aggregation (pure function, testable)
3. **`_synthesize()`** — LLM-powered natural language output

`_gather()` and `_compute()` results are cached in Redis. Only `_synthesize()` requires the LLM. Each phase is independently testable.

### 16.4 A-MEM Pattern Graph (Organizational Memory)

Beyond flat pgvector embeddings, patterns are linked:

| Link Type | Meaning | Example |
|-----------|---------|--------|
| `causal` | A caused B | auth-token-rotation → cascading-auth-failures |
| `co-occurring` | A and B happen together | stripe-degradation + deploy-timing |
| `escalation` | A always precedes B | rising-error-trend → outage |

When the Pattern Miner stores a new pattern, it searches for top-5 similar existing patterns and creates explicit `PatternLink` records. The Reliability Coach traverses this graph for deeper, more contextual coaching.

### 16.5 Agent Reliability Metrics

```python
class AgentMetrics(BaseModel):
    agent_name: str
    consistency_score: float    # Same input → same output?
    robustness_score: float     # Handles missing sources gracefully?
    avg_latency_ms: float
    error_rate: float
    token_usage_avg: int
    window: str = "30d"         # Rolling window
```

Collected automatically on every `analyze()` call. Stored in Redis. The Supervisor uses these to weight agent outputs in synthesis (higher reliability → higher weight in composite scores).

---

*Document Version: 3.0 — May 26, 2026*
