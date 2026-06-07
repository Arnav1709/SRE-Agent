# Activity Diagrams

## **OpsCrew — Autonomous Engineering Command Center**

> *UML-style activity diagrams showing workflows, decision logic, and state transitions across all three operating modes.*

> [!IMPORTANT]
> **v3.1 reading notes (diagrams predate these fixes):**
> - **Verifier thresholds** shown as `≥0.90 / 0.70-0.89 / <0.70` (§2, §7) are **superseded** by `<0.85 → refine(), max 2 iters`; bands `≥0.85` / `0.70-0.85` / `<0.70` (ADR-007).
> - **"PagerDuty webhook"** triggers (§1, §3, §5) = the **incident poller** (Coral is pull-only; ADR-003).
> - **Startup gate** "≥4 of 8 sources" (§1, §8) is replaced by **per-agent capability gating** — disable agents whose required sources are absent; abort only if a mode has zero runnable agents (coral_integration_spec §8).
> - **Demo numbers** are canonical: Payments **78 → +14 → 92**; **4 auth incidents/90d** (ADR-010). Treat any other deltas in §9 as legacy.
> - Every "Query: …" step assumes the **Service Catalog** supplies the source's required filters (ADR-001).

---

## 1. Master System Activity — Full Lifecycle

```mermaid
flowchart TD
    Start(["🟢 OpsCrew Starts"]) --> Init["Initialize System"]

    Init --> I1["Connect to Coral via MCP"]
    I1 --> I2["Discover available sources"]
    I2 --> I3{"≥ 4 of 8 sources<br/>available?"}

    I3 -->|No| I4["❌ Abort:<br/>Insufficient data sources"]
    I3 -->|Yes| I5["Cache table schemas"]
    I5 --> I6["Connect Redis + pgvector"]
    I6 --> I7["Start Temporal workers"]
    I7 --> I8["Start WebSocket server"]
    I8 --> Ready["✅ System Ready"]

    Ready --> Listen["Listen for triggers"]

    Listen --> T1{"Trigger Type?"}

    T1 -->|"Scheduled scan<br/>(Temporal, every 15m)"| Prevent
    T1 -->|"User: 'What's at risk?'"| Prevent
    T1 -->|"PagerDuty webhook"| Investigate
    T1 -->|"User: 'Incident in payments'"| Investigate
    T1 -->|"Resolution event"| Learn
    T1 -->|"User: 'What did we learn?'"| Learn
    T1 -->|"User: 'Full briefing'"| All

    subgraph Prevent["🛡️ PREVENT MODE"]
        P1["Activate Prevent Agents"] --> P2["Parallel: Delivery Risk,<br/>Burnout, Knowledge Silo,<br/>Reliability Drift"]
        P2 --> P3["Aggregate risk scores"]
        P3 --> P4["Evidence Verification"]
        P4 --> P5["Cache in Redis"]
        P5 --> P6["Push updates via WebSocket"]
    end

    subgraph Investigate["🔥 INVESTIGATE MODE"]
        V1["Activate Investigate Agents"] --> V2["Parallel: Deploy Correlator,<br/>Telemetry, Internal Context,<br/>Third-Party Deps"]
        V2 --> V3["Stream timeline events<br/>via WebSocket"]
        V3 --> V4["Root Cause Synthesizer"]
        V4 --> V5["Evidence Verification"]
        V5 --> V6["Deliver RCA + Timeline"]
    end

    subgraph Learn["🧠 LEARN MODE"]
        L1["Activate Learn Agents"] --> L2["Postmortem Generator"]
        L2 --> L3["Pattern Miner<br/>(pgvector similarity search)"]
        L3 --> L4["Reliability Coach"]
        L4 --> L5["Evidence Verification"]
        L5 --> L6["Update org memory"]
    end

    subgraph All["ALL MODES"]
        A1["Run Prevent + Investigate +<br/>Learn in sequence"]
    end

    Prevent --> ClosedLoop
    Investigate --> ClosedLoop
    Learn --> ClosedLoop
    All --> ClosedLoop

    ClosedLoop["Closed Loop:<br/>Learn → updates → Prevent"]
    ClosedLoop --> Listen
```

---

## 2. 🛡️ Prevent Mode — Detailed Activity

```mermaid
flowchart TD
    Start(["🛡️ PREVENT Mode<br/>Triggered"]) --> A["Supervisor: Identify<br/>target services"]

    A --> B["Retrieve service list<br/>from Coral schemas"]
    B --> C["For Each Service"]

    C --> D["Fork: 4 Parallel Agents"]

    D --> E["Delivery Risk Agent"]
    D --> F["Burnout Detection Agent"]
    D --> G["Knowledge Silo Agent"]
    D --> H["Reliability Drift Agent"]

    subgraph DR["Delivery Risk"]
        E --> E1["Query: GitHub aging PRs"]
        E1 --> E2["Query: Linear stalled issues"]
        E2 --> E3["Query: Review queue imbalance"]
        E3 --> E4["Compute delivery risk score"]
        E4 --> E5["Identify top 3 factors"]
    end

    subgraph BO["Burnout Detection"]
        F --> F1["Query: After-hours commits<br/>(GitHub)"]
        F1 --> F2["Query: Incident response load<br/>(PagerDuty)"]
        F2 --> F3["Query: Late-night Slack activity"]
        F3 --> F4["Query: Sprint overcommitment<br/>(Linear)"]
        F4 --> F5["Cross-correlate by engineer"]
        F5 --> F6["Compute burnout score<br/>per engineer"]
    end

    subgraph KS["Knowledge Silo"]
        G --> G1["Query: Commit ownership<br/>concentration (GitHub)"]
        G1 --> G2["Query: PR review monopolies<br/>(GitHub)"]
        G2 --> G3["Query: Doc coverage<br/>(Notion)"]
        G3 --> G4["Query: Repeated questions<br/>(Slack)"]
        G4 --> G5["Compute bus factor<br/>per service"]
    end

    subgraph RDrift["Reliability Drift"]
        H --> H1["Query: Sentry error trends<br/>(7-day new vs. resolved)"]
        H1 --> H2["Query: Deploy frequency<br/>anomaly (GitHub)"]
        H2 --> H3["Query: Datadog metric<br/>drift (latency, error rate)"]
        H3 --> H4["Compare against<br/>30-day baselines"]
        H4 --> H5["Compute drift severity"]
    end

    E5 --> I["Join: Merge All<br/>Agent Results"]
    F6 --> I
    G5 --> I
    H5 --> I

    I --> J["Compute Composite<br/>Risk Score per Service"]

    J --> K["Risk = w₁×delivery + w₂×burnout<br/>+ w₃×silo + w₄×drift<br/>+ baseline_adjustment (from Learn)"]

    K --> L{"Risk Level?"}

    L -->|"0-30"| M1["🟢 LOW"]
    L -->|"31-60"| M2["🟡 MODERATE"]
    L -->|"61-80"| M3["🟠 HIGH"]
    L -->|"81-100"| M4["🔴 CRITICAL"]

    M1 --> N["Evidence Verifier:<br/>Spot-check 20-30%"]
    M2 --> N
    M3 --> N
    M4 --> N

    N --> O{"Verified?"}
    O -->|"≥ 90%"| P["✅ Cache in Redis"]
    O -->|"70-89%"| Q["⚠️ Cache with caveats"]
    O -->|"< 70%"| R["🔄 Retry flagged agents"]
    R --> D

    P --> S["Push to Dashboard<br/>via WebSocket"]
    Q --> S

    S --> T{"More services?"}
    T -->|Yes| C
    T -->|No| End(["🛡️ Prevent Scan<br/>Complete"])
```

---

## 3. 🔥 Investigate Mode — Detailed Activity

```mermaid
flowchart TD
    Start(["🔥 INVESTIGATE Mode<br/>INC-2847 detected"]) --> A["Supervisor: Extract<br/>incident metadata"]

    A --> A1["Service: payments"]
    A --> A2["Start time: 12:03"]
    A --> A3["Severity: HIGH"]

    A1 --> B["Set investigation<br/>time window: 11:00-13:00"]
    A2 --> B
    A3 --> B

    B --> C["Check org memory"]
    C --> C1["pgvector: Similar<br/>past incidents?"]
    C1 --> C2{"Match found?"}
    C2 -->|Yes| C3["Pre-load context:<br/>'INC-2201 (March, auth module)'"]
    C2 -->|No| C4["No prior context"]

    C3 --> D["Fork: 4 Parallel<br/>Investigation Agents"]
    C4 --> D

    D --> E["Deploy Correlator"]
    D --> F["Telemetry Agent"]
    D --> G["Internal Context Agent"]
    D --> H["Third-Party Dep Agent"]

    subgraph DCor["Deploy Correlator"]
        E --> E1["Query: GitHub PRs merged<br/>±4h of 12:03"]
        E1 --> E2["Query: GitHub commits<br/>±2h of 12:03"]
        E2 --> E3["Query: Datadog deploy<br/>events near 12:03"]
        E3 --> E4["Score: deploy-as-cause<br/>confidence"]
        E4 --> E5["📡 WebSocket:<br/>'12:01 🚀 Deploy PR #1923'"]
    end

    subgraph Telem["Telemetry Agent"]
        F --> F1["Query: Datadog metrics<br/>(payments, 11:00-13:00)"]
        F1 --> F2["Detect anomalies vs.<br/>7-day baseline"]
        F2 --> F3["Query: Sentry errors<br/>(payments, 11:00-13:00)"]
        F3 --> F4["Identify error spike"]
        F4 --> F5["📡 WebSocket:<br/>'12:03 📈 Latency spike'<br/>'12:03 🐛 847 auth errors'"]
    end

    subgraph IntCtx["Internal Context Agent"]
        G --> G1["Query: Slack #payments<br/>messages (11:00-13:00)"]
        G1 --> G2["Identify escalation<br/>language + confusion"]
        G2 --> G3["Query: Notion runbooks<br/>for payments"]
        G3 --> G4["Check runbook freshness"]
        G4 --> G5["Query: PagerDuty history<br/>for payments service"]
        G5 --> G6["📡 WebSocket:<br/>'12:05 💬 Slack escalation'"]
    end

    subgraph ThirdP["Third-Party Dep Agent"]
        H --> H1["Query: StatusGator<br/>services status"]
        H1 --> H2["Check: Stripe, AWS,<br/>Cloudflare status"]
        H2 --> H3{"External<br/>degradation?"}
        H3 -->|Yes| H4["Correlate timeline<br/>with incident"]
        H3 -->|No| H5["External deps clear"]
        H4 --> H6["📡 WebSocket:<br/>'11:58 🌐 Stripe degraded'"]
    end

    E5 --> I["Collect All<br/>Timeline Events"]
    F5 --> I
    G6 --> I
    H6 --> I
    H5 --> I

    I --> J["Sort events<br/>chronologically"]

    J --> K["Root Cause Synthesizer"]

    K --> K1["Build temporal<br/>causality chain"]
    K1 --> K2{"Single cause or<br/>compound failure?"}
    K2 -->|Single| K3["Identify primary cause"]
    K2 -->|Compound| K4["Map interacting factors"]

    K3 --> K5["Generate RCA narrative"]
    K4 --> K5

    K5 --> K6["Assign confidence score"]
    K6 --> K7["Generate mitigation<br/>recommendation"]

    K7 --> L["Evidence Verifier"]
    L --> L1{"Timeline events<br/>verified?"}
    L1 -->|Yes| M["📡 WebSocket:<br/>'rca:ready'"]
    L1 -->|No| N["Retry with corrected<br/>data points"]
    N --> K

    M --> End(["🔥 Investigation<br/>Complete"])
```

---

## 4. 🧠 Learn Mode — Detailed Activity

```mermaid
flowchart TD
    Start(["🧠 LEARN Mode<br/>INC-2847 Resolved"]) --> A["Supervisor: Load<br/>investigation results"]

    A --> A1["Timeline: 6 events"]
    A --> A2["RCA: Compound failure"]
    A --> A3["Duration: 12 minutes"]

    A1 --> B["Step 1: Postmortem Generator"]
    A2 --> B
    A3 --> B

    subgraph PM["Postmortem Generation"]
        B --> B1["Compile incident timeline"]
        B1 --> B2["Structure root cause<br/>narrative"]
        B2 --> B3["Calculate impact:<br/>12 min downtime,<br/>payments service affected"]
        B3 --> B4["Generate action items<br/>with suggested owners"]
        B4 --> B5["Write what went well /<br/>what went wrong"]
    end

    B5 --> C["Step 2: Pattern Miner"]

    subgraph PatMine["Pattern Mining"]
        C --> C1["Embed current incident:<br/>service + error_type +<br/>module + symptoms"]
        C1 --> C2["pgvector: Similarity<br/>search (top 5)"]
        C2 --> C3{"Similar incidents<br/>found?"}
        C3 -->|Yes| C4["Analyze commonalities"]
        C3 -->|No| C5["First occurrence<br/>of this pattern"]
        C4 --> C6["Query: PagerDuty history<br/>for this service (90 days)"]
        C6 --> C7["Query: GitHub ownership<br/>for affected module"]
        C7 --> C8["Classify pattern type"]
        C5 --> C8

        C8 --> C9{"Pattern Type?"}
        C9 -->|"👤 People"| C10["Same engineer bottleneck<br/>Same responder overload"]
        C9 -->|"🏗️ Architecture"| C11["Same dependency failure<br/>Same module breaking"]
        C9 -->|"⚙️ Process"| C12["Missing deploy gates<br/>Inadequate review"]
        C9 -->|"💻 Code"| C13["Similar error signatures<br/>Repeated bug patterns"]
    end

    C10 --> D["Step 3: Reliability Coach"]
    C11 --> D
    C12 --> D
    C13 --> D

    subgraph Coach["Reliability Coaching"]
        D --> D1["Analyze patterns +<br/>bus factors + doc gaps"]
        D1 --> D2["Generate recommendations<br/>per category"]

        D2 --> D3["Ownership:<br/>Redistribute, rotate,<br/>pair programming"]
        D2 --> D4["Documentation:<br/>Create runbooks,<br/>update stale docs"]
        D2 --> D5["Testing:<br/>Add integration tests,<br/>failure scenario coverage"]
        D2 --> D6["Architecture:<br/>Reduce SPOFs,<br/>add canaries"]
        D2 --> D7["Process:<br/>Improve deploy gates,<br/>review requirements"]

        D3 --> D8["Prioritize by impact"]
        D4 --> D8
        D5 --> D8
        D6 --> D8
        D7 --> D8
    end

    D8 --> E["Evidence Verifier:<br/>Validate pattern claims"]

    E --> E1{"Patterns verified?"}
    E1 -->|Yes| F["Update Organizational Memory"]
    E1 -->|No| E2["Retry pattern mining<br/>with corrected data"]
    E2 --> C

    subgraph Memory["Memory Updates (Closed Loop)"]
        F --> F1["pgvector: Store<br/>incident embedding"]
        F --> F2["pgvector: Store<br/>pattern embeddings"]
        F --> F3["Redis: Adjust<br/>risk:payments (+25)"]
        F --> F4["Redis: Update<br/>org:silo:payments"]
        F --> F5["Redis: Flag<br/>org:burnout:engineer_x"]
    end

    F1 --> G["Outputs Ready"]
    F2 --> G
    F3 --> G
    F4 --> G
    F5 --> G

    G --> G1["📄 Postmortem document"]
    G --> G2["🔍 Pattern analysis report"]
    G --> G3["📋 Prioritized recommendations"]
    G --> G4["🔄 Updated risk scores"]

    G1 --> End(["🧠 Learn Complete<br/>Org memory updated<br/>Prevent mode recalibrated"])
    G2 --> End
    G3 --> End
    G4 --> End
```

---

## 5. Closed-Loop Intelligence — State Machine

```mermaid
flowchart TD
    subgraph CL["CLOSED-LOOP STATE MACHINE"]

        P["🛡️ PREVENT<br/>Continuous monitoring"]
        I["🔥 INVESTIGATE<br/>Active investigation"]
        L["🧠 LEARN<br/>Post-incident learning"]

        P -->|"Incident detected<br/>(PagerDuty webhook)"| I
        I -->|"Incident resolved<br/>(resolution event)"| L
        L -->|"Memory updated<br/>(risk scores recalibrated)"| P

        P -->|"No incident<br/>(scheduled scan)"| P
        I -->|"Still investigating<br/>(agents running)"| I
        L -->|"Still learning<br/>(patterns mining)"| L
    end

    subgraph FeedbackPaths["FEEDBACK PATHS"]
        L1["Pattern: 'auth = systemic risk'"]
        L2["Risk adjustment: +25 points"]
        L3["Incident embedding stored"]

        L --> L1
        L --> L2
        L --> L3

        L1 -->|"Next Prevent scan"| P1["Payments starts at<br/>ELEVATED baseline"]
        L2 --> P1
        L3 -->|"Next investigation"| I1["Pre-loaded context:<br/>'4 auth incidents in 90 days'"]
    end
```

---

## 6. Agent Internal Activity — Generic Pattern

Every specialist agent follows this internal workflow:

```mermaid
flowchart TD
    Start(["Agent Activated"]) --> A["Receive task +<br/>shared state context"]

    A --> B["Schema Discovery"]
    B --> B1["Coral: list_tables()"]
    B1 --> B2["Coral: describe_table()"]
    B2 --> B3["Identify required filters<br/>+ available columns"]

    B3 --> C["Query Construction"]
    C --> C1["Build SQL queries<br/>for domain"]
    C1 --> C2["Apply required filters"]
    C2 --> C3["Add time bounds + LIMIT"]

    C3 --> D["Execute Queries"]
    D --> D1["Coral: sql(query)"]

    D1 --> E{"Success?"}

    E -->|"✅ Results"| F["Analyze"]
    E -->|"❌ Missing filter"| G1["describe_table()<br/>→ reformulate"]
    E -->|"❌ Rate limit"| G2["Coral handles<br/>backoff → retry"]
    E -->|"❌ Auth error"| G3["Report source<br/>unavailable"]

    G1 --> D
    G2 --> D
    G3 --> H["Return partial<br/>with disclaimer"]

    F --> F1["Compute domain-specific<br/>metrics + scores"]
    F1 --> F2["Identify anomalies<br/>+ patterns"]
    F2 --> F3["Generate insights<br/>(natural language)"]

    F3 --> I{"Multi-source<br/>JOIN needed?"}
    I -->|Yes| I1["Execute cross-source<br/>JOIN query via Coral"]
    I1 --> I2["Identify causal<br/>correlations"]
    I -->|No| I3["Single-source<br/>analysis complete"]

    I2 --> J["Structure Output"]
    I3 --> J

    J --> J1["Build typed result object"]
    J1 --> J2["Attach evidence citations<br/>(SQL queries + data points)"]
    J2 --> J3["Set confidence level"]

    J3 --> K["Write to LangGraph<br/>shared state"]
    H --> K

    K --> End(["Return to Supervisor"])
```

---

## 7. Evidence Verification — Detailed Activity

```mermaid
flowchart TD
    Start(["Evidence Verifier<br/>Activated"]) --> A["Parse all claims<br/>from agent outputs"]

    A --> B["Categorize Claims"]

    B --> B1["📊 Numeric claims<br/>'78% of commits'<br/>'847 errors'<br/>'3× increase'"]
    B --> B2["📅 Temporal claims<br/>'increased this week'<br/>'spiked at 12:03'"]
    B --> B3["🔗 Relational claims<br/>'X owns service Y'<br/>'caused by deploy Z'"]

    B1 --> C["Sample 20-30%<br/>of all claims"]
    B2 --> C
    B3 --> C

    C --> D["For Each Sampled Claim"]

    D --> E["Extract: original SQL query<br/>from evidence citation"]
    E --> F["Re-execute via Coral"]

    F --> G{"Results Match?"}

    G -->|"Match<br/>(±5% tolerance)"| H["✅ VERIFIED"]
    G -->|"Minor discrepancy<br/>(5-20% off)"| I["⚠️ ADJUSTED<br/>Update with correct value"]
    G -->|"Major discrepancy<br/>(>20% off)"| J["❌ FLAGGED<br/>Mark for retry"]

    H --> K{"More claims?"}
    I --> K
    J --> K

    K -->|Yes| D
    K -->|No| L["Compute Confidence Score"]

    L --> L1["confidence = verified / total_sampled"]

    L1 --> M{"Confidence<br/>Level?"}

    M -->|"≥ 0.90"| N["🟢 HIGH CONFIDENCE<br/>Proceed to output"]
    M -->|"0.70 - 0.89"| O["🟡 MEDIUM CONFIDENCE<br/>Proceed with caveats"]
    M -->|"< 0.70"| P["🔴 LOW CONFIDENCE<br/>Trigger agent retry"]

    N --> Q["Return VerifiedResults"]
    O --> Q
    P --> R["Return flagged claims<br/>for re-investigation"]

    Q --> End(["Back to Supervisor"])
    R --> End
```

---

## 8. System Startup — Initialization Activity

```mermaid
flowchart TD
    Start(["🟢 OpsCrew Boot"]) --> A["Initialize Python runtime<br/>+ LangGraph state graph"]

    A --> B["Connect to Coral<br/>via MCP stdio"]
    B --> B1{"Coral responds?"}
    B1 -->|No| B2["❌ Fatal: Coral required"]
    B1 -->|Yes| C["Schema Discovery"]

    C --> C1["Coral: list_tables()"]
    C1 --> C2["Parse available sources"]

    C2 --> D["Health Check: Each Source"]
    D --> D1["For each source:<br/>sql('SELECT 1 FROM source.table LIMIT 1')"]

    D1 --> D2{"Source<br/>responds?"}
    D2 -->|Yes| D3["✅ AVAILABLE"]
    D2 -->|No| D4["⚠️ UNAVAILABLE"]

    D3 --> D5{"More sources?"}
    D4 --> D5
    D5 -->|Yes| D1
    D5 -->|No| E["Build availability map"]

    E --> E1{"≥ 4 sources<br/>available?"}
    E1 -->|No| E2["❌ Abort:<br/>Insufficient coverage"]
    E1 -->|Yes| F["Configure agent pool"]

    F --> F1["Enable agents with<br/>available sources"]
    F1 --> F2["Disable agents with<br/>missing sources"]

    F2 --> G["Connect Redis"]
    G --> G1{"Redis available?"}
    G1 -->|Yes| G2["✅ Full caching"]
    G1 -->|No| G3["⚠️ In-memory fallback"]

    G2 --> H["Connect pgvector"]
    G3 --> H
    H --> H1{"pgvector available?"}
    H1 -->|Yes| H2["✅ Full org memory"]
    H1 -->|No| H3["⚠️ No similarity search"]

    H2 --> I["Start services"]
    H3 --> I

    I --> I1["Start Temporal worker<br/>(scheduled Prevent scans)"]
    I1 --> I2["Start WebSocket server"]
    I2 --> I3["Start REST API server"]

    I3 --> J["Run initial Prevent scan"]
    J --> K["Cache baseline risk scores"]

    K --> Ready(["✅ System Ready<br/>Listening for triggers"])
```

---

## 9. Demo Journey — End-to-End Activity

```mermaid
flowchart TD
    Start(["🎬 DEMO START"]) --> Act1

    subgraph Act1["ACT 1 — PREVENT"]
        A1["Trigger: Scheduled scan completes"]
        A1 --> A2["Dashboard shows:<br/>Payments: 78/100 🟠 HIGH"]
        A2 --> A3["Details:<br/>• 3 aging PRs (oldest: 6 days)<br/>• Bus factor = 1 (Engineer X)<br/>• Sentry errors +45%<br/>• Engineer X burnout risk: 87"]
        A3 --> A4["Narrator: 'This service<br/>is set up to fail.'"]
    end

    Act1 --> Act2

    subgraph Act2["ACT 2 — INVESTIGATE"]
        B1["⚡ Outage hits payments"]
        B1 --> B2["Agents auto-activate"]
        B2 --> B3["Live timeline builds<br/>on screen in real-time:"]
        B3 --> B4["11:58 🌐 Stripe degraded"]
        B4 --> B5["12:01 🚀 Deploy PR #1923"]
        B5 --> B6["12:03 📈 Latency spike"]
        B6 --> B7["12:03 🐛 847 auth errors"]
        B7 --> B8["12:05 💬 Slack escalation"]
        B8 --> B9["12:06 🚨 PagerDuty alert"]
        B9 --> B10["RCA: Compound failure<br/>(deploy + Stripe degradation)"]
        B10 --> B11["Narrator: 'Here's exactly<br/>what happened and why.'"]
    end

    Act2 --> Act3

    subgraph Act3["ACT 3 — LEARN"]
        C1["Incident resolved (rollback)"]
        C1 --> C2["Postmortem auto-generated"]
        C2 --> C3["Pattern Miner:<br/>'4th auth incident in 90 days.<br/>Systemic risk, not isolated.'"]
        C3 --> C4["Reliability Coach:<br/>5 recommendations"]
        C4 --> C5["Risk scores updated:<br/>Payments: 78 → 92 🔴"]
        C5 --> C6["Narrator: 'The system just<br/>got smarter. Next time,<br/>Prevent catches this earlier.'"]
    end

    Act3 --> End(["🎬 DEMO END<br/>'An autonomous engineering<br/>command center that<br/>continuously improves.'"])
```

## 10. Budget-Aware Three-Phase Agent — Internal Workflow

```mermaid
flowchart TD
    Start(["Agent Activated"]) --> Init["BudgetTracker initialized<br/>(max_tokens, max_duration, max_queries)"]

    Init --> Phase1

    subgraph Phase1["Phase 1: _gather()"]
        G1["Execute SQL Query 1"] --> G2["Execute SQL Query 2"]
        G2 --> G3["Execute SQL Query N"]
        G3 --> G4["Raw data collected"]
    end

    Phase1 --> BC1{"Budget ≥ 80%<br/>consumed?"}
    BC1 -->|Yes| PR1["Return PARTIAL result<br/>(raw data only, partial=True)"]
    BC1 -->|No| Phase2

    subgraph Phase2["Phase 2: _compute()"]
        C1["Domain logic:<br/>scoring, aggregation"] --> C2["Anomaly detection<br/>against baselines"]
        C2 --> C3["Generate typed metrics<br/>(Pydantic models)"]
    end

    Phase2 --> BC2{"Budget ≥ 80%<br/>consumed?"}
    BC2 -->|Yes| PR2["Return PARTIAL result<br/>(computed scores, partial=True)"]
    BC2 -->|No| Phase3

    subgraph Phase3["Phase 3: _synthesize()"]
        S1["Build LLM prompt<br/>with computed data"] --> S2["LLM generates<br/>natural language insight"]
        S2 --> S3["Attach evidence citations"]
    end

    Phase3 --> FR["Return FULL result<br/>(partial=False)"]

    PR1 --> Cache
    PR2 --> Cache
    FR --> Cache

    Cache["Cache _gather() and<br/>_compute() results in Redis"] --> Metrics["Record AgentMetrics:<br/>latency, tokens, queries, errors"]
    Metrics --> End(["Return to Supervisor"])
```

---

## 11. FSM Supervisor — Auto-Cascading Activity

```mermaid
flowchart TD
    Start(["FSM: IDLE State"]) --> Trigger{"Trigger received?"}

    Trigger -->|"Scheduled scan /<br/>User query"| SCANNING["FSM → SCANNING"]
    Trigger -->|"Incident webhook<br/>(direct)"| INVESTIGATING["FSM → INVESTIGATING"]

    SCANNING --> RunPrevent["Run 4 Prevent Agents<br/>(parallel, budget-aware)"]
    RunPrevent --> EvalRisk{"Max risk score<br/>≥ threshold?"}

    EvalRisk -->|"No"| BackIdle1["FSM → IDLE<br/>(no risk detected)"]
    EvalRisk -->|"Yes"| RISK_DETECTED["FSM → RISK_DETECTED<br/>Alert generated"]

    RISK_DETECTED --> WaitIncident{"Incident webhook<br/>within timeout?"}
    WaitIncident -->|"No (timeout)"| BackIdle2["FSM → IDLE<br/>(risk noted, no incident)"]
    WaitIncident -->|"Yes"| CASCADE["🔄 AUTO-CASCADE:<br/>Carry Prevent context<br/>into Investigation"]

    CASCADE --> INVESTIGATING

    INVESTIGATING --> RunInvestigate["Run 5 Investigate Agents<br/>(parallel, budget-aware)"]
    RunInvestigate --> EvalOpLoop["Evaluator-Optimizer Loop<br/>(verify evidence, max 2 iter)"]
    EvalOpLoop --> SafetyGuard1["SafetyGuard: classify<br/>+ redact outputs"]
    SafetyGuard1 --> DeliverRCA["Deliver RCA +<br/>Timeline via WebSocket"]
    DeliverRCA --> WaitResolve{"Resolution<br/>event?"}

    WaitResolve -->|"Yes"| RESOLVED["FSM → RESOLVED<br/>(transition state)"]

    RESOLVED --> AutoLearn["🔄 AUTO-CASCADE:<br/>Feed investigation data<br/>into Learn pipeline"]

    AutoLearn --> LEARNING["FSM → LEARNING"]
    LEARNING --> RunLearn["Run 3 Learn Agents<br/>(sequential)"]
    RunLearn --> LinkPatterns["A-MEM: Create PatternLinks<br/>to existing patterns"]
    LinkPatterns --> UpdateMemory["Update org memory<br/>(pgvector + Redis baselines)"]
    UpdateMemory --> BackIdle3["FSM → IDLE<br/>(risk baselines recalibrated)"]

    BackIdle1 --> End(["Return to listening"])
    BackIdle2 --> End
    BackIdle3 --> End
```

---

## 12. Evaluator-Optimizer Loop — Detailed Activity

```mermaid
flowchart TD
    Start(["Evidence Verifier<br/>Activated"]) --> Parse["Parse all claims<br/>from agent results"]
    Parse --> Sample["Sample 20-30%<br/>of claims"]
    Sample --> ReQuery["Re-execute original<br/>SQL via Coral"]
    ReQuery --> Compare["Compare results"]

    Compare --> Score["Compute confidence_score"]
    Score --> Check1{"confidence<br/>≥ 0.85?"}

    Check1 -->|"Yes"| Pass["✅ PASS<br/>Write verified_results"]
    Check1 -->|"No (Iteration 1)"| Feedback["Generate VerificationFeedback:<br/>• List unsupported claims<br/>• Identify data discrepancies<br/>• Suggest corrections"]

    Feedback --> SendBack["Send feedback to<br/>originating agents"]
    SendBack --> Refine["Agents call refine(feedback):<br/>• Re-query with additional context<br/>• Adjust calculations<br/>• Update evidence citations"]
    Refine --> ReVerify["Re-execute verification<br/>on refined results"]

    ReVerify --> Score2["Recompute confidence_score"]
    Score2 --> Check2{"confidence<br/>≥ 0.85?"}

    Check2 -->|"Yes"| PassRefined["✅ PASS (after refinement)<br/>Write verified_results"]
    Check2 -->|"No (Iteration 2 — FINAL)"| AcceptLow["⚠️ ACCEPT with LOW confidence<br/>Write verified_results +<br/>flagged_claims list"]

    Pass --> End(["Return to graph"])
    PassRefined --> End
    AcceptLow --> End
```

---

## 13. Safety Guard Middleware — Processing Pipeline

```mermaid
flowchart TD
    Start(["Agent output<br/>enters SafetyGuard"]) --> InputGuard

    subgraph InputGuard["INPUT GUARD"]
        IG1["Scan Coral SQL results<br/>in evidence citations"] --> IG2{"Injection<br/>patterns found?"}
        IG2 -->|"Yes"| IG3["Sanitize:<br/>• Strip HTML/JS from Slack data<br/>• Escape special characters<br/>• Log security warning"]
        IG2 -->|"No"| IG4["Pass through clean"]
    end

    IG3 --> OutputGuard
    IG4 --> OutputGuard

    subgraph OutputGuard["OUTPUT GUARD"]
        OG1["Classify each recommendation"] --> OG2{"Sensitivity<br/>level?"}
        OG2 -->|"LOW"| OG3["ℹ️ Informational<br/>(metric updates,<br/>trend observations)"]
        OG2 -->|"MEDIUM"| OG4["⚠️ Action-Suggested<br/>(process improvements,<br/>doc updates)"]
        OG2 -->|"HIGH"| OG5["🔴 Action-Required<br/>(ownership changes,<br/>architecture decisions)"]
        OG2 -->|"SENSITIVE"| OG6["🔒 Human Approval Required<br/>(personnel recommendations,<br/>individual performance data)"]
    end

    OG3 --> PIIFilter
    OG4 --> PIIFilter
    OG5 --> PIIFilter
    OG6 --> PIIFilter

    subgraph PIIFilter["PII REDACTION"]
        PII1["Scan for personally<br/>identifiable information"] --> PII2{"PII found in<br/>burnout/Slack data?"}
        PII2 -->|"Yes"| PII3["Redact: replace names<br/>with 'Engineer A/B/C'<br/>in external-facing outputs"]
        PII2 -->|"No"| PII4["No redaction needed"]
    end

    PII3 --> Deliver["Deliver to frontend<br/>with sensitivity badges"]
    PII4 --> Deliver

    Deliver --> End(["Output rendered<br/>in Command Center"])
```

---

*Document Version: 3.0 — May 26, 2026*

