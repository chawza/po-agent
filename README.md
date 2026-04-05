# AI Product Owner

> Autonomous agent for issue triage, prioritization, and project health across GitHub, Sentry, Discord, and more.

**Status: Architecture & Planning Phase**

## What Is This?

An AI agent that acts as a Product Owner for small teams. It watches GitHub Issues, Sentry errors, and Discord messages — triages, prioritizes, assigns, and follows up — while keeping humans in the loop.

## Architecture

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

Four independent modules connected through a shared memory store:
- **Ingestion** — pull events from GitHub, Sentry, Discord (plugin adapters)
- **Reasoning** — rules engine + LLM for triage, prioritization, assignment
- **Action** — execute decisions, human approval gate, retry
- **Memory** — SQLite state, audit trail, deduplication

## Documentation

| Doc | Description |
|---|---|
| [Architecture](docs/architecture.md) | Full module breakdown, data flow, interfaces, tech stack, config schema |
| [Planning Summary](docs/planning-summary.md) | Requirements, PO role context, build phases, delegation model |
| [Existing Tools Research](docs/existing-tools-research.md) | 13 tools analyzed (Linear, DevRev, CrewAI, n8n, etc.) with comparison matrix |

## Key Features (Planned)

- 🔀 **Multi-source ingestion** — GitHub Issues, Sentry errors, Discord messages
- 🧠 **Smart triage** — rules engine for clear cases + LLM for ambiguous ones
- 📋 **Auto-prioritize & assign** — urgency × impact × effort, matched to dev expertise
- ⏰ **Scheduled jobs** — daily digests, stale issue follow-ups, weekly reports
- 🔁 **Deferred follow-ups** — "follow up in 4h, escalate if no response"
- ✅ **Human-in-the-loop** — low-confidence actions require approval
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

## License

MIT
