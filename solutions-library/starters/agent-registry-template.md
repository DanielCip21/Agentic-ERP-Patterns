# Starter — Agent Registry Template

Every agent in production belongs in a register with an owner, a purpose, its
data access, and its approval gates. An agent that is not in the register does
not run. Copy this template into your estate's documentation store (SharePoint
or Dataverse) and keep it current — the register is a living record, reviewed
on the same cadence as the estate itself.

## The register

| Field | What to record |
|---|---|
| **Agent name** | The name the business knows it by |
| **Registry ID** | `AGT-###` — stable for the agent's life |
| **Purpose** | One sentence: the job it exists to remove or accelerate |
| **Owner** | A named person — accountable for its behavior, not just its uptime |
| **Platform** | Microsoft Foundry / Copilot Studio / other |
| **Front door** | Where people meet it (Teams, VS Code, IVR, embedded) |
| **Data access** | Each source it reads, and whether read-only or read/write per source |
| **Tools / connections** | MCP servers, connectors, APIs it can call |
| **Approval gates** | The actions it may only *prepare*, and who approves them (see the [human-approval matrix](../governance/human-approval-matrix.md)) |
| **Identity** | Its managed/service identity; least-privilege scope |
| **Grounding sources** | The approved content it answers from — an explicit list |
| **Evaluation** | The eval set, the last measured accuracy, the date last evaluated |
| **Lifecycle state** | Pilot → Approved → In review → Retired (with dates) |
| **Review cadence** | When its behavior, grounding, and access are next reviewed |
| **Incident route** | Who is paged when it misbehaves, and how it is switched off |

## Example row (illustrative)

| Field | Example |
|---|---|
| Agent name | Failure Analyst |
| Registry ID | AGT-004 |
| Purpose | Pre-sorts the morning failure queue: probable root cause and a drafted fix or escalation for each failed run |
| Owner | Integration lead (named) |
| Platform | Microsoft Foundry |
| Front door | Daily digest in Teams; detail in the operations workspace |
| Data access | Run history (read-only), runbooks (read-only) |
| Tools / connections | Log Analytics via MCP |
| Approval gates | Drafts only — every fix and escalation is executed by a person |
| Identity | Managed identity, read-only on the estate's Log Analytics workspace |
| Grounding sources | Runbook store v-current; known-failure library |
| Evaluation | 120-case triage set; 91% first-cause accuracy; last evaluated at pilot exit |
| Lifecycle state | Approved — pilot exited, quarterly review |
| Review cadence | Quarterly, or after any estate restructure |
| Incident route | Integration lead; disable via Foundry project access revocation |

## Rules of the register

1. **No register entry, no production access.** Pilots are registered too, marked Pilot.
2. **Access changes are register changes.** If an agent gains a data source or a
   tool, the register is updated in the same change — not at the next review.
3. **Retirement is a state, not a disappearance.** Retired agents keep their row,
   with access revoked and the retirement date recorded.
4. **The register is the audit answer.** When someone asks "what agents do we
   run, and what can they touch?" — this document is the whole answer.
