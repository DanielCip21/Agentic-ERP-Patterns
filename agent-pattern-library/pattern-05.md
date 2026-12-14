# Pattern 05 — Multi-Agent Team Composition

**Status: PARTIAL** (see the package README for the status key).
**Studied from:** Google ADK's approach to composing agent teams — multiple agents, built with different tools and in different languages, assembled into one cooperating system.

## The pattern

A system too large for one crew is composed as a **team of teams**: several role-based crews (Pattern 02), each owning a bounded domain, coordinated through declared interfaces rather than shared internals. Composition is a design act, done before anything is built: the team's topology is written down — which crews exist, what each owns, what passes between them and in what form, who coordinates, and where a disagreement between crews goes. Teams are assembled per engagement from a roster of known agents with known capabilities and permission profiles; an agent joins a team by registration, not by being reachable.

The multi-language lesson translates, it does not transfer literally. In the source framework it means crews written in different programming languages cooperating. Inside a client's tenant the equivalent diversity is build surface and model: one crew built in Copilot Studio behind a conversational front door, another in Foundry over records and documents, coordination and deterministic steps in Logic Apps, each crew on the model sized to its job. The composition discipline is what matters — declared interfaces, a written topology, a coordinator with no domain tools of its own — and it is independent of which surface each crew is built on.

## Dynavyx tenant-native implementation

The roster is the client's Agent 365 registry: every agent and crew registered with identity, owner, capability declaration, permission profile, and lifecycle stage. Composition is recorded as a team record in the governed store — topology, interfaces, coordinator assignment — approved at scope lock like any other design artefact. Coordination runs through the AGC pattern: AGC-01 routes tasks between crews, AGC-02 holds shared state with one recorded owner per task, AGC-03 monitors the whole team's runs against audit logs and reports to the client's administrators, who can pause a crew, an agent, or the team entire through the controls they already own. Interfaces between crews are the Pattern 03 handoff package, reused unchanged — a team is crews plus handoffs plus a coordinator, nothing more exotic. No external agent development kit is deployed, referenced at run time, or required for any of this; the team exists entirely as tenant-resident registrations, workflows, and records, and dissolves cleanly at decommission because every element is the client's.

## Where it plugs in

- **Concept 03 — Multi-Agent Systems:** this pattern is Concept 03 at team scale; Concept 03's orchestrator standard governs within the composition, this sheet governs the composition itself.
- **AGC package:** AGC-01 to AGC-03 are the team's operating machinery — coordinator, shared state, monitor — built and staged with the Market 2027 packages.
- **PRD-07 — Multi-Agent Orchestration Implementation Package:** PRD-07 is this pattern sold as a product; the product's topology record, roster discipline, and acceptance evidence are this sheet's implementation section, productised.
- **Pattern 02 — Role-Based Crew:** the unit of composition. A team that cannot state its crews cannot be composed under this pattern.

## Honest status

PARTIAL. Embodied: the registry-as-roster exists (228 Agent 365 records), the coordination machinery is built in the AGC package, the Executive Orchestration kit already supervises five ERP/CRM kits as a working supervisor over subordinate kits, and multi-surface delivery (Copilot Studio front doors, Foundry engines, Logic Apps coordination) is the standing kit shape. Genuinely new in this sheet: the team record as a required design artefact — topology, interfaces, and coordinator written and approved before build — and composition stated as a discipline distinct from orchestration. The first PRD-07 engagement, or the first kit family that ships as a declared team, is where the team record gets its first real instance.
