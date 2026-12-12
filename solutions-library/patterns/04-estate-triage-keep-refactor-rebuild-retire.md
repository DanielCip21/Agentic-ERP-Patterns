# Pattern 04 — Estate Triage: Keep / Refactor / Rebuild / Retire

**Capability:** Assessment method — governance of an existing integration estate
**Domains:** All
**Pairs with:** [Pattern 01 — Foundry Agent Mesh](01-foundry-agent-mesh.md) ·
[Pattern 03 — Reliable ERP Integration](03-reliable-erp-integration-logic-apps.md) ·
[ERP AI-Readiness Assessment](../assessments/erp-ai-readiness-assessment.md)

---

## Business problem

Every mature ERP estate contains workflows nobody would build today and nobody
dares to touch: the estate grew by accretion, the people who built parts of it
have moved on, and any modernization conversation stalls on the same question —
*what do we actually have, and what is each piece worth doing something about?*
Rebuilding everything is waste; keeping everything is risk. What is missing is
an evidence-based disposition for every flow.

## When to use it

- Before any rebuild, migration, or agent program touches an existing estate.
- When an estate's failure modes are discovered by the business instead of by
  the team running it.
- When a new owner (internal or a delivery partner) inherits an estate and needs
  a defensible map before committing to a plan.

**When not to use it:** a greenfield estate. There is nothing to triage yet —
build on Pattern 03 instead.

## Architecture of the method

The method is a pipeline: **inventory → dossier → scoring → dependency mapping →
disposition**. An Estate Analyst agent (Pattern 01) can prepare the dossiers at
speed, but the disposition is a human judgment, made per workflow, from evidence.

```mermaid
flowchart LR
    INV["Inventory<br/>every workflow, owner,<br/>systems, credentials"] --> DOS["Dossier<br/>per workflow"]
    DOS --> SCORE["Scoring<br/>1–5, six factors"]
    SCORE --> DEP["Dependency map<br/>call graph · connectors<br/>queues · identities"]
    DEP --> DISP{{"DISPOSITION"}}
    DISP --> K["KEEP<br/>document & monitor"]
    DISP --> RF["REFACTOR<br/>same behavior,<br/>standard shape"]
    DISP --> RB["REBUILD<br/>new pattern,<br/>parallel-run, reconcile"]
    DISP --> RT["RETIRE<br/>confirm, disable,<br/>archive, then delete"]
    classDef core fill:#101C32,color:#FFFFFF,stroke:#3478F6
    class INV,DOS,SCORE,DEP core
```

### The dossier — one per workflow

Name and business owner · parent or child, and its position in the call graph ·
trigger type · connectors and systems touched · whether financial data moves
through it · run volume and failure rate from history · retry posture ·
dead-letter path, present or absent · idempotency, present or absent ·
last change, and by whom.

### Scoring — 1 to 5, six factors

Business criticality · financial risk · failure rate · structural complexity
(nesting depth, loop count, expression sprawl) · duplication against other
flows · standards compliance. The scores do not make the decision; they sort
the estate so judgment is spent where the risk is.

### Dependency mapping — before any disposition is executed

The parent-to-child call graph, because a shared child has the blast radius of
every parent above it · connector dependencies — which source objects and which
ERP entities each flow touches · messaging dependencies — which queues and
topics feed and receive · credential dependencies — which identities,
certificates, and secrets each flow runs on. **Sequencing rule: shared children
are classified and stabilized first, parents after; no parent is rebuilt before
its children are known.**

## The dispositions

| Disposition | Evidence | Action |
|---|---|---|
| **Keep** | Healthy runs, standards met, retry and dead-letter in place, idempotency where money moves | Document, monitor, leave alone. Most estates have fewer of these than they hope. |
| **Refactor** | Sound business logic in poor structure: loops doing a child's job, no error handling, hard-coded values | Extract children, parameterize, add retry, dead-letter, tracking. Same behavior, standard shape. |
| **Rebuild** | Wrong pattern for the job: polling where events exist, record-by-record where bulk exists, no idempotency on a financial posting, failures silent | Rebuild on the standard pattern in test, parallel-run against the old flow, reconcile outputs, then cut over. |
| **Retire** | Zero runs in 90 days, superseded by another flow, or the business process it served no longer exists | Confirm with the owner, disable for one cycle, archive the definition in source control, then delete. Never delete first. |

## The characters of the estate

Every estate's flows reduce to a handful of recurring characters. Naming them
makes the analysis fast and the stakeholder conversation plain:

- **The Orchestrator** — a parent that sequences children and owns the business
  outcome. Keep and standardize; it is the unit the business recognizes.
- **The Worker** — a child doing one bounded job. The building block everything
  else is made of.
- **The Batch Mule** — scheduled bulk movement. Judge it on volume discipline:
  bulk-API territory, not record loops.
- **The Listener** — event-driven; wakes on a message or an event. The healthiest
  character; where polling flows want to end up.
- **The Nested Monster** — loops inside loops inside conditions. Always a refactor
  or rebuild; it is where run time and failure hide.
- **The Ghost** — no recent runs, no known owner. Retire candidate; also a
  security question, because something still holds its credentials.
- **The Duplicate Risk** — posts financial data with no idempotency. Fixed first,
  regardless of queue order.
- **The Silent Failer** — errors with no dead-letter and no alert. It is losing
  data quietly. Instrumentation before anything else.

## Governance & security notes

- The Ghost hunt is a security exercise as much as a cleanup: every retired flow's
  identities and secrets are revoked at retirement, not left standing.
- No flow is deleted on the strength of run history alone; the business owner
  confirms retirement in writing.
- Dossiers and the estate map are living documents, regenerated at each milestone —
  use the [living estate map template](../starters/living-estate-map-template.md).

## What it delivers for a client

A defensible, priced plan instead of an opinion: every flow accounted for, every
disposition tied to evidence, the dangerous characters fixed first, and the
rebuild queue sequenced so shared components are stabilized before the flows
that depend on them. It is also the natural front end of an agent program —
the triage dossiers are exactly what the Foundry mesh (Pattern 01) grounds on.
