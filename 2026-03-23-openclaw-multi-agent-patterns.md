# Building an Autonomous Execution Engine: Multi-Agent Patterns with OpenClaw

*Published: March 23, 2026*

---

Last month, I shipped a full-stack freelance marketplace — tech stack recommendation, database schema, payment architecture — in a single weekend. I didn't do it alone. I had a team of AI agents running in parallel, each handling a different slice of the work, coordinated by a project manager agent that tracked every task, every decision, and every blocker in a shared state file.

That experience changed how I think about building software. Not because AI wrote the code — it didn't, not entirely — but because I stopped being a solo contributor and became an orchestra conductor. The work still got done. It just got done faster, and I got to focus on the decisions that actually needed a human.

This is what multi-agent orchestration looks like in practice. And after six months of building with OpenClaw, I want to share the patterns that actually work — not the theory, not the demos, but the gritty details of running multiple AI agents on real projects.

---

## What Is OpenClaw?

[OpenClaw](https://github.com/openclaw/openclaw) is an open-source agentic AI assistant framework built by [Peter Steinberger](https://x.com/steipete) (who recently joined OpenAI to work on agents). It provides the infrastructure layer for running autonomous AI subagents that can read files, execute shell commands, spawn child agents, and coordinate their work through a shared state system.

Think of it as an operating system for AI agents. Instead of one LLM doing everything in a single conversation, OpenClaw lets you spin up multiple specialized agents that work in parallel, communicate through a structured event log, and defer to a project manager agent for coordination.

The key insight: **single-agent systems bottleneck on context window limits and sequential execution**. A multi-agent system distributes cognitive load across specialized agents, each carrying only the context it needs. One agent handles research. Another writes code. A third deploys and tests. They never get in each other's way.

This isn't science fiction. This is the architecture powering my daily workflow.

---

## Why Multi-Agent Systems Matter for Automation

The AI productivity space is crowded. Zapier connects 8,000+ apps. Make offers visual workflow automation. n8n provides open-source workflow engine with AI agent nodes. Microsoft Copilot Studio and Salesforce Agentforce embed agents deep into enterprise ecosystems. Tools like Lindy AI and Moveworks bring proactive personal assistants to knowledge workers.

These are all real products solving real problems. But most of them are **deterministic automation dressed up as AI**. They trigger on events, run predefined logic, connect A to B. Powerful, but brittle.

What the AI agent category adds — and what multi-agent orchestration unlocks — is **adaptive, reasoning-driven automation**:

- **Parallelism = speed.** Independent tasks run simultaneously. Research, writing, coding, and outreach happen at the same time instead of sequentially.
- **Specialization.** A research agent doesn't carry deployment pipeline context. A coding agent doesn't need to know your content calendar. Each agent is scoped to its domain.
- **Resilience.** If one agent crashes, the others keep working. Tasks are independent by design.
- **Context liberation.** Instead of stuffing everything into one conversation's context window, each agent operates with focused, relevant context.
- **Human oversight preserved.** The coordination layer stays human-controlled. Agents execute; a PM agent (or the human directly) decides priorities.

The gap between "AI chatbot" and "autonomous execution engine" is exactly this: moving from "AI answers questions" to "AI completes projects." That's what multi-agent orchestration enables.

---

## The Three-Layer Architecture

OpenClaw's architecture is built around three distinct layers, each with a clear responsibility. Understanding these layers is the difference between a toy demo and a production system.

### Layer 1: The Conversational Layer

This is what the human sees and talks to. Natural language goes in; status updates, summaries, and completed work come out. In my setup, this is a Telegram session — I send a message, the main agent parses it, delegates work, and reports back.

The conversational layer never executes tasks directly. It only coordinates. This is the **CEO rule**: the main session is a coordinator, not a worker. All execution happens in subagents.

### Layer 2: The Event / State Layer

Everything significant that happens gets logged to a shared event store. In my case, this is a SQLite database (`events/events.db`) with append-only event records:

- **progress** — task started, completed, or updated
- **blocker** — something is blocking work
- **decision** — a significant choice was made and why
- **pivot** — direction changed
- **git_push** — code was pushed to a repository

The event layer is the memory of the system. Any agent — including the main session — can query it to understand what happened, what's blocked, and why a particular decision was made. It's also the audit trail. When something goes wrong, I can trace back through events to find the exact point of failure.

Alongside the event DB, each project has a `STATE.yaml` file. This is the PM coordination file — task list, current status, blockers, next actions. It's the single source of truth for project state, owned exclusively by the PM agent.

### Layer 3: The Execution Layer

This is where work actually happens. Subagents are spawned per project or per task, running in parallel, coordinated through the state layer. A coding agent writes code. A research agent scrapes competitor data. A deployment agent ships to Vercel. Results are written back to the event layer.

The critical rule: **subagents read STATE.yaml, they never write it directly**. Only the PM agent writes state. Subagents append to the task log and emit events. This prevents race conditions where two agents try to update the same file simultaneously.

```
┌─────────────────────────────────────────────────────┐
│               CONVERSATIONAL LAYER                  │
│         (What Ethan sees and talks to)               │
│  Natural language updates → event log                │
│  Queries → summaries, status, decision history       │
└──────────────────────┬──────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────┐
│              EVENT / STATE LAYER                     │
│  events/events.db (SQLite) — rich context log        │
│  projects/{name}/STATE.yaml — PM coordination        │
└──────────────────────┬──────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────┐
│              EXECUTION LAYER                         │
│  Subagents spawned per project/task                  │
│  Parallel work via STATE.yaml coordination          │
│  Results written back to event layer                 │
└─────────────────────────────────────────────────────┘
```

---

## Real-World Use Case: HK Freelance Match

The best way to understand these patterns is through a real project. I'm building **HK Freelance Match** — a freelance marketplace specifically for Hong Kong, with escrow payments via Stripe Connect, bilingual Cantonese/English support, and real-time messaging.

### The Old Way (Sequential)

Before multi-agent orchestration, building this would have meant:
1. Spending a week researching competitors and payment providers
2. Another week on tech stack decisions
3. Writing architecture docs in isolation
4. Then finally, starting to code

Each step waited for the previous one. Context got lost between sessions. Decisions made in week one were forgotten by week three.

### The New Way (Parallel)

With the PM delegation pattern, here's how it actually worked:

**Day 1:** I gave the main session a single instruction — "Research and spec out the architecture for HK Freelance Match." The main session:
1. Spawned a PM subagent (`pm-hk-freelance-match`) with full project scope
2. The PM read the project brief, created `STATE.yaml` with task breakdown
3. Spawned parallel execution subagents: research agents gathered Stripe Connect docs and competitor marketplace fees, a writing agent drafted the architecture doc, another agent profiled 10 competitor SaaS products
4. All subagents wrote back to the event log and tasks-log
5. PM synthesized results into a comprehensive architecture recommendation

**The result:** In one session, I got a full tech stack recommendation (Next.js 14 + Supabase + Stripe Connect + Vercel), a 13-week build timeline with milestone mapping, i18n strategy for Cantonese/English, and an escrow payment flow design. All logged, all queryable.

### The Key Pattern: Append-Only Logs

The secret to making this work without race conditions is the **Two-File Rule**:

- **`AUTONOMOUS.md`** — token-light goals and backlog. Only the main session touches this.
- **`memory/tasks-log.md`** — append-only completed tasks. Subagents only ever add new lines at the bottom.

I learned this the hard way. Before the Two-File Rule, I'd occasionally get silent overwrites where two agents edited the same file and one change disappeared. Append-only logs have zero merge conflicts. An agent either appends successfully or it doesn't — no silent data loss.

---

## Core Patterns That Actually Work

After six months, these are the patterns I return to every time:

### The PM Delegation Pattern (CEO Rule)

The main session coordinates. Subagents execute. This isn't just a suggestion — it's structural. If the main session tries to do work directly, it becomes a bottleneck. The moment Ethan assigns a project, the main session spawns a PM subagent and steps back.

**The delegation chain:**
```
User → Main Session → PM Agent → Worker Subagents
```

PM agents own `STATE.yaml`. They spawn workers, track progress, emit events. Workers report back through events and task-log appends. The main session only intervenes for decisions or blockers that need human input.

### Event-Driven Coordination

Agents don't poll each other. They don't block waiting for status updates. They communicate through the event log. When a worker finishes a task, it emits a `progress` event. The PM agent picks this up on its next query cycle and updates `STATE.yaml`.

This means the system is **asynchronous by default**. Any agent can die and be restarted without losing work. Any agent can query the full history. The event log is the source of truth for what happened, and `STATE.yaml` is the source of truth for current state.

### Human-in-the-Loop by Design

The biggest fear with autonomous agents is losing control. With this architecture, it's structurally prevented:

- **Big decisions** always route through the main session (via PM escalation)
- **External actions** (emails, payments, social posts) require explicit human confirmation
- **Event log is sacred** — nothing is deleted, everything is traceable
- **PM agents never go fully autonomous** without human sign-off on direction

This isn't paranoia. It's the difference between "AI that works for you" and "AI that works around you."

---

## Lessons Learned

### What I'd Do Differently

**Start with one agent, not five.** The temptation is to spawn a team of specialists immediately. Don't. Start with 1 PM + 1 worker. Understand the coordination overhead before scaling. I over-invested early in parallel subagents and spent time debugging coordination issues that wouldn't have existed with sequential execution.

**Event log everything, even the boring stuff.** I initially skipped logging for "minor" tasks. Then I needed to reconstruct why a particular stack decision was made three weeks ago. Now I log progress events for everything, even if it feels obvious. The audit trail is only useful if it's complete.

**Define blocker escalation explicitly.** Early on, agents would get stuck in loops — retrying the same failing action indefinitely. Now blockers automatically escalate to the main session after two retries. Explicit escalation thresholds prevent both over-escalation and under-escalation.

### What Surprised Me

**The PM agent pays for itself immediately.** A good PM agent — one that reads `STATE.yaml`, spawns workers intelligently, aggregates results, and maintains the task list — costs almost nothing to run. But it eliminates the biggest bottleneck: me switching between contexts.

**Append-only logs prevent the most painful class of bugs.** Race conditions in multi-agent systems are nastier than in concurrent code, because the agents are opaque. The Two-File Rule eliminates an entire category of heisenbugs.

**Human oversight scales better than expected.** I was worried that human-in-the-loop would become a bottleneck. In practice, with well-structured PM agents, I spend ~15 minutes per day on coordination, and the rest is actual decision-making — the part that's uniquely human.

---

## How to Get Started

If you want to build this yourself, here's the minimal viable setup:

1. **Install OpenClaw** and configure your first project directory with `STATE.yaml`
2. **Set up the event layer** — even a simple SQLite DB or JSON file works to start
3. **Spawn your first PM agent** with one task, not ten
4. **Log every action** — events are cheap to write and invaluable to query
5. **Keep the main session as coordinator** — never let it do execution work

The gap between "AI assistant" and "autonomous execution engine" is mostly structural. It's about how agents communicate, how state is managed, and how humans stay in the loop. The rest is just execution.

---

## What's Next

I'm writing more about this in public as I build. Follow along as I ship HK Freelance Match, explore agent patterns, and figure out what autonomous AI systems actually look like in production — not in demos.

If you're building with AI agents or thinking about it, I'd love to hear what's working for you.

---

*Ethan builds with AI agents in Hong Kong. This post is part of a series on autonomous execution and multi-agent orchestration.*
