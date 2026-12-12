# Pattern 01 — Foundry Agent Mesh for ERP Estates

**Capability:** Microsoft Foundry agent orchestration
**Domains:** All — Finance & Operations, Supply Chain, Customer Service, Sales & Commerce
**Pairs with:** [Pattern 03 — Reliable ERP Integration](03-reliable-erp-integration-logic-apps.md) ·
[Pattern 04 — Estate Triage](04-estate-triage-keep-refactor-rebuild-retire.md) ·
[Agent Registry Template](../starters/agent-registry-template.md)

---

## Business problem

An ERP integration estate — several dozen workflows, connectors, and batch jobs —
generates a steady tax of manual effort that has nothing to do with business value:
classifying what exists, checking new work against build standards, decoding the ERP's
validation errors, sorting failed runs every morning, inspecting dead-lettered
messages, and packaging releases. Each task is small; together they consume the
senior people the estate can least spare, and they recur forever.

## When to use it

- An integration or ERP estate is large enough that triage and review are a visible
  line in the team's week.
- A rebuild or modernization program is starting, and discovery itself would take
  weeks of manual inventory work.
- Leadership wants AI value that is measurable in hours returned, not demonstrations.

**When not to use it:** a handful of workflows with one maintainer. The mesh earns
its keep at estate scale; below that, the patterns inside it (especially Pattern 03)
are enough on their own.

## Architecture

The mesh is a set of small, single-purpose agents built in **Microsoft Foundry**,
each grounded on one estate asset (the inventory, the build standards, run history,
the runbooks), each connected through **MCP servers** so the whole mesh is driven
from one workbench. **Copilot is the front door** — GitHub Copilot at the keyboard
for builders, a Copilot Studio operations agent (Pattern 02) for the business.
Foundry is the back door: the engine room where agents are evaluated, traced, and
governed.

One rule governs every agent in the mesh, without exception:

> **Agents prepare, people approve.** No agent promotes to production, posts
> financial data, or replays a message on its own authority.

```mermaid
flowchart TB
    subgraph FRONT["FRONT DOOR — Copilot"]
        BC["Bench Copilot<br/>builders, at the keyboard"]
        OA["Operations Agent<br/>business, in Teams"]
    end
    subgraph FOUNDRY["BACK DOOR — Microsoft Foundry"]
        EA["Estate Analyst"]
        DR["Design Reviewer"]
        IA["ERP Integration Agent"]
        MW["Messaging Watch Agent"]
        FA["Failure Analyst"]
        RA["Release Agent"]
    end
    subgraph ESTATE["THE ESTATE"]
        INV[("Inventory &<br/>build standards")]
        RUN[("Run history &<br/>runbooks")]
        PIPE["Pipelines &<br/>source control"]
        SB["Service Bus"]
        ERP["Dynamics 365 ERP"]
    end
    HUMAN{{"HUMAN APPROVAL GATE"}}
    BC --> FOUNDRY
    OA --> FA
    EA --- INV
    DR --- INV
    IA --- ERP
    MW --- SB
    FA --- RUN
    RA --- PIPE
    FOUNDRY --> HUMAN
    HUMAN -->|approved changes only| ESTATE
    classDef door fill:#101C32,color:#FFFFFF,stroke:#3478F6
    classDef engine fill:#18304E,color:#FFFFFF,stroke:#18B6A4
    classDef store fill:#F3F5F8,color:#101C32,stroke:#C0C6CE
    class FRONT,FOUNDRY door
    class EA,DR,IA,MW,FA,RA engine
    class INV,RUN,PIPE,SB,ERP store
```

### The agent catalog

| Agent | Its job | Inputs it reads | Approval gate |
|---|---|---|---|
| Bench Copilot | Drafts workflow definitions, expressions, infrastructure, and test payloads at the keyboard; queries cloud resources through MCP | Source repo, cloud resource state via MCP | Builder reviews every draft before commit |
| Estate Analyst | Classifies the estate: parent/child shape, connectors, retry posture, dead-letter path, financial risk | Workflow inventory, run history | Analyst output is advisory; triage decisions stay human (Pattern 04) |
| Design Reviewer | Checks every drafted workflow against the build standards; returns pass or a specific fix list | Draft workflows, build standards | Human reviewer makes the final call on exceptions |
| ERP Integration Agent | Proposes entity/field mappings, checks financial-dimension sequencing, validates batches, translates ERP validation errors into plain language | ERP data-entity documentation, mapping tables, batch results | No payload is sent and nothing posts without human approval |
| Messaging Watch Agent | Inspects and classifies dead-lettered messages; prepares the corrected replay package | Service Bus diagnostics, dead-letter queues | A person reviews and sends every replay; the agent never replays |
| Failure Analyst | Daily triage: pattern-matches failures to known cases, names the probable root cause, drafts the fix or escalation | Run history, runbooks | Fixes and escalations are drafted, never executed, by the agent |
| Release Agent | Packages each release: promotion checklist, gate evidence, release notes from actual commits, rollback plan | Source control, pipeline runs | Deployment stays behind the human approval gate in the pipeline |
| Operations Agent | Answers business questions ("where is my transaction?") read-only in Teams, in plain language | Runbooks, tracked-property records | Read-only by design — no state change exists to approve (Pattern 02) |

## Workflow — building the mesh

1. **Inventory first.** Nothing is built until the estate inventory exists: every
   workflow, its owner, its systems, its failure history. The mesh is built *during*
   discovery, in the order the knowledge arrives — it is not a separate project
   after the real work.
2. **Bench first.** The builder-facing agent (drafting workflow definitions,
   expressions, infrastructure, and test payloads at the keyboard, querying cloud
   resources through MCP instead of portal-hopping) is live in the first days,
   because it accelerates everything after it.
3. **Analyst next.** The Estate Analyst classifies the inventory; its output feeds
   the triage decisions in Pattern 04.
4. **Reviewer before volume.** Once build standards are written down, the Design
   Reviewer gates every draft against them, so rebuilt work arrives pre-checked.
5. **Domain agents as the work reaches them.** The ERP Integration Agent when the
   first integrations are designed; the Messaging Watch and Failure Analyst once
   run history exists to ground them; the Release Agent when the first promotion
   approaches; the Operations Agent last, when there are runbooks worth grounding on.
6. **Evaluate before trusting.** Every agent gets defined evaluations before its
   pilot: accuracy is a number, not an impression. Pilots run against dev/test;
   production connections are enabled only through the client's own approval gates.

## Components

- Microsoft Foundry project for the engagement's agents; model deployments chosen
  per job — classification does not need the largest model.
- MCP servers as the tool plug: cloud resources and diagnostics, source control
  and pipelines, messaging.
- Grounding stores: the estate inventory, Log Analytics run history, runbooks,
  build standards — each agent grounded only on what its job needs.
- Application Insights tracing, so every agent answer can be audited back to its
  inputs.

## Governance & security notes

- Least-privilege identity per agent; read-only wherever reading is enough.
- Secrets in vault storage only — never in workflow definitions, pipeline files,
  or agent configuration.
- Client data stays inside the client's boundary for every agent; nothing is sent
  to outside or personal AI services, under any time pressure, ever.
- Every agent is entered in the [agent registry](../starters/agent-registry-template.md)
  with an owner, a purpose, its data access, and its approval gates — and a
  lifecycle: pilot → approved → periodically reviewed → retired.
- Human gates sit on: production promotion, message replay, and any agent-proposed
  change to a financial flow.

## What it delivers for a client

Discovery measured in days instead of weeks; a morning failure queue that arrives
pre-sorted; ERP errors explained in plain language instead of decoded by hand;
releases packaged with their evidence while approval stays human. The estate's
senior people stop spending their week on sorting and checking, and the mesh is
maintained and extended scenario by scenario from then on — which is why the
operating cost of an estate falls after the first quarter instead of rising.
