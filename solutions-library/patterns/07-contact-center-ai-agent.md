# Pattern 07 — Contact Center AI Agent

**Domain:** Customer Service / Contact Center
**Capabilities:** Copilot Studio agents · Dynamics 365 Contact Center
**Pairs with:** [Pattern 02 — Operations Agent](02-copilot-studio-operations-agent.md) ·
[Governance Pack](../governance/README.md)

---

## Business problem

Contact centers carry a heavy load of contacts that are not really service
problems: order status, appointment and delivery questions, account lookups,
simple changes, "did my payment go through." Each is a full contact for an
agent to handle and a full wait for a customer to endure — while the contacts
that genuinely need a skilled human queue behind them. The center's scarcest
resource, experienced agent time, is spent on its most routine work.

## When to use it

- Contact volume includes a measurable share of routine, answerable-from-records
  contacts across voice and digital channels.
- The service estate runs on (or is moving to) Dynamics 365 Contact Center /
  Customer Service, with case and knowledge content an agent can ground on.
- Leadership will accept the discipline that matters most: the AI agent handles
  what it can prove, and hands off everything else early and gracefully.

**When not to use it:** as a deflection wall. A service agent designed to keep
customers away from humans damages the brand it was bought to protect. This
pattern is designed the other way: solve the simple, escalate the rest with
full context, and measure both halves honestly.

## Architecture

- **Front door:** a Copilot Studio service agent across the center's channels —
  voice (IVR) and digital (chat, messaging) — authenticated where the request
  touches account data.
- **Grounding:** the client's approved knowledge content and the customer's own
  records in Dynamics 365 (orders, cases, entitlements) — retrieved as the
  signed-in customer, under the customer's own permissions.
- **Back door:** Microsoft Foundry for the heavier work behind the conversation —
  case summarization, classification, and agent-assist drafting for the human
  agents — evaluated and traced like every Foundry workload.
- **Human handoff is a designed path:** the human agent receives the customer,
  the verified identity, the conversation summary, and the records already
  checked. The customer never repeats themselves.

```mermaid
flowchart TB
    CUST["Customer<br/>voice · chat · messaging"] --> AGENT["Copilot Studio<br/>service agent"]
    AGENT --> KB[("Approved knowledge<br/>content")]
    AGENT --> REC[("Customer records<br/>D365 — as the customer")]
    AGENT -->|routine, proven| SOLVE["Resolved in-channel<br/>case logged"]
    AGENT -->|complex, sensitive,<br/>or customer asks| HAND["Human handoff<br/>summary + records attached"]
    HAND --> HA["Human agent<br/>Dynamics 365 Contact Center"]
    HA -.->|case summary,<br/>classification drafts| FOUNDRY["Microsoft Foundry<br/>agent assist"]
    classDef door fill:#101C32,color:#FFFFFF,stroke:#3478F6
    classDef store fill:#F3F5F8,color:#101C32,stroke:#C0C6CE
    class AGENT door
    class KB,REC store
```

## Workflow

1. **Greeting and identification.** The agent identifies the customer and, for
   anything account-specific, verifies identity before a single record is read.
2. **Intent and grounding.** The request is matched against approved knowledge
   and the customer's records. The agent answers only what the grounding supports.
3. **Action within limits.** Simple, reversible actions the client has approved
   for automation (status, scheduling within rules, confirmations) are completed
   and confirmed back to the caller before anything is changed — for voice,
   responses are short, spoken plainly, and the customer confirms before any
   appointment or account update is applied.
4. **Case discipline.** Every contact creates or updates a case: what was asked,
   what was answered, what was done. An AI contact is a documented contact.
5. **Handoff without repetition.** On complexity, sensitivity, low confidence,
   or the customer's request, the contact moves to a human with the full context
   package. Handoff rate is reported, not hidden — it is a quality metric.
6. **Learning loop.** Transcripts are analyzed for failure patterns and mapped
   to root causes (knowledge gaps, content quality, integration issues); the
   knowledge content follows the governed lifecycle — validate, publish, test,
   review on a cadence — rather than being edited casually.

## Components

- Copilot Studio service agent, connected to Dynamics 365 Customer Service /
  Contact Center knowledge and case management.
- Dynamics 365 Contact Center for voice and digital channel handling and the
  human agent workspace.
- Microsoft Foundry: case summarization, classification, agent-assist drafts.
- Knowledge lifecycle tooling and analytics: containment and handoff rates,
  per-intent accuracy from sampled human review.

## Governance & security notes

- The agent acts **as the customer** for record access: its reach is the
  customer's own entitlements, enforced by the platform, not by prompt wording.
- Human review gates apply to outbound content classes the client designates
  (anything contractual, financial, or complaint-related is drafted for a human,
  never sent by the agent).
- Sensitivity labels and DLP policies govern what content the agent can surface;
  audit logging and telemetry are on from the first pilot contact.
- Quality is monitored the way the AB-100 method requires: sampled human review,
  scenario evaluations, low-confidence review queues, and business-rule
  validation — with degradation metrics (latency, error rate, dependency
  failures) watched alongside answer quality.

## What it delivers for a client

Routine contacts resolved in-channel, at the hour the customer actually has
the question; human agents spending their shifts on the contacts that need
judgment and empathy; and a service operation that can prove — from its own
transcripts and case records — what the agent handles well, what it hands off,
and where the knowledge needs work.
