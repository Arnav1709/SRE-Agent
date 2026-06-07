# Implementation Plan — OpsCrew (Production Level)

## Autonomous Engineering Command Center

> Production-grade, Clean Architecture, SOLID principles, proper abstractions, hexagonal boundaries, dependency injection, comprehensive testing.

> [!IMPORTANT]
> **v3.1 — this plan was revised for viability.** The original under-specified the parts that actually make or break the build. **Execution is now driven by [`../master_prompt.md`](../master_prompt.md)** (subagent orchestration + build ledger + feature manifest so nothing is silently skipped). This file is the *architecture/structure reference*; where it conflicts with [`coral_integration_spec.md`](./coral_integration_spec.md) or [`ARCHITECTURE_DECISIONS.md`](./ARCHITECTURE_DECISIONS.md), those win.
>
> **Missing pieces now added to the structure below:**
> - `config/` — `service_catalog.yaml`, `identity_overrides.yaml` (ADR-001/004)
> - `mockserver/` — FastAPI mock of the 8 REST APIs serving `demo_data/*.json` (ADR-005)
> - `coral_sources/` + `scripts/prepare_coral_sources.sh` — patched manifests pointing Coral at the mock (ADR-005)
> - `domain/models/service_catalog.py`, `domain/services/identity_resolver.py`, `domain/ports/service_catalog.py`
> - `infrastructure/scheduler/apscheduler_adapter.py` (default `SchedulerPort`) + `incident_poller.py` (ADR-002/003)
> - Temporal demoted to an **optional** adapter; removed from the required stack & default `docker-compose`.

---

## Guiding Principles

| Principle | Application |
|-----------|-------------|
| **Clean Architecture** | Domain core has zero framework dependencies. Infrastructure is pluggable at the edges. |
| **Hexagonal (Ports & Adapters)** | Business logic defines abstract ports; infrastructure implements concrete adapters. |
| **SOLID** | Single Responsibility per class, Open/Closed via protocols, Liskov substitution for agents, Interface Segregation for ports, Dependency Inversion everywhere. |
| **Domain-Driven Design** | Each mode (Prevent/Investigate/Learn) is a bounded context with its own agents, use cases, and value objects. |
| **Composition Root** | All wiring happens in one place (`main.py`). No module self-wires its dependencies. |
| **Type Safety** | Pydantic models at boundaries, TypedDict for LangGraph state, mypy strict mode. |
| **Testability First** | Every component testable in isolation with mocks. No infrastructure needed for unit tests. |

---

## Project Structure

```
opscrew/
├── pyproject.toml                    # uv/pip deps, ruff, mypy, pytest config
├── Makefile                          # Dev commands (lint, test, run, format)
├── .env.example                      # Environment template
├── docker-compose.yml                # Redis + PostgreSQL (pgvector + checkpointer) + Temporal
├── alembic/                          # DB migrations for pgvector + checkpointer tables
│   ├── alembic.ini
│   └── versions/
│
├── demo_data/                        # ★ Synthetic demo data for all 8 sources
│   ├── README.md                     # How to load and use demo data
│   ├── github/
│   │   ├── pull_requests.json        # ~50 PRs with realistic timelines
│   │   ├── commits.json              # ~200 commits with ownership patterns
│   │   └── reviews.json              # Review activity (skewed for bus factor demo)
│   ├── linear/
│   │   ├── issues.json               # Sprint tasks with blocked/stalled items
│   │   └── cycles.json               # Sprint cycles with velocity data
│   ├── slack/
│   │   ├── messages.json             # Channel messages with confusion signals
│   │   └── channels.json             # Service channels mapping
│   ├── datadog/
│   │   ├── metrics.json              # Latency/error rate with spike patterns
│   │   └── events.json               # Deploy markers
│   ├── sentry/
│   │   ├── issues.json               # Error trends (rising auth failures)
│   │   └── events.json               # Error events timeline
│   ├── pagerduty/
│   │   ├── incidents.json            # Incident history (recurring patterns)
│   │   └── services.json             # Service mapping
│   ├── notion/
│   │   ├── pages.json                # Runbooks (some stale, some missing)
│   │   └── databases.json            # Knowledge base entries
│   └── statusgator/
│       ├── services.json             # External dependency list
│       └── incidents.json            # Stripe degradation event for demo
│
├── src/
│   └── opscrew/
│       ├── __init__.py
│       ├── main.py                   # ★ Composition Root — all DI wiring
│       ├── config.py                 # Pydantic Settings (env-based config)
│       ├── exceptions.py             # Domain exception hierarchy
│       │
│       │── ─── DOMAIN LAYER ─────────────────────────────────
│       ├── domain/
│       │   ├── __init__.py
│       │   │
│       │   ├── models/               # Pure domain value objects & entities
│       │   │   ├── __init__.py
│       │   │   ├── risk.py           # RiskScore, RiskLevel, RiskFactor
│       │   │   ├── incident.py       # Incident, IncidentSeverity, TimelineEvent
│       │   │   ├── ownership.py      # BusFactor, OwnershipConcentration
│       │   │   ├── burnout.py        # BurnoutSignal, BurnoutScore
│       │   │   ├── drift.py          # DriftMetric, DriftSeverity
│       │   │   ├── postmortem.py     # Postmortem, ActionItem
│       │   │   ├── pattern.py        # RecurringPattern, PatternCategory, PatternLink
│       │   │   ├── recommendation.py # Recommendation, RecommendationCategory, SensitivityLevel
│       │   │   ├── budget.py         # ★ [NEW] AgentBudget, BudgetTracker
│       │   │   └── metrics.py        # ★ [NEW] AgentMetrics (consistency, robustness, latency)
│       │   │
│       │   ├── ports/                # ★ Abstract interfaces (Protocols)
│       │   │   ├── __init__.py
│       │   │   ├── data_source.py    # DataSourcePort — SQL execution abstraction
│       │   │   ├── schema_discovery.py # SchemaDiscoveryPort — table/column discovery
│       │   │   ├── cache.py          # CachePort — key-value cache abstraction
│       │   │   ├── vector_store.py   # VectorStorePort — embedding storage/search
│       │   │   ├── event_bus.py      # EventBusPort — real-time event publishing
│       │   │   ├── llm.py            # LLMPort — LLM inference abstraction
│       │   │   └── scheduler.py      # SchedulerPort — background job scheduling
│       │   │
│       │   └── services/             # Domain services (pure business logic)
│       │       ├── __init__.py
│       │       ├── risk_calculator.py    # Composite risk score computation
│       │       ├── timeline_builder.py   # Temporal event ordering & causal chain
│       │       ├── pattern_matcher.py    # Pattern classification logic
│       │       └── evidence_checker.py   # Claim verification logic (pure)
│       │
│       │── ─── APPLICATION LAYER ────────────────────────────
│       ├── application/
│       │   ├── __init__.py
│       │   │
│       │   ├── use_cases/            # ★ Orchestration use cases (one per user action)
│       │   │   ├── __init__.py
│       │   │   ├── run_prevent_scan.py       # UC: Full Prevent mode scan
│       │   │   ├── start_investigation.py    # UC: Trigger Investigate mode
│       │   │   ├── run_learn_pipeline.py     # UC: Post-incident Learn mode
│       │   │   ├── get_risk_dashboard.py     # UC: Retrieve cached risk data
│       │   │   ├── get_investigation_status.py # UC: Current investigation state
│       │   │   └── get_command_center.py     # UC: Full briefing (all modes)
│       │   │
│       │   ├── dto/                  # Data Transfer Objects (boundary contracts)
│       │   │   ├── __init__.py
│       │   │   ├── requests.py       # PreventScanRequest, InvestigateRequest, etc.
│       │   │   └── responses.py      # PreventResult, InvestigationResult, etc.
│       │   │
│       │   └── interfaces/           # Application-level protocols
│       │       ├── __init__.py
│       │       └── agent.py          # AgentProtocol — what every agent must implement
│       │
│       │── ─── AGENTS LAYER ─────────────────────────────────
│       ├── agents/
│       │   ├── __init__.py
│       │   ├── base.py               # ★ BaseAgent ABC — shared agent infrastructure
│       │   ├── registry.py           # AgentRegistry — factory for mode→agents mapping
│       │   │
│       │   ├── supervisor/           # Supervisor agent (FSM-driven graph orchestrator)
│       │   │   ├── __init__.py
│       │   │   ├── agent.py          # SupervisorAgent — FSM-driven mode detection + dispatch
│       │   │   ├── state_machine.py  # ★ [NEW] SupervisorFSM — explicit state machine (IDLE→SCANNING→...)
│       │   │   ├── classifier.py     # QueryClassifier — deterministic mode routing
│       │   │   └── prompts.py        # System prompts for supervisor
│       │   │
│       │   ├── prevent/              # 🛡️ Prevent mode agents
│       │   │   ├── __init__.py
│       │   │   ├── delivery_risk.py  # DeliveryRiskAgent
│       │   │   ├── burnout.py        # BurnoutDetectionAgent
│       │   │   ├── knowledge_silo.py # KnowledgeSiloAgent
│       │   │   ├── reliability_drift.py # ReliabilityDriftAgent
│       │   │   └── prompts.py        # Prevent agent prompts
│       │   │
│       │   ├── investigate/          # 🔥 Investigate mode agents
│       │   │   ├── __init__.py
│       │   │   ├── deploy_correlator.py  # DeployCorrelatorAgent
│       │   │   ├── telemetry.py          # TelemetryAgent
│       │   │   ├── internal_context.py   # InternalContextAgent
│       │   │   ├── third_party.py        # ThirdPartyDepAgent
│       │   │   ├── root_cause.py         # RootCauseSynthesizerAgent
│       │   │   └── prompts.py            # Investigate agent prompts
│       │   │
│       │   ├── learn/                # 🧠 Learn mode agents
│       │   │   ├── __init__.py
│       │   │   ├── postmortem.py     # PostmortemGeneratorAgent
│       │   │   ├── pattern_miner.py  # PatternMinerAgent
│       │   │   ├── reliability_coach.py # ReliabilityCoachAgent
│       │   │   └── prompts.py        # Learn agent prompts
│       │   │
│       │   └── shared/               # Cross-cutting agent components
│       │       ├── __init__.py
│       │       ├── evidence_verifier.py  # EvidenceVerifierAgent (evaluator-optimizer loop)
│       │       ├── safety_guard.py       # ★ [NEW] SafetyGuard — input sanitization, output classification, PII redaction
│       │       ├── executive_summary.py  # ExecutiveSummaryAgent
│       │       └── query_builder.py      # SQL query construction helpers
│       │
│       │── ─── GRAPHS LAYER ─────────────────────────────────
│       ├── graphs/
│       │   ├── __init__.py
│       │   ├── state.py              # ★ OpsCrewState TypedDict + reducers
│       │   ├── checkpointer.py       # ★ PostgresSaver setup for durable state
│       │   ├── prevent_graph.py      # LangGraph: Prevent mode subgraph
│       │   ├── investigate_graph.py  # LangGraph: Investigate mode subgraph
│       │   ├── learn_graph.py        # LangGraph: Learn mode subgraph
│       │   ├── master_graph.py       # ★ LangGraph: Top-level graph (mode routing)
│       │   └── nodes.py              # Node wrapper functions (agent → graph node)
│       │
│       │── ─── INFRASTRUCTURE LAYER ─────────────────────────
│       ├── infrastructure/
│       │   ├── __init__.py
│       │   │
│       │   ├── coral/                # Coral adapter (DataSourcePort implementation)
│       │   │   ├── __init__.py
│       │   │   ├── adapter.py        # ★ CoralAdapter — implements DataSourcePort
│       │   │   ├── mcp_client.py     # MCP stdio transport client
│       │   │   ├── query_result.py   # Query result parsing & type mapping
│       │   │   └── schema_adapter.py # SchemaDiscoveryPort implementation
│       │   │
│       │   ├── redis/                # Redis adapter (CachePort implementation)
│       │   │   ├── __init__.py
│       │   │   ├── adapter.py        # RedisAdapter — implements CachePort
│       │   │   └── serializers.py    # Domain model ↔ Redis serialization
│       │   │
│       │   ├── pgvector/             # pgvector adapter (VectorStorePort implementation)
│       │   │   ├── __init__.py
│       │   │   ├── adapter.py        # PgVectorAdapter — implements VectorStorePort
│       │   │   ├── embeddings.py     # Embedding generation (via LLM or local model)
│       │   │   └── models.py         # SQLAlchemy models for incident_embeddings, pattern_links, etc.
│       │   │
│       │   ├── llm/                  # LLM adapter (LLMPort implementation)
│       │   │   ├── __init__.py
│       │   │   ├── gemini_adapter.py # GeminiAdapter — implements LLMPort
│       │   │   └── prompts.py        # Prompt templates + formatting
│       │   │
│       │   ├── websocket/            # WebSocket adapter (EventBusPort implementation)
│       │   │   ├── __init__.py
│       │   │   ├── adapter.py        # WebSocketEventBus — implements EventBusPort
│       │   │   └── events.py         # Event type definitions
│       │   │
│       │   └── temporal/             # Temporal adapter (SchedulerPort implementation)
│       │       ├── __init__.py
│       │       ├── adapter.py        # TemporalAdapter — implements SchedulerPort
│       │       └── workflows.py      # Workflow definitions (scheduled scans)
│       │
│       │── ─── PRESENTATION LAYER ───────────────────────────
│       ├── api/
│       │   ├── __init__.py
│       │   ├── app.py                # FastAPI app factory
│       │   ├── dependencies.py       # FastAPI Depends() — DI for routes
│       │   ├── middleware.py         # CORS, error handling, request logging
│       │   │
│       │   ├── routes/
│       │   │   ├── __init__.py
│       │   │   ├── prevent.py        # /api/prevent/* endpoints
│       │   │   ├── investigate.py    # /api/investigate/* endpoints
│       │   │   ├── learn.py          # /api/learn/* endpoints
│       │   │   ├── status.py         # /api/status (health, source availability)
│       │   │   └── ws.py             # WebSocket endpoint handler
│       │   │
│       │   └── schemas/              # Pydantic API request/response schemas
│       │       ├── __init__.py
│       │       ├── prevent.py
│       │       ├── investigate.py
│       │       ├── learn.py
│       │       └── common.py
│       │
│       └── cli/                      # CLI interface (alternative to API)
│           ├── __init__.py
│           └── app.py                # Typer/Click CLI
│
├── frontend/                         # Next.js — Single-page Command Center with tabs
│   ├── package.json
│   ├── next.config.js
│   ├── tsconfig.json
│   │
│   ├── src/
│   │   ├── app/                      # Next.js App Router
│   │   │   ├── layout.tsx            # Root layout (dark theme, sidebar)
│   │   │   └── page.tsx              # ★ Single-page Command Center
│   │   │
│   │   ├── components/               # Reusable UI components
│   │   │   ├── ui/                   # Primitives (buttons, cards, badges, tabs)
│   │   │   ├── command-center/       # ★ Main view with tabbed modes
│   │   │   │   ├── CommandCenter.tsx  # Tab container (Prevent | Investigate | Learn)
│   │   │   │   ├── PreventTab.tsx     # Risk Dashboard tab
│   │   │   │   ├── InvestigateTab.tsx # War Room tab (live timeline)
│   │   │   │   └── LearnTab.tsx       # Insights Board tab
│   │   │   ├── dashboard/            # Risk score cards, charts
│   │   │   ├── timeline/             # Live investigation timeline
│   │   │   ├── agents/               # Agent status indicators
│   │   │   └── layout/               # Header, sidebar, mode indicators
│   │   │
│   │   ├── hooks/                    # Custom React hooks
│   │   │   ├── useWebSocket.ts       # WebSocket connection + event handling
│   │   │   ├── useRiskScores.ts      # Risk data fetching + caching
│   │   │   └── useInvestigation.ts   # Investigation state management
│   │   │
│   │   ├── lib/                      # Utilities
│   │   │   ├── api.ts                # API client (fetch wrapper)
│   │   │   └── types.ts              # Shared TypeScript types
│   │   │
│   │   └── styles/
│   │       └── globals.css           # Design system tokens + base styles
│   │
│   └── public/
│
└── tests/
    ├── conftest.py                   # Shared fixtures, mock factories
    ├── factories.py                  # Test data factories (factory_boy)
    │
    ├── unit/
    │   ├── domain/
    │   │   ├── test_risk_calculator.py
    │   │   ├── test_timeline_builder.py
    │   │   ├── test_pattern_matcher.py
    │   │   └── test_evidence_checker.py
    │   ├── agents/
    │   │   ├── test_delivery_risk.py
    │   │   ├── test_burnout.py
    │   │   ├── test_deploy_correlator.py
    │   │   └── ...
    │   └── application/
    │       ├── test_run_prevent_scan.py
    │       └── ...
    │
    ├── integration/
    │   ├── test_coral_adapter.py
    │   ├── test_redis_adapter.py
    │   ├── test_pgvector_adapter.py
    │   └── test_graphs.py
    │
    └── e2e/
        ├── test_prevent_flow.py
        ├── test_investigate_flow.py
        └── test_learn_flow.py
```

---

## Design Patterns & SOLID Principles

### Ports (Domain Interfaces)

Every external dependency is abstracted behind a `Protocol`. The domain and application layers **never** import infrastructure.

```python
# src/opscrew/domain/ports/data_source.py
from typing import Protocol, Any
from opscrew.domain.models.risk import RiskScore

class DataSourcePort(Protocol):
    """Port for executing SQL queries against data sources."""

    async def execute_sql(self, query: str) -> list[dict[str, Any]]:
        """Execute a SQL query and return rows as dicts."""
        ...

    async def execute_sql_typed[T](self, query: str, model: type[T]) -> list[T]:
        """Execute SQL and parse results into Pydantic models."""
        ...


# src/opscrew/domain/ports/schema_discovery.py
class SchemaDiscoveryPort(Protocol):
    """Port for discovering available tables, columns, and filters."""

    async def list_tables(self) -> list[TableInfo]: ...
    async def describe_table(self, schema: str, table: str) -> TableSchema: ...
    async def list_columns(self, schema: str, table: str) -> list[ColumnInfo]: ...


# src/opscrew/domain/ports/cache.py
class CachePort(Protocol):
    """Port for caching computed results."""

    async def get[T](self, key: str, model: type[T]) -> T | None: ...
    async def set(self, key: str, value: Any, ttl_seconds: int = 900) -> None: ...
    async def delete(self, key: str) -> None: ...


# src/opscrew/domain/ports/vector_store.py
class VectorStorePort(Protocol):
    """Port for embedding storage and similarity search."""

    async def store_embedding(self, id: str, embedding: list[float],
                              metadata: dict[str, Any]) -> None: ...
    async def search_similar(self, embedding: list[float], top_k: int = 5,
                             filters: dict | None = None) -> list[SimilarityResult]: ...


# src/opscrew/domain/ports/event_bus.py
class EventBusPort(Protocol):
    """Port for publishing real-time events (WebSocket, SSE, etc.)."""

    async def publish(self, event_type: str, payload: dict[str, Any]) -> None: ...
    async def subscribe(self, event_type: str, handler: Callable) -> None: ...


# src/opscrew/domain/ports/llm.py
class LLMPort(Protocol):
    """Port for LLM inference."""

    async def generate(self, prompt: str, system: str | None = None,
                       temperature: float = 0.0) -> str: ...
    async def generate_structured[T](self, prompt: str, response_model: type[T],
                                      system: str | None = None) -> T: ...
```

> [!IMPORTANT]
> **Dependency Inversion Principle**: `domain/` and `application/` only depend on these Protocols. They never import from `infrastructure/`. The `main.py` composition root wires concrete adapters to these ports.

---

### Agent Base Class (Open/Closed + Liskov Substitution)

```python
# src/opscrew/agents/base.py
from abc import ABC, abstractmethod
from opscrew.domain.ports.data_source import DataSourcePort
from opscrew.domain.ports.llm import LLMPort

class BaseAgent(ABC):
    """
    Base for all specialist agents.

    Open/Closed: Extend by subclassing, not by modifying this class.
    Liskov: Any subclass can be substituted wherever BaseAgent is expected.
    Single Responsibility: Each subclass handles one analytical domain.
    Three-Phase Decomposition: _gather() → _compute() → _synthesize()
    Budget-Aware: BudgetTracker enforces token/time/query limits.
    """

    def __init__(
        self,
        data_source: DataSourcePort,
        llm: LLMPort,
        name: str,
        description: str,
        required_sources: list[str],
        budget: AgentBudget | None = None,
    ) -> None:
        self._data_source = data_source
        self._llm = llm
        self.name = name
        self.description = description
        self.required_sources = required_sources
        self._budget = budget or AgentBudget()
        self._tracker = BudgetTracker(self._budget)
        self._metrics = AgentMetricsCollector(name)

    async def analyze(self, context: AgentContext) -> AgentResult:
        """
        Template method: _gather() → _compute() → _synthesize().
        Each phase checks budget. Produces partial result if budget exceeded.
        Metrics collected automatically.
        """
        self._tracker.reset()
        self._metrics.start()

        try:
            # Phase 1: SQL execution, raw data collection (cacheable)
            gathered = await self._gather(context)
            if self._tracker.is_at_limit():
                return self._partial_result(gathered=gathered)

            # Phase 2: Domain logic, scoring (pure, testable)
            computed = await self._compute(context, gathered)
            if self._tracker.is_at_limit():
                return self._partial_result(gathered=gathered, computed=computed)

            # Phase 3: LLM-powered narrative
            return await self._synthesize(context, gathered, computed)
        finally:
            self._metrics.finish(self._tracker)

    @abstractmethod
    async def _gather(self, context: AgentContext) -> dict:
        """Phase 1: Execute SQL queries, collect raw data."""
        ...

    @abstractmethod
    async def _compute(self, context: AgentContext, gathered: dict) -> dict:
        """Phase 2: Domain logic, scoring, aggregation."""
        ...

    @abstractmethod
    async def _synthesize(self, context: AgentContext, gathered: dict, computed: dict) -> AgentResult:
        """Phase 3: LLM-powered natural language output."""
        ...

    async def refine(self, feedback: VerificationFeedback) -> AgentResult:
        """Re-analyze with feedback from Evidence Verifier (evaluator-optimizer loop)."""
        # Default: re-run analyze() with feedback injected into context
        return await self.analyze(feedback.augmented_context)

    async def can_run(self, available_sources: set[str]) -> bool:
        """Check if all required sources are available."""
        return all(s in available_sources for s in self.required_sources)

    async def _query(self, sql: str) -> list[dict]:
        """Convenience: execute SQL via the data source port. Tracked by BudgetTracker."""
        self._tracker.record_query()
        return await self._data_source.execute_sql(sql)
```

---

### Agent Registry (Factory Pattern)

```python
# src/opscrew/agents/registry.py
from opscrew.agents.base import BaseAgent

class AgentRegistry:
    """
    Factory + Registry for creating mode-specific agent pools.

    Dependency Inversion: Agents receive their dependencies via constructor.
    Interface Segregation: Each mode only activates its relevant agents.
    """

    def __init__(self) -> None:
        self._agents: dict[str, dict[str, BaseAgent]] = {
            "prevent": {},
            "investigate": {},
            "learn": {},
            "shared": {},
        }

    def register(self, mode: str, agent: BaseAgent) -> None:
        self._agents[mode][agent.name] = agent

    def get_agents_for_mode(self, mode: str) -> list[BaseAgent]:
        return list(self._agents[mode].values())

    def get_available_agents(
        self, mode: str, available_sources: set[str]
    ) -> list[BaseAgent]:
        """Return only agents whose required sources are available."""
        return [
            a for a in self._agents[mode].values()
            if all(s in available_sources for s in a.required_sources)
        ]
```

---

### Domain Models (Value Objects — Immutable, Validated)

```python
# src/opscrew/domain/models/risk.py
from enum import Enum
from pydantic import BaseModel, Field

class RiskLevel(str, Enum):
    LOW = "low"           # 0-30
    MODERATE = "moderate"  # 31-60
    HIGH = "high"         # 61-80
    CRITICAL = "critical"  # 81-100

class RiskFactor(BaseModel):
    """A single contributing factor to a risk score."""
    name: str
    score: float = Field(ge=0, le=100)
    source: str          # Which data source this came from
    evidence: str        # Human-readable evidence
    sql_query: str       # The SQL query that produced this evidence

class RiskScore(BaseModel):
    """Composite risk score for a service."""
    service: str
    score: float = Field(ge=0, le=100)
    level: RiskLevel
    factors: list[RiskFactor]
    baseline_adjustment: float = 0.0  # From Learn mode feedback

    @classmethod
    def compute(cls, service: str, factors: list[RiskFactor],
                weights: dict[str, float], baseline: float = 0.0) -> "RiskScore":
        raw = sum(weights.get(f.name, 1.0) * f.score for f in factors)
        normalized = min(100.0, max(0.0, raw + baseline))
        level = (
            RiskLevel.CRITICAL if normalized > 80 else
            RiskLevel.HIGH if normalized > 60 else
            RiskLevel.MODERATE if normalized > 30 else
            RiskLevel.LOW
        )
        return cls(service=service, score=normalized, level=level,
                   factors=factors, baseline_adjustment=baseline)
```

---

### LangGraph State (Contract Between Agents)

```python
# src/opscrew/graphs/state.py
from typing import TypedDict, Literal, Annotated
from operator import add

class TimelineEvent(TypedDict):
    timestamp: str
    event_type: str     # "deploy", "error", "alert", "slack", "external"
    source: str         # "github", "sentry", "pagerduty", etc.
    detail: str
    icon: str

class OpsCrewState(TypedDict):
    # ── Input ──
    query: str
    trigger_type: Literal["user_query", "incident_webhook", "scheduled_scan", "resolution"]

    # ── Mode ──
    active_mode: Literal["prevent", "investigate", "learn", "all"]
    active_agents: list[str]

    # ── Context ──
    target_service: str | None
    incident_id: str | None
    time_window_start: str | None
    time_window_end: str | None

    # ── Agent Results (keyed by agent name) ──
    agent_results: Annotated[dict, merge_dicts]   # Custom reducer

    # ── Investigation Timeline ──
    timeline: Annotated[list[TimelineEvent], add]  # Append-only reducer

    # ── Verification ──
    verified_results: dict
    flagged_claims: list[dict]
    confidence_score: float

    # ── Memory (from pgvector) ──
    historical_patterns: list[dict]
    similar_past_incidents: list[dict]
    org_memory_updates: list[dict]

    # ── Output ──
    final_output: dict

    # ── Meta ──
    source_availability: dict[str, bool]
    errors: Annotated[list[str], add]


def merge_dicts(left: dict, right: dict) -> dict:
    """Custom reducer: merge agent results without overwriting."""
    return {**left, **right}
```

---

### Composition Root (Dependency Injection Wiring)

```python
# src/opscrew/main.py
"""
★ COMPOSITION ROOT ★

All dependency injection wiring happens here.
No module self-wires its own dependencies.
"""

from opscrew.config import Settings
from opscrew.infrastructure.coral.adapter import CoralAdapter
from opscrew.infrastructure.coral.schema_adapter import CoralSchemaAdapter
from opscrew.infrastructure.redis.adapter import RedisAdapter
from opscrew.infrastructure.pgvector.adapter import PgVectorAdapter
from opscrew.infrastructure.llm.gemini_adapter import GeminiAdapter
from opscrew.infrastructure.websocket.adapter import WebSocketEventBus
from opscrew.agents.registry import AgentRegistry
from opscrew.agents.prevent.delivery_risk import DeliveryRiskAgent
from opscrew.agents.prevent.burnout import BurnoutDetectionAgent
# ... all agents

def create_app(settings: Settings) -> FastAPI:
    # ── Infrastructure (Adapters) ──
    coral = CoralAdapter(binary_path=settings.coral_binary_path)
    coral_schema = CoralSchemaAdapter(coral)
    redis = RedisAdapter(url=settings.redis_url)
    pgvector = PgVectorAdapter(dsn=settings.postgres_dsn)
    llm = GeminiAdapter(api_key=settings.gemini_api_key, model=settings.gemini_model)
    event_bus = WebSocketEventBus()

    # ── Agents (injected with ports, not concrete infra) ──
    registry = AgentRegistry()

    registry.register("prevent", DeliveryRiskAgent(
        data_source=coral,       # DataSourcePort
        llm=llm,                 # LLMPort
    ))
    registry.register("prevent", BurnoutDetectionAgent(
        data_source=coral,
        llm=llm,
    ))
    # ... register all agents

    # ── Use Cases ──
    prevent_uc = RunPreventScanUseCase(
        registry=registry,
        cache=redis,             # CachePort
        event_bus=event_bus,     # EventBusPort
    )
    investigate_uc = StartInvestigationUseCase(
        registry=registry,
        vector_store=pgvector,   # VectorStorePort
        event_bus=event_bus,
    )
    learn_uc = RunLearnPipelineUseCase(
        registry=registry,
        vector_store=pgvector,
        cache=redis,
    )

    # ── API ──
    app = create_fastapi_app(prevent_uc, investigate_uc, learn_uc, event_bus)
    return app
```

> [!IMPORTANT]
> Notice: agents receive `DataSourcePort` and `LLMPort`, not `CoralAdapter` and `GeminiAdapter`. The agents don't know (or care) what concrete implementation they're using. You can swap Coral for a mock, or Gemini for Claude, without touching any agent code.

---

## Proposed Changes — Build Order

### Phase 1: Foundation (Domain + Infrastructure Skeleton)

#### [NEW] Project setup & configuration

- `pyproject.toml` — Dependencies: `langgraph`, `langgraph-checkpoint-postgres`, `langchain-google-genai`, `fastapi`, `uvicorn`, `redis`, `asyncpg`, `pgvector`, `pydantic-settings`, `typer`, `structlog`, `ruff`, `mypy`, `pytest`, `pytest-asyncio`, `factory-boy`, `httpx`, `temporalio`
- `Makefile` — Commands: `make lint`, `make format`, `make test`, `make test-unit`, `make test-integration`, `make run`, `make typecheck`
- `docker-compose.yml` — Redis + PostgreSQL (pgvector + LangGraph checkpointer) + Temporal server
- `.env.example` — All configuration variables
- `src/opscrew/config.py` — Pydantic `BaseSettings` with env validation

#### [NEW] Demo data

- `demo_data/` — Synthetic JSON data for all 8 sources (GitHub, Linear, Slack, Datadog, Sentry, PagerDuty, Notion, StatusGator)
- `demo_data/README.md` — How to load and use demo data
- Data shaped to demonstrate: aging PRs, bus factor = 1, burnout signals, incident patterns, Stripe degradation, stale runbooks

#### [NEW] Domain layer

- `domain/models/` — All value objects (RiskScore, Incident, TimelineEvent, BusFactor, BurnoutSignal, DriftMetric, Postmortem, Pattern, Recommendation)
- `domain/ports/` — All port protocols (DataSourcePort, SchemaDiscoveryPort, CachePort, VectorStorePort, EventBusPort, LLMPort, SchedulerPort)
- `domain/services/` — Pure business logic (RiskCalculator, TimelineBuilder, PatternMatcher, EvidenceChecker)
- `exceptions.py` — Domain exception hierarchy (OpsCrewError, SourceUnavailableError, VerificationError, etc.)

#### [NEW] Infrastructure adapters (skeleton)

- `infrastructure/coral/adapter.py` — CoralAdapter implementing DataSourcePort (MCP stdio)
- `infrastructure/coral/schema_adapter.py` — SchemaDiscoveryPort impl
- `infrastructure/redis/adapter.py` — RedisAdapter implementing CachePort
- `infrastructure/pgvector/adapter.py` — PgVectorAdapter implementing VectorStorePort
- `infrastructure/llm/gemini_adapter.py` — GeminiAdapter implementing LLMPort (locked to Gemini 2.5 Pro / Flash)
- `infrastructure/websocket/adapter.py` — WebSocketEventBus implementing EventBusPort
- `infrastructure/temporal/adapter.py` — TemporalAdapter implementing SchedulerPort

---

### Phase 2: Agent Framework + Prevent Mode

#### [NEW] Agent framework

- `agents/base.py` — BaseAgent ABC with DI constructor, `analyze()`, `can_run()`, `_query()`
- `agents/registry.py` — AgentRegistry (factory + mode→agents mapping)
- `application/interfaces/agent.py` — AgentProtocol, AgentContext, AgentResult

#### [NEW] Prevent mode agents (4 agents)

- `agents/prevent/delivery_risk.py` — DeliveryRiskAgent (GitHub × Linear)
- `agents/prevent/burnout.py` — BurnoutDetectionAgent (GitHub × PagerDuty × Slack × Linear)
- `agents/prevent/knowledge_silo.py` — KnowledgeSiloAgent (GitHub × Notion × Slack × PagerDuty)
- `agents/prevent/reliability_drift.py` — ReliabilityDriftAgent (Sentry × GitHub × Datadog)

#### [NEW] Prevent graph + use case

- `graphs/state.py` — OpsCrewState TypedDict with custom reducers
- `graphs/checkpointer.py` — PostgresSaver setup for durable state persistence (crash recovery)
- `graphs/prevent_graph.py` — LangGraph subgraph (parallel agents → evidence verifier)
- `graphs/nodes.py` — Node wrappers (agent.analyze() → graph node function)
- `application/use_cases/run_prevent_scan.py` — Orchestrates Prevent mode

#### [NEW] Shared agents + cross-cutting capabilities

- `agents/shared/evidence_verifier.py` — EvidenceVerifierAgent with evaluator-optimizer loop (feedback → refine, max 2 iterations)
- `agents/shared/safety_guard.py` — SafetyGuard middleware (input sanitization, output classification, PII redaction)
- `agents/shared/query_builder.py` — SQL query construction helpers
- `domain/models/budget.py` — AgentBudget, BudgetTracker
- `domain/models/metrics.py` — AgentMetrics, AgentMetricsCollector

---

### Phase 3: Investigate Mode

#### [NEW] Investigate mode agents (5 agents)

- `agents/investigate/deploy_correlator.py` — DeployCorrelatorAgent (GitHub × Datadog)
- `agents/investigate/telemetry.py` — TelemetryAgent (Datadog × Sentry)
- `agents/investigate/internal_context.py` — InternalContextAgent (Slack × Notion × PagerDuty)
- `agents/investigate/third_party.py` — ThirdPartyDepAgent (StatusGator)
- `agents/investigate/root_cause.py` — RootCauseSynthesizerAgent (all results → RCA)

#### [NEW] Investigate graph + use case

- `graphs/investigate_graph.py` — LangGraph subgraph (parallel → synthesizer)
- `application/use_cases/start_investigation.py` — Orchestrates Investigate mode

---

### Phase 4: Learn Mode + Closed Loop

#### [NEW] Learn mode agents (3 agents)

- `agents/learn/postmortem.py` — PostmortemGeneratorAgent
- `agents/learn/pattern_miner.py` — PatternMinerAgent (pgvector similarity)
- `agents/learn/reliability_coach.py` — ReliabilityCoachAgent

#### [NEW] Learn graph + use case + closed loop

- `graphs/learn_graph.py` — LangGraph subgraph (sequential: postmortem → patterns → coaching)
- `application/use_cases/run_learn_pipeline.py` — Orchestrates Learn mode
- Implement closed-loop feedback: Pattern Miner → Redis risk score adjustment
- Implement A-MEM pattern linking: PatternMinerAgent creates PatternLinks after embedding storage
- `infrastructure/pgvector/models.py` — Add PatternLink SQLAlchemy model

---

### Phase 5: Master Graph + API

#### [NEW] Master orchestration

- `graphs/master_graph.py` — Top-level LangGraph (FSM-driven mode routing → subgraphs)
- `agents/supervisor/agent.py` — SupervisorAgent (FSM-driven mode detection, auto-cascading dispatch)
- `agents/supervisor/state_machine.py` — SupervisorFSM (IDLE→SCANNING→RISK_DETECTED→INVESTIGATING→RESOLVED→LEARNING→IDLE)
- `agents/supervisor/classifier.py` — Deterministic query classifier
- `agents/shared/executive_summary.py` — ExecutiveSummaryAgent

#### [NEW] FastAPI server

- `api/app.py` — FastAPI app factory
- `api/dependencies.py` — DI providers for routes
- `api/middleware.py` — CORS, error handling, structured logging
- `api/routes/prevent.py` — POST `/api/prevent/scan`, GET `/api/prevent/risk-scores`
- `api/routes/investigate.py` — POST `/api/investigate/start`, GET `/api/investigate/timeline`
- `api/routes/learn.py` — GET `/api/learn/postmortem/{id}`, GET `/api/learn/patterns`
- `api/routes/status.py` — GET `/api/status`
- `api/routes/ws.py` — WebSocket endpoint
- `api/schemas/` — Pydantic request/response schemas

#### [NEW] CLI

- `cli/app.py` — Typer CLI (prevent, investigate, learn, status commands)

---

### Phase 6: Frontend

#### [NEW] Next.js — Single-page Command Center with Tabs

- Project setup with `create-next-app`
- Dark-themed design system (CSS variables, tokens, Inter/JetBrains Mono typography)
- **Single-page layout** with tabbed navigation: 🛡️ Prevent | 🔥 Investigate | 🧠 Learn
- `CommandCenter.tsx` — Main container with mode tabs + agent status sidebar
- `PreventTab.tsx` — Risk score cards (Recharts), bus factor badges, burnout indicators
- `InvestigateTab.tsx` — Live investigation timeline (WebSocket-driven), RCA panel
- `LearnTab.tsx` — Postmortem viewer, pattern cards, recommendation list
- WebSocket integration for real-time timeline event streaming
- Recharts for risk score gauges, trend sparklines, and timeline visualization
- Glassmorphism cards, smooth tab transitions, micro-animations for agent activity
- Responsive layout (desktop-first, functional on tablet)

---

### Phase 7: Testing + Polish

#### [NEW] Test suite

- Unit tests for domain services (pure functions, no infra)
- Unit tests for each agent (mocked DataSourcePort, mocked LLMPort)
- Integration tests for Coral adapter, Redis adapter, pgvector adapter
- Graph tests (mode routing, agent composition)
- E2E tests (full Prevent → Investigate → Learn flow)

#### [NEW] Observability

- `structlog` for structured JSON logging
- LangSmith integration for agent tracing
- Request/response logging middleware

---

## Verification Plan

### Automated Tests

```bash
# Unit tests (domain + agents, no infra needed)
make test-unit

# Integration tests (requires Docker: Redis + PostgreSQL + Coral)
make test-integration

# Full E2E (requires all services running)
make test-e2e

# Type checking
make typecheck    # mypy --strict

# Linting
make lint         # ruff check .

# All checks
make check        # lint + typecheck + test-unit
```

### Manual Verification

1. Start all services: `docker-compose up -d && make run`
2. Verify source availability: `curl localhost:8000/api/status`
3. Run Prevent scan: `curl -X POST localhost:8000/api/prevent/scan`
4. Trigger investigation: `curl -X POST localhost:8000/api/investigate/start -d '{"incident_id": "INC-2847"}'`
5. Verify WebSocket timeline events in frontend
6. Trigger Learn: verify postmortem + pattern generation
7. Verify closed loop: check Redis risk score adjustment after Learn

---

## Resolved Decisions

| Decision | Resolution | Impact |
|----------|-----------|--------|
| **LLM Choice** | Locked to **Gemini 2.5 Pro** (analysis/synthesis) + **Gemini 2.5 Flash** (verification/summarization) | `GeminiAdapter` is the sole `LLMPort` implementation. No multi-backend abstraction needed. |
| **State Persistence** | **PostgresSaver** for durable checkpointing | `graphs/checkpointer.py` configures PostgresSaver. Graphs survive process crashes. PostgreSQL in docker-compose serves dual duty: pgvector + checkpointer. |
| **Scheduler** | **APScheduler** (default) behind `SchedulerPort`; **Temporal optional** | `infrastructure/scheduler/apscheduler_adapter.py` implements `SchedulerPort` (Postgres jobstore — no extra server). Runs scheduled Prevent scans **and the incident poller** (Coral is pull-only; no webhooks — ADR-003). Temporal is a swappable adapter, not in the default stack (ADR-002). |
| **Frontend Scope** | **Single-page Command Center with tabs** | One page, three tabs (🛡️ Prevent \| 🔥 Investigate \| 🧠 Learn). Premium glassmorphism design. Faster to build, more polished feel than multi-page navigation. |
| **Demo Data** | **Synthetic JSON served through a Mock API Server** (`mockserver/` + patched `coral_sources/`) | The 8 core sources are live-HTTP, so `demo_data/*.json` reaches Coral only via a mock: patch each manifest's `base_url` to `{{input.*_API_BASE}}` (default real URL), `coral source add --file`, point all 8 `*_API_BASE` at one plain-HTTP mock (ADR-005). Keeps real schemas (`github.pulls`, `pagerduty.incidents`) identical in demo and prod. Production unsets the overrides — same code/SQL. |
| **Supervisor Architecture** | **FSM-driven** state machine | Explicit states (IDLE→SCANNING→RISK_DETECTED→INVESTIGATING→RESOLVED→LEARNING) enable automatic mode cascading without manual triggers. Inspired by MetaAgent FSM pattern. |
| **Agent Execution** | **Budget-aware** with 3-phase decomposition | `_gather()` → `_compute()` → `_synthesize()`. BudgetTracker enforces token/time/query limits. Partial results at 80% budget. Inspired by BATS budget awareness pattern. |
| **Evidence Verification** | **Evaluator-Optimizer loop** (max 2 iterations) | Low-confidence claims trigger agent refinement via `refine(feedback)`. Inspired by Anthropic's evaluator-optimizer workflow pattern. |
| **Organizational Memory** | **A-MEM pattern graph** (linked patterns) | PatternLink table stores causal/co-occurring/escalation relationships. Pattern Miner creates links on storage. Reliability Coach traverses graph. Inspired by A-MEM Zettelkasten method. |
| **Safety** | **SafetyGuard middleware** (co-designed with capability) | Input sanitization, output sensitivity classification (LOW/MEDIUM/HIGH/SENSITIVE), PII redaction. Inspired by three-tier agent safety framework. |
| **Agent Observability** | **Per-agent reliability metrics** (30-day rolling) | consistency_score, robustness_score, avg_latency, error_rate, token_usage tracked per agent. Supervisor uses for output weighting. |

---

*Document Version: 3.0 — May 26, 2026*
