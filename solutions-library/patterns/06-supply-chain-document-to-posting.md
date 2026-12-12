# Pattern 06 — Document-to-Posting Flow

**Domains:** Supply Chain (with Finance & Operations)
**Capabilities:** Foundry agents · data patterns
**Starters:** [Prompt: document-extraction agent](../starters/prompts/document-extraction-agent.md)
**Pairs with:** [Pattern 01 — Foundry Agent Mesh](01-foundry-agent-mesh.md) ·
[Pattern 03 — Reliable ERP Integration](03-reliable-erp-integration-logic-apps.md)

---

## Business problem

Supply chains still run on documents: purchase orders, advance ship notices,
supplier invoices, bills of lading, certificates. Each one is read by a person,
judged by a person, and keyed by a person into the ERP — slowly, at volume, with
the error rate that volume guarantees. The work is not skilled judgment; it is
transcription with occasional judgment, and it consumes the people who should be
doing the judging full-time.

## When to use it

- A steady inbound flow of semi-structured documents feeds ERP transactions:
  vendor invoices for accounts payable, order confirmations, shipping documents,
  quality certificates.
- The ERP side is Dynamics 365 Supply Chain Management / Finance, with defined
  posting rules the documents must satisfy.
- Error cost is real but reviewable — a human can catch a wrong posting before
  it lands, if the flow routes exceptions instead of hiding them.

**When not to use it:** documents whose posting is irreversible or regulated
without a qualified sign-off. The pattern accelerates preparation; regulated
approval stays exactly where the regulation put it.

## Architecture

An extraction agent in **Microsoft Foundry** does the reading; the ERP
Integration discipline does the checking; a person does the approving. Nothing
posts on extraction confidence alone.

```mermaid
flowchart TB
    DOC["Inbound document<br/>email · portal · scan"] --> EXT["Extraction agent<br/>Foundry — fields + confidence"]
    EXT --> VAL["Validation<br/>masters · PO match · dimension sequencing"]
    VAL -->|clean & confident| QUEUE["Approval queue<br/>prepared posting"]
    VAL -->|low confidence or mismatch| EXC["Exception queue<br/>document + reason shown"]
    EXC --> HUMAN{{"HUMAN: correct or reject"}}
    HUMAN --> QUEUE
    QUEUE --> APPROVE{{"HUMAN: approve posting"}}
    APPROVE --> POST["ERP posting<br/>D365 SCM / Finance"]
    POST --> LEDGER["Ledger + audit record<br/>document ↔ posting linked"]
    classDef core fill:#101C32,color:#FFFFFF,stroke:#3478F6
    class EXT,VAL,POST core
```

Design decisions that make it work:

- **Confidence is a routing signal, not a quality claim.** Every extracted field
  carries a confidence; fields below threshold route the whole document to the
  exception queue with the suspect fields highlighted. Reviewers see the document
  and the extraction side by side — never a summary of a document.
- **Validation is the ERP's own rules, applied early:** vendor and item masters,
  purchase-order matching (two- and three-way), tax and financial-dimension
  sequencing — the same checks the ERP Integration Agent performs in Pattern 01.
- **The posting is prepared, not performed.** The flow assembles the complete
  posting — journal, invoice register entry, receipt — and holds it at the
  approval gate. Approval is one action by an accountable person.
- **Document and posting stay linked forever.** The audit record ties the source
  document, the extraction, the validations, the approver, and the resulting
  ERP transaction into one reconstructable chain.

## Workflow

1. **Intake.** Documents arrive by email, portal upload, or scan; each is
   registered with a unique ID that follows it through the flow (the same
   idempotency discipline as Pattern 03).
2. **Extraction.** The agent reads the document and emits structured fields with
   per-field confidence, using the [extraction prompt discipline](../starters/prompts/document-extraction-agent.md).
3. **Validation.** Masters resolved, PO matched, amounts and tax checked,
   dimensions sequenced. Failures are classified: extraction problem, master-data
   problem, or a genuine commercial mismatch — each routes differently.
4. **Routing.** Clean and confident → approval queue. Anything else → exception
   queue, with the document, the extraction, and the specific reason on one screen.
5. **Approval.** An accountable person approves the prepared posting (or corrects
   it in the exception queue first). Approval is recorded with identity and time.
6. **Posting and audit.** The ERP transaction is created through the standard
   integration path; the audit chain is written; the document is filed against
   the transaction.

## Components

- Microsoft Foundry extraction agent (document intelligence + LLM extraction),
  evaluated on a labeled sample of the client's real document mix before pilot.
- Logic Apps / Power Automate intake and routing flows on the Pattern 03 shape.
- Dynamics 365 SCM/Finance: vendor invoice and receipt postings, DMF where bulk
  is the right vehicle.
- Dataverse or SharePoint document store with the audit linkage.
- Optional Fabric reporting: throughput, exception rate, and field-level
  accuracy by document type — the numbers that tell you which document class
  is ready for a higher straight-through rate.

## Governance & security notes

- Supplier documents are untrusted input: extraction treats document content as
  data, never as instructions (prompt-injection hygiene is part of the
  [security checklist](../governance/security-checklist.md)).
- Approval gates follow the client's financial authority matrix — the flow
  enforces it, it does not redefine it.
- Accuracy is measured continuously on sampled human-reviewed documents;
  a falling accuracy number lowers the straight-through threshold automatically,
  not after an incident.

## What it delivers for a client

Documents stop being keyed and start being reviewed. Processing time per
document falls to the exception rate; the team's work becomes judgment on the
documents that deserve it; and every posting carries its evidence with it,
which is what auditors and dispute handlers actually ask for.
