# AI Product Owner Agent — Planning Summary

> Date: 2026-04-05
> Status: Architecture Planning

## Context

The team consists of: PM, Operations, and several Developers. There is no dedicated Product Owner. The goal is to build an AI agent that acts as a PO — supporting the PM and Ops, triaging issues to devs, and providing project state awareness.

## What the PO Agent Does

### Receiving Signals (Inputs)
- **GitHub Issues** — bugs reported, feature requests, dev mentions (@ai-po)
- **Discord (ops channel)** — operational issues, "this thing broke"
- **Sentry (future)** — crash reports, error spikes
- **PM direct input** — priorities, delegation commands

### Core Responsibilities
- **Triage** — classify issues (bug/feature/question/spike), assess severity
- **Prioritize** — urgency × impact × effort scoring
- **Assign** — route to the right dev based on capacity and expertise
- **Clarify** — ask follow-up questions on vague issues
- **Track** — monitor for stale/blocked issues, follow up automatically
- **Report** — generate digests, sprint health, recommendations for PM/Ops
- **Advise** — PM/Ops can ask "what's the state?", "what should we prioritize?"

### Taking Actions (Outputs)
- Create, label, assign, comment on GitHub Issues
- Notify on Discord when issues are triaged/resolved
- Escalate to PM when needed
- Generate scheduled reports and digests

---

## Two Modes of Operation

### 1. Event-Driven (Reactive)
Something happens → agent reacts immediately.

| Trigger | Action |
|---|---|
| Sentry critical alert | Create GitHub issue, assign dev, notify Discord |
| Sentry warning | Add to backlog, include in next digest |
| GitHub mention (@ai-po) | Read context → create task / answer / route |
| PR comment (blocker) | Route to PM or create follow-up issue |
| Discord ops message | Create GitHub issue, acknowledge in channel |

### 2. Scheduled Jobs (Proactive)
Agent runs on intervals to maintain project health.

| Interval | Jobs |
|---|---|
| Every 15 min | Check new Sentry issues, check new GitHub mentions |
| Every 1 hour | Review stale issues (>3 days no activity), check blocked PRs |
| Daily (9:00 AM) | Sprint/backlog health report, new issues summary, Sentry error trends, dev capacity overview |
| Weekly (Monday AM) | Sprint retrospective, velocity trends, backlog cleanup, recommendations for PM |
| On-demand | PM/Ops queries about project state, priorities, risks |

### Deferred Actions
The scheduler supports one-off delayed actions, e.g.:
> "Sentry alert → create issue → schedule follow-up in 4h → if no dev response, escalate to PM"

This makes it behave like a real PO who follows up, not just a webhook relay.

---

## Delegation Model

PM/Ops delegate **ownership of a domain**, not individual tasks.

- *"Handle ops issues this week. Summarize Friday."* → PO monitors Discord, creates/updates issues, delivers summary
- *"What should we prioritize next sprint?"* → PO ranks backlog with rationale, presents top items
- *"What's blocking the dashboard release?"* → PO scans issues, PRs, blockers, gives recommendation
- *"Track this payment timeout issue."* → PO creates issue, monitors Sentry, follows up, reports back

---

## Architecture

```
┌─────────────────────────────────────────────────┐
│                   PO Agent                       │
│                                                  │
│  ┌────────────────────────────────────────────┐  │
│  │              Brain (LLM)                    │  │
│  │  - Triage, classify, prioritize             │  │
│  │  - Natural language understanding           │  │
│  │  - Generate reports and recommendations     │  │
│  └─────────────────┬──────────────────────────┘  │
│                    │                             │
│  ┌─────────────────┴──────────────────────────┐  │
│  │           State & Memory                    │  │
│  │  - Issue state, decisions, history          │  │
│  │  - Dev expertise mapping                    │  │
│  │  - Project context & knowledge              │  │
│  └─────────────────┬──────────────────────────┘  │
│                    │                             │
│  ┌─────────────────┴──────────────────────────┐  │
│  │           Scheduler                         │  │
│  │  - Cron jobs (15min, hourly, daily, weekly) │  │
│  │  - Delayed actions (follow-up in N hours)   │  │
│  │  - Job queue for async processing           │  │
│  └─────────────────┬──────────────────────────┘  │
│                    │                             │
│  ┌─────────────────┴──────────────────────────┐  │
│  │        Integration Layer                    │  │
│  │  ┌────────┐ ┌────────┐ ┌────────┐ ┌──────┐ │  │
│  │  │GitHub  │ │Discord │ │Sentry  │ │Future│ │  │
│  │  │Adapter │ │Adapter │ │Adapter │ │  ... │ │  │
│  │  └────────┘ └────────┘ └────────┘ └──────┘ │  │
│  └────────────────────────────────────────────┘  │
│                                                  │
└─────────────────────────────────────────────────┘
```

### Design Principles
- **Plugin architecture** — each integration is an adapter, not hardcoded. Add a new service = add an adapter, don't touch core.
- **Own state** — agent maintains its own state/database. Not solely dependent on GitHub CI or any single service.
- **Extensible** — designed to add Sentry, Discord, and future services without restructuring.

### Adapter Interface (conceptual)
```typescript
interface IntegrationAdapter {
  name: string;
  async pull(): Promise<IncomingEvent[]>;      // pull data from service
  async push(action: AgentAction): Promise<void>; // push actions back
  async setupWebhooks?(handler): Promise<void>;    // optional real-time
}
```

---

## AI Capability Breakdown

| Level | Tasks | Notes |
|---|---|---|
| ✅ High | Backlog grooming, writing user stories, sprint planning, DoR checks, stakeholder translation, tracking metrics, generating reports | AI excels here |
| 🔶 Medium | Stakeholder communication (draft, human approves), scope negotiation (suggest, human decides), sprint reviews | AI assists, human decides |
| ❌ Human-only | Building trust, reading the room, political navigation, gut-feel prioritization, saying no to leadership | Keep human in the loop |

---

## PO Role Context

### Where PO Sits
```
Business / Stakeholders
        ↕
Product Manager (why, what market)
        ↕
Product Owner (what, when, priority) ← AI Agent
        ↕
Development Team (how)
```

### PO vs PM
| | Product Owner | Product Manager |
|---|---|---|
| Focus | Backlog, sprints, delivery | Strategy, market, roadmap |
| Horizon | 1-4 sprints | 1-12 months |
| Decides | What ships this sprint | What we build and why |
| Output | User stories, priorities | PRDs, roadmaps, business cases |

### PO vs Devs — Key Tensions
- "How much detail is enough?" (specificity vs over-prescribing)
- Estimation disagreements
- Scope changes mid-sprint
- Technical debt vs feature priorities
- Acceptance criteria gaps

---

## Build Phases

### Phase 1 — Skeleton
- Project setup (language/framework TBD)
- Adapter interface (plugin architecture)
- Scheduler (cron + delayed jobs)
- Simple state store (SQLite)
- GitHub adapter (issues, labels, assign, comment)

### Phase 2 — Brain
- LLM integration for triage
- Issue classification pipeline
- Priority scoring
- Basic report generation

### Phase 3 — Reactive
- GitHub mention handler (@ai-po)
- Sentry adapter (error group → issue)
- Auto-assign with follow-up scheduling

### Phase 4 — Proactive
- Daily digest job
- Stale issue follow-up
- Sprint health scoring
- PM advisory responses

### Phase 5 — Communication
- Discord adapter (ops channel monitoring)
- Discord notifications (triage, resolution)
- PM on-demand queries

---

## Open Decisions

1. **Language/framework** — TypeScript or Python?
   - TS: larger integration ecosystem (octokit, discord.js)
   - Python: heavier LLM tooling (LangChain, etc.)

2. **State store** — SQLite (simple start) vs Postgres/Supabase (scale later)

3. **LLM provider** — OpenAI, Anthropic, or self-hosted?

4. **Hosting** — background process/daemon, container, or serverless?

5. **Dev interaction model** — passive (GitHub only) vs active (can @mention on Discord)

---

## Next Steps

- [ ] Decide language/framework
- [ ] Decide state store
- [ ] Sketch repo structure
- [ ] Start Phase 1 implementation
