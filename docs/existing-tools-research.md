# Existing Tools & Projects Research — AI PO Agent

> Date: 2026-04-05
> Goal: Find existing SaaS/OSS projects that match or partially match the AI PO Agent requirements

---

## Requirements Recap

- Auto-act on Sentry issues and GitHub mentions
- Schedule recurring/deferred jobs
- Act as PM/Ops advisor and delegate for task management
- Extensible to Discord, Sentry, and other services
- Not solely a GitHub CI — independent agent with integrations
- Plugin/adapter architecture

---

## Category 1: Closest Matches (Product Management + AI Agents)

### 1. Linear (linear.app)
**Type:** SaaS (paid)
**What it does:** Issue tracking system with built-in AI agents. Can triage issues from Slack conversations, auto-label, auto-assign, and has "Linear Agent" that can work on issues end-to-end (integrates with Codex/Claude).
**Overlap with our requirements:**
- ✅ Triage and auto-label issues
- ✅ Intake from Slack conversations → create issues
- ✅ AI agent can take on issues (with Codex integration)
- ✅ Sprint/cycle management
- ❌ Sentry integration (not built-in)
- ❌ Discord integration (Slack only)
- ❌ Proactive scheduled jobs/digests
- ❌ Self-hosted / open source
- ❌ Custom PO agent behavior — it's a product tool, not an agent framework
**Verdict:** Closest product-level match, but it's a closed SaaS. You'd adopt it, not build on it. Missing Sentry, limited to Slack, and you don't control the AI behavior.

### 2. DevRev (devrev.ai) — "Computer"
**Type:** SaaS (free tier available)
**What it does:** AI teammate that connects all data (tickets, spreadsheets, emails). Has Agent Studio to build custom agents that create tickets, update records, follow up with customers.
**Overlap:**
- ✅ Custom AI agents via Agent Studio
- ✅ Ticket management and auto-actions
- ✅ Proactive alerts and follow-ups
- ✅ Connects multiple data sources
- ❌ GitHub-native (uses its own system)
- ❌ Sentry integration (not confirmed)
- ❌ Discord integration
- ❌ Open source / self-hosted
**Verdict:** Interesting but DevRev wants to be the entire platform. Not a good fit if you want to stay GitHub-native.

### 3. GitHub Copilot for Project Management
**Type:** SaaS (GitHub add-on)
**What it does:** AI within GitHub for issue summarization, code review, and PR descriptions.
**Overlap:**
- ✅ GitHub-native
- ✅ Issue triage (limited)
- ❌ No Sentry integration
- ❌ No Discord integration
- ❌ No scheduled jobs/digests
- ❌ No proactive PO behavior — it's a coding assistant, not a product agent
**Verdict:** Too developer-focused. Doesn't address the PO/PM/Ops use case.

---

## Category 2: Agent Frameworks (Build Your Own)

### 4. CrewAI (crewAI)
**Type:** OSS (MIT), Python
**What it does:** Multi-agent orchestration framework. Define agents with roles, tools, and goals. Agents collaborate to complete tasks. Has "Crews" (agent teams) and "Flows" (event-driven pipelines).
**Overlap:**
- ✅ Role-based agents (can define a "Product Owner" agent)
- ✅ Tool system (can add GitHub, Sentry, Discord tools)
- ✅ Event-driven with CrewAI Flows
- ✅ Enterprise control plane for monitoring
- ❌ No built-in scheduler (you'd add your own)
- ❌ No built-in integrations (you'd build adapters)
- ❌ More of a framework than a product — significant work to build what you want
**Verdict:** Strong candidate as the framework to build ON. You'd define a PO agent role, give it GitHub/Sentry/Discord tools, and use Flows for the event-driven behavior. But you still build everything yourself.

### 5. Microsoft AutoGen (autogen)
**Type:** OSS (MIT), Python
**What it does:** Multi-agent framework with human-in-the-loop. Agents can hand off to each other. Supports MCP servers for tool integration.
**Overlap:**
- ✅ Multi-agent orchestration
- ✅ Human-in-the-loop (good for PM approval)
- ✅ MCP support for integrations
- ✅ GUI (AutoGen Studio)
- ❌ No built-in scheduler
- ❌ No built-in GitHub/Sentry/Discord adapters
- ❌ Microsoft ecosystem focus
**Verdict:** Good framework option. Similar to CrewAI. The MCP support is useful for future integrations.

### 6. OpenAI Agents SDK (openai-agents-python)
**Type:** OSS, Python
**What it does:** Production evolution of OpenAI Swarm. Lightweight multi-agent orchestration with handoffs and function calling.
**Overlap:**
- ✅ Lightweight and production-ready
- ✅ Handoff patterns (triage → PO → dev)
- ✅ Function calling for tool integration
- ❌ No scheduler
- ❌ No integrations
- ❌ OpenAI-only models
**Verdict:** Good if you're committed to OpenAI. Lightweight but bare-bones.

### 7. Dify (dify.ai)
**Type:** OSS (Apache 2.0)
**What it does:** Visual AI workflow builder with agent capabilities. 50+ built-in tools, RAG pipeline, model management.
**Overlap:**
- ✅ Visual workflow builder (could build PO logic visually)
- ✅ Agent capabilities with tools
- ✅ Self-hostable
- ✅ 50+ built-in integrations
- ❌ More of a low-code platform than a custom agent
- ❌ Limited custom scheduling
- ❌ Not designed for the PO use case specifically
**Verdict:** Could work as a rapid-prototyping platform. Build the PO workflow visually, then export/customize. But limited for production-grade custom behavior.

### 8. SuperAGI
**Type:** OSS, Python
**What it does:** Autonomous AI agent framework with GUI. Has toolkits marketplace, memory storage, performance telemetry.
**Overlap:**
- ✅ Autonomous agents with toolkits
- ✅ GUI for management
- ✅ Memory and performance tracking
- ❌ No built-in GitHub/Sentry/Discord adapters
- ❌ No scheduler
- ❌ More general-purpose than PO-specific
**Verdict:** Decent framework option but less mature than CrewAI/AutoGen.

---

## Category 3: Workflow Automation (Not AI-native, but relevant)

### 9. n8n (n8n.io)
**Type:** OSS (fair-code), Node.js
**What it does:** Visual workflow automation with 400+ integrations. Now has AI/LangChain capabilities.
**Overlap:**
- ✅ GitHub integration (built-in)
- ✅ Sentry integration (possible)
- ✅ Discord integration (built-in)
- ✅ Scheduling (cron nodes)
- ✅ Self-hostable
- ✅ AI capabilities (LangChain nodes)
- ❌ Not an AI agent — it's a workflow automator
- ❌ LLM triage/prioritization requires custom setup
- ❌ No "PO brain" — just connects services
**Verdict:** Could be the glue. Use n8n for the integration layer and scheduling, but you'd need to add an LLM-based triage brain on top. Interesting hybrid approach.

### 10. GitHub Actions + Custom Workflows
**Type:** Built into GitHub
**What it does:** CI/CD and automation within GitHub.
**Overlap:**
- ✅ GitHub-native
- ✅ Can trigger on issues, comments, PRs
- ✅ Cron scheduling
- ❌ No Sentry integration (would need webhooks)
- ❌ No Discord integration (would need API calls)
- ❌ No LLM reasoning — just scripts
- ❌ You explicitly don't want this ("not solely in GitHub CI")
**Verdict:** Use as PART of the solution (e.g., webhook receiver) but not the whole thing.

---

## Category 4: Code Review / Dev Tools (Partial Overlap)

### 11. Qodo PR Agent (qodo-ai/pr-agent)
**Type:** OSS (Apache 2.0), Python
**What it does:** AI-powered PR review. Describes PRs, reviews code, suggests improvements.
**Overlap:**
- ✅ GitHub integration
- ✅ Auto-label and categorize
- ❌ PR review focused, not PO/issue management
- ❌ No Sentry/Discord
- ❌ No scheduling
**Verdict:** Useful complementary tool but not a PO agent. Could be installed alongside your PO agent.

### 12. Sweep AI (sweep.dev)
**Type:** SaaS + OSS
**What it does:** Turns GitHub issues into PRs. AI coding agent.
**Overlap:**
- ✅ GitHub issues → code changes
- ❌ Dev-focused, not PO-focused
- ❌ No Sentry/Discord
**Verdict:** Complementary, not a replacement.

---

## Category 5: Product Management Tools (Traditional, Adding AI)

### 13. Productboard
**Type:** SaaS (paid)
**What it does:** Product management platform with feature prioritization, customer feedback, and roadmaps.
**Overlap:**
- ✅ Backlog management and prioritization
- ✅ Stakeholder feedback collection
- ❌ Not an AI agent — it's a tool
- ❌ No GitHub auto-triage
- ❌ No Sentry integration
- ❌ No scheduled proactive behavior
**Verdict:** Traditional PM tool. Not what you're looking for.

---

## Comparison Matrix

| Tool | PO Logic | GitHub | Sentry | Discord | Scheduler | Self-Host | OSS | Agent Framework |
|------|----------|--------|--------|---------|-----------|-----------|-----|-----------------|
| **Linear** | ✅ Good | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| **DevRev** | ✅ Good | ❌ own | 🔶 | ❌ | 🔶 | ❌ | ❌ | ✅ Agent Studio |
| **CrewAI** | 🔶 Build | 🔶 Tools | 🔶 Tools | 🔶 Tools | 🔶 Build | ✅ | ✅ | ✅ Core |
| **AutoGen** | 🔶 Build | 🔶 MCP | 🔶 MCP | 🔶 MCP | 🔶 Build | ✅ | ✅ | ✅ Core |
| **OpenAI Agents SDK** | 🔶 Build | 🔶 Tools | 🔶 Tools | 🔶 Tools | 🔶 Build | ✅ | ✅ | ✅ Core |
| **Dify** | 🔶 Visual | 🔶 | 🔶 | 🔶 | 🔶 | ✅ | ✅ | ✅ Workflow |
| **n8n** | ❌ No AI | ✅ | 🔶 | ✅ | ✅ | ✅ | 🔶 | ❌ Workflow |
| **SuperAGI** | 🔶 Build | 🔶 Tools | 🔶 Tools | 🔶 Tools | 🔶 Build | ✅ | ✅ | ✅ Core |
| **GitHub Copilot** | ❌ Dev | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| **Qodo PR Agent** | ❌ PR | ✅ | ❌ | ❌ | ❌ | ✅ | ✅ | ❌ |

---

## Recommendation

**No single existing tool fully matches your requirements.** The closest products (Linear, DevRev) are closed SaaS platforms that don't give you control. The agent frameworks (CrewAI, AutoGen) give you the building blocks but you build everything.

**Three viable approaches:**

### Option A: Build on an Agent Framework (Recommended)
Use **CrewAI** or **AutoGen** as the foundation:
- Define a "Product Owner" agent with specific role instructions
- Build GitHub/Sentry/Discord as tools
- Add a scheduler (node-cron or APScheduler)
- You own everything, fully customizable

### Option B: Build on n8n + LLM
Use **n8n** as the integration/scheduling layer:
- n8n handles GitHub, Sentry, Discord connections
- Add an LLM node (OpenAI/Claude) for triage decisions
- Visual workflow builder makes iteration faster
- Less code, but less control over agent behavior

### Option C: Build from Scratch
Use our original architecture:
- Full control over every component
- Most work, but most tailored to your needs
- TypeScript or Python, your choice
- No framework lock-in

**My pick for your use case:** **Option A (CrewAI)** if you want Python and strong agent orchestration, or **Option C (from scratch in TypeScript)** if you want maximum control and your team is TS-heavy. n8n (Option B) is a solid middle ground if you want to move fast.

---

## Tools Worth Exploring Further

1. **CrewAI** — https://github.com/crewAIInc/crewAI — Best agent framework for role-based PO agent
2. **n8n** — https://github.com/n8n-io/n8n — Best integration/scheduling layer
3. **Linear** — https://linear.app — Study their AI agent UX and feature design (inspiration)
4. **Dify** — https://github.com/langgenius/dify — Good for rapid prototyping the workflow
5. **OpenAI Agents SDK** — https://github.com/openai/openai-agents-python — If committed to OpenAI ecosystem
