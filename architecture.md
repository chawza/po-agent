# AI Product Owner — Architecture

> Python · Plugin-based · Event-driven + Scheduled

## The Problem

Small teams (PM, Ops, Devs) without a dedicated Product Owner need help triaging issues, prioritizing work, and maintaining project health across GitHub, Sentry, Discord, and more.

The AI PO Agent is an autonomous agent that watches multiple services, makes intelligent decisions, and takes action — while keeping humans in the loop for important calls.

---

## Design Philosophy

- **Independent agent** — owns its own state, not a GitHub Action or Sentry plugin
- **Plugin architecture** — each integration (GitHub, Sentry, Discord) is an adapter. Add a new service without touching core.
- **Rules before LLM** — deterministic rules handle clear-cut cases (critical Sentry error → always create issue). LLM handles ambiguity. Cheaper, faster, predictable.
- **Human-in-the-loop** — low-confidence or destructive actions require approval before execution.
- **Audit everything** — every decision is logged with reasoning. Full transparency.

---

## Architecture Overview

```
                     ┌─────────────┐
                     │  Scheduler  │
                     │  (cron +    │
                     │   deferred) │
                     └──────┬──────┘
                            │ triggers
       ┌────────────────────┼────────────────────┐
       ▼                    ▼                     ▼
┌─────────────┐     ┌─────────────┐      ┌────────────┐
│  Ingestion   │────▶│  Reasoning  │─────▶│   Action   │
│  (adapters)  │     │  (LLM +     │      │ (handlers) │
│              │     │   rules)    │      │            │
└──────┬───────┘     └──────┬──────┘      └─────┬──────┘
       │                    │                    │
       └────────────────────┼────────────────────┘
                            ▼
                  ┌─────────────────┐
                  │     Memory      │
                  │  (SQLite store) │
                  └─────────────────┘
```

Four independent modules connected through a shared memory store. The Scheduler orchestrates timing. Each layer is decoupled — swap LLM provider, swap database, swap integrations without touching other layers.

---

## Module Breakdown

### 1. Ingestion (`src/ingestion/`)

Pulls events from external sources and normalizes them into a standard format.

```python
# All events become this, regardless of source
@dataclass
class IncomingEvent:
    id: str
    source: str                    # "github" | "sentry" | "discord" | "manual"
    event_type: str                # "issue.created" | "error.spike" | "message.received"
    payload: dict                  # raw data, source-specific
    timestamp: datetime
    metadata: EventMetadata        # severity, repository, assignee, labels
```

Adapters implement a single interface:

```python
class Adapter(ABC):
    @abstractmethod
    async def pull(self) -> list[IncomingEvent]: ...

    @abstractmethod
    async def subscribe(self, handler: Callable[[IncomingEvent], Awaitable[None]]) -> None: ...
```

**Adapters:** GitHub (octokit REST), Sentry (REST API), Discord (discord.py), webhook receiver (FastAPI/Starlette).

**Why normalize?** Reasoning doesn't care where events come from. It sees `IncomingEvent` and decides what to do. Adding PagerDuty = one new adapter, zero changes to reasoning or action.

---

### 2. Reasoning (`src/reasoning/`)

The brain. Takes an `IncomingEvent`, decides what to do. Combines deterministic rules with LLM analysis.

```python
@dataclass
class Decision:
    action: Literal[
        "create_issue", "label", "assign", "comment",
        "escalate", "ignore", "schedule_followup"
    ]
    params: dict                   # action-specific (title, body, labels, assignee...)
    confidence: float              # 0.0 - 1.0
    reasoning: str                 # why this decision (audit trail)
    deferred_until: datetime | None  # for follow-up scheduling
```

**Execution flow:**
```
event → rules_check → if matched: return decision (skip LLM)
                   → if not:    send to LLM with prompt → return decision
```

**Rules engine** handles clear cases without AI:
- Sentry severity `critical` → always `create_issue`
- Issue labeled `duplicate` or `wontfix` → always `ignore`
- Issue untouched for 3 days → `schedule_followup` to ping assignee

**LLM handles** the fuzzy cases:
- Classify a vague Discord message (bug? feature? question?)
- Write issue title and body from error context
- Score priority based on impact signals
- Recommend assignee based on expertise match

**Model abstraction** — plug in any LLM:
```python
class LLMProvider(ABC):
    @abstractmethod
    async def complete(self, messages: list[Message], **kwargs) -> str: ...
```

Implementations: OpenAI, Anthropic, local/ollama, Azure.

---

### 3. Action (`src/action/`)

Executes decisions. Talks back to external services. Handles approvals and retries.

```python
@dataclass
class ActionResult:
    success: bool
    external_id: str | None       # e.g. GitHub issue #42
    error: str | None
    took_ms: int
```

**Approval gate** — some actions require human sign-off:
```python
# Before executing, check:
if decision.confidence < 0.7 or decision.action == "escalate":
    queue_for_approval(decision)   # stored in memory, exposed via API
else:
    execute(decision)              # auto-execute
```

**Handlers** — one per service:
- `GitHubHandler` — create issue, label, assign, comment, close
- `SentryHandler` — acknowledge, link issue, silence alert
- `DiscordHandler` — send message, thread reply, notify channel
- `ReportHandler` — generate digest and deliver

**Retry** with exponential backoff for transient failures.

---

### 4. Memory (`src/memory/`)

SQLite-backed persistent state. Everything the agent needs between sessions.

```python
class Store(ABC):
    async def save_event(self, event: IncomingEvent) -> None: ...
    async def save_decision(self, decision: Decision) -> None: ...
    async def save_action(self, result: ActionResult) -> None: ...
    async def get_pending_actions(self) -> list[ActionRecord]: ...
    async def get_scheduled_jobs(self, after: datetime) -> list[ScheduledJob]: ...
    async def is_event_processed(self, event_id: str) -> bool: ...
    async def get_decision_history(self, filters: dict) -> list[Decision]: ...
```

**Entities stored:**
- `EventRecord` — every processed event (dedup check)
- `DecisionRecord` — every decision with reasoning (audit trail)
- `ActionRecord` — every executed action with result
- `ScheduledJob` — deferred and recurring jobs
- `ProjectConfig` — team roster, priorities, rules

SQLite to start. Interface is abstract — swap to Postgres later if needed.

---

### 5. Scheduler (`src/scheduler/`)

Runs things on time. Two types:

| Type | Use | Example |
|---|---|---|
| **Recurring** | Cron jobs | Poll for new events every 15min |
| **Deferred** | One-shot, scheduled by agent | "Follow up on issue #42 in 4 hours" |

```python
class Scheduler:
    def every(self, cron: str, handler: Callable): ...    # recurring
    def at(self, dt: datetime, handler: Callable): ...    # deferred
    def run_pending(self): ...                             # execute due jobs
```

**Built-in jobs:**
| Job | Schedule | What it does |
|---|---|---|
| `ingest` | Every 15 min | Poll all adapters for new events |
| `stale_check` | Every hour | Flag issues with no activity >3 days |
| `daily_digest` | 9:00 AM daily | Backlog health, new issues, Sentry trends |
| `weekly_report` | Monday AM | Velocity, retrospective, recommendations |
| `followup` | On-demand | Execute deferred follow-up actions |

---

### 6. API & Webhook (`src/api/`)

FastAPI server for human interaction and webhook receiving.

```
GET  /api/status              → agent health, last run times
GET  /api/issues              → backlog state, filter by status/assignee/priority
GET  /api/decisions           → decision history (audit trail)
POST /api/advise              → ask the PO a question ("What's blocking us?")
GET  /api/approvals           → pending approval queue
POST /api/approvals/:id       → approve or reject a pending action
POST /webhook/:source         → webhook receiver (GitHub, Sentry, Discord)
```

---

## End-to-End Flow

```
Sentry fires critical error spike
         │
    [Scheduler] triggers ingest job
         │
    [Ingestion] SentryAdapter.pull()
         │  → normalizes to IncomingEvent
         │
    [Memory] save_event() → dedup check → not processed
         │
    [Reasoning] engine.analyze(event)
         │  → rules: severity=critical → create_issue
         │  → LLM: generate title, body, labels
         │  → Decision { create_issue, assignee: "alice", followup_in: 4h }
         │
    [Memory] save_decision()
         │
    [Action] approval gate → confidence=0.95 → auto-execute
         │  → GitHubHandler.create_issue()
         │  → DiscordHandler.notify("Critical issue #42 created, assigned to alice")
         │
    [Memory] save_action()
         │
    [Scheduler] schedule_deferred("followup_42", now + 4h)
         │
    ─── 4 hours later ───
         │
    [Scheduler] runs followup job
         │
    [Memory] check: issue #42 acknowledged? → NO
         │
    [Reasoning] escalate decision
         │
    [Action] DiscordHandler.notify(pm_channel, "Issue #42 not acknowledged")
```

---

## Project Structure

```
ai-product-owner/
├── src/
│   ├── ingestion/
│   │   ├── __init__.py
│   │   ├── models.py              # IncomingEvent, EventMetadata
│   │   ├── base.py                # Adapter ABC
│   │   ├── normalizer.py          # raw payload → IncomingEvent
│   │   ├── github.py              # GitHubAdapter
│   │   ├── sentry.py              # SentryAdapter
│   │   └── discord.py             # DiscordAdapter
│   │
│   ├── reasoning/
│   │   ├── __init__.py
│   │   ├── models.py              # Decision, AdvisoryResponse
│   │   ├── engine.py              # Main reasoning engine
│   │   ├── rules.py               # Deterministic rule engine
│   │   ├── llm/
│   │   │   ├── base.py            # LLMProvider ABC
│   │   │   ├── openai.py
│   │   │   ├── anthropic.py
│   │   │   └── ollama.py
│   │   └── prompts/
│   │       ├── triage.py
│   │       ├── assign.py
│   │       ├── summarize.py
│   │       └── advise.py
│   │
│   ├── action/
│   │   ├── __init__.py
│   │   ├── models.py              # ActionResult
│   │   ├── dispatcher.py          # Route decision → handler
│   │   ├── executor.py            # Execute with retry/rollback
│   │   ├── approval.py            # Human-in-the-loop gate
│   │   ├── github.py              # GitHubHandler
│   │   ├── sentry.py              # SentryHandler
│   │   ├── discord.py             # DiscordHandler
│   │   └── report.py              # ReportHandler (digest generation)
│   │
│   ├── memory/
│   │   ├── __init__.py
│   │   ├── models.py              # EventRecord, DecisionRecord, ActionRecord, etc.
│   │   ├── base.py                # Store ABC
│   │   ├── sqlite.py              # SQLite implementation
│   │   └── migrations/
│   │       ├── 001_initial.py
│   │       └── ...
│   │
│   ├── scheduler/
│   │   ├── __init__.py
│   │   ├── engine.py              # Scheduler core
│   │   ├── jobs/
│   │   │   ├── ingest.py
│   │   │   ├── stale_check.py
│   │   │   ├── daily_digest.py
│   │   │   ├── weekly_report.py
│   │   │   └── followup.py
│   │   └── cron.py                # Cron expression parser
│   │
│   ├── api/
│   │   ├── __init__.py
│   │   ├── server.py              # FastAPI app
│   │   ├── routes/
│   │   │   ├── status.py
│   │   │   ├── issues.py
│   │   │   ├── decisions.py
│   │   │   ├── approvals.py
│   │   │   └── advise.py
│   │   └── webhooks.py            # Webhook receiver
│   │
│   ├── config/
│   │   ├── __init__.py
│   │   ├── settings.py            # Pydantic settings (env + YAML)
│   │   └── schemas.py             # Config validation
│   │
│   └── main.py                    # Entry point
│
├── config.example.yaml
├── pyproject.toml
├── Dockerfile
├── docker-compose.yaml
├── README.md
├── LICENSE
└── docs/
    ├── architecture.md
    ├── adding-adapters.md
    ├── adding-rules.md
    └── deployment.md
```

---

## Configuration (config.yaml)

```yaml
project:
  name: "my-product"
  repositories:
    - owner: "myorg"
      repo: "backend"
    - owner: "myorg"
      repo: "frontend"

team:
  devs:
    - name: "alice"
      github: "alice-dev"
      expertise: ["backend", "api", "database"]
      capacity: 5
    - name: "bob"
      github: "bob-dev"
      expertise: ["frontend", "ui", "css"]
      capacity: 3

integrations:
  github:
    token: "${GITHUB_TOKEN}"
    webhook_secret: "${GITHUB_WEBHOOK_SECRET}"
  sentry:
    token: "${SENTRY_AUTH_TOKEN}"
    org_slug: "myorg"
    projects: ["backend", "frontend"]
  discord:
    token: "${DISCORD_TOKEN}"
    ops_channel: "ops-alerts"
    pm_channel: "product-updates"

llm:
  provider: "openai"           # "openai" | "anthropic" | "ollama"
  model: "gpt-4o"
  temperature: 0.1

schedules:
  ingest: "*/15 * * * *"
  stale_check: "0 * * * *"
  daily_digest: "0 9 * * *"
  weekly_report: "0 9 * * 1"

rules:
  auto_create_issue:
    - source: "sentry"
      severity: ["critical", "high"]
  auto_ignore:
    - source: "github"
      labels: ["wontfix", "duplicate", "invalid"]
  require_approval:
    - action: "escalate"
    - confidence_below: 0.7

memory:
  type: "sqlite"
  path: "./data/po-agent.db"
```

---

## Tech Stack (Python)

| Component | Library | Why |
|---|---|---|
| Web framework | FastAPI | Async, webhook receiver, REST API |
| GitHub API | PyGithub or httpx + REST | Issue management |
| Sentry API | httpx + Sentry REST | Error group management |
| Discord | discord.py or httpx + REST | Channel monitoring + notifications |
| LLM | litellm | Unified interface for OpenAI, Anthropic, Ollama, etc. |
| Database | SQLite (aiosqlite) | Zero setup, async, upgradeable to Postgres |
| Scheduler | APScheduler or custom | Cron + deferred jobs |
| Config | Pydantic Settings + YAML | Type-safe config with env var support |
| Task queue | asyncio (built-in) | No external queue needed for single-agent |
| Testing | pytest + pytest-asyncio | Standard Python testing |

---

## Key Design Decisions

| Decision | Choice | Rationale |
|---|---|---|
| State ownership | Own SQLite DB | Not dependent on any single service; audit trail |
| Event format | Normalized `IncomingEvent` | Decouples reasoning from data sources |
| Rules vs LLM | Rules first, LLM for ambiguity | Cost, speed, predictability |
| Approvals | Configurable confidence threshold | Human-in-the-loop without blocking everything |
| Deduplication | Event ID check in memory | Same Sentry error shouldn't create 3 issues |
| LLM abstraction | `litellm` or custom ABC | Swap providers without code changes |
| Fail behavior | Degrade to rules-only | If LLM is down, agent still handles clear-cut cases |
| Single process | asyncio, no external queue | Simpler deployment, sufficient for one agent |

---

## Extensibility

**Add a new integration (e.g., PagerDuty):**
1. Create `src/ingestion/pagerduty.py` implementing `Adapter`
2. Create `src/action/pagerduty.py` implementing action handler
3. Add config in `config.yaml`
4. Done — reasoning, memory, scheduler don't change.

**Add a new scheduled job:**
1. Create `src/scheduler/jobs/my_job.py`
2. Register in config `schedules`
3. Done.

**Swap LLM provider:**
1. Point `llm.provider` in config
2. Done (litellm handles it).

---

## What Makes This Different from Existing Tools

| This project | Linear | DevRev | n8n |
|---|---|---|---|
| Open source | ✅ | ❌ | 🔶 (fair-code) |
| Self-hosted | ✅ | ❌ | ✅ |
| GitHub-native issues | ✅ | ❌ (own system) | 🔶 |
| Sentry integration | ✅ | ❌ | 🔶 |
| Discord integration | ✅ | ❌ | ✅ |
| Autonomous PO decisions | ✅ | 🔶 | ❌ |
| Deferred follow-ups | ✅ | ❌ | 🔶 |
| Custom LLM brain | ✅ | ❌ | 🔶 |
| Human-in-the-loop | ✅ | ❌ | ❌ |
| You control the behavior | ✅ | ❌ | 🔶 |
