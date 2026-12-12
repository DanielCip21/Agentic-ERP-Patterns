# Dynavyx Solutions Library — Agentic AI Patterns for Microsoft ERP Estates

Reusable solution patterns, starter artifacts, and assessment instruments for bringing
agentic AI into Microsoft Dynamics 365, Power Platform, and Azure estates — designed,
built, and governed the way enterprise delivery actually requires.

Maintained by **Dynavyx Technologies** as the working library behind its consulting
practice. Everything here is original, generalized material: no client names, no
client-derived content, no credentials. Patterns describe *how to build*, drawn from
repeatable architecture practice — they are not case studies of any specific engagement.

---

## The model every pattern follows

Two doors, one rule.

- **Front door — Copilot.** People meet the system through conversation: Microsoft 365
  Copilot and Copilot Studio agents in Teams for the business, GitHub Copilot at the
  keyboard for the builders.
- **Back door — Microsoft Foundry.** Behind the conversation sits the engine room:
  agents are built, evaluated, traced, and governed in Foundry. The business never
  sees it; the delivery team lives in it.
- **Between the doors — MCP and APIs.** MCP servers are the common tool plug that lets
  Copilot and agents reach Azure, source control, and messaging as tools instead of
  portals. REST/OData and managed connectors do the system-to-system talking. Azure
  Service Bus runs underneath as the asynchronous backbone.
- **The rule — agents prepare, people approve.** No agent promotes to production,
  posts financial data, or replays a message on its own authority. Every state-changing
  action passes a human approval gate that lives in the pipeline and the runbook,
  not in anyone's memory.

---

## Patterns — index by business domain

| Domain | Pattern |
|---|---|
| Finance & Operations | [Quote-to-Billing Integration](patterns/05-quote-to-billing-integration.md) · [Document-to-Posting Flow](patterns/06-supply-chain-document-to-posting.md) |
| Supply Chain | [Document-to-Posting Flow](patterns/06-supply-chain-document-to-posting.md) · [Reliable ERP Integration](patterns/03-reliable-erp-integration-logic-apps.md) |
| Customer Service / Contact Center | [Contact Center AI Agent](patterns/07-contact-center-ai-agent.md) |
| Sales & Commerce | [Quote-to-Billing Integration](patterns/05-quote-to-billing-integration.md) |
| Real Estate (vertical) | [Field Inspection & Sealed Evidence](patterns/08-real-estate-inspection-evidence.md) |
| All domains | [Foundry Agent Mesh](patterns/01-foundry-agent-mesh.md) · [Operations Agent](patterns/02-copilot-studio-operations-agent.md) · [Estate Triage](patterns/04-estate-triage-keep-refactor-rebuild-retire.md) |

## Patterns — index by capability

| Capability | Pattern |
|---|---|
| Foundry agent orchestration | [01 — Foundry Agent Mesh for ERP Estates](patterns/01-foundry-agent-mesh.md) |
| Copilot Studio agents | [02 — Operations Agent: the Business Front Door](patterns/02-copilot-studio-operations-agent.md) · [07 — Contact Center AI Agent](patterns/07-contact-center-ai-agent.md) |
| Azure integration (Logic Apps / Service Bus) | [03 — Reliable ERP Integration on Logic Apps Standard](patterns/03-reliable-erp-integration-logic-apps.md) |
| Data patterns (Dataverse / Dual-Write / Fabric) | [05 — Quote-to-Billing Integration](patterns/05-quote-to-billing-integration.md) · [06 — Document-to-Posting Flow](patterns/06-supply-chain-document-to-posting.md) |
| Governance, security & method | [04 — Estate Triage: Keep / Refactor / Rebuild / Retire](patterns/04-estate-triage-keep-refactor-rebuild-retire.md) · [Governance Pack](governance/README.md) |

---

## Starter artifacts — lift these directly

| Artifact | What it is |
|---|---|
| [Logic Apps parent workflow skeleton](starters/logic-apps/workflow-parent.skeleton.json) | Logic Apps Standard parent (orchestrator) definition: trigger, idempotency check, child call, retry posture, dead-letter path. Generic placeholders only. |
| [Logic Apps child workflow skeleton](starters/logic-apps/workflow-child.skeleton.json) | The matching worker child: one bounded job, try/catch scope, tracked properties, structured result. |
| [Prompt: F&O validation-error translator](starters/prompts/fo-validation-error-translator.md) | Turns cryptic Dynamics 365 F&O validation errors into plain language with the likely cause. |
| [Prompt: document-extraction agent](starters/prompts/document-extraction-agent.md) | Extracts structured fields from inbound business documents with confidence flags and a human-review route. |
| [Agent registry template](starters/agent-registry-template.md) | The register every agent estate should keep: owner, purpose, data access, approval gates, lifecycle state. |
| [ROI / business-case worksheet](starters/roi-business-case-worksheet.md) | The AB-100 planning method as a fill-in worksheet: benefit = successful runs × time saved × labor rate, weighed against total cost of ownership. |
| [Living estate map template](starters/living-estate-map-template.md) | The one-page visual of the whole estate — systems, parents, shared children, queues, agents, owners — with the discipline for regenerating it from the inventory at every milestone. |

## Assessment & governance instruments

| Instrument | What it is |
|---|---|
| [ERP AI-Readiness Assessment](assessments/erp-ai-readiness-assessment.md) | A structured questionnaire for scoping where an ERP estate is ready for agents — and where it is not yet. |
| [Governance Pack](governance/README.md) | Agent governance policy template, human-approval matrix, and security checklist — the controls that make agent delivery auditable. |

---

## How a pattern document is structured

Every pattern is self-contained and follows the same shape: the business problem,
when to use it (and when not to), the architecture, the workflow step by step, the
components, governance and security notes, and what it delivers for a client.
A practitioner should be able to lift a pattern into a design workshop without
needing the rest of the library open.

## Companion code in this repository

The patterns here are the Microsoft-ecosystem delivery library. The repository also
carries working reference code — a Python agent package with a human-in-the-loop
approval pattern and a Dynamics 365 agentic RAG sub-project with its own MCP server —
useful when a design conversation turns into a proof of concept.

## Extending the library

New patterns are added one at a time, complete rather than stubbed, following the
structure above. If a pattern cannot yet be written completely, it stays out until
it can.

---

© Dynavyx Technologies LLC. Patterns are provided for use in client delivery;
attribution appreciated. Client names and engagement details are never included —
all Dynavyx client work is under NDA and is described, when it is described at all,
by industry and region only.
