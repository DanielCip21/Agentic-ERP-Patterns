# Assessment — ERP AI-Readiness Questionnaire

A structured scoping instrument for one question: **where is this ERP estate
ready for agents, and where is it not yet?** It is the front end of a paid
readiness assessment: the questionnaire scopes the work; the assessment itself
verifies the answers against the estate's records. Answers are scored
0 (absent) / 1 (partial) / 2 (in place) per question. The pattern of low scores —
not the total — is the finding: it tells you which foundation to build first.

Score honestly. A flattering answer here becomes an expensive discovery later.

---

## Section A — Estate knowledge

1. Is there a current inventory of integrations/workflows: owner, systems,
   trigger, and failure history for each? (0/1/2)
2. Can the team answer "did it run, and did it run once?" for any financial
   transaction, from records?
3. Are runbooks written for the top operational procedures — or does the
   knowledge live in specific people's heads?
4. Is there a map of the estate (systems, queues, dependencies) less than a
   quarter old?

*Low scores here → the first engagement is discovery and triage
([Pattern 04](../patterns/04-estate-triage-keep-refactor-rebuild-retire.md)),
not agent building.*

## Section B — Integration reliability

5. Do money-moving integrations carry idempotency protection (a processed-ID
   ledger or equivalent)?
6. Does every integration failure land somewhere visible (dead-letter + alert),
   with a named reviewer and a response time?
7. Are integrations built to a written standard shape (parent/child, retry
   posture, tracked properties)?
8. Is messaging (queues/topics) used between systems that don't need an
   immediate answer — or is everything point-to-point and synchronous?

*Low scores here → reliability before intelligence:
[Pattern 03](../patterns/03-reliable-erp-integration-logic-apps.md). Agents on
top of silent failures automate the silence.*

## Section C — Data & grounding

9. Is master data (customers, vendors, items, dimensions) governed — one owner,
   one definition, known quality?
10. Is there an approved, maintained knowledge base (policies, procedures,
    product/service content) an agent could ground on?
11. Are documents that feed the business (invoices, orders, forms) captured
    digitally at intake, or do they arrive as paper and attachments?
12. Is reporting data layered and trustworthy (a gold layer BI can rely on),
    or does every report re-litigate the numbers?

## Section D — Identity, security & governance

13. Do applications and integrations run on managed identities / least-privilege
    service accounts — or shared credentials?
14. Are secrets in a vault, referenced — never embedded in flows, scripts, or
    configuration files?
15. Is there an approval-gate policy: which actions must a human approve before
    any automation or agent performs them?
16. Does the organization have data-sensitivity labeling and DLP in force for
    the content AI would touch?
17. Is there an AI governance owner — a named role accountable for what agents
    exist, what they can access, and how they are evaluated?

*Low scores here → the [governance pack](../governance/README.md) is the first
deliverable. In regulated and public-sector estates, this section gates
everything else.*

## Section E — Value discipline

18. Can the business name its three most expensive manual, repetitive processes
    — with volumes from records?
19. Is there a standard way a proposed automation must prove its case
    (the [ROI worksheet](../starters/roi-business-case-worksheet.md))?
20. Has build-vs-buy been priced for the obvious candidates (prebuilt Copilot /
    vendor capabilities) before custom building is discussed?
21. Is there a named process owner for each candidate — someone who will say
    in writing that the numbers are real?

## Section F — People & adoption

22. Do the intended users already work in Teams / Microsoft 365 daily?
23. Is there an escalation culture — do people trust a "hand this to a human"
    path, or do workarounds flourish?
24. Is leadership prepared for the honest metric: handoff and exception rates
    reported openly, not hidden to protect the project?

---

## Reading the results

| Pattern of scores | First move |
|---|---|
| A low | Discovery & estate triage before anything is built |
| B low | Reliability remediation on the Pattern 03 shape |
| C low | Master-data and knowledge foundations; start with one document class ([Pattern 06](../patterns/06-supply-chain-document-to-posting.md)) |
| D low | Governance pack first — policy, approval matrix, security baseline |
| E low | One worksheet, one candidate, one pilot with a named owner |
| F low | Start with the read-only front door ([Pattern 02](../patterns/02-copilot-studio-operations-agent.md)) — trust is built by agents that only look |

**The standing rule the scores serve:** agents are added to estates in the
order the foundations allow — knowledge, reliability, governance, then
automation — because an agent multiplies whatever it stands on, including
the disorder.
