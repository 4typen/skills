# Intent Review

**Question:** Are we building the right solution?

**Inputs:** Requirement, proposed change, acceptance criteria, constraints, relevant system context. A proposal is sufficient for an early review.

## Procedure

1. Restate the problem, intended observable behavior, and non-goals. Distinguish requirements from proposed solutions.
2. Identify consequential assumptions, constraints, and decisions. Check consistency with acceptance criteria and applicable architecture rules.
3. Compare the chosen direction with the simplest viable alternative when a material trade-off exists. Include costs, risks, and reversibility; do not generate alternatives for their own sake.
4. Identify ambiguous or untestable criteria and propose the smallest observable acceptance check. If implementation exists, compare its actual behavior to the original intent.
5. Investigate available requirements first. Batch material unresolved questions for a genuine human checkpoint; surface all blockers. Do not require a separate meeting for a clear, low-risk intent.

**Output:** Intent in one or two sentences; key decisions and rationale; material assumptions or alternatives; acceptance evidence needed; `INTENT READY`, `INVESTIGATE`, or `REWORK` as applicable. For completed changes use the main assurance dispositions.

**Escalate:** Unresolved requirement conflicts, safety or security constraints, irreversible decisions, or unclear ownership. Do not treat agreement with the design as verification of implementation.

Use the shared [Finding Protocol](finding-protocol.md) for every material finding. Method-specific views supplement, never replace, that format. Return findings to the orchestrator for autonomous challenge, verification and consolidation. Ask for human input only under the Interaction Protocol.
