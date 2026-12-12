# Pattern 03 — Reliable ERP Integration on Logic Apps Standard

**Capability:** Azure integration — Logic Apps Standard, Service Bus, dead-lettering, idempotency
**Domains:** Finance & Operations, Supply Chain — any estate where integrations move money or inventory
**Starters:** [Parent workflow skeleton](../starters/logic-apps/workflow-parent.skeleton.json) ·
[Child workflow skeleton](../starters/logic-apps/workflow-child.skeleton.json)
**Pairs with:** [Pattern 04 — Estate Triage](04-estate-triage-keep-refactor-rebuild-retire.md)

---

## Business problem

ERP integrations fail in two expensive ways. The loud way — a run errors and someone
notices — is the cheap one. The expensive ways are quiet: a flow that posts the same
financial transaction twice because nothing stopped it, and a flow whose failures
go nowhere visible, so data is not failing, it is *disappearing*. Most estates
contain both, usually in the flows nobody has opened in a year, because the estate
grew flow by flow with no standard shape: loops doing a child workflow's job,
retries absent or reckless, errors swallowed.

## When to use it

- Any integration that posts financial data, moves inventory, or feeds a system of record.
- An estate where "did it run?" and "did it run twice?" cannot be answered from records.
- A rebuild or refactor program that needs one standard shape every flow is built to.

**When not to use it:** throwaway, one-off data movement with no system of record
at the end of it. The pattern's weight is reliability machinery; spend it where
loss or duplication costs money.

## Architecture

One standard shape, everywhere:

- **Parents orchestrate, children work.** A parent workflow owns one business
  outcome and sequences child workflows; each child does one bounded job. A shared
  child is a building block with the blast radius of every parent above it — it is
  stabilized first, always.
- **Service Bus is the backbone** between systems that do not need an immediate
  answer: queues and topics decouple sender from receiver, and the dead-letter
  queue is where failures go to be *seen*, not lost.
- **Idempotency is a ledger, not a hope.** Every money-moving flow carries a unique
  source ID; a processed-ID ledger (a Dataverse table is the natural home) is
  checked before posting and written after. Duplicate detection on the bus is the
  second net, with its window matched to the source system's retry behavior.
- **Failures are data.** Try/catch scopes route every failure to the dead-letter
  path with the payload and the reason attached, tracked properties on every
  financial flow let any transaction's path be reconstructed end to end, and
  alerts fire on dead-letter growth — silence is treated as a defect.

```mermaid
flowchart TB
    SRC["Source system<br/>CRM · files · schedule"] --> PARENT["Parent workflow<br/>owns the business outcome"]
    PARENT --> LEDGER{"Idempotency check<br/>processed-ID ledger"}
    LEDGER -->|already processed| SKIP["Skip safely<br/>log duplicate attempt"]
    LEDGER -->|new| CHILD["Child workflow<br/>one bounded job"]
    CHILD --> BUS["Service Bus queue"]
    BUS --> POST["Posting child<br/>ERP data entity / API"]
    POST -->|success| DONE["Write ledger entry<br/>tracked properties"]
    POST -->|failure| DLQ["Dead-letter queue<br/>payload + reason attached"]
    DLQ --> ALERT["Alert + daily triage<br/>(Pattern 01, Failure Analyst)"]
    ALERT --> HUMAN{{"HUMAN: review & replay"}}
    HUMAN --> BUS
    classDef core fill:#101C32,color:#FFFFFF,stroke:#3478F6
    classDef store fill:#F3F5F8,color:#101C32,stroke:#C0C6CE
    class PARENT,CHILD,POST core
    class LEDGER,DLQ store
```

### The two characters this pattern exists to kill

Every estate review finds them; naming them makes the stakeholder conversation plain:

- **The Duplicate Risk** — posts financial data with no idempotency. The highest-risk
  character in any estate; it is fixed first regardless of queue order.
- **The Silent Failer** — errors with no dead-letter and no alert. It is not failing
  quietly; it is losing data quietly. Instrumentation before anything else.

(The full cast of estate characters, and how each is dispositioned, is in
[Pattern 04](04-estate-triage-keep-refactor-rebuild-retire.md).)

## Workflow — building a flow on the pattern

1. **Name the business outcome** the parent owns, in the business's words.
2. **Decompose** into child workflows of one bounded job each; extract any loop
   that is secretly a child.
3. **Assign the idempotency key** from the source system's unique ID; wire the
   ledger check before any posting step.
4. **Set the retry posture** deliberately: exponential backoff for transient
   faults, no retry for validation failures (they will fail identically forever).
5. **Build the failure path before the success path is trusted:** try/catch scope,
   dead-letter send with payload + reason, tracked properties, alert.
6. **Prove it by hand first.** Every ERP and source-system call is exercised with
   an API test client before the workflow depends on it; the saved calls become
   the regression set.
7. **Parallel-run rebuilds.** A rebuilt flow runs beside the old one in test,
   outputs reconciled, then cut over. Financial flows are never swapped on faith.

## Components

- Logic Apps Standard: one app per business domain, workflows as folders in source
  control; managed identity on every app; diagnostics streaming to Log Analytics
  from day one.
- Service Bus (Premium where duplicate detection and private networking are
  required); dead-letter policy agreed in writing — who reviews, how fast, what
  replay means.
- Dataverse bookkeeping tables: the processed-ID ledger, the runbook store.
- Azure Functions for the transformations and calculations a workflow should not
  carry — called as a step, kept small, tested like code.
- Event Grid where a flow exists only to poll for a change an event could announce;
  each conversion removes a schedule and a failure mode.

## Governance & security notes

- Managed identities and RBAC for messaging access — no shared access keys.
- Secrets in Key Vault only, referenced, never embedded in workflow definitions.
- Tracked properties on financial flows are mandatory, not optional: any
  transaction's path must be reconstructable end to end.
- Dead-letter review is a named duty with a named owner and a response time —
  an unreviewed dead-letter queue is just a slower silent failer.
- Replay is a human action (see the [human-approval matrix](../governance/human-approval-matrix.md)).

## What it delivers for a client

An estate where "did it run, and did it run once?" is answered from records, not
from memory. Duplicates become structurally impossible rather than carefully
avoided. Failures surface the same morning with their payloads attached, ready
for triage. And every new flow is built to one shape, so the estate stops
re-growing the problem.
