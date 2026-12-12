# Starter — Living Estate Map Template

**The one page stakeholders actually read.** A single-page visual of the whole
estate — systems, integrations, queues, agents, and owners — regenerated from
the inventory at every milestone. A map that is drawn once and never updated
is worse than no map: it teaches people a confident wrong picture. This one is
a template with a regeneration discipline attached.

## How to use it

1. Copy the Mermaid block below into your estate's documentation.
2. Replace the example nodes with your estate's real systems, parents, shared
   children, queues, and agents. Keep it to **one page**: if it does not fit,
   the answer is a second map per domain — never smaller fonts.
3. Color by disposition (from [Pattern 04](../patterns/04-estate-triage-keep-refactor-rebuild-retire.md)):
   keep = steady, refactor = blue, rebuild = amber, retire = grey.
4. Regenerate at every milestone from the inventory — never edit the picture
   by hand to match a hope.
5. Date it, every time. An undated map is an unaccountable map.

## The template

```mermaid
flowchart LR
    subgraph SRC["SOURCE SYSTEMS"]
        CRM["CRM / CPQ"]
        FILES["Files & email intake"]
    end
    subgraph CORE["INTEGRATION CORE"]
        P1["Parent: Contract events"]
        P2["Parent: Document intake"]
        C1["Child: Dimension check"]
        C2["Child: Posting"]
        Q1[("Queue: intake")]
        Q2[("Queue: dead-letter")]
        LEDGER[("Processed-ID ledger")]
    end
    subgraph TARGET["SYSTEMS OF RECORD"]
        FO["Dynamics 365 F&O"]
        DV["Dataverse"]
    end
    subgraph AGENTS["AGENT MESH"]
        A1["Estate Analyst"]
        A2["Failure Analyst"]
        A3["Operations Agent"]
    end
    CRM --> P1
    FILES --> P2
    P1 --> Q1 --> C1 --> C2 --> FO
    P2 --> C2
    C2 --- LEDGER
    C1 -.->|failures| Q2
    C2 -.->|failures| Q2
    FO --- DV
    A1 -.->|classifies| CORE
    A2 -.->|triages| Q2
    A3 -.->|answers from records| DV
    OWN["Owners: one name<br/>per parent & queue"] -.-> CORE
    classDef core fill:#101C32,color:#FFFFFF,stroke:#3478F6
    classDef store fill:#F3F5F8,color:#101C32,stroke:#C0C6CE
    class P1,P2,C1,C2 core
    class Q1,Q2,LEDGER store
```

## What every map must show (checklist)

- [ ] Every parent workflow, named by the business outcome it owns
- [ ] Shared child workflows on a visible center rail — their blast radius is
      the point of the picture
- [ ] Every queue and topic, with its dead-letter destination
- [ ] The idempotency ledger and any other integration-owned data stores
- [ ] Systems of record and the direction of every flow between them
- [ ] The agents, drawn against what they read — not floating in a corner
- [ ] One named owner per parent and per queue
- [ ] Disposition colors current as of the map's date
- [ ] The date, and the milestone it was regenerated for

## Regeneration moments

Estate discovery complete · triage dispositions decided · first rebuild cut
over · each agent's pilot exit · quarterly in steady state. If a stakeholder
meeting needs the map and none of those has happened recently, regenerate it
anyway — the inventory, not memory, is the source.
