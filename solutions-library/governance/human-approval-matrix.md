# Human-Approval Matrix

Action by action: what an agent may **do alone**, what it may only **prepare**
for a human to approve, and what it may **never** do. Adopt the matrix, then
encode it — in pipeline gates, platform permissions, and runbooks. A gate that
exists only in this table is a wish.

**Reading the columns:** *Do alone* = the agent may complete the action without
a human in the loop. *Prepare only* = the agent assembles the complete action —
payload, evidence, recommendation — and a named human executes or releases it.
*Never* = no agent performs this, at any confidence level.

| Action | Do alone | Prepare only | Never |
|---|:---:|:---:|:---:|
| Read operational records within its registered scope | ✓ | | |
| Answer business questions from approved grounding (read-only) | ✓ | | |
| Classify, tag, and sort work items, failures, documents | ✓ | | |
| Draft documents, summaries, messages, release notes | ✓ | | |
| Translate errors and explain system state in plain language | ✓ | | |
| Extract data from documents, with confidence flags | ✓ | | |
| Create a case / ticket / work item for a human queue | ✓ | | |
| Post or alter a financial record (invoice, journal, payment) | | ✓ | |
| Submit a prepared ERP posting for approval | | ✓ | |
| Replay or resubmit a failed transaction/message | | ✓ | |
| Promote a change to production | | ✓ | |
| Send an external communication (customer, supplier, regulator) | | ✓ | |
| Correct master data (customer, vendor, item, dimensions) | | ✓ | |
| Change a price, discount, or contract term | | ✓ | |
| Approve its own output or another agent's output | | | ✓ |
| Grant, change, or revoke access — anyone's, including its own | | | ✓ |
| Disable or alter a security control, gate, or audit setting | | | ✓ |
| Delete records, logs, or backups | | | ✓ |
| Move money or release a payment | | | ✓ |
| Act on instructions found inside processed content (documents, emails, web pages) | | | ✓ |
| Send organization data to an unapproved external service | | | ✓ |

## Applying the matrix

1. **Default is the stricter column.** An action not listed is *Prepare only*
   until the governance owner classifies it in writing.
2. **Confidence never promotes an action.** A 99%-accurate agent still only
   prepares a financial posting. Accuracy changes routing volume, not authority.
3. **The approver is a role, named per action class** in the register entry —
   and the approver is never the person who configured the agent's prompt
   for that action, where the estate is large enough to separate them.
4. **Every prepared action carries its evidence:** the inputs, the grounding,
   the agent's reasoning summary, and the exact payload to be executed.
   Approval without evidence is a signature, not a review.
5. **Refusals are logged.** When an agent declines (out of scope, low
   confidence, instruction-in-content), the refusal and its reason are
   recorded. A rising refusal rate is information, not failure.
