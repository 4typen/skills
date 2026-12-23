# Adversarial AI Review

**Question:** What have we overlooked?

**Inputs:** Requirement, implementation or design, relevant constraints, tests and other evidence, available tools.

## Procedure

1. Select relevant critical perspectives (functional correctness, security/privacy, reliability, data integrity, compatibility, performance, maintainability). Use only those with meaningful impact.
2. Apply the shared agent and coverage protocols. Use blind focused discovery before aggregation; disclose actual isolation and coverage. Form hypotheses from requirements and artifacts before relying on the author's rationale.
3. Seek counterexamples, violated invariants, boundary conditions, hidden assumptions, regressions, and missing test oracles. Consider how a plausible failure can occur, not just how a checklist can fail.
4. Verify material findings against the implementation, tests, or other sources. Attempt to refute each hypothesis. Deduplicate findings; distinguish confirmed defects from plausible but unverified risks. Do not present stylistic preferences as defects.
5. Recommend the smallest verification or correction. Route reproducible hypotheses to Failure Simulation Review. Explicitly identify evidence gaps and material perspectives not covered.

**Output:** Prioritized findings with severity, affected behavior, source, impact, and next action; label analysis coverage and independence limitations. Report "no material findings in the inspected scope" only when supported; never claim defect-free code.

Use the shared [Finding Protocol](finding-protocol.md) for every material finding. Method-specific views supplement, never replace, that format. Return findings to the orchestrator for autonomous challenge, verification and consolidation. Ask for human input only under the Interaction Protocol.
