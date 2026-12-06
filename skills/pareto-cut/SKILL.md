---
name: pareto-cut
metadata:
  author: "André Schubert"
description: "Find the 20% of scope that causes 80% of effort and propose concrete cuts before building."
disable-model-invocation: true
---

Cut scope before building. Answer one question: **which 20% of this task can we drop or simplify to eliminate ~80% of the effort, risk, and coupling?**

## Steps

1. **Ground in reality.** Inspect the task, affected files, and actual constraints first. Base every cost driver on verified code, interfaces, or requirements.
2. **Isolate the cost drivers.** Identify the few requirements, edge cases, integrations, or abstractions that cause most of the work. Name the concrete mechanism behind each cost (e.g. schema migration, cross-layer contract change, state sync, new dependency).
3. **Build the ranked cut list.** Order cuts by **leverage** (most effort saved per unit of lost value). Number every cut and state four facts:
   - **Cut / cheaper substitute** — what is dropped, deferred, or replaced
   - **Work saved** — the concrete complexity removed
   - **Trade-off** — what the user loses or handles manually
   - **Reversibility** — easy to add later vs. one-way door
4. **Protect hard invariants.** Mention non-negotiables (data integrity, security, core user outcome) only where a tempting cut would break one.
5. **Recommend one lean scope and stop.** Propose a single recommended cut combination so the user can reply with numbers (e.g. `cut 1+2, keep 3`). Wait for the user's scope decision before planning or editing.

## Completion criterion

Every major complexity driver is accounted for with a concrete cut or explicit reason to keep it, every cut names its trade-off and reversibility, and execution pauses for the user's scope decision.
