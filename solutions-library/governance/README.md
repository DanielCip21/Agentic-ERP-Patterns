# Agent Governance Pack

The controls that make agent delivery auditable. Three instruments, designed to
be adopted as an organization's own policy set — each is a template: keep the
structure, replace the bracketed specifics with your organization's names,
roles, and thresholds.

| Instrument | What it settles |
|---|---|
| [Agent Governance Policy Template](agent-governance-policy-template.md) | Who may approve agents, what agents may never do, how data may be used, and what happens when something goes wrong |
| [Human-Approval Matrix](human-approval-matrix.md) | Action by action: what an agent may do alone, what it may prepare for approval, and what it may never touch |
| [Security Checklist](security-checklist.md) | The technical baseline every agent and integration must pass before production |

**The principle the pack encodes:** agents prepare, people approve. Governance
is not a review meeting held after the build; it is the set of gates built into
the pipelines, the runbooks, and the register, so that the safe path is the
only path an agent can take.

Adopt the pack in this order: policy first (it names the owners), the approval
matrix second (it names the gates), the checklist last (it verifies the gates
exist). Then register every agent against all three using the
[agent registry template](../starters/agent-registry-template.md).
