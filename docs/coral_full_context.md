# Coral — Complete Context & Knowledge Base

  

> **Purpose**: Persistent reference capturing everything we know about Coral, source authoring, and our strategy. Use this to restore context in future sessions.

  

---

  

## 1. What Is Coral

  

Coral is a **local-first SQL runtime** that sits between agents and data sources (APIs, files, databases). Agents write SQL, Coral translates it into API calls or file reads, and returns unified tabular results.

  

- **Repo**: [github.com/withcoral/coral](https://github.com/withcoral/coral)

- **Docs**: [withcoral.com/docs](https://withcoral.com/docs)

- **License**: Apache 2.0

- **Language**: Rust

- **Local workspace**: `/home/arnav/Desktop/coral`

  

### Why Coral Exists

  

Most agent workflows access company data one tool at a time, creating:

- Too many tool calls

- Repeated auth, pagination, retry logic

- Poor cross-source reasoning

- High token traffic

- Brittle glue code

  

Coral solves this with **one SQL interface** over multiple live sources, with cross-source JOINs, schema discovery, and MCP exposure.

  

### Benchmarks vs Direct Provider MCPs

  

- **20% more accurate**, **2× more cost efficient**, **42% lower latency** overall

- **31% more accurate**, **3.4× more cost efficient** for complex coding agent tasks

- Full report: [withcoral.com/benchmarks](https://withcoral.com/benchmarks)

  

---

  

## 2. Architecture

  

### Crate Structure

  

```

crates/

├── coral-api # Protobuf contract + generated Rust bindings

├── coral-app # Composition root — state, workspaces, source lifecycle

├── coral-cli # Terminal adapter (thin)

├── coral-client # Thin local transport bootstrap + Arrow IPC decode/render helpers

├── coral-engine # Backend compilation, runtime registration, SQL execution

├── coral-mcp # MCP stdio adapter over coral-client

├── coral-spec # Source-spec YAML parsing, validation, input discovery

└── auth # Authentication flows

```

  

### Request Flow

  

```

Agent/CLI → SQL query → Coral (local) → API calls/file reads → Result rows → Agent/CLI

```

  

### Design Principles (from AGENTS.md)

  

- Keep adapters thin (CLI, MCP). If behavior gets complex, move it inward.

- Transport contract → `coral-api`, source-spec → `coral-spec`, app/state → `coral-app`, query/runtime → `coral-engine`

- Shared Arrow IPC decoding and rendering → `coral-client`

- `coral-app` is the internal composition root

- Process env access: `coral-app` owns runtime/bootstrap reads, `coral-cli` owns CLI-surface reads

- Changes to CLI or MCP surfaces must include docs updates under `docs/`

- PR titles use Conventional Commits: `type(scope): summary`

- Run `make rust-checks` before submitting PRs

  

### What Counts as Breaking

  

For a CLI, the user interface IS the API. Breaking if it changes:

- Command/subcommand names

- Flags and positional arguments

- Exit codes

- Structured output (JSON)

- Config file keys, format, location

- Environment variables and precedence

  

---

  

## 3. Sources

  

### Directory Layout

  

```

sources/

├── core/ # Bundled with the binary (22 sources)

│ ├── clickup/

│ ├── cloudwatch_logs/

│ ├── cloudwatch_metrics/

│ ├── confluence/

│ ├── datadog/

│ ├── github/

│ ├── gitlab/

│ ├── grafana/

│ ├── incident_io/

│ ├── intercom/

│ ├── jira/

│ ├── launchdarkly/

│ ├── linear/

│ ├── notion/

│ ├── openobserve/

│ ├── pagerduty/

│ ├── posthog/

│ ├── sentry/

│ ├── slack/

│ ├── statusgator/

│ ├── stripe/

│ └── wandb/

└── community/ # Not bundled in the binary (67+ sources)

```

  

### Each Source Contains

  

- `manifest.yaml` — The source spec (can be very large, e.g. GitHub is ~197K lines)

- `README.md` — Setup instructions, auth guide, example queries

  

---

  

## 4. Source Spec Reference (Complete)

  

### Top-Level Fields

  

```yaml

name: my_source # Snake_case, becomes the SQL schema name

version: 0.1.0 # Semver

dsl_version: 3 # Always 3 (current)

backend: http # http | jsonl | parquet

description: >- # Human-readable, shown in coral.tables

What this source does.

base_url: "{{input.API_BASE}}" # For HTTP sources

test_queries:

- SELECT * FROM my_source.table_name LIMIT 1

```

  

### Column Types

  

| Type | Description |

|------|-------------|

| `Utf8` | String |

| `Int64` | 64-bit integer |

| `Float64` | 64-bit float |

| `Boolean` | true/false |

| `Timestamp` | Date/time (use with `format_timestamp`) |

| `Json` | Preserved JSON (queryable with `json_get_*` functions) |

  

Column properties:

- `nullable` (boolean, default true)

- `description` (string, shown in `coral.columns`)

- `virtual` (boolean) — filter-only columns (accepted in WHERE but return NULL)

  

### Nested Field Naming Convention

  

Use double underscores: `parent__child__grandchild`

- `assignee__name` → `assignee.name` in JSON

- `repository__owner__login` → `repository.owner.login`

  

### Column Expressions

  

```yaml

# Simple path (most common)

expr: {kind: path, path: [field_name]}

expr: {kind: path, path: [parent, child]} # nested

  

# Join array elements into string

expr:

kind: join_array_path

path: [labels, nodes]

item_path: [name]

separator: ","

  

# Timestamp formatting

expr:

kind: format_timestamp

input: seconds # or milliseconds, iso8601, microseconds, nanoseconds

expr: {kind: path, path: [ts]}

  

# Base64 decode

expr:

kind: base64_decode

expr: {kind: path, path: [content]}

  

# String replace

expr:

kind: replace

expr: {kind: path, path: [ts]}

from: "."

to: ""

  

# Template (compose values)

expr:

kind: template

template: "https://example.com/{{filter.channel}}/p{{expr.ts_id}}"

values:

ts_id:

kind: replace

expr: {kind: path, path: [ts]}

from: "."

to: ""

```

  

### JSON Column Querying

  

```sql

SELECT id, json_get_str(properties, '$browser') AS browser

FROM posthog.events

WHERE json_get_int(properties, 'count') > 5

```

  

Available functions: `json_get`, `json_get_str`, `json_get_int`, `json_get_float`, `json_get_bool`, `json_get_array`, `json_get_json`, `json_contains`, `json_length`, `json_as_text`

  

### Source Inputs

  

```yaml

inputs:

API_BASE:

kind: variable # Stored as source variable

default: https://api.example.com

hint: Base URL for the API

API_TOKEN:

kind: secret # Stored in secret store

hint: API bearer token

```

  

- `kind: variable` → non-secret config (base URLs, org IDs)

- `kind: secret` → API keys, tokens (never exposed, `value = NULL` in `coral.inputs`)

- `default` only for variables

- `hint` shown during `coral source add --interactive`

- Referenced as `{{input.KEY}}` in templates or `from: input`

  

### Authentication

  

#### HeaderAuth

```yaml

auth:

type: HeaderAuth

headers:

- name: Authorization

from: template

template: Bearer {{input.API_TOKEN}}

```

  

Header value sources: `from: literal`, `from: template`, `from: input`

  

#### BasicAuth

```yaml

auth:

type: BasicAuth

username: "{{input.API_USER}}"

password: "{{input.API_TOKEN}}"

```

  

#### CustomAuth (e.g., AWS SigV4)

```yaml

auth:

type: CustomAuth

authenticator: aws_sigv4

service: logs

region: "{{input.AWS_REGION}}"

access_key_id: "{{input.AWS_ACCESS_KEY_ID}}"

secret_access_key: "{{input.AWS_SECRET_ACCESS_KEY}}"

```

  

### Non-Auth Request Headers

  

```yaml

request_headers:

- name: Accept

from: literal

value: application/json

- name: X-Api-Version

from: literal

value: "2024-10-01"

```

  

Coral always sends `User-Agent: coral` automatically.

  

### Rate Limiting

  

```yaml

rate_limit:

extra_statuses: [403] # Beyond default 429

remaining_header: X-RateLimit-Remaining

reset_header: X-RateLimit-Reset

retry_after_header: Retry-After # Optional

```

  

### HTTP Tables

  

```yaml

tables:

- name: messages

description: Messages from the API

guide: >

Requires channel filter. Use LIMIT for spot checks.

filters:

- name: owner

required: true

- name: state

required: false

request:

method: GET

path: /repos/{{filter.owner}}/{{filter.repo}}/issues

query:

- name: state

from: filter

key: state

response:

rows_path: [data, items] # JSON path to array of rows

row_strategy: direct # direct | dict_entries | series_point_list

allow_404_empty: false

ok_path: []

error_path: []

pagination:

mode: link_header # See pagination modes below

page_size:

default: 30

max: 100

query_param: per_page

columns:

- name: id

type: Utf8

nullable: true

description: Unique identifier

expr: {kind: path, path: [id]}

```

  

### HTTP Value Sources (the `from` field)

  

| `from` | Purpose |

|--------|---------|

| `literal` | Static value |

| `template` | Template with `{{input.*}}` etc. |

| `input` | From declared inputs |

| `filter` | From SQL WHERE clause (string) |

| `filter_int` | From WHERE clause (integer) |

| `filter_bool` | From WHERE clause (boolean) |

| `filter_split` | Split a filter value by separator + pick a part |

| `filter_split_int` | Same but cast to int |

| `arg` | From table function argument (string) |

| `arg_int` | From function argument (integer) |

| `arg_bool` | From function argument (boolean) |

| `state` | From pagination state |

| `now_epoch_minus_seconds` | Current time minus N seconds |

  

### HTTP Table Functions

  

```yaml

functions:

- name: search_issues

description: Search issues by query

args:

- name: q

required: true

bind: {arg: q}

- name: sort

bind: {arg: sort}

request:

method: GET

path: /search/issues

query:

- name: q

from: arg

key: q

response:

rows_path: [items]

pagination:

mode: page

page_size: {default: 30, max: 100, query_param: per_page}

page_param: page

page_start: 1

columns:

- name: title

type: Utf8

```

  

Called in SQL as: `SELECT * FROM source.search_issues(q => 'bug') LIMIT 10`

  

### Pagination Modes

  

| Mode | Description |

|------|-------------|

| `none` | No pagination |

| `auto` | Auto-detect |

| `cursor_query` | Cursor passed as query param |

| `cursor_body` | Cursor passed in request body (GraphQL-style) |

| `page` | Page number in query param |

| `offset` | Offset in query param |

| `link_header` | Follow RFC 5988 Link headers |

  

Common pagination fields:

- `response_cursor_path` — Where to find next cursor in response

- `cursor_param` / `cursor_body_path` — Where to send cursor

- `page_param`, `page_start`, `page_step`

- `offset_param`, `offset_start`

- `page_size.default`, `page_size.max`, `page_size.query_param`, `page_size.body_path`

- `max_pages` — Hard cap

- `link_header_require_results` — Stop if page has no results

  

### File-Backed Tables

  

```yaml

backend: jsonl # or parquet

tables:

- name: messages

source:

location: file:///absolute/path/to/data/

glob: "**/*.jsonl"

columns:

- name: type

type: Utf8

```

  

- `jsonl` supports `file://` locations

- `parquet` supports `file://` and `s3://` locations

  

### Response Fields

  

```yaml

response:

rows_path: [data, items] # Path to row array (default: root)

row_strategy: direct # direct | dict_entries | series_point_list

allow_404_empty: false # Treat 404 as empty result set

ok_path: [] # Path to success indicator

error_path: [] # Path to error message

```

  

### Test Queries

  

```yaml

test_queries:

- SELECT * FROM my_source.messages LIMIT 1

```

  

- Run during `coral source test`

- Must be read-only (no CREATE, INSERT, UPDATE, DELETE, SET)

- Prefer cheap bounded checks (`LIMIT 1`)

  

---

  

## 5. MCP Surface

  

Coral exposes 3 MCP tools:

  

| Tool | Purpose | Read-only? |

|------|---------|------------|

| `sql` | Execute SQL against sources | Yes (reads only) |

| `list_tables` | List table metadata | Yes |

| `feedback` | Submit feedback when blocked | No (creates report) |

  

Plus discovery tools: `search_tables`, `describe_table`, `list_columns`

  

### MCP Configuration (Antigravity)

  

File: `/home/arnav/.gemini/antigravity/mcp_config.json`

  

```json

{

"mcpServers": {

"coral": {

"type": "stdio",

"command": "coral",

"args": ["mcp-stdio"]

}

}

}

```

  

### MCP Setup for Other Agents

  

```bash

claude mcp add --scope user coral -- coral mcp-stdio # Claude Code

codex mcp add coral -- coral mcp-stdio # Codex

```

  

---

  

## 6. Coral Skill (Discovery-First SQL Workflow)

  

Located at: `/home/arnav/.agents/skills/coral/SKILL.md`

  

### Workflow

  

1. **List tables**: `SELECT schema_name, table_name, description, required_filters, guide FROM coral.tables;`

2. **Read the guide column** — per-table patterns and gotchas

3. **List table functions**: `SELECT * FROM coral.table_functions ORDER BY schema_name, function_name;`

4. **Check required filters**: `SELECT column_name, data_type, is_required_filter, is_virtual, description FROM coral.columns WHERE schema_name = '<source>' AND table_name = '<table>';`

5. **Inspect source inputs**: `SELECT key, kind, value, default_value, hint, required, is_set FROM coral.inputs WHERE schema_name = '<source>';`

6. **Query**: `coral sql "SELECT <columns> FROM <source>.<table> WHERE <required_filters> LIMIT 10"`

  

### Install Skills

  

```bash

npx skills add withcoral/skills

```

  

---

  

## 7. CLI Commands

  

### Source Management

```bash

coral source discover # List bundled sources

coral source add github # Add from bundled

coral source add --interactive github # Interactive mode (prompts for secrets)

coral source add --file ./my.yaml # Add custom source

coral source test my_source # Strict validation

coral source lint ./my.yaml # Fast local precheck (no install)

```

  

### Querying

```bash

coral sql "SELECT * FROM github.issues WHERE owner = 'withcoral' AND repo = 'coral' LIMIT 10"

coral sql "SELECT schema_name, table_name FROM coral.tables ORDER BY 1, 2"

```

  

### Validation Gate

```bash

make rust-checks # Required before PRs

# Equivalent to:

cargo fmt --all -- --check

cargo clippy --workspace --all-targets --all-features --locked -- -D warnings

cargo test --workspace --all-targets --all-features --locked

RUSTDOCFLAGS="-D warnings" cargo doc --workspace --all-features --no-deps --locked

```

  

### Source Manifest Linting

```bash

cargo install ryl --locked # Install yamllint (one-time)

make lint-sources # Check manifests

make fix-sources # Auto-fix

```

  

---

  

## 8. Source Authoring Workflow

  

### Iterative Loop

1. Write/update YAML source spec

2. `coral source lint ./my-source.yaml` — catch errors before installing

3. `coral source add --file ./my-source.yaml` — install

4. `coral source test my_source` — validate

5. Inspect `coral.tables`, `coral.columns`, `coral.inputs`

6. Refine and repeat

  

### Best Practices

- **Lint before installing** — fast, no credentials needed

- **Start small** — one table, few columns, validate, then expand

- **Use `coral.tables/columns/inputs`** — see exactly what Coral sees

- **Look at bundled sources** — `sources/core/` has working patterns

- **Column naming** — `parent__child` for nested JSON fields

- **Keep nested payloads as `Json`** — don't over-flatten

- **Use `Timestamp` for ISO-8601 dates** where possible

- **Add `test_queries`** — cheap `LIMIT 1` checks

  

### PR Checklist for New Source

- Files: `sources/community/<name>/manifest.yaml` + `README.md`

- PR title: `feat(sources/community/<name>): add <name> community source`

- Must pass `make lint-sources`

- Must include `test_queries` in the manifest

- README must document setup, auth, and example queries

  

### Submission Flow

1. **Open a design issue**: `design: add <name> community source`

2. **Get maintainer feedback** (Discord / GitHub)

3. **Create source spec** (manifest.yaml + README.md)

4. **Open PR**: `feat(sources/community/<name>): add <name> community source`

5. **Validate**: `coral source lint`, `coral source add --file`, `coral source test`

  

### Design Issue Template

  

```markdown

## Summary

One paragraph: what source, what it enables for Coral users.

  

## Motivation

Why this source is valuable. Common workflows it would enable.

  

## Proposed design

### Inputs

- `SOURCE_API_KEY` — kind: secret, hint

- `SOURCE_BASE_URL` — kind: variable, default

  

### Auth

- HeaderAuth with Bearer token / BasicAuth / etc.

  

### Proposed v1 tables

- `source.table_name` — endpoint, required filters, key columns

  

### Design details

- Column naming, JSON handling, pagination strategy, rate limiting

  

### Affected surface

- Community source only

- Expected files: manifest.yaml, README.md

  

## Drawbacks and trade-offs

Scope limitations, API quirks.

  

## Alternatives considered

Why this approach vs others.

  

## Open questions

For maintainer feedback.

  

- [x] I've read the What we welcome and Please discuss first sections of CONTRIBUTING.md.

```

  

---

  

## 9. Current Sources (as of May 25, 2026)

  

### Core Sources (22)

Bundled with the binary: `clickup`, `cloudwatch_logs`, `cloudwatch_metrics`, `confluence`, `datadog`, `github`, `gitlab`, `grafana`, `incident_io`, `intercom`, `jira`, `launchdarkly`, `linear`, `notion`, `openobserve`, `pagerduty`, `posthog`, `sentry`, `slack`, `statusgator`, `stripe`, `wandb`

  

### Community Sources (67+)

Not bundled in the binary: `airflow`, `axiom`, `beehiiv`, `betterstack`, `cal`, `clear_ml`, `clerk`, `clickhouse`, `clickhouse_mcp`, `cloudflare`, `codecov`, `coralogix`, `crates_io`, `databricks`, `datahub`, `digitalocean`, `elasticsearch`, `figma`, `fly`, `ghost`, `google_drive`, `hn`, `honeycomb`, `hubspot`, `huggingface`, `influxdb`, `jenkins`, `kafka`, `kestra`, `keycloak`, `langfuse`, `langsmith`, `loops`, `mailgun`, `milvus`, `mixpanel`, `n8n`, `neo4j`, `neondb`, `netlify`, `novu`, `okta`, `opsgenie`, `osv`, `pinecone`, `plausible`, `postman`, `postmark`, `prefect`, `qdrant_cloud`, `rabbitmq`, `remotive`, `resend`, `sendgrid`, `shopify`, `signoz`, `splunk`, `tailscale`, `todoist`, `travis_ci`, `trino`, `turso`, `umami_cloud`, `upstash`, `vercel`, `weaviate`, `zulip`

  

*(Note: Additional sources like `railway` and `supabase` are in development on separate branches)*

  

---

  

## 10. Unclaimed High-Value Sources

---

  

## 11. Quick Reference

  

### Key URLs

- Docs: https://withcoral.com/docs

- Source Spec Reference: https://withcoral.com/docs/reference/source-spec-reference

- Custom Source Guide: https://withcoral.com/docs/guides/write-a-custom-source

- Bundled Sources: https://withcoral.com/docs/reference/bundled-sources

- CLI Reference: https://withcoral.com/docs/reference/cli-reference

- Architecture: https://withcoral.com/docs/project/architecture

- GitHub: https://github.com/withcoral/coral

- Discord: https://withcoral.com/discord

- Docs Index: https://withcoral.com/docs/llms.txt

  

### Key File Paths

- Workspace: `/home/arnav/Desktop/coral`

- MCP Config: `/home/arnav/.gemini/antigravity/mcp_config.json`

- Coral Skill: `/home/arnav/.agents/skills/coral/SKILL.md`

- Bundled Sources: `/home/arnav/Desktop/coral/sources/core/`

- Community Sources: `/home/arnav/Desktop/coral/sources/community/`

- AGENTS.md: `/home/arnav/Desktop/coral/AGENTS.md`

- CONTRIBUTING.md: `/home/arnav/Desktop/coral/CONTRIBUTING.md`