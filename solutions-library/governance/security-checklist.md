# Security Checklist — Agents & ERP Integrations

The technical baseline. Every agent and every integration passes every
applicable line **before production**, and the passing state is verified —
a control that exists only in documentation does not count as implemented.
Label each line honestly: **Implemented & tested / Implemented, not tested /
Partial / Not implemented**.

## Identity

- [ ] Managed or service identity per agent/integration — no shared accounts,
      no human credentials in automation
- [ ] Human access via Entra ID with MFA and Conditional Access
- [ ] Least privilege verified per identity: the access it holds is the access
      its job needs, reviewed against the register entry
- [ ] Retired flows' and agents' identities and secrets revoked at retirement

## Secrets

- [ ] All secrets in the vault, referenced — none embedded in workflow
      definitions, pipeline files, prompts, or agent configuration
- [ ] Secret scanning enabled on the estate's repositories
- [ ] Rotation procedure tested: the estate absorbs a rotation without a rebuild
- [ ] Exposure playbook known by the team: revoke first, replace, update vault,
      validate, review logs, document

## Data

- [ ] Agent data access enforced by platform permissions, not prompt wording
- [ ] Sensitivity labels and DLP applied to content agents can read or surface
- [ ] No customer/financial data sent to external, personal, or free-tier AI
      services — provider inventory records what each connection may receive
- [ ] Processed content (documents, emails) treated as untrusted input:
      instruction-in-content is detected, flagged, and never obeyed
- [ ] Retention set for conversation logs, run history, and audit records

## Network & platform

- [ ] Private endpoints / VNet integration where the tiers support them;
      public exposure listed explicitly in the estate map
- [ ] Diagnostics streaming to the central log workspace from day one
- [ ] Alerts live on: dead-letter growth, failure-rate spikes, batch failures,
      agent error-rate and latency degradation

## Approvals & audit

- [ ] Human gates implemented in pipelines and runbooks for: production
      promotion, message replay, financial postings, external sends
- [ ] Every agent action that changes state is logged with identity, inputs,
      and outcome
- [ ] Tracked properties on financial flows — any transaction's path
      reconstructable end to end
- [ ] The approval matrix is encoded, not just documented: an agent *cannot*
      perform a "Never" action, by permission, not by instruction

## Agent-specific

- [ ] Evaluation set exists and was run before production; accuracy recorded
      in the register with its threshold
- [ ] Grounding sources are an explicit approved list; adding a source is a
      reviewed change
- [ ] Escalation path tested end to end (a person actually received a handoff)
- [ ] Kill switch tested: the agent can be isolated or set read-only in
      minutes, by a named person, without deleting anything
- [ ] Quality monitoring scheduled: sampled human review, low-confidence
      queue review, business-rule validation

## Sign-off

| | |
|---|---|
| Estate / agent set covered | |
| Verified by / date | |
| Lines not fully implemented (with the accepted risk and the plan) | |
| Next verification date | |
