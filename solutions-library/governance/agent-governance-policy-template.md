# Agent Governance Policy — Template

*Template. Adopt as your organization's policy by replacing bracketed items
and having [the accountable executive] approve it. Review at least annually,
and after any agent incident.*

## 1. Purpose and scope

This policy governs every AI agent and AI-assisted automation that operates on
[organization] systems or data, on any platform (Microsoft Foundry, Copilot
Studio, Power Platform, or vendor equivalents). If it acts on our data or in
our name, it is in scope.

## 2. Ownership

- **[AI Governance Owner]** — a named role — is accountable for this policy,
  the agent register, and every exception to either.
- Every agent has a named **business owner** (accountable for its behavior and
  its value) and a named **technical owner** (accountable for its build and
  operation). An agent without both does not run.

## 3. The register

Every agent is entered in the agent register before it touches production data,
with its purpose, owners, data access, tools, approval gates, identity,
evaluation results, and lifecycle state. Unregistered agents are unauthorized
software.

## 4. The standing rule

**Agents prepare; people approve.** No agent may, on its own authority:
post or alter a financial record · send an external communication in the
organization's name · change a price, a contract, or a customer commitment ·
promote anything to production · replay or resubmit a failed transaction ·
grant or change anyone's access, including its own.

The full action-by-action gates are in the
[human-approval matrix](human-approval-matrix.md).

## 5. Data boundaries

- Agents operate inside [organization]'s tenant and boundary. Customer data,
  financial data, credentials, and private documents are never sent to external,
  personal, or free-tier AI services — under any deadline pressure, without
  exception.
- Each AI provider connection is inventoried: what data classes it may receive,
  its retention terms, and its owner. New providers, new data-sharing
  destinations, or new production credentials require approval from
  [the accountable executive] before connection.
- An agent's data access is the least privilege its job requires, enforced by
  platform permissions — never by prompt wording alone.

## 6. Identity and secrets

- Agents and integrations run under managed or service identities, one per
  agent, never shared human accounts.
- Secrets live only in the approved vault, referenced — never in prompts,
  workflow definitions, code, documents, or chat.
- If a secret is exposed: **revoke first**, then replace it at the provider,
  update the vault, validate the dependent systems, review the access logs,
  and document the incident. Deleting a key from a file is not remediation.

## 7. Evaluation and monitoring

- No agent enters production without an evaluation on real cases, with a
  recorded accuracy and a named threshold it must hold.
- Production agents are monitored for quality (sampled human review, scenario
  evaluations, low-confidence queues) and for health (latency, error rate,
  dependency failures). A sustained fall in measured quality reduces the
  agent's autonomy automatically until reviewed.
- Grounding content follows a governed lifecycle: validated, published,
  tested after change, reviewed on a cadence.

## 8. Human oversight and escalation

- Every agent has a designed human path: who it escalates to, with what
  context, and how a person takes over. Escalation is a feature, not a failure.
- Any person may halt any agent. Halting is never a disciplinary event.

## 9. Incident response and the kill switch

- Agent incidents (wrong output at scale, unauthorized access, data exposure)
  follow the incident process, with the agent suspended first and investigated
  second.
- **Kill switch levels:** (1) isolate the feature or agent · (2) read-only mode ·
  (3) security lockdown of the affected estate · (4) emergency shutdown of the
  service — never deleting data, source, logs, or backups · (5) recovery from
  verified clean backups. Levels 1–2: [technical owner]. Levels 3–5:
  [accountable executive] authorization required.

## 10. Changes that always require executive approval

Disabling a security control · changing an agent's approval gates · granting
an agent a new data class or external destination · connecting a new AI
provider to production data · deleting audit records · permanently shutting
down a production agent service. No agent or automation may approve these —
including an agent asked to approve them for another agent.

## 11. Review

This policy, the register, and the approval matrix are reviewed together
[quarterly], and the review is minuted. A control that exists only in this
document does not count as implemented; implementation is verified against
the [security checklist](security-checklist.md).
