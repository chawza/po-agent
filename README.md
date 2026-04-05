# AI Product Owner

> Autonomous agent for issue triage, prioritization, and project health across GitHub, Sentry, Discord, and more.

AI PO watches your services, makes intelligent decisions, and takes action — while keeping humans in the loop for important calls.

## How It Works

```
                     ┌─────────────┐
                     │  Scheduler  │
                     └──────┬──────┘
                            │
       ┌────────────────────┼────────────────────┐
       ▼                    ▼                     ▼
┌─────────────┐     ┌─────────────┐      ┌────────────┐
│  Ingestion   │────▶│  Reasoning  │─────▶│   Action   │
│  (adapters)  │     │  (LLM +     │      │ (handlers) │
└──────┬───────┘     │   rules)    │      └─────┬──────┘
       │             └──────┬──────┘            │
       └────────────────────┼───────────────────┘
                            ▼
                  ┌─────────────────┐
                  │     Memory      │
                  │  (SQLite store) │
                  └─────────────────┘
```

**4 core modules**, connected through a shared memory store. Each layer is decoupled — swap LLM provider, database, or integrations without touching other layers.

## Features

- 🔀 **Multi-source ingestion** — GitHub Issues, Sentry errors, Discord messages (add your own via adapters)
- 🧠 **Smart triage** — rules engine for clear cases + LLM for ambiguous ones
- 📋 **Auto-prioritize & assign** — scores urgency × impact × effort, matches to dev expertise
- ⏰ **Scheduled jobs** — daily digests, stale issue follow-ups, weekly reports
- 🔁 **Deferred follow-ups** — "follow up in 4h, escalate if no response"
- ✅ **Human-in-the-loop** — low-confidence actions require approval before execution
- 📝 **Full audit trail** — every decision logged with reasoning
- 🔌 **Plugin architecture** — add new integrations without touching core

## What Makes This Different

| This project | Linear | DevRev | n8n |
|---|---|---|---|
| Open source | ✅ | ❌ | 🔶 |
| Self-hosted | ✅ | ❌ | ✅ |
| GitHub-native issues | ✅ | ❌ | 🔶 |
| Sentry integration | ✅ | ❌ | 🔶 |
| Discord integration | ✅ | ❌ | ✅ |
| Autonomous PO decisions | ✅ | 🔶 | ❌ |
| Custom LLM brain | ✅ | ❌ | 🔶 |
| Human-in-the-loop | ✅ | ❌ | ❌ |

## Quick Start

```bash
# Clone
git clone https://github.com/chawza/po-agent.git
cd po-agent

# Install
pip install -e .

# Configure
cp config.example.yaml config.yaml
# Edit config.yaml with your tokens, team, and repos

# Run
po-agent start
```

Or with Docker:
```bash
docker compose up -d
```

## Configuration

See [`config.example.yaml`](config.example.yaml) for the full configuration reference.

Key sections:
- **`project`** — repositories to watch
- **`team`** — dev roster with expertise and capacity
- **`integrations`** — API tokens for GitHub, Sentry, Discord
- **`llm`** — which LLM provider and model to use
- **`schedules`** — when to run recurring jobs
- **`rules`** — deterministic triage rules

## Documentation

- [Architecture](docs/architecture.md) — full module breakdown, data flow, and design decisions
- [Planning Summary](docs/planning-summary.md) — original requirements and scope
- [Existing Tools Research](docs/existing-tools-research.md) — what's out there and why we're different

## Tech Stack

| Component | Library |
|---|---|
| Web framework | FastAPI |
| GitHub API | PyGithub |
| LLM abstraction | litellm |
| Database | SQLite (aiosqlite) |
| Scheduler | APScheduler |
| Config | Pydantic Settings |

## Adding Integrations

1. Create `src/ingestion/your_service.py` implementing the `Adapter` interface
2. Create `src/action/your_service.py` implementing the action handler
3. Add config in `config.yaml`
4. Done — reasoning, memory, and scheduler don't change.

See [Adding Adapters](docs/adding-adapters.md) for the full guide.

## License

MIT
