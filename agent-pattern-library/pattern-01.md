# Pattern 01 — Checkpointed Graph Workflow

**Status: PARTIAL** (see the package README for the status key).
**Studied from:** LangGraph's graph-based workflow model, in which a run moves through named steps and its working state is persisted at each one.

## The pattern

Long agent work is shaped as a graph of named steps — decide, retrieve, draft, check, post — rather than as one continuous generation. After every step, the run's full working state is written to a durable checkpoint: what has been established, what evidence it rests on, what remains open, and which step comes next. Three consequences follow. A failed run resumes from its last sound checkpoint instead of restarting or, worse, continuing on a corrupted half-state. Any step can be re-entered deliberately, with the checkpoint as the agreed starting point. And the checkpoint trail is itself an audit record: the state of the work at every moment can be reconstructed after the fact, not just its final output.

The discipline is in the checkpoint content. A checkpoint that stores only the last message is a transcript, not a state. A Dynavyx checkpoint carries the unit of work, the records read, the decisions taken and their grounds, the approvals in force, and the next lawful step.

## Dynavyx tenant-native implementation

Inside the client's tenant the graph is carried by the established kit workflow shape: a parent Logic Apps workflow sequences the steps and a child workflow runs one step at a time. The checkpoint is the step record the kit pattern already writes — plan record, build record, check record — persisted per step in a governed store inside the tenant (Dataverse or an equivalent tenant-resident store named at scope lock), keyed by the run's idempotency key. Resume is a workflow property, not a hope: a run that fails mid-graph is re-driven from its last completed step record, and steps already recorded complete are not re-executed. Foundry agent threads carry conversational state within a step; the governed step records, not the thread, are the checkpoint of record, because the thread belongs to the model session and the records belong to the client.

No external graph runtime is involved at any point. The graph is a design discipline over tenant-resident workflows and records, which is precisely why it survives handover intact.

## Where it plugs in

- **Concept 01 — Agentic Loops:** the loop's observe and reflect phases are what a checkpoint records; this pattern gives the loop a durable state to loop over.
- **Concept 09 — Agent Harness:** checkpointing is the harness's State component made explicit for multi-step work — explicit state, idempotent writes, read-back verification.
- **Developer line:** the natural home for the pattern as a build standard; long-running Developer and ERP integration kits are its first consumers.
- **AGC package:** AGC-02 Shared Task State Manager holds the cross-agent form of the same discipline — one recorded owner per task, state accepted only from records.

## Honest status

PARTIAL. The embodied half is real: parent/child workflows, per-unit idempotency keys, and per-step records exist across the pilot build kits, and several kits already verify-and-resume rather than restart. What is genuinely new in this sheet is checkpointing named as a uniform standard — the required checkpoint content, the resume-from-last-sound-step rule, and the checkpoint trail's standing as an audit record. No kit yet claims full graph-state checkpointing, and none should until a kit revision implements the checkpoint content list above and its Prove Pack set tests a mid-graph failure and resume.
