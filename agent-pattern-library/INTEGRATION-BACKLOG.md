# Integration Backlog — Cross-Framework Agent Pattern Library

The patterns in this library are staged, not scheduled. This backlog orders them for later integration into products and development lines, and states — for each pattern — the trigger that moves it from backlog to build. A pattern leaves the backlog only when its trigger fires; enthusiasm is not a trigger. Until then, kit and product revisions may **cite** a pattern sheet, but may not claim the pattern as implemented beyond what the sheet's own status records.

## Order

### 1. Pattern 04 — Gather–Act–Verify Loop · EXISTING
- **Integrates into:** Developer line first (kit README revisions cite the loop as the working method), then every line at natural revision.
- **Work required:** documentation only — citation retrofit, no machinery.
- **Trigger:** the next scheduled revision of any Developer kit. No separate build event; this pattern is first because it is already true and merely under-cited.

### 2. Pattern 03 — Triage-to-Specialist Handoff · PARTIAL
- **Integrates into:** PRD-07 engagements and the service/front-door kits (Customer Service and operations front doors first — the highest-volume triage surfaces).
- **Work required:** implement the handoff package content list explicitly in the front-door kit pattern; add the two Prove Pack case types (malformed package, injected package) to the shared evaluation harness.
- **Trigger:** the first PRD-07 scope lock, or the next revision of a conversational front-door kit, whichever comes first.

### 3. Pattern 02 — Role-Based Crew · PARTIAL
- **Integrates into:** PRD-07 (crews are its unit of composition) and Agentic-ERP-Patterns (a crew citation pass over the existing pattern library, where the mesh already embodies it).
- **Work required:** citation and terminology pass; the three-role minimum and written-artefact hand-off rule adopted as review criteria for new kits.
- **Trigger:** the first new kit designed as a crew from the outset, or the next Agentic-ERP-Patterns library revision.

### 4. Pattern 01 — Checkpointed Graph Workflow · PARTIAL
- **Integrates into:** Developer line and the long-running ERP integration kits — the work with the most to lose from a mid-run restart.
- **Work required:** the real build item in this library: implement the checkpoint content list and the resume-from-last-sound-step rule in the kit workflow pattern, and add a mid-graph failure-and-resume case to the Prove Pack sets of adopting kits.
- **Trigger:** a pilot whose runs are long enough, or failure-prone enough, that restart-from-zero is a named risk in its scope lock — or a client requirement for step-level audit reconstruction, whichever arrives first.

### 5. Pattern 05 — Multi-Agent Team Composition · PARTIAL
- **Integrates into:** PRD-07 at team scale, on top of the AGC package.
- **Work required:** the team record artefact (topology, interfaces, coordinator assignment) added to PRD-07's deliverables and to the Agent 365 registration conventions.
- **Trigger:** the first PRD-07 engagement scoped as a team rather than a crew — two or more crews under one coordinator. Until a client scopes work at that size, the pattern stays a design discipline, deliberately unbuilt beyond the AGC machinery that already exists.

## Standing rules for the backlog

- A pattern's sheet is updated in the same change that implements it, and its status moves only on evidence the sheet itself names (a kit revision, a case set, a delivered artefact) — never on intention.
- No product material may cite a pattern at a higher status than this library records for it at the time of writing.
- If a trigger fires for two patterns in the same engagement, they integrate in the order above; Pattern 01's build work is never bundled silently into another pattern's integration.
