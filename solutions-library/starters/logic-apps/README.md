# Starter — Logic Apps Reliable Workflow Skeletons

The standard shape from [Pattern 03 — Reliable ERP Integration](../../patterns/03-reliable-erp-integration-logic-apps.md),
as liftable Logic Apps Standard workflow definitions.

| File | Role |
|---|---|
| `workflow-parent.skeleton.json` | The **orchestrator**: owns one business outcome. Receives the event, checks the idempotency ledger, calls the child, owns the failure path. |
| `workflow-child.skeleton.json` | The **worker**: one bounded job. Try/catch scope, deliberate retry posture, tracked properties, structured result. |

## Placeholder conventions

Everything environment-specific is a placeholder you replace at adoption:

| Placeholder | Replace with |
|---|---|
| `<servicebus-connection>` | Your Service Bus managed connection name (from `connections.json`) |
| `<dataverse-connection>` | Your Dataverse connection name |
| `<ledger-table>` | Your processed-ID ledger table (see Pattern 03) |
| `<child-workflow-name>` | The deployed child workflow's name |
| `<erp-endpoint>` | The ERP API base (called through your API connection / managed identity) |
| `PLACEHOLDER-*` action names | The real step each placeholder stands for |

No real endpoints, keys, or tenant values belong in these files — keep them that
way when you adopt the skeleton. Secrets live in Key Vault and managed identity,
never in workflow definitions.

## What is deliberately already in the skeleton

- **Idempotency before work.** The parent checks the processed-ID ledger before
  calling the child and writes the entry only after success. A duplicate delivery
  is skipped safely and logged, never posted twice.
- **Retry posture set, not defaulted.** Exponential backoff for transient faults
  on the posting call; validation failures are *not* retried (they fail
  identically forever) — they route straight to the failure path.
- **Failure path built in.** The catch scope composes a dead-letter message with
  the original payload, the error, and the correlation ID, and sends it to the
  dead-letter handling queue. Silence is treated as a defect.
- **Tracked properties** on the money-moving actions, so any transaction's path
  can be reconstructed from Log Analytics.

## Adoption checklist

1. Create the ledger table and the dead-letter handling queue first.
2. Replace every placeholder; create the connections in `connections.json` with
   managed identity where the connector supports it.
3. Prove every external call by hand with an API test client before the workflow
   depends on it; save the calls as your regression set.
4. Set the dead-letter review duty (owner + response time) before go-live —
   an unreviewed dead-letter queue is just a slower silent failer.
