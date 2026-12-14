# Cross-Framework Agent Pattern Library — Dynavyx Development Standards

Five agent design patterns, studied from the wider agent-framework field and rewritten as Dynavyx pattern standards in Dynavyx's own terms. Each sheet states the pattern, how the same pattern is carried inside a client's Microsoft 365 tenant, where it plugs into existing Dynavyx assets, and an honest status.

**The binding judgment — read it before citing any sheet in this library:**

Dynavyx does **not** adopt external agent runtimes for client deployments. Client delivery is Microsoft 365 tenant-native — Copilot Studio and Azure AI Foundry packages living inside the client's own tenant, governed in Microsoft Agent 365, with no external runtime and nothing fetched from outside at run time — per the Hybrid Master Instruction and the M365-Native Deployment Principle. The frameworks these patterns were studied from (LangGraph, CrewAI, the OpenAI Agents SDK, the Claude Agent SDK, Google ADK) are **not** Dynavyx delivery vehicles: no Dynavyx agent is built on them, deployed on them, or dependent on them, and no client material may claim otherwise.

What Dynavyx takes from the field is the **patterns** — the reusable shapes of agent work. A pattern is portable in a way a runtime is not: each shape below is re-expressed in tenant-resident constructs the client owns outright after handover. Where a pattern is already embodied in existing Dynavyx standards, the sheet says so and points at the artifact; where the sheet is the first written form, it says that instead.

**Status key — same key as the 2027 Architecture Concepts package:**
- **EXISTING** — the pattern is embodied in the framework today, at design level, in the named artifacts.
- **PARTIAL** — real parts are embodied; the sheet names what is genuinely new.
- **NEW STANDARD** — the sheet itself is the first written form of the pattern as a Dynavyx standard.

Nothing in this library claims a deployed implementation: everything is Designed or Built at package level, nothing is Deployed or Independently Validated, and no client deployment exists.

| # | Pattern | Studied from | Status |
|---|---|---|---|
| 01 | [Checkpointed Graph Workflow](pattern-01.md) | LangGraph | PARTIAL |
| 02 | [Role-Based Crew](pattern-02.md) | CrewAI | PARTIAL |
| 03 | [Triage-to-Specialist Handoff](pattern-03.md) | OpenAI Agents SDK | PARTIAL |
| 04 | [Gather–Act–Verify Loop](pattern-04.md) | Claude Agent SDK | EXISTING |
| 05 | [Multi-Agent Team Composition](pattern-05.md) | Google ADK | PARTIAL |

[INTEGRATION-BACKLOG.md](INTEGRATION-BACKLOG.md) orders these patterns for later product and development integration, with the trigger that moves each one from backlog to build.
