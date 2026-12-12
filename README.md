# Agentic-ERP-Patterns

**Enterprise agentic AI architecture patterns for Microsoft Dynamics 365, Power Platform, Azure AI, Copilot Studio, Dataverse, and ERP automation.**

Maintained by **Dynavyx Technologies LLC** — an enterprise Microsoft consulting practice led by a Microsoft Certified Agentic AI Business Solutions Architect Expert (AB-100). Everything here is original, generalized material: no client names, no client-derived content, no credentials. Patterns describe *how to build*, drawn from repeatable architecture practice — they are not case studies of any specific engagement.

The rule that runs through every pattern: **agents prepare, people approve.** No agent promotes to production, posts financial data, or replays a message on its own authority. Every state-changing action passes a human approval gate.

---

## Dynavyx Solutions Library

The delivery library behind Dynavyx Technologies' consulting practice — reusable solution patterns, starter artifacts, and assessment instruments for agentic AI in Microsoft Dynamics 365 / Power Platform / Azure estates:

**[→ Browse the Solutions Library](solutions-library/README.md)**

**Eight named patterns**, each with its own diagram:

| Pattern | What it covers |
|---|---|
| Foundry Agent Mesh | Multi-agent orchestration in Microsoft Foundry, with visual catalog and approval gates |
| Operations Agent | The Copilot Studio front door for ERP operations in Teams |
| Reliable ERP Integration | Logic Apps Standard parent/child workflows with retry, dead-letter, and idempotency |
| Estate Triage | Keep / Refactor / Rebuild / Retire analysis for an existing integration estate |
| Quote-to-Billing | Salesforce quote to Dynamics 365 Finance billing, end to end |
| Document-to-Posting | Documents to governed ERP postings |
| Contact Center AI Agent | AI-assisted contact center work on Dynamics 365 |
| Field Inspection & Sealed Evidence | Field inspection with integrity-sealed evidence records |

**Starter artifacts** — Logic Apps workflow skeletons (parent + child, with retry/dead-letter/idempotency), agent prompt templates, an agent registry template, an ROI worksheet, and a living estate map template.

**Instruments** — a 24-question ERP AI-Readiness Assessment and a public Agent Governance Pack.

### The model every pattern follows

Two doors, one rule.

- **Front door — Copilot.** People meet the system through conversation: Microsoft 365 Copilot and Copilot Studio agents in Teams for the business, GitHub Copilot at the keyboard for the builders.
- **Back door — Microsoft Foundry.** Agents are built, evaluated, traced, and governed in Foundry. The business never sees it; the delivery team lives in it.
- **Between the doors — MCP and APIs.** MCP servers are the common tool plug; REST/OData and managed connectors do the system-to-system talking; Azure Service Bus runs underneath as the asynchronous backbone.

---

## Built on the Microsoft agent stack

The patterns and designs in this repository target the current Microsoft agent platform:

- **Microsoft Foundry** — the agent platform: build, evaluation, and tracing
- **Microsoft Agent Framework** — multi-agent orchestration
- **Microsoft 365 Agents SDK & Copilot Studio** — the Teams and Microsoft 365 front door
- **Agent 365** — agent identity, registry, and governance lifecycle
- **Work IQ** — Microsoft's work-context intelligence layer (people, meetings, messages, documents, and Business Applications context) that Dynavyx agent designs draw context from

These are the design targets of the published patterns. Dynavyx Technologies is registered in the Microsoft AI Partner Program.

---

## Reference implementation

Alongside the pattern library, this repository carries a Python reference implementation of an ERP+CRM agent platform (`src/`, `tests/`): a master orchestrator routing natural-language tasks to specialized ERP and CRM agents, with human-in-the-loop approval patterns and connectors for Dynamics 365 / Dataverse and workflow automation.

```
┌─────────────────────────────────────────────────────────────────┐
│                    Master ERP+CRM Orchestrator                  │
├──────────────────────┬──────────────────────────────────────────┤
│     ERP Agents       │           CRM Agents                     │
│  Order · Inventory   │  Leads · Contacts · Accounts             │
│  Finance · Compliance│  Opportunities · Pipeline                │
│  Fraud · Vendor Risk │                                          │
├──────────────────────┴──────────────────────────────────────────┤
│                  Infrastructure Connectors                      │
│  Workflow automation · Health monitoring · D365 / Dataverse     │
└─────────────────────────────────────────────────────────────────┘
```

**Agent set** — order processing, inventory, finance (cash-flow forecasting), compliance, fraud detection, vendor risk, and a CRM agent covering leads, contacts, accounts, opportunities, and pipeline.

**Orchestration patterns** — master ERP+CRM orchestration, multi-agent execution, human-in-the-loop approval gates for high-value actions, asynchronous parallel execution, and Microsoft Teams adaptive-card approvals.

### Quick start

```bash
# 1. Install
pip install -e ".[dev]"

# 2. Configure your environment
cp .env.example .env
# edit .env with your own keys

# 3. Run tests
pytest
```

### Usage

```python
from agentic_erp.patterns.master_orchestrator import MasterERPCRMOrchestrator

orch = MasterERPCRMOrchestrator()

# Natural-language task routing — automatically hits the right agents
results = orch.run("Check all at-risk accounts and flag any unassigned leads.")
print(results["crm_agent"])

results = orch.run("Process all pending orders and replenish low stock.")
print(results["order_agent"])
print(results["inventory_agent"])

# Full daily reconciliation — ERP + CRM + infra health in one call
daily = orch.run_daily_reconciliation()
```

### Connecting to real systems

The Dynamics 365 / Dataverse connector (`src/` connectors) is written against the Dataverse Web API — replace the stubs with live calls under your own tenant credentials:

```python
import requests, os

def get_order(order_id: str) -> dict:
    url = f"{os.environ['D365_URL']}/api/data/v9.2/salesorders({order_id})"
    r = requests.get(url, headers={"Authorization": f"Bearer {get_token()}"})
    return r.json()
```

### Self-hosted deployment

Deployment assets live under `deploy/`: a Docker Compose stack (ERP+CRM API, n8n workflow automation, Uptime Kuma monitoring), a Coolify project definition for GUI-managed deployment, Proxmox VE provisioning notes, importable n8n workflows, Uptime Kuma monitor definitions, and zero-trust tunnel configuration for secure public access without opening firewall ports.

| Workflow key | Webhook path | Description |
|---|---|---|
| `erp_order_pipeline` | `/webhook/erp/order-pipeline` | Order-to-cash: validate → check stock → process → update CRM |
| `crm_lead_nurturing` | `/webhook/crm/lead-nurturing` | Score lead → qualify → assign or nurture |
| `inventory_alert` | `/webhook/erp/inventory-alert` | Low-stock alert → create purchase order |
| `customer_health_check` | `/webhook/crm/health-check` | Account health scan → flag at-risk |
| `invoice_approval` | `/webhook/erp/invoice-approval` | Invoice → human approval gate → post |

### Requirements

- Python 3.11+
- `anthropic >= 0.40.0`
- `pydantic >= 2.0.0`
- `python-dotenv >= 1.0.0`
- Docker + Docker Compose (for deployment)

---

## Copyright

© 2026 Dynavyx Technologies LLC. All rights reserved.

The Solutions Library — patterns, documents, diagrams, and starter artifacts — is proprietary Dynavyx Technologies material, published here for review and evaluation. Code in this repository is provided under the terms of the [LICENSE](LICENSE) file.
