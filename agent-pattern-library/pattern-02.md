# Pattern 02 — Role-Based Crew

**Status: PARTIAL** (see the package README for the status key).
**Studied from:** CrewAI's model of an agent team in which every member holds an explicit role and the work passes between roles in sequence.

## The pattern

A unit of complex work is divided among agents by **role**, the way a competent human team divides it: one role gathers and establishes facts, a second role drafts or builds from those facts, a third role checks the result against the standard and the source records. Each role has its own grounding, its own tool set, and its own permission profile; no role inherits another's access by standing next to it in the sequence. The hand between roles is a written artefact — the researcher hands over findings with their evidence, the builder hands over a draft with its build record, the reviewer returns a verdict with a fix list or an approval — never an unrecorded conversation.

The pattern's value is separation of duties. The agent that produces work never grades it; the agent that grades it cannot alter it silently; and the factual basis is established by a role that does not benefit from the conclusion. That is the same reason financial controls separate preparation from approval, applied to agent teams.

## Dynavyx tenant-native implementation

Inside the client's tenant a crew is a set of Foundry agents — or a Copilot Studio agent with child agents where the front door is conversational — each grounded only on what its role needs, each registered separately in the client's Agent 365 registry with its own identity, owner, and lifecycle. Role tool sets are MCP-defined and least-privilege per role: the gathering role reads, the building role drafts into staging, the reviewing role reads and records verdicts. The sequence between roles runs over the kit workflow pattern (Pattern 01's parent/child shape), and every role hand-off is a record in the governed store, so the crew's division of labour is auditable after the fact. A crew is assembled from the client's own registry; nothing about it phones out to an external team runtime.

## Where it plugs in

- **Agentic-ERP-Patterns, Pattern 01 — Foundry Agent Mesh:** the mesh is this pattern already embodied in the ERP estate context — Estate Analyst (gathers and classifies), drafting agents (build), Design Reviewer (checks against build standards), with human approval over all of it.
- **Concept 03 — Multi-Agent Systems:** a crew is the smallest useful multi-agent system; this sheet is the role discipline Concept 03's decomposition assumes.
- **Concept 09 — Agent Harness:** each role is a full harness in its own right — own tools, own evals, own identity — not a persona prompt on a shared agent.
- **PRD-07 — Multi-Agent Orchestration Implementation Package:** crews are the unit PRD-07 composes into larger systems; this sheet is the composition rule for the unit.

## Honest status

PARTIAL, and the embodied half is substantial: the Foundry Agent Mesh pattern in Agentic-ERP-Patterns already specifies role-separated agents with per-role grounding, tools, and approval gates, and the pilot kits separate preparation from approval throughout. What is new here is the generalisation — the crew named as a cross-domain pattern with the three-role minimum (gather, build, check) and the written-artefact hand-off rule, stated once for every line rather than re-derived per engagement. No new machinery is required; kit revisions cite this sheet when they crew a workflow.
