# OpsCrew — Error Audit (runtime + build reality vs. docs)

> **Method:** every finding below was produced by *running the project's own tooling*
> (imports, `pytest`, `ruff`, `mypy`, `uvicorn`, `pip`, `alembic`, live HTTP probes) on
> 2026-06-07 — not read from the docs. Severity:
> 🔴 **Critical** (project does not actually run end-to-end / documented quick-start broken) ·
> 🟠 **High** (gate red / real bug) · 🟡 **Medium** (false-completion / missing coverage) ·
> 🔵 **Low** (hygiene).
>
> **TL;DR:** The codebase *imports* cleanly and **305/305 unit tests pass**, which makes it
> *look* complete. But the tests pass only because they use fakes + `app.dependency_overrides`.
> The real application is a **hollow shell**: the composition root never wires anything, so every
> API endpoint returns a hardcoded placeholder. The DB migration layer does not exist, and several
> declared core dependencies are not installed. `BUILD_LEDGER.md` says *"PROJECT COMPLETE"* — that
> claim is false.

---

## 0. What actually works (so we don't re-fix it)

- ✅ `import opscrew.main` succeeds with zero live-infra connections.
- ✅ `make test-unit` → **305 passed in ~0.9s**.
- ✅ `uvicorn opscrew.main:app` **boots**; `GET /api/status` returns the 8 sources, healthy.
- ✅ All 12 agents, 4 graphs, 3 use-cases, 6 infra adapters, domain models **exist and are unit-tested in isolation**.
- ✅ `docker compose config` is valid; `frontend/` Next.js app builds (per ledger) and has `node_modules`.
- ✅ `pip install -e .` **resolves** — alembic/langgraph/etc. *would* install (the venv is just stale).

The skeleton is sound. The problem is **integration / wiring / migrations / install-state**, not the building blocks.

---

## 🔴 Critical

### C1 — Composition root wires nothing; every endpoint serves a hardcoded stub
**File:** `src/opscrew/main.py` (lifespan, lines ~30–55) + `src/opscrew/api/deps.py`

The production wiring in the `lifespan` is **entirely commented out** — and even the commented
template passes `prevent=None, investigate=None, master=None`. `deps.set_deps(...)` and
`set_event_bus(...)` are **never called**. Therefore the module-level singletons in `deps.py`
stay `None`, and every route short-circuits its `if use_case is None:` branch.

**Proof (live):**
```
POST /api/scan/payments  -> 200 {"service":"payments","risk_score":0.0,"risk_level":"LOW","baseline_adjustment":0.0}
```
The documented demo must produce **78 → +14 → 92**. It returns `0.0 / LOW` because
`get_prevent_use_case()` returned `None`. Same stub pattern in `risk.py`, `investigate.py`, `fsm.py`.

**Impact:** The "12-agent autonomous SRE system" never runs end-to-end. README step 9 is a no-op.
**Fix:** Author the real composition root in the lifespan — construct adapters (Redis, pgvector,
Gemini, Coral, WebSocketEventBus, SupervisorFSM), build `RunPreventScanUseCase` /
`RunInvestigateUseCase` / `RunLearnUseCase` / `MasterGraph`, and call `deps.set_deps(...)` +
`set_event_bus(bus)`. Components already exist in `application/use_cases/` and `graphs/`.

### C2 — Alembic migration layer does not exist
**Dir:** `alembic/` (only `alembic.ini`, which is a self-described *placeholder*)

There is **no `env.py`, no `versions/`, no migration scripts** anywhere in the repo
(`find . -name env.py -o -name '*initial*.py'` → nothing). `alembic.ini` has no `sqlalchemy.url`
and its header literally says *"Full configuration … will be populated in EPIC 2."*

**Impact:** README **step 5** (`alembic upgrade head`) cannot run. The pgvector schema
(4 tables + `CREATE EXTENSION vector`) is never created → real persistence impossible and the
pgvector integration tests have no schema to hit (see M2).
**Note:** `BUILD_LEDGER.md` claims *"Alembic migration `001_initial.py` creates all 4 pgvector
tables"* — **that file does not exist.** The ledger is wrong.
**Fix:** Generate `alembic/env.py` (async engine from `config.database_url`), set
`script_location`/`sqlalchemy.url`, and author `versions/0001_initial.py` creating the vector
extension + the 4 tables the `PgVectorAdapter` expects.

### C3 — Declared core dependencies are not installed in `.venv`
**File:** `pyproject.toml` vs. the active `.venv`

`pip show` confirms these **required** deps are **missing** from the venv:
```
MISSING: alembic
MISSING: langgraph
MISSING: langgraph-checkpoint-postgres
MISSING: langchain-google-genai
```
`.venv/bin/alembic` does not exist; `import alembic` silently resolves to the **local
`./alembic/` config directory** (namespace-package shadow returning `__file__ = None`), which
masks the missing library. The venv is **out of sync with `pyproject.toml`**.

**Impact:** Any `alembic` CLI use fails; the venv does not match the declared stack.
**Fix:** Re-install the project into the venv: `.venv/bin/pip install -e ".[test]"`. (This also
resolves the import-level half of H1, though the langgraph deps are still *unused* — see H1.)

---

## 🟠 High

### H1 — Phantom orchestration stack: `langgraph` / `langchain` declared but never used
**Files:** `pyproject.toml` (deps) vs. all of `src/`

`grep -rn 'import langgraph|from langgraph|import langchain|from langchain' src/` → **zero hits.**
The only references are two *unused* config fields (`config.py:67–68`:
`langchain_tracing_v2`, `langchain_api_key`). The "graphs" (`prevent_graph`, `investigate_graph`,
`master_graph`, …) and `GeminiAdapter` are **hand-rolled** (Gemini uses raw `httpx` against the
REST API).

**Impact:** README/HLD advertise *"LangGraph orchestration"* — false. Installing the project pulls
a large, entirely unused dependency tree (`langgraph`, `langgraph-checkpoint-postgres`,
`langchain-google-genai`, `langchain-core`, `langsmith`, …).
**Fix (choose one):** (a) Drop the three langchain/langgraph deps from `pyproject.toml` and correct
the README/HLD to describe the hand-rolled graphs; **or** (b) if LangGraph is actually desired,
re-implement the graphs on it. Recommended: **(a)** — matches what's built.

### H2 — `make check` (the advertised CI gate) is RED
`check: lint typecheck test-unit`. Unit tests pass, but the first two gates fail:

- **ruff:** `196 errors` (85 in `src/`, 111 in `tests/`). Top codes:
  `E501` line-too-long ×65, `F401` unused-import ×37, `I001` unsorted-imports ×24,
  `S608` hardcoded-SQL ×20, `UP042` str-enum ×11, `F841` unused-var ×5. ~79 auto-fixable
  (`ruff check --fix`).
- **mypy --strict:** `35 errors in 17 files`. Includes real signal, not just noise:
  - `agents/investigate/root_cause_synthesizer.py:62` — `list.sort(key=...)` returns `object`
    (key not comparable) → also `:65` `> ` on `object`. **Likely a real bug.**
  - `api/routes/{scan,investigate,risk,fsm}.py` — `"object" has no attribute execute/get/state`
    + `unused type: ignore`. This is the **type-level shadow of C1**: providers are typed `object`
    returning `None`, so the real call site is dead.
  - `infrastructure/{redis,pgvector}/*` — several `unused type: ignore` + a `no-redef`
    (`adapter.py:35` `session` redefined) and a `bytes|str|None` vs `bytes|None` assignment.
  - `domain/models/service_catalog.py:6` — missing `types-PyYAML` stubs.

**Fix:** `ruff check --fix` for the mechanical 79; manually resolve the rest; fix the mypy bugs
(the synthesizer sort key is the one with runtime risk); install `types-PyYAML`; delete the now-dead
`# type: ignore` comments once C1 wiring gives the providers real types.

### H3 — `GET /api/investigation/{service}` is wired to `Depends(None)`
**File:** `src/opscrew/api/routes/investigate.py:39`

```python
cache: object = Depends(None),   # <- invalid: Depends(None) is a no-op
```
The endpoint never reads the cache and **always** returns hardcoded `cause_type="unknown",
confidence=0.0`. It should depend on `get_cache` and read the cached investigation.
**Fix:** `cache: object = Depends(get_cache)` and implement the cache read (mirror `risk.py`).

---

## 🟡 Medium

### M1 — No E2E tests despite advertised `make test-e2e`
`tests/e2e/` contains only `__init__.py` → **0 tests collected**. README and Makefile advertise an
"E2E demo journey," and the README documents canonical numbers (78→92, 4 incidents/90d, the
11:56→12:06 cascade) that **no executable test verifies**. With C1 unwired, the journey cannot
currently produce those numbers anyway.
**Fix:** After C1/C2, author the demo-journey E2E (poller → prevent → investigate → learn) asserting
the canonical numbers.

### M2 — pgvector integration tests cannot pass (no schema)
`tests/integration/test_pgvector_adapter.py` (5 tests) collects fine and needs live Postgres, but
the schema is created by a migration that **does not exist** (C2), and `docker-compose.yml`'s
`pgvector/pgvector:pg16` service has **no init SQL** to `CREATE EXTENSION vector` or create tables.
So even with `docker compose up -d`, these fail. (Redis integration tests should be fine.)
**Fix:** Land C2's migration and run it in the integration `conftest` setup (or add a Postgres
init script).

### M3 — `BUILD_LEDGER.md` STATE is false-positive
STATE says **"PROJECT COMPLETE — all buildable items done · 305/305 unit tests PASS."** But the
same ledger admits (LOG) *"F9.wire production adapter wiring is commented out in lifespan"* and
claims a migration file that isn't there. Passing unit tests mask the unwired root because they use
`app.dependency_overrides` + fakes.
**Fix:** Update STATE to reflect open blockers: composition-root wiring (C1), migrations (C2),
stale venv (C3), red `make check` (H2), missing E2E (M1).

### M4 — README quick-start is not runnable as written
- Step 2 (`pip install -e ".[test]"`) — the active venv is missing alembic/langgraph (C3); a clean
  reinstall is required.
- Step 5 (`alembic upgrade head`) — no migrations (C2).
- Step 9 (`curl POST /api/scan/payments`) — returns a `0.0/LOW` stub, not a risk assessment (C1).
**Fix:** Re-validate the 10 steps after C1–C3; adjust wording.

---

## 🔵 Low

- **L1** `fastapi.testclient` `StarletteDeprecationWarning` (httpx). Cosmetic; pin/migrate later.
- **L2** `GeminiAdapter` default model `gemini-2.5-pro` (`infrastructure/llm/gemini_adapter.py`) —
  confirm the id is current for the v1beta endpoint before demo.
- **L3** `docker-compose.yml` ships `temporal` + `mockserver` behind profiles while
  `pyproject.toml` lists `temporalio` only as an optional extra — consistent, but the heavy
  Temporal image may surprise; document that it's off by default.
- **L4** `CORSMiddleware` `allow_origins=["*"]` in `main.py` — fine for demo, tighten for prod.

---

## Recommended fix order (unblock the demo path)

1. **C3** — reinstall venv: `.venv/bin/pip install -e ".[test]"` (fast, unblocks tooling).
2. **C2** — author `alembic/env.py` + `versions/0001_initial.py`; verify `alembic upgrade head`.
3. **C1** — implement the real composition root in `main.py` lifespan; call `set_deps` + `set_event_bus`.
4. **H3** — fix `Depends(None)` → `Depends(get_cache)`.
5. **H2** — `ruff check --fix`, then clear remaining ruff + the mypy bugs (synthesizer sort key first).
6. **H1** — remove unused langgraph/langchain deps (or build on them) and correct the docs.
7. **M2 / M1** — make pgvector integration tests pass; author the E2E demo journey.
8. **M3 / M4** — correct `BUILD_LEDGER.md` STATE and re-validate the README quick-start.

---

## Evidence appendix (commands run)

```bash
PYTHONPATH=src .venv/bin/python -c "import opscrew.main"      # OK
PYTHONPATH=src .venv/bin/pytest tests/unit -q                  # 305 passed
.venv/bin/ruff check src/ tests/ --statistics                 # 196 errors
.venv/bin/mypy --strict src/                                   # 35 errors / 17 files
.venv/bin/pip show alembic langgraph langchain-google-genai    # not found
find . -name env.py -o -name '*initial*.py'                    # (none)
uvicorn opscrew.main:app … ; curl -X POST /api/scan/payments   # {"risk_score":0.0,"risk_level":"LOW"}
PYTHONPATH=src pytest tests/e2e --collect-only                 # 0 collected
PYTHONPATH=src pytest tests/integration --collect-only         # 11 collected (need infra+schema)
```
