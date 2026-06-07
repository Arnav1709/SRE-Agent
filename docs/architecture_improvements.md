# Architecture Improvements (engineering ideas)

> [!NOTE]
> **v3.1:** the *engineering ideas* below (budget awareness, evaluator-optimizer, A-MEM linking, FSM, safety tiers) are sound and adopted. The `[[wiki]]` citations are **inspiration only (informational)** — no build step depends on a wiki page existing (ADR-014). Paths corrected from the old `CoralHackathon/` folder to this repo.

Cross-referencing internal research notes against the current OpsCrew [HLD](./HLD.md) and [Implementation Plan](./implementation_plan.md). See also [`ARCHITECTURE_DECISIONS.md`](./ARCHITECTURE_DECISIONS.md), which records how each idea was finalized.

---

## 🔴 High-Impact — Should Adopt

### 1. Budget-Aware Agent Execution

> **Wiki source:** [[test-time-scaling]] — Budget Tracker provides continuous budget awareness; BATS decides whether to "dig deeper" or "pivot"

**Gap:** Currently, agents run until completion with no cost or time guardrails. The Prevent mode runs 4 agents in parallel — but what if 3 agents finish quickly and 1 is burning tokens on an expensive cross-source JOIN? There's no mechanism to stop, throttle, or reallocate.

**Proposed change:**
- Add `budget: AgentBudget` to `BaseAgent.__init__()` — contains `max_tokens`, `max_duration_seconds`, `max_sql_queries`
- Add a `BudgetTracker` middleware that wraps `_query()` and `_llm.generate()` calls, tracking cumulative usage
- When 80% budget consumed → agent must produce a partial result instead of continuing
- The Supervisor can redistribute unused budget from fast agents to slower ones

**Files affected:**
- `agents/base.py` — add `AgentBudget` dataclass and tracking
- `domain/models/budget.py` — `[NEW]` budget model
- `graphs/nodes.py` — wrap node execution with budget enforcement

---

### 2. Evaluator-Optimizer Loop for Evidence Verification

> **Wiki source:** [[agent-workflow-patterns]] — Anthropic's Pattern #5: "One LLM generates, another provides feedback in loop"
> Also: [[agent-evaluation]] — "Evaluation must account for process, not just outcomes"

**Gap:** The current Evidence Verifier is a single pass — it samples 20-30% of claims, re-queries, and reports confidence. But it never sends feedback back to the originating agent to fix or refine claims. If confidence is low, the system just reports it. That's passive, not agentic.

**Proposed change:**
- Implement a **verification loop**: Evidence Verifier → feedback → agent re-analyzes → Evidence Verifier re-checks
- Max 2 iterations (budget-aware — see improvement #1)
- The loop only triggers when `confidence_score < 0.85` (configurable threshold)
- Add `refine(feedback: VerificationFeedback) -> AgentResult` method to `BaseAgent`

**Files affected:**
- `agents/base.py` — add `refine()` method (default: re-run `analyze()` with feedback context)
- `agents/shared/evidence_verifier.py` — add feedback generation + loop logic
- `graphs/prevent_graph.py`, `investigate_graph.py` — add conditional edge: verifier → agents → verifier

---

### 3. A-MEM-Style Memory Linking in Organizational Memory

> **Wiki source:** [[agent-memory]] — A-MEM creates interconnected knowledge networks through dynamic indexing and linking. When new memory is added: generate note with structured attributes, analyze historical memories for connections, establish links.

**Gap:** The current pgvector design stores embeddings as flat, disconnected vectors. When a new pattern is stored, it's findable by similarity search, but there's no explicit **linking** between related patterns. The system can't say "this auth pattern is linked to 3 incidents AND the bus-factor-1 pattern in the payments service."

**Proposed change:**
- Add a `PatternLink` table alongside embeddings: `(source_pattern_id, target_pattern_id, link_type, strength)`
- When `PatternMinerAgent` stores a new pattern, also run a **linking step**: search for top-5 similar existing patterns and create explicit links
- Link types: `causal` (A caused B), `co-occurring` (A and B happen together), `escalation` (A always precedes B)
- The `ReliabilityCoachAgent` can then traverse the **pattern graph**, not just do flat similarity search

**Files affected:**
- `infrastructure/pgvector/models.py` — add `PatternLink` SQLAlchemy model
- `domain/ports/vector_store.py` — add `store_link()`, `get_linked_patterns()` methods
- `agents/learn/pattern_miner.py` — add linking step after pattern storage
- `agents/learn/reliability_coach.py` — traverse links for deeper coaching

---

### 4. FSM-Based Supervisor State Machine

> **Wiki source:** [[meta-agents]] — MetaAgent uses FSM to control agent actions and state transitions during deployment
> Also: [[multi-agent-collaboration]] — Static vs Dynamic coordination patterns

**Gap:** The current Supervisor does mode detection via a classifier, then dispatches to a subgraph. But there's no explicit state machine governing the transitions. What happens when Prevent detects a risk, and then 10 minutes later an incident fires? The system should **transition from Prevent to Investigate automatically**, carrying forward the Prevent context. Currently this requires a new manual trigger.

**Proposed change:**
- Model the Supervisor as an explicit **FSM** with states: `IDLE → SCANNING → RISK_DETECTED → INVESTIGATING → RESOLVED → LEARNING → IDLE`
- Define transition triggers: `risk_threshold_exceeded`, `incident_webhook`, `resolution_event`, `learn_complete`
- The FSM enables **automatic mode cascading**: Prevent risk detection → auto-trigger Investigate → auto-trigger Learn on resolution
- Store FSM state in PostgresSaver for durability

**Files affected:**
- `agents/supervisor/state_machine.py` — `[NEW]` FSM implementation
- `agents/supervisor/agent.py` — refactor to use FSM for mode transitions
- `graphs/master_graph.py` — add conditional edges based on FSM state

---

## 🟡 Medium-Impact — Strong Improvements

### 5. Four Reliability Dimensions as Agent Metrics

> **Wiki source:** [[agent-evaluation]] — Consistency, Robustness, Predictability, Safety

**Gap:** The current plan has no internal metrics measuring agent quality over time. We track `confidence_score` on outputs but don't measure whether the same agent gives the same answer for the same data (consistency), handles missing sources gracefully (robustness), or stays within expected bounds (predictability).

**Proposed change:**
- Add an `AgentMetrics` dataclass: `consistency_score`, `robustness_score`, `avg_latency`, `error_rate`, `token_usage`
- `BaseAgent` collects metrics automatically on every `analyze()` call
- Store in Redis with a 30-day rolling window
- The Supervisor can use these metrics to weight agent outputs in synthesis (higher reliability → higher weight)

**Files affected:**
- `domain/models/metrics.py` — `[NEW]` AgentMetrics model
- `agents/base.py` — add metrics collection wrapper
- `api/routes/status.py` — expose agent health metrics

---

### 6. Three-Tier Safety Architecture

> **Wiki source:** [[agent-safety]] — Single Agent → MAS → IMAS safety tiers. "Safety must be co-designed with capability as a fundamental architectural property"

**Gap:** The current design has `can_run()` (source availability check) and confidence thresholds, but no systematic safety framework. Specific gaps:
- No **prompt injection protection** on Coral SQL results (adversarial data in Slack messages)
- No **output guardrails** — an agent could recommend firing an employee based on burnout data
- No **action severity classification** — all recommendations treated equally

**Proposed change:**
- Add a `SafetyGuard` middleware (wraps all agent outputs before they reach the user):
  - **Input guard**: sanitize Coral SQL results for injection patterns
  - **Output guard**: classify recommendation severity (informational / action-required / sensitive)
  - **Sensitive data filter**: redact PII from Slack messages, names from burnout reports
- Add `sensitivity_level` field to `Recommendation` model: `LOW | MEDIUM | HIGH | SENSITIVE`

**Files affected:**
- `agents/shared/safety_guard.py` — `[NEW]` safety middleware
- `domain/models/recommendation.py` — add `sensitivity_level`
- `graphs/nodes.py` — wrap agent output through SafetyGuard

---

### 7. Production Workflow Best Practices

> **Wiki source:** [[workflow-automation]] — "Single-tool, single-responsibility agents", "Pure-function invocation", "KISS"

**Gap:** The current agent design is already SRP-aligned (each agent owns one domain). But some agents do too much internally — e.g., `BurnoutDetectionAgent` runs 4 SQL queries across 4 sources, does aggregation, AND generates natural language. That's 3 responsibilities inside one `analyze()`.

**Proposed change:**
- Decompose complex agents into **3 internal phases** (explicit in code, not separate agents):
  1. `_gather()` — SQL execution, raw data collection (pure function)
  2. `_compute()` — domain logic, scoring, aggregation (pure function)  
  3. `_synthesize()` — LLM-powered natural language output
- This makes each phase independently testable and cacheable
- `_gather()` and `_compute()` results can be cached in Redis; only `_synthesize()` needs the LLM

**Files affected:**
- `agents/base.py` — refactor `analyze()` to call `_gather()`, `_compute()`, `_synthesize()` template method
- All 12 agent implementations — implement the 3 phases

---

### 8. Corrective Agentic RAG for Pattern Mining

> **Wiki source:** [[agentic-rag-pattern]] — "Corrective: self-correction loops", "Adaptive: dynamic strategy selection"

**Gap:** The Pattern Miner does a single pgvector similarity search. If results are poor (low similarity scores), it just reports "no similar patterns found." It doesn't **adapt its search strategy** — e.g., widening the time window, changing the embedding granularity, or decomposing the query.

**Proposed change:**
- Add **corrective retrieval** to `PatternMinerAgent`:
  1. First search: exact service + 90 days
  2. If `max_similarity < 0.7`: broaden to service category + 180 days
  3. If still low: decompose into sub-patterns (e.g., search "auth failure" separately from "deploy correlation")
- Add `retrieval_strategy` field to the agent context so the Learn graph can track which strategy worked

**Files affected:**
- `agents/learn/pattern_miner.py` — add adaptive retrieval cascade
- `domain/ports/vector_store.py` — add `search_similar_with_filters()` for category/time filtering

---

## 🟢 Lower Priority — Nice-to-Have

### 9. Self-Evolving Agent Prompts

> **Wiki source:** [[self-evolving-agents]] — Inter-test-time adaptation: agents that evolve across sessions via textual feedback

**Proposed change:** After each Learn cycle, store a `prompt_amendment` in pgvector that captures "what I wish I'd known during the last Prevent scan." Next Prevent scan loads relevant amendments into agent system prompts. The agents literally get smarter over time — not just the risk scores.

---

### 10. Agent-to-Agent Context Sharing via Shared Memory

> **Wiki source:** [[multi-agent-collaboration]] — CORAL framework uses "Shared Persistent Memory" for knowledge reuse across agents

**Proposed change:** Currently agents within a mode share state only through the `OpsCrewState` TypedDict (append-only). Add a `SharedContext` scratchpad in Redis where agents can leave notes for other agents in the same run — e.g., Telemetry agent writes "I found a latency spike at 14:32" and Deploy Correlator reads it to narrow its search window.

---

### 11. MCP Protocol Awareness for Future Extensibility

> **Wiki source:** [[agent-protocols]] — Adoption roadmap: MCP → ACP → A2A → ANP

**Proposed change:** The current Coral adapter uses MCP stdio (level 1). Document in the HLD that the architecture is designed for progressive protocol adoption: future agents could communicate via A2A (peer-to-peer task delegation) if OpsCrew becomes multi-service or multi-tenant.

---

## Summary Matrix

| # | Improvement | Wiki Source | Priority | Effort |
|---|-------------|-------------|----------|--------|
| 1 | Budget-Aware Execution | test-time-scaling | 🔴 High | Medium |
| 2 | Evaluator-Optimizer Loop | agent-workflow-patterns, agent-evaluation | 🔴 High | Medium |
| 3 | A-MEM Memory Linking | agent-memory | 🔴 High | Medium |
| 4 | FSM Supervisor | meta-agents, multi-agent-collaboration | 🔴 High | High |
| 5 | Reliability Metrics | agent-evaluation | 🟡 Medium | Low |
| 6 | Safety Guardrails | agent-safety | 🟡 Medium | Medium |
| 7 | 3-Phase Agent Decomposition | workflow-automation | 🟡 Medium | Medium |
| 8 | Corrective Pattern Mining | agentic-rag-pattern | 🟡 Medium | Low |
| 9 | Self-Evolving Prompts | self-evolving-agents | 🟢 Low | Low |
| 10 | Shared Agent Scratchpad | multi-agent-collaboration | 🟢 Low | Low |
| 11 | Protocol Roadmap | agent-protocols | 🟢 Low | Docs only |
