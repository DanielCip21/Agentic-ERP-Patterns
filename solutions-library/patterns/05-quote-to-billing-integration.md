# Pattern 05 — Quote-to-Billing Integration

**Domains:** Sales & Commerce + Finance & Operations
**Capabilities:** Azure integration · data patterns (Dual-Write, DMF, Fabric)
**Pairs with:** [Pattern 03 — Reliable ERP Integration](03-reliable-erp-integration-logic-apps.md) ·
[Prompt: F&O validation-error translator](../starters/prompts/fo-validation-error-translator.md)

---

## Business problem

A subscription or project deal is sold in the CRM — products, quantities, term,
billing frequency, discounts, start date — and that signed quote is the birth
certificate of everything Finance must then do: create the billing schedule,
generate the invoices, defer and recognize the revenue. When the handoff between
the sale and the bill is manual or fragile, the symptoms are always the same:
invoices that do not match what was sold, billing that starts late or twice,
revenue recognized on the wrong schedule, and a finance team reconciling by
spreadsheet what two systems should have agreed on by construction.

## When to use it

- A business sells subscriptions, recurring services, or fixed-price projects and
  bills from Dynamics 365 Finance (subscription billing and project accounting).
- The CRM (Dynamics 365 Sales or Salesforce, including CPQ quoting) and Finance
  are both in place, but the connection between them is manual, batch-file based,
  or a tangle of point-to-point flows.
- A go-live or a finance transformation has put a date on fixing it.

**When not to use it:** one-off product sales with immediate invoicing. The pattern
exists for recurring and project revenue, where a contract lives and bills over time.

## Architecture

The integration is a small estate of its own, built on Pattern 03's reliable shape:
a parent flow owns each business event (quote won, contract amended, renewal due),
child flows do the bounded jobs, Service Bus decouples the systems, and the
processed-ID ledger makes every handoff exactly-once in effect.

```mermaid
flowchart TB
    QUOTE["Signed quote / contract<br/>CRM + CPQ"] --> PARENT["Parent flow<br/>contract event"]
    PARENT --> SEQ["Dimension & sequencing check<br/>ERP Integration Agent assists"]
    SEQ --> SCHED["Billing schedule<br/>created in D365 Finance"]
    SCHED --> INV["Invoice generation<br/>batch, on cadence"]
    INV --> REV["Deferral & revenue<br/>recognition schedules"]
    QUOTE -.->|CE ↔ F&O alignment| DW["Dual-Write<br/>accounts, contacts, products"]
    SCHED --> REC["Reconciliation<br/>sold vs. billed report"]
    REV --> REC
    REC --> FIN["Finance review<br/>exceptions only"]
    classDef core fill:#101C32,color:#FFFFFF,stroke:#3478F6
    class PARENT,SEQ,SCHED core
```

Key design decisions:

- **The quote is the contract's source of truth.** Billing schedules are derived
  from the signed quote's lines — products, quantities, term, frequency, price,
  discounts — never re-keyed, never reinterpreted downstream.
- **Financial dimensions are sequenced before anything is sent.** The order and
  completeness of dimension values decides whether Finance accepts a posting;
  the check happens in the integration, assisted by the ERP Integration Agent
  (Pattern 01), not discovered from a failed batch at month-end.
- **Billing and revenue are separate schedules.** Invoicing cadence, deferral,
  and revenue recognition (including multiple-element allocation for bundled
  contracts) are modeled as the distinct schedules they are in subscription
  billing — a bundled price is allocated across its elements by standalone
  selling price, not recognized as one lump.
- **Dual-Write keeps the shared nouns aligned** — accounts, contacts, products —
  between Customer Engagement and Finance; transactional handoffs ride the
  integration flows, not Dual-Write.
- **Reconciliation is a report, not a project.** Sold-versus-billed, generated
  from the same records, reviewed by exception.

## Workflow

1. **Quote won** in the CRM/CPQ. The signed quote's data is captured as the
   integration payload — the full commercial truth of the deal.
2. **Validation and sequencing.** Customer and product resolved against Finance
   masters; financial dimensions assembled and sequenced; the payload proven
   against Finance's rules before anything is created.
3. **Billing schedule created** in subscription billing: cadence, pricing,
   escalations, renewal terms, milestone billing where the contract calls for it.
4. **Project contracts** (for services work) are created with their funding
   sources, limits, and billing rules, so project accounting and subscription
   billing tell one story.
5. **Invoices generate on cadence** by batch; failures land in the dead-letter
   path with payload and reason (Pattern 03), triaged the same morning.
6. **Deferrals and recognition run their schedules** independently of invoicing.
7. **Amendments and renewals re-enter at step 1** as new contract events — the
   same path, never a side channel.
8. **Reconciliation by exception:** finance reviews the sold-versus-billed
   report; the integration's tracked properties reconstruct any disputed line.

## Components

- CRM/CPQ source (Dynamics 365 Sales or Salesforce CPQ) with the quote as the
  integration trigger.
- Logic Apps Standard parent/child flows on the Pattern 03 shape; Service Bus
  backbone; processed-ID ledger in Dataverse.
- Dynamics 365 Finance: subscription billing (billing schedules, deferral
  templates, multiple-element allocation), project management and accounting
  (project contracts, billing rules), DMF for bulk/master loads.
- Dual-Write for shared master data between CE and F&O.
- Optional: Microsoft Fabric as the reporting layer for sold-versus-billed and
  revenue analytics — gold-layer tables only for BI (Pattern 06 uses the same
  layering discipline).

## Governance & security notes

- No agent or flow posts a financial document unapproved during the proving
  period; cutover to straight-through processing is a named, dated decision
  per flow, taken by Finance, after parallel-run reconciliation is clean.
- Tracked properties on every financial flow; any invoice traceable to the
  quote line that created it.
- Access to billing schedules and pricing follows Finance's own role model —
  the integration runs under managed identities scoped to the entities it touches.

## What it delivers for a client

A deal signed in the CRM becomes a correct bill in Finance — once, on time,
every time — and the revenue follows the schedule the contract actually specifies.
Month-end stops being a reconciliation project. Finance gains an exception
report instead of a suspicion, and sales gains the confidence that what they
sell is what the customer will be billed.
