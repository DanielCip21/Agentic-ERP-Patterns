# Pattern 04 — Gather–Act–Verify Loop

**Status: EXISTING** (see the package README for the status key).
**Studied from:** the Claude Agent SDK's working loop — assemble context, take action, then check the work before proceeding — the same loop its coding tooling runs on.

## The pattern

Every unit of agent work runs in three movements. **Gather:** before touching anything, the agent assembles the context the work actually needs — the source records, the governing rules, the current state — and its working picture is built from records, not from the request's assertions. **Act:** the agent performs one bounded unit of work through its registered tools, inside its approval gates. **Verify:** before the result is allowed to stand, it is checked against the system of record — the read-back, not the tool's own success message, decides whether the action happened and whether its content is right. A verification failure is a loop event, not an embarrassment: the cycle repeats with the failure as new context, or stops and escalates when the lawful cycles are exhausted.

The pattern's teeth are in the verify movement's independence. Verification reads a source the acting step does not control, and a result that cannot be verified does not get reported as done. That single rule is what separates an agent that works from an agent that narrates.

## Dynavyx tenant-native implementation

This is the loop the Dynavyx kit pattern already runs, and the tenant-native mapping is the kit pattern itself: the parent Logic Apps workflow gathers (scan, classify, assemble the unit's records), the child workflow acts (one unit, one idempotency key), and verification is the read-back step written into the kits — outputs checked against the system of record before anything is staged, with self-verification before staging a standing kit behaviour (the MKT-01 audience build verifying against suppression records is the reference example). Prove Pack evaluation is the same pattern at estate level: golden cases gather the expected record, the agent acts, and the rubric judges the result against evidence. Agent 365 registration and the governance framework's containment ladder sit outside the loop and can stop it at any point; the client's kill switch is never inside the loop's own control.

## Where it plugs in

- **Concept 01 — Agentic Loops:** this pattern and Concept 01 are the same discipline seen from two sides — Concept 01 states it as plan–act–observe–reflect, this sheet as gather–act–verify. Concept 01 remains the canonical Dynavyx sheet; this pattern is recorded so the correspondence is explicit and the library is complete.
- **Concept 06 — Evals:** the verify movement, run before deployment, is the Prove Pack; run in production, it is the read-back rule.
- **Concept 09 — Agent Harness:** the loop is what the harness runs; the harness is what makes the loop governable.
- **Developer line:** the loop is the working method the Developer agents themselves follow and the behaviour their kits are evaluated against.

## Honest status

EXISTING. Unlike the other sheets in this library, nothing here needed inventing or generalising: the gather–act–verify shape, read-back verification, and stop-and-escalate on unverifiable results are already the stated and built behaviour of the pilot build kits and the stated standard of Concept 01 (whose own status is PARTIAL only because the uniform observe/reflect wording has not yet been retrofitted into every kit README — a documentation retrofit, not a missing capability). This sheet's contribution is the mapping, recorded once, so no future Dynavyx material treats the loop as an external framework's property: it is how Dynavyx kits already work, expressed in tenant-native constructs from the start.
