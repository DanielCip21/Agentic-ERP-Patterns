# Pattern 02 — Operations Agent: the Business Front Door

**Capability:** Copilot Studio agents
**Domains:** All — any estate with an integration or ERP operations queue
**Pairs with:** [Pattern 01 — Foundry Agent Mesh](01-foundry-agent-mesh.md) ·
[Governance Pack](../governance/README.md)

---

## Business problem

In most ERP estates, the same operational questions arrive as tickets, week after
week: *Where is my transaction? Why did this posting fail? Has the batch run yet?*
Each one is cheap to answer and expensive to route — a business user waits hours
for information that already exists in run records, while an engineer context-switches
to go and read them. The knowledge is in the estate; there is no front door to it.

## When to use it

- A support queue carries a visible share of "where is it / why did it fail" questions
  about integrations, batches, or postings.
- Runbooks and tracked records exist (or are being built) that answers can be
  grounded on.
- The business audience already lives in Microsoft Teams.

**When not to use it:** before there is anything true to ground it on. An operations
agent built ahead of the runbooks will improvise, and an improvising agent in front
of the business destroys trust faster than no agent at all. Build it after the
first rebuilds give it something true to say — in the mesh sequence (Pattern 01)
it is deliberately the last agent to arrive.

## Architecture

- **Front door:** a Copilot Studio agent published to Microsoft Teams, authenticated
  through Entra ID, answering in plain business language.
- **Back door:** Microsoft Foundry holds the heavier machinery when a question needs
  it (failure classification, run-history analysis); the Studio agent stays the
  conversational surface.
- **Grounding:** approved content only — the runbook store and the tracked-property
  records of the estate (run identifiers, statuses, timestamps). Generative answers
  are grounded on that content and nothing else.
- **Read-only by design.** The agent can look and explain. It cannot retry, replay,
  post, or change anything. Escalation to a human is a designed path, not a failure.

```mermaid
flowchart LR
    U["Business user<br/>in Teams"] --> CS["Copilot Studio<br/>Operations Agent"]
    CS --> REC[("Tracked records<br/>status · timestamps")]
    CS --> RB[("Runbook store<br/>approved content only")]
    CS -->|failure needs<br/>classification| FOUNDRY["Microsoft Foundry<br/>failure analysis"]
    FOUNDRY --> CS
    CS -->|answer + record cited| U
    CS -->|out of scope,<br/>sensitive, disputed| H["Human queue<br/>context attached"]
    classDef door fill:#101C32,color:#FFFFFF,stroke:#3478F6
    classDef store fill:#F3F5F8,color:#101C32,stroke:#C0C6CE
    class CS door
    class REC,RB store
```

## Workflow

1. **Question arrives in Teams.** The user asks in their own words; no ticket form,
   no queue, no category dropdown.
2. **Identify the transaction.** The agent resolves the business reference (order,
   invoice, batch, posting) to the estate's tracked records.
3. **Answer from the record.** Status, where it is in the flow, and — for failures —
   the reason translated into plain language with the likely cause (the translation
   discipline in the [error-translator starter](../starters/prompts/fo-validation-error-translator.md)).
4. **Offer the next step, don't take it.** "This failed at the dimension check. The
   integration team can replay it once the cost center is corrected." The agent
   names the action; a person performs it.
5. **Escalate cleanly.** Anything outside the grounded content, anything sensitive,
   and anything the user disputes routes to a human with the conversation and the
   records attached — the human starts with context, not with a blank ticket.

## Components

- Copilot Studio agent: topics for the top business questions, generative answers
  grounded only on approved content sources.
- Entra ID authentication; Teams as the channel.
- Runbook store (SharePoint or Dataverse) maintained as part of the estate's
  documentation discipline — the agent is only ever as good as this store.
- Tracked-property records from the integration estate (Pattern 03 puts them there).
- Escalation path: human queue with conversation context attached.

## Governance & security notes

- Read-only access, scoped to operational records; no financial write path exists
  for this agent at all.
- Grounding sources are an explicit, approved list. Adding a source is a governed
  change, reviewed like code.
- Answers cite the record they came from (run ID, timestamp) so a user can verify
  instead of trust.
- Conversation logs retained per the client's policy; the agent's questions log
  is itself an asset — it shows exactly what the business cannot see today.
- Capacity is licensed per tenant; confirm the client's Copilot Studio capacity
  before promising the agent to the business.

## What it delivers for a client

Routine operational questions stop becoming tickets. Business users get answers
in seconds, in language they use, from records they can check. Engineers get their
interruption budget back. And because every question is logged, the client gains
a precise map of where the estate confuses its own business — which is usually the
best requirements list for the next improvement round.
