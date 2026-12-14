# Pattern 03 — Triage-to-Specialist Handoff

**Status: PARTIAL** (see the package README for the status key).
**Studied from:** the OpenAI Agents SDK's handoff model, in which a triage agent routes a request to a specialist agent, with guardrails applied at the boundary between them.

## The pattern

One agent faces the requester and does exactly one job: understand what is being asked, establish the minimum facts needed to route it, and hand it to the specialist who owns that class of work. The triage agent does not attempt the work itself, however capable it appears — a front door that also does the work becomes an unaccountable generalist. The specialist receives not the raw conversation but a **handoff package**: the classified intent, the facts established, the records in play, the requester's authority, and every approval gate already recorded on the work.

The boundary is where the pattern earns its keep. Guardrails are applied at the handoff, in both directions: inbound, the package is checked — is this classification supported by the facts, is the requester entitled to this class of work, does any content in the request attempt to instruct the specialist past a gate; outbound, the specialist's result returns through the same boundary, so what reaches the requester has passed the output bounds. A handoff that cannot produce a lawful package does not degrade into the triage agent improvising — it escalates to a human queue with the reason recorded.

## Dynavyx tenant-native implementation

Inside the client's tenant the front door is a Copilot Studio agent (the established front-door pattern in every kit) or a Foundry triage agent where the channel is programmatic. Routing runs over the kit workflow pattern: the triage step classifies and assembles the handoff package into the governed state store (AGC-02's discipline — state accepted only from records), and the specialist kit's child workflow picks the package up as its input of record. Boundary guardrails are Concept 07's layer, enforced in the established order of strength: tool design first (the triage agent has no tool that performs specialist work; the specialist has no tool that accepts an unpackaged request), then prompt rules, then evaluation — every kit's adversarial case class already tests embedded-instruction refusal, and handoff packages are content under that same rule: data, never instruction. Both agents are separately registered in Agent 365 with their own identities; the client sees the front door and every specialist behind it, and can pause either independently.

## Where it plugs in

- **Concept 07 — Guardrails:** this pattern is the guardrails standard applied at a specific, named surface — the agent-to-agent boundary — rather than only at the user boundary.
- **Concept 03 — Multi-Agent Systems:** handoff is the routing primitive Concept 03's orchestrator uses; the handoff package is the merged-output discipline applied at intake instead of at merge.
- **AGC package:** AGC-01 Cross-Agent Task Coordinator is the pattern's operational form for agent-originated work; this sheet covers the requester-facing form.
- **PRD-07:** front-door-plus-specialists is the default topology PRD-07 proposes for service and operations estates; this sheet is its routing and boundary spec.

## Honest status

PARTIAL. Embodied today: every kit already ships a front door with declared channels, the guardrails layer exists as Concept 07 (EXISTING), hand-offs that preserve approval gates are a stated rule in Concept 03 and the AGC kits, and gate survival across hand-off is built into the coordination package. Genuinely new in this sheet: the handoff package named as a required artefact with a defined content list, the rule that a specialist accepts no unpackaged request, and the boundary check in both directions stated as one pattern. The next kit revision with a conversational front door should implement the package content list explicitly and add Prove Pack cases for a malformed package and an injected package.
