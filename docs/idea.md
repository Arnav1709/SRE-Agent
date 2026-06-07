# OpsCrew — Autonomous Engineering Command Center

> A continuous organizational intelligence system that detects delivery risk BEFORE outages, investigates incidents WHEN they happen, and learns organizational patterns AFTER resolution.

> [!NOTE]
> **v3.1:** vision unchanged, but the build is grounded in verified Coral behavior. Cross-source reasoning needs a **Service Catalog** + **Identity Resolver** (Coral tables require per-source filters and share no person key). See [`coral_integration_spec.md`](./coral_integration_spec.md) and [`ARCHITECTURE_DECISIONS.md`](./ARCHITECTURE_DECISIONS.md).

---

## Core Concept

Most incident systems are **reactive**. Most engineering dashboards are **passive**.

OpsCrew is **autonomous** — a closed-loop intelligence system that:

1. **🛡️ PREVENT** — detects delivery risk, burnout, knowledge silos, and reliability drift before incidents happen
2. **🔥 INVESTIGATE** — runs parallel war-room agents when outages occur, building temporal causality timelines
3. **🧠 LEARN** — generates postmortems, mines recurring patterns, coaches reliability improvements, updates organizational memory

**The closed loop**: Learn feeds preventive signals back into Prevent → system catches risk earlier → fewer incidents → better learnings → continuously improving organization.

---

## Why Coral Is Essential

Coral is the **central nervous system**, not decoration:

- **Cross-source JOINs**: deploy at 12:01 → error spike at 12:03 → Slack escalation at 12:06 (GitHub × Sentry × Slack × PagerDuty)
- **Organization-wide relational reasoning**: burnout = after-hours commits + incident overload + Slack activity + sprint overcommitment
- **Single SQL interface** over 8 live sources — no per-API auth/pagination/retry glue; correlation & identity live in one thin domain layer (not brittle per-source integrations)

**Without Coral, this system doesn't exist.**

---

## Data Sources (8 — all Coral core bundled)

| Source | Purpose |
|--------|---------|
| GitHub | PRs, commits, ownership, review latency, deploy frequency |
| Linear | Sprint health, blocked issues, velocity, scope creep |
| Slack | Confusion signals, escalations, after-hours activity |
| Datadog | Infrastructure metrics, latency, deploy markers |
| Sentry | Runtime errors, error trends, project mapping |
| PagerDuty | Incidents, response times, responder load |
| Notion | Runbooks, documentation coverage, knowledge freshness |
| StatusGator | Third-party dependency health |

---

## Architecture

```
Signals from 8 sources
        ↓
Coral Unified SQL Layer (cross-source JOINs)
        ↓
LangGraph Multi-Agent System (12 specialist agents)
        ↓
FSM Supervisor (IDLE → SCANNING → RISK_DETECTED → INVESTIGATING → RESOLVED → LEARNING)
        ↓
Three Operating Modes: PREVENT → INVESTIGATE → LEARN (auto-cascading)
        ↓
Engineering Command Center (Next.js + WebSocket)
```

## Architectural Innovations

| Innovation | Description |
|-----------|-------------|
| **FSM Supervisor** | Explicit state machine enables automatic mode cascading — Prevent risk detection auto-triggers Investigate when incidents fire, auto-triggers Learn on resolution |
| **Budget-Aware Execution** | Every agent has token/time/query budgets. Supervisor redistributes unused budget from fast agents to slower ones. Prevents runaway costs |
| **Evaluator-Optimizer Loop** | Evidence Verifier sends feedback to agents; low-confidence claims trigger agent refinement (max 2 iterations) |
| **A-MEM Memory Linking** | Pattern graph (not flat vectors) — patterns are linked by causal, co-occurring, and escalation relationships. Reliability Coach traverses the graph |
| **3-Phase Agent Decomposition** | Every agent internally separates `_gather()` → `_compute()` → `_synthesize()` — each phase independently testable and cacheable |
| **Safety Guardrails** | Input sanitization, output sensitivity classification, PII redaction — co-designed with capability |
| **Agent Reliability Metrics** | Consistency, robustness, latency, error rate tracked per agent. Supervisor weights outputs by reliability |

---

## 🛡️ MODE 1 — PREVENT

**Audience**: Engineering Manager, VP Eng

### Agents

| Agent | Purpose | Key Signals |
|-------|---------|-------------|
| **Delivery Risk** | Aging PRs, blocked issues, review bottlenecks | GitHub × Linear |
| **Burnout Detection** | After-hours commits, incident overload, Slack activity | GitHub × PagerDuty × Slack × Linear |
| **Knowledge Silo** | Single-owner services, undocumented systems | GitHub × Notion × Slack × PagerDuty |
| **Reliability Drift** | Rising errors, deploy anomalies, metric drift | Sentry × GitHub × Datadog |

### Example Output

> "Checkout service risk increased 67% this week due to:
> - 3 unresolved infra PRs
> - Only 1 active maintainer
> - Elevated incident frequency
> - Repeated auth-related Slack escalations"

---

## 🔥 MODE 2 — INVESTIGATE

**Audience**: SRE, On-Call Engineer

### Agents

| Agent | Purpose | Key Signals |
|-------|---------|-------------|
| **Deploy Correlator** | Match deploys/commits to incident start time | GitHub × Datadog |
| **Telemetry** | Analyze metrics, errors, anomalies during incident | Datadog × Sentry |
| **Internal Context** | Read Slack threads, Notion docs, past incidents | Slack × Notion × PagerDuty |
| **Third-Party Dependency** | Check external service health | StatusGator |
| **Root Cause Synthesizer** | Combine all evidence into temporal RCA | All agents |

### Killer Feature: Live Investigation Timeline

```
11:58  🌐  Stripe API degradation begins
12:01  🚀  PR #1923 (auth token rotation) deployed
12:03  📈  Latency spike: p99 → 2,100ms
12:03  🐛  Sentry: 847 auth_token_expired errors
12:05  💬  Slack: "auth tokens failing after deploy"
12:06  🚨  PagerDuty alert triggered
12:08  🌐  Stripe confirms degradation
12:10  🔄  Rollback recommended
```

---

## 🧠 MODE 3 — LEARN

**Audience**: Staff Engineer, Principal Engineer

### Agents

| Agent | Purpose |
|-------|---------|
| **Postmortem Generator** | Auto-generate incident summary, RCA, timeline, action items |
| **Pattern Miner** | Find recurring causes across incident history |
| **Reliability Coach** | Suggest ownership redistribution, missing docs, testing gaps, infra hardening |

### What Makes This Unique

Most projects stop at "AI summarizes incident." Ours becomes "AI continuously improves engineering operations."

---

## Technology Stack

| Layer | Technology |
|-------|-----------|
| Data Plane | Coral (MCP) |
| Agent Orchestration | LangGraph |
| LLM | Gemini 2.5 Pro / Flash |
| State & Memory | Redis |
| Vector Search | pgvector |
| Frontend | Next.js |
| Real-time | WebSockets |
| Charts | Recharts |
| Background Jobs | Temporal |
| Observability | LangSmith |

---

## Demo Journey

**One story across all three modes:**

**ACT 1 — PREVENT**: OpsCrew shows Payments service at 78/100 risk. Aging PRs, single maintainer, rising errors, burnout risk. *"This service is set up to fail."*

**ACT 2 — INVESTIGATE**: Outage hits. Agents auto-activate. Live timeline builds on screen. Root cause synthesized: compound failure. *"Here's exactly what happened and why."*

**ACT 3 — LEARN**: Postmortem generated. Pattern Miner: "4th auth incident in 90 days — systemic." Reliability Coach: 5 recommendations. Risk scores updated. *"The system just got smarter."*

---

## Why This Wins

1. **Real enterprise pain** — every engineering org has this problem
2. **Strong agent story** — not one chatbot, a coordinated crew with FSM-driven mode transitions
3. **Coral is central** — not decorative, powers every cross-source insight
4. **Extremely demoable** — temporal causality visualizations are unforgettable
5. **Feels inevitable** — "companies will absolutely have this in 5 years"
6. **Research-backed architecture** — budget-aware execution, evaluator-optimizer loops, A-MEM memory linking drawn from 28+ academic papers
7. **Production-grade safety** — not an afterthought; guardrails, PII redaction, and output classification built into the architecture