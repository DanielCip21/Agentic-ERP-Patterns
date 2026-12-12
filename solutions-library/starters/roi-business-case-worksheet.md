# Starter — ROI / Business-Case Worksheet for Agent Solutions

The planning method behind the AB-100 discipline, as a fill-in worksheet.
One worksheet per candidate agent or automation. If the numbers cannot be
filled in honestly, the candidate is not ready to be a business case — it is
still an idea, and it stays in the idea column.

> **The core formula**
> **Benefit = successful runs × time saved per run × loaded labor rate**
> weighed against **total cost of ownership** — build, licenses/consumption,
> and the ongoing cost of running, evaluating, and governing the agent.

---

## 1. The candidate

| | |
|---|---|
| Candidate agent / automation | |
| Business process it serves | |
| Process owner (named) | |
| What people do today, in their words | |

## 2. The benefit side — measured, not imagined

| Input | Value | How it was measured |
|---|---|---|
| Runs per month (the task's real volume) | | From system records, not estimates |
| Success rate expected (%) — runs the agent completes acceptably | | From the pilot eval set |
| **Successful runs per month** (volume × success rate) | | Calculated |
| Minutes saved per successful run | | Timed observation of the manual task |
| Loaded labor rate ($/hour of the people who do it today) | | Finance's standard loaded rate |
| **Gross monthly benefit** = successful runs × (minutes ÷ 60) × rate | | Calculated |

**Other value dimensions** (name them, quantify only what you can defend):

| Dimension | Present? | Note |
|---|---|---|
| Revenue impact (faster cycle → earlier billing, fewer lost orders) | | |
| Risk reduction (errors avoided, audit findings closed, duplicates prevented) | | Price an avoided error at its historical cost |
| Quality / customer impact (response time, accuracy) | | |
| Strategic value (capability the business needs for a stated plan) | | Stated plan, named — not "strategic" as a fog |

## 3. The cost side — total cost of ownership

| Cost | One-time | Monthly |
|---|---|---|
| Design & build (delivery hours × rate) | | |
| Licenses & consumption (Copilot Studio capacity, Foundry tokens, Azure) | | |
| Evaluation & governance (eval sets, reviews, registry upkeep) | | |
| Operations (monitoring, incident time, content/runbook maintenance) | | |
| Change cost (training, process redesign, communications) | | |
| **Totals** | | |

Most agent solutions run on the client's existing Microsoft agreements; the
genuinely additional lines are usually consumption and one capacity license.
Say which lines are already owned — a business case that hides sunk licenses
in the cost column is as dishonest as one that hides them in the benefit column.

## 4. The verdict arithmetic

| | |
|---|---|
| Monthly net (gross benefit − monthly TCO) | |
| Payback period (one-time cost ÷ monthly net), in months | |
| ROI % over 12 months ((12 × monthly net − one-time) ÷ (one-time + 12 × monthly TCO)) | |
| **Sensitivity band** — re-run at success rate −15 points and volume −25% | Still positive? |

## 5. The honesty checks

- [ ] Volume came from records, not from the sponsor's memory.
- [ ] Success rate came from an evaluation on real cases, not a demo.
- [ ] Time saved was timed, and the saved time has somewhere real to go
      (a queue that shrinks, a close that shortens) — saved minutes nobody
      redeploys are worth $0 and are counted as $0.
- [ ] Build-vs-buy was considered: a prebuilt/vendor capability that already
      does this was priced before building was proposed.
- [ ] The process owner has read this worksheet and disputes nothing in it.

## 6. Decision

| | |
|---|---|
| Recommendation (build / buy / pilot first / not now) | |
| Pilot scope and success threshold (the number that decides scale-up) | |
| Decided by / date | |
