---
name: refactoring
description: Execute behavior-preserving structural changes safely when modifying shared contracts, call routing, or module boundaries, or when `/refactoring` is invoked.
argument-hint: "Describe the target structure and why it is needed."
metadata:
  author: "André Schubert"
  date: "2026-11-05"
---

Change structure, keep behavior. Run Steps 1–4 in one pass; stop and ask only on the stop conditions below.

### 1. Pin invariant and consumers

State the **invariant** (observable contracts, data, and outputs that stay unchanged) and list every affected consumer, including repositories you cannot inspect.

**Proceed once** all consumers are accounted for. **Stop** if a public contract has unknown external consumers before removing or breaking it.

### 2. Verify the safety net

Run tests covering every affected path on unchanged code. Tests that only assert mocks do not count. Keep the baseline **green**; fill coverage gaps with **characterization tests** as the first edit.

**Stop** if the baseline is red, cannot run safely on disposable resources, or an affected path cannot be pinned.

### 3. Refactor in green steps

Keep structural edits separate from new behavior. Choose the mechanism that fits the coupling:

- **Direct steps** for local changes.
- **Parallel change** (expand → migrate → contract) when many consumers share a contract.
- **Strangler** when replacing a component behind a stable entry point.
- **Mikado** when dependencies are tangled: probe, revert on failure, record the prerequisite, start at the leaf.

Make each step small, mechanical, and green. With multiple consumers, migrate and verify one real consumer end to end first. **Revert and stop** if a step changes observable behavior unexpectedly.

### 4. Verify and close

Confirm every consumer is migrated (or intentionally kept with a reason) and the full safety net passes. Report only the structural changes, verification results, and any deferred behavior work.
