# Flow & Sequence Diagrams

## **OpsCrew — Autonomous Engineering Command Center**

> *End-to-end request flows, agent interactions, and data pipelines across all three operating modes.*

> [!IMPORTANT]
> **v3.1 reading notes (the diagrams below predate these fixes):**
> - **Confidence thresholds:** §8 shows `≥90% / 70-89% / <70% retry ×3`. That scheme is **superseded** by the canonical one used in §11: trigger `refine()` at **<0.85, max 2 iterations**; final bands `≥0.85` PASS / `0.70-0.85` caveats / `<0.70` flagged (ADR-007).
> - **"PagerDuty Webhook" triggers** (§3, §5) are the **incident poller** — Coral is pull-only; an optional webhook endpoint is just a latency optimization (ADR-003).
> - **Cross-source JOIN (§7):** real tables require per-source filters; correlation happens in the domain layer via the Service Catalog, not a single org-wide SQL JOIN ([`coral_integration_spec.md`](./coral_integration_spec.md) §4).

---

## 1. System Overview — Mode Selection Flow

```mermaid
flowchart TD
    A["Input Received"] --> B{"Trigger Type?"}

    B -->|"User query:<br/>'What's at risk?'"| C["🛡️ PREVENT Mode"]
    B -->|"PagerDuty webhook /<br/>User reports incident"| D["🔥 INVESTIGATE Mode"]
    B -->|"Incident resolved /<br/>'What did we learn?'"| E["🧠 LEARN Mode"]
    B -->|"'Full briefing' /<br/>'Command center status'"| F["ALL Modes"]

    C --> G["Activate Prevent Agents:<br/>Delivery Risk, Burnout,<br/>Knowledge Silo, Reliability Drift"]
    D --> H["Activate Investigate Agents:<br/>Deploy Correlator, Telemetry,<br/>Internal Context, Third-Party,<br/>Root Cause Synthesizer"]
    E --> I["Activate Learn Agents:<br/>Postmortem Generator,<br/>Pattern Miner, Reliability Coach"]
    F --> J["Activate ALL Agents"]

    G --> K["Parallel Agent Execution"]
    H --> K
    I --> K
    J --> K

    K --> L["Evidence Verifier"]
    L --> M["Mode-Specific Output"]

    M --> N["🛡️ Risk Dashboard"]
    M --> O["🔥 Live Investigation Timeline"]
    M --> P["🧠 Postmortem + Patterns + Recommendations"]
```

---

## 2. 🛡️ PREVENT Mode — Full Sequence Diagram

```mermaid
sequenceDiagram
    actor User
    participant Sup as Supervisor Agent
    participant DR as Delivery Risk Agent
    participant BO as Burnout Detection Agent
    participant KS as Knowledge Silo Agent
    participant RD as Reliability Drift Agent
    participant EV as Evidence Verifier
    participant Coral as Coral SQL Runtime
    participant Redis as Redis Cache
    participant Sources as External APIs

    User->>Sup: "What services are at risk?"
    Note over Sup: Mode: PREVENT<br/>Activate: All Prevent agents

    Sup->>Redis: Check cached risk scores
    Redis-->>Sup: Cache miss (or stale)

    par Parallel Prevent Analysis
        Sup->>DR: Analyze delivery risk
        DR->>Coral: SQL: GitHub aging PRs
        Coral->>Sources: GitHub API
        Sources-->>Coral: PR data
        Coral-->>DR: Results
        DR->>Coral: SQL: Linear stalled issues
        Coral->>Sources: Linear API
        Sources-->>Coral: Issue data
        Coral-->>DR: Results
        DR-->>Sup: DeliveryRisk {score: 78, aging_prs: [...]}

    and
        Sup->>BO: Detect burnout signals
        BO->>Coral: SQL: GitHub after-hours commits JOIN PagerDuty incidents
        Coral->>Sources: GitHub + PagerDuty APIs
        Sources-->>Coral: Commit + incident data
        Coral-->>BO: Cross-source results
        BO->>Coral: SQL: Slack late-night activity
        Coral->>Sources: Slack API
        Sources-->>Coral: Message data
        Coral-->>BO: Results
        BO-->>Sup: BurnoutAnalysis {at_risk: [{name: "X", score: 87}]}

    and
        Sup->>KS: Map knowledge silos
        KS->>Coral: SQL: GitHub commit ownership concentration
        Coral->>Sources: GitHub API
        Sources-->>Coral: Commit data
        Coral-->>KS: Results
        KS->>Coral: SQL: Notion doc coverage by service
        Coral->>Sources: Notion API
        Sources-->>Coral: Doc data
        Coral-->>KS: Results
        KS-->>Sup: SiloAnalysis {bus_factors: [{service: "checkout", score: 1}]}

    and
        Sup->>RD: Check reliability drift
        RD->>Coral: SQL: Sentry error trends (7d)
        Coral->>Sources: Sentry API
        Sources-->>Coral: Error data
        Coral-->>RD: Results
        RD->>Coral: SQL: Datadog latency baselines
        Coral->>Sources: Datadog API
        Sources-->>Coral: Metric data
        Coral-->>RD: Results
        RD-->>Sup: DriftAnalysis {drift_score: 62, error_trend: "+45%"}
    end

    Sup->>EV: Verify all claims
    EV->>Coral: Re-query 20-30% of claims
    Coral-->>EV: Verification data
    EV-->>Sup: VerifiedResults {confidence: 0.92}

    Sup->>Redis: Cache risk scores (TTL: 15min)

    Sup-->>User: Risk Dashboard:<br/>Payments: 78/100 (HIGH)<br/>Checkout: Bus Factor = 1<br/>Engineer X: Burnout risk 87/100
```

---

## 3. 🔥 INVESTIGATE Mode — Full Sequence Diagram

```mermaid
sequenceDiagram
    actor Trigger as PagerDuty Webhook
    participant Sup as Supervisor Agent
    participant DC as Deploy Correlator
    participant TA as Telemetry Agent
    participant IC as Internal Context Agent
    participant TP as Third-Party Dep Agent
    participant RCS as Root Cause Synthesizer
    participant EV as Evidence Verifier
    participant Coral as Coral SQL Runtime
    participant pgv as pgvector
    participant WS as WebSocket
    participant Sources as External APIs

    Trigger->>Sup: Incident INC-2847 (payments service, 12:03)
    Note over Sup: Mode: INVESTIGATE<br/>Service: payments<br/>Window: 11:00-13:00

    Sup->>WS: Emit "investigation:started"
    Sup->>pgv: Retrieve similar past incidents
    pgv-->>Sup: Similar: INC-2201 (March, auth module)

    par Parallel Investigation
        Sup->>DC: Correlate deploys
        DC->>Coral: SQL: GitHub PRs merged near 12:03
        Coral->>Sources: GitHub API
        Sources-->>Coral: PR data
        Coral-->>DC: PR #1923 merged at 11:56
        DC->>Coral: SQL: Datadog deploy events
        Coral->>Sources: Datadog API
        Sources-->>Coral: Deploy marker at 12:01
        Coral-->>DC: Deploy event
        DC-->>Sup: Deploy correlation found
        Sup->>WS: Emit timeline event: "12:01 🚀 Deploy"

    and
        Sup->>TA: Analyze telemetry
        TA->>Coral: SQL: Datadog metrics (payments, 11:00-13:00)
        Coral->>Sources: Datadog API
        Sources-->>Coral: Metric data
        Coral-->>TA: Latency spike at 12:03
        TA->>Coral: SQL: Sentry errors (payments, 11:00-13:00)
        Coral->>Sources: Sentry API
        Sources-->>Coral: Error data
        Coral-->>TA: 847 auth_token_expired errors
        TA-->>Sup: Telemetry anomalies found
        Sup->>WS: Emit timeline event: "12:03 📈 Latency spike"
        Sup->>WS: Emit timeline event: "12:03 🐛 847 auth errors"

    and
        Sup->>IC: Gather internal context
        IC->>Coral: SQL: Slack #payments messages (11:00-13:00)
        Coral->>Sources: Slack API
        Sources-->>Coral: Message data
        Coral-->>IC: "auth tokens failing after deploy" (12:05)
        IC->>Coral: SQL: Notion runbooks for payments
        Coral->>Sources: Notion API
        Sources-->>Coral: Runbook data (stale)
        Coral-->>IC: Runbook last updated 4 months ago
        IC-->>Sup: Internal context gathered
        Sup->>WS: Emit timeline event: "12:05 💬 Slack escalation"

    and
        Sup->>TP: Check external dependencies
        TP->>Coral: SQL: StatusGator (Stripe, AWS, Cloudflare)
        Coral->>Sources: StatusGator API
        Sources-->>Coral: Status data
        Coral-->>TP: Stripe DEGRADED since 11:58
        TP-->>Sup: External dependency issue found
        Sup->>WS: Emit timeline event: "11:58 🌐 Stripe degraded"
    end

    Sup->>RCS: Synthesize root cause
    Note over RCS: Input: all 4 agent results<br/>+ similar past incident INC-2201

    RCS->>RCS: Build temporal timeline
    RCS->>RCS: Identify causal chain
    RCS->>RCS: Determine compound failure

    RCS-->>Sup: RCA: Compound failure<br/>(deploy + Stripe degradation)<br/>Confidence: 85%

    Sup->>EV: Verify RCA claims
    EV->>Coral: Re-query key data points
    Coral-->>EV: Verified
    EV-->>Sup: Confidence: 0.88

    Sup->>WS: Emit "rca:ready"

    Sup-->>Trigger: Investigation Complete<br/>Timeline: 6 events<br/>Root Cause: Compound failure<br/>Recommendation: Rollback PR #1923
```

---

## 4. 🧠 LEARN Mode — Full Sequence Diagram

```mermaid
sequenceDiagram
    actor Trigger as Resolution Event
    participant Sup as Supervisor Agent
    participant PM as Postmortem Generator
    participant PMi as Pattern Miner
    participant RC as Reliability Coach
    participant EV as Evidence Verifier
    participant Coral as Coral SQL Runtime
    participant pgv as pgvector
    participant Redis as Redis Cache
    participant Sources as External APIs

    Trigger->>Sup: INC-2847 resolved (rollback at 12:15)
    Note over Sup: Mode: LEARN<br/>Input: Investigation results for INC-2847

    Sup->>PM: Generate postmortem
    PM->>PM: Compile timeline from investigation
    PM->>PM: Structure RCA narrative
    PM->>PM: Calculate impact (12 min downtime)
    PM->>PM: Generate action items
    PM-->>Sup: Postmortem document

    Sup->>PMi: Mine patterns
    PMi->>pgv: Search similar past incidents
    pgv-->>PMi: INC-2201, INC-1987, INC-1654 (auth-related)
    PMi->>Coral: SQL: PagerDuty incidents for payments (90 days)
    Coral->>Sources: PagerDuty API
    Sources-->>Coral: 4 incidents
    Coral-->>PMi: Incident history
    PMi->>Coral: SQL: GitHub ownership for payments/auth
    Coral->>Sources: GitHub API
    Sources-->>Coral: Ownership data
    Coral-->>PMi: Single owner detected

    PMi->>PMi: Pattern: "4 auth incidents in 90 days"
    PMi->>PMi: Pattern: "Same engineer, sole responder"
    PMi->>PMi: Pattern: "No runbook for critical module"
    PMi->>PMi: Classify: systemic risk (not isolated)
    PMi-->>Sup: PatternAnalysis {recurring: 3 patterns}

    Sup->>RC: Generate recommendations
    RC->>RC: Analyze patterns + bus factor + doc gaps
    RC-->>Sup: Recommendations:<br/>1. Redistribute auth ownership<br/>2. Create auth incident runbook<br/>3. Add Stripe degradation tests<br/>4. Implement deploy canary<br/>5. Rotate on-call for payments

    Sup->>EV: Verify pattern claims
    EV->>Coral: Re-query incident history counts
    Coral-->>EV: Verified: 4 incidents confirmed
    EV-->>Sup: Confidence: 0.95

    Note over Sup: CLOSED LOOP:<br/>Update org memory + risk scores

    Sup->>pgv: Store incident embedding
    Sup->>pgv: Store pattern embeddings
    Sup->>Redis: Update risk:payments (+25 points)
    Sup->>Redis: Update org:silo:payments (bus_factor=1)

    Sup-->>Trigger: Learn Complete:<br/>Postmortem generated<br/>3 patterns identified<br/>5 recommendations<br/>Risk scores updated
```

---

## 5. Closed-Loop Feedback — Sequence Diagram

This shows how Learn mode outputs flow back into Prevent mode.

```mermaid
sequenceDiagram
    participant Learn as 🧠 Learn Mode
    participant Redis as Redis
    participant pgv as pgvector
    participant Prevent as 🛡️ Prevent Mode
    participant Investigate as 🔥 Investigate Mode

    Note over Learn: After INC-2847 resolution

    Learn->>Redis: SET risk:payments = base + 25
    Learn->>Redis: SET org:silo:payments:auth = {bus_factor: 1}
    Learn->>pgv: INSERT incident embedding (INC-2847)
    Learn->>pgv: INSERT pattern: "auth = systemic risk"

    Note over Prevent: Next scheduled scan (15 min later)

    Prevent->>Redis: GET risk:payments
    Redis-->>Prevent: Elevated risk (+25 from Learn)
    Prevent->>Prevent: Payments now starts at ELEVATED baseline

    Note over Prevent: Result
    Prevent->>Prevent: "Payments risk: 82/100 (was 57)<br/>+25 from systemic auth pattern (INC-2847)"

    Note over Investigate: Next payments incident

    Investigate->>pgv: Search similar incidents for payments
    pgv-->>Investigate: INC-2847, INC-2201 (auth pattern)
    Investigate->>Investigate: Pre-loaded context:<br/>"4 auth incidents in 90 days.<br/>Last resolved by rollback."
    Investigate->>Investigate: Suggest resolution immediately
```

---

## 6. Live Investigation Timeline — Construction Flow

```mermaid
flowchart TD
    A["Incident Detected:<br/>INC-2847, payments, 12:03"] --> B["Supervisor: Set time window<br/>11:00 - 13:00"]

    B --> C["4 Agents Execute in Parallel"]

    C --> D["Deploy Correlator"]
    C --> E["Telemetry Agent"]
    C --> F["Internal Context Agent"]
    C --> G["Third-Party Dep Agent"]

    D --> D1["Event: 12:01 🚀<br/>PR #1923 deployed"]

    E --> E1["Event: 12:03 📈<br/>Latency spike p99→2100ms"]
    E --> E2["Event: 12:03 🐛<br/>847 auth_token_expired"]

    F --> F1["Event: 12:05 💬<br/>'auth failing after deploy'"]
    F --> F2["Event: 12:06 🚨<br/>PagerDuty alert triggered"]

    G --> G1["Event: 11:58 🌐<br/>Stripe API degraded"]

    D1 --> H["Collect All Events"]
    E1 --> H
    E2 --> H
    F1 --> H
    F2 --> H
    G1 --> H

    H --> I["Sort by Timestamp"]

    I --> J["Built Timeline"]
    J --> J1["11:58 🌐 Stripe degraded"]
    J --> J2["12:01 🚀 Deploy PR #1923"]
    J --> J3["12:03 📈 Latency spike"]
    J --> J4["12:03 🐛 Auth errors begin"]
    J --> J5["12:05 💬 Slack escalation"]
    J --> J6["12:06 🚨 PagerDuty alert"]

    J1 --> K["Root Cause Synthesizer"]
    J2 --> K
    J3 --> K
    J4 --> K
    J5 --> K
    J6 --> K

    K --> L["Identify Causal Chain:<br/>Stripe degradation (11:58)<br/>+ Deploy changed auth timing (12:01)<br/>= Cascading auth failures (12:03)"]

    L --> M["Compound Root Cause<br/>Confidence: 85%"]

    M --> N["Push to UI via WebSocket"]
```

---

## 7. Coral Data Layer — Cross-Source JOIN Sequence

```mermaid
sequenceDiagram
    participant Agent as Burnout Agent
    participant MCP as Coral MCP
    participant Engine as Coral SQL Engine
    participant GH as GitHub API
    participant PD as PagerDuty API
    participant Slack as Slack API

    Agent->>MCP: sql("SELECT engineer, after_hours, incidents, slack_activity<br/>FROM github.commits g<br/>JOIN pagerduty.incidents pd ON ...<br/>JOIN slack.messages s ON ...")

    MCP->>Engine: Parse cross-source JOIN

    par Fetch from each source
        Engine->>GH: GET /repos/{owner}/{repo}/commits
        GH-->>Engine: Page 1..N (with pagination)

    and
        Engine->>PD: GET /incidents
        PD-->>Engine: Page 1..N (with pagination)

    and
        Engine->>Slack: POST /conversations.history
        Slack-->>Engine: Messages (with cursor pagination)
    end

    Engine->>Engine: Materialize all result sets
    Engine->>Engine: Execute JOIN in-memory
    Engine->>Engine: Apply GROUP BY, aggregations
    Engine->>Engine: Apply ORDER BY, LIMIT
    Engine->>Engine: Format as Arrow IPC

    Engine-->>MCP: Unified tabular result
    MCP-->>Agent: Cross-source burnout data

    Note over Agent: Single SQL query →<br/>3 API sources →<br/>1 unified result set
```

---

## 8. Error Handling & Retry Flow

```mermaid
flowchart TD
    A["Agent Executes SQL"] --> B{"Coral Response?"}

    B -->|✅ Success| C["Process Results"]
    B -->|"429 Rate Limit"| D["Coral Auto-Backoff"]
    B -->|"401/403 Auth Error"| E["Source Unavailable"]
    B -->|"Query Syntax Error"| F["Schema Discovery"]
    B -->|"Timeout"| G["Simplify Query"]

    D --> D1["Wait per rate_limit config"]
    D1 --> A

    E --> E1["Mark source unavailable<br/>in shared state"]
    E1 --> E2["Supervisor: disable<br/>dependent agents"]
    E2 --> E3["Partial report with<br/>degradation notice"]

    F --> F1["describe_table()"]
    F1 --> F2["Reformulate with<br/>correct schema"]
    F2 --> A

    G --> G1["Add LIMIT<br/>Narrow time range<br/>Remove JOINs"]
    G1 --> A

    C --> H["Evidence Verifier"]
    H --> I{"Verified?"}

    I -->|"≥ 90% confidence"| J["Proceed to output"]
    I -->|"70-89%"| K["Proceed with caveats"]
    I -->|"< 70%"| L{"Retry count < 3?"}
    L -->|Yes| M["Retry agent with<br/>corrected parameters"]
    M --> A
    L -->|No| N["Proceed with low<br/>confidence warning"]
```

---

## 9. Scheduled Prevent Scan — Temporal Worker Flow

```mermaid
sequenceDiagram
    participant Temporal as Temporal Worker
    participant Sup as Supervisor Agent
    participant Agents as Prevent Agents
    participant Redis as Redis
    participant WS as WebSocket

    loop Every 15 minutes
        Temporal->>Sup: Trigger scheduled Prevent scan

        Sup->>Redis: GET last_scan_timestamp
        Redis-->>Sup: 15 min ago

        Sup->>Agents: Run full Prevent analysis
        Note over Agents: All 4 Prevent agents<br/>execute in parallel

        Agents-->>Sup: Updated risk scores

        Sup->>Redis: SET risk:{service} for all services
        Sup->>Redis: SET org:burnout:{engineer} for flagged

        alt Risk score changed significantly (>10 points)
            Sup->>WS: Emit "risk:updated" with delta
            Note over WS: Dashboard updates<br/>in real-time
        end
    end
```

---

## 10. FSM Supervisor — State Machine Diagram

```mermaid
stateDiagram-v2
    [*] --> IDLE

    IDLE --> SCANNING : user_query / scheduled_scan
    SCANNING --> RISK_DETECTED : risk_score >= threshold
    SCANNING --> IDLE : scan_complete (no risk)

    RISK_DETECTED --> INVESTIGATING : incident_webhook
    RISK_DETECTED --> IDLE : timeout (no incident)

    IDLE --> INVESTIGATING : incident_webhook (direct)

    INVESTIGATING --> RESOLVED : resolution_event
    RESOLVED --> LEARNING : auto_trigger

    LEARNING --> IDLE : learn_complete

    note right of RISK_DETECTED
        Prevent context carried forward
        into Investigation if cascaded
    end note

    note right of LEARNING
        Updated risk baselines
        immediately available
        for next Prevent scan
    end note
```

---

## 11. Evaluator-Optimizer Verification Loop

```mermaid
sequenceDiagram
    participant Agents as Specialist Agents
    participant EV as Evidence Verifier
    participant State as OpsCrewState

    Agents->>State: Write agent_results
    State->>EV: Read agent_results

    EV->>EV: Sample 20-30% of claims
    EV->>EV: Re-query Coral for verification

    alt confidence >= 0.85
        EV->>State: Write verified_results (PASS)
    else confidence < 0.85 (iteration 1)
        EV->>Agents: Send VerificationFeedback<br/>(unsupported claims identified)
        Note over Agents: refine(feedback) method<br/>re-analyzes with additional context
        Agents->>State: Write refined agent_results
        State->>EV: Re-verify refined results

        alt confidence >= 0.85
            EV->>State: Write verified_results (PASS after refinement)
        else confidence < 0.85 (iteration 2 — final)
            EV->>State: Write verified_results<br/>with flagged_claims and LOW confidence
        end
    end
```

---

## 12. Budget-Aware Agent Execution Flow

```mermaid
flowchart TD
    A["Agent.analyze() called"] --> B["BudgetTracker initialized<br/>(max_tokens, max_duration, max_queries)"]

    B --> C["Phase 1: _gather()<br/>Execute SQL queries via Coral"]

    C --> D{"Budget at 80%?"}
    D -->|No| E["Phase 2: _compute()<br/>Domain logic, scoring"]
    D -->|Yes| F["Produce partial AgentResult<br/>(partial=True, gathered data only)"]

    E --> G{"Budget at 80%?"}
    G -->|No| H["Phase 3: _synthesize()<br/>LLM-powered narrative"]
    G -->|Yes| I["Produce partial AgentResult<br/>(partial=True, computed scores only)"]

    H --> J["Full AgentResult<br/>(partial=False)"]

    F --> K["Return to Supervisor"]
    I --> K
    J --> K

    K --> L{"Any agents under budget?"}
    L -->|Yes| M["Supervisor redistributes<br/>unused budget to slow agents"]
    L -->|No| N["Proceed to Evidence Verifier"]
    M --> N
```

---

## 13. A-MEM Pattern Graph — Memory Linking Flow

```mermaid
sequenceDiagram
    participant PM as Pattern Miner Agent
    participant PG as pgvector
    participant Links as PatternLink Table
    participant RC as Reliability Coach Agent

    PM->>PM: Extract pattern from incident
    PM->>PG: Generate embedding + store pattern

    PM->>PG: search_similar(embedding, top_k=5)
    PG-->>PM: Similar existing patterns

    loop For each similar pattern (similarity > 0.7)
        PM->>PM: Classify link type<br/>(causal / co-occurring / escalation)
        PM->>Links: INSERT PatternLink<br/>(source_id, target_id, link_type, strength)
    end

    Note over Links: Pattern graph grows<br/>with every incident resolution

    RC->>PG: search_similar(current_service_pattern)
    PG-->>RC: Direct matches
    RC->>Links: GET linked patterns (traverse graph)
    Links-->>RC: Causal chains + co-occurring patterns
    RC->>RC: Generate deeper coaching<br/>using graph context
```

---

## 14. Safety Guard Middleware Flow

```mermaid
flowchart TD
    A["Agent produces AgentResult"] --> B["SafetyGuard Middleware"]

    B --> C["Input Guard:<br/>Scan Coral SQL results<br/>for injection patterns"]
    C --> D{"Injection detected?"}
    D -->|Yes| E["Sanitize + log warning"]
    D -->|No| F["Pass through"]

    E --> F
    F --> G["Output Guard:<br/>Classify recommendation severity"]
    G --> H{"Sensitivity level?"}
    H -->|LOW / MEDIUM| I["Pass to user directly"]
    H -->|HIGH| J["Add severity banner"]
    H -->|SENSITIVE| K["Redact PII +<br/>require human approval"]

    I --> L["Deliver to frontend"]
    J --> L
    K --> L
```

---

*Document Version: 3.0 — May 26, 2026*

