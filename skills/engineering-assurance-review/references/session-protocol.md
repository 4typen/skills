# EAR session protocol

Follow the [interaction protocol](interaction-protocol.md) for progress, interruptions and the final action line. Load the [assessment protocol](assessment-protocol.md) before planning. Start work immediately; no plan approval or finish command.

## State and re-review

Track per run: change, pinned base/head, intent, requirements and policy sources, risks, mode changes, methods, planned and actual coverage, execution strategy and isolation per task, milestones, human waits and runtime interruptions, findings, evidence, AI assessments, reviewer decisions and rationale, pending checks and questions. Export a Markdown snapshot on request; do not promise persistent storage.

On re-review, start a new run history. Compare previous and current base and head, including changes in requirements, configuration and dependencies. Inspect the current full PR scope as well as the delta since the last review. Map corrections to stable IDs; mark affected evidence stale, reopen affected findings and preserve earlier rationale. Recheck fixes and regressions, expand to newly affected consumers and rerun affected tasks. Reuse only demonstrably unchanged evidence. Report verified corrections, remaining gaps and new findings separately. A verified fix is not a reviewer decision. If prior context is unavailable, review the current scope afresh; request a snapshot only if necessary for material comparison. Never invent continuity.

## Completion gate

Before the pause-or-conclude decision, account for each item with evidence or an explicit limitation:

1. Compare each material requirement with behavior. Cover applicable perspectives, unchanged affected code, contracts and interactions; resolve pending applicability or record gaps.
2. Challenge each material candidate, investigate disagreements, record counterevidence and check that each verification actually tests the claim. Run all feasible authorized material checks.
3. Revisit discovery when a new failure mechanism, contradicted assumption, disagreement, uncovered boundary or ineffective test suggests a concrete check that could change the assessment. Target that question, not a pass count. Stop repeating equivalent checks without new evidence.
4. Record unresolved risks, unperformed work, mandatory controls, owners when known and effects on readiness. If useful work remains but a hard limit prevents it, disclose the incomplete scope. Apply the interaction protocol before closing. On explicit early finish, report what was skipped.

## Technical recommendation — first matching rule wins

1. REWORK: established material defect or confirmed mandatory requirement violation. Still report missing checks.
2. INVESTIGATE: material uncertainty, inadequate coverage, unresolved blockers or missing prerequisites for this assessment prevent readiness. Missing evidence alone does not prove a defect.
3. INTENT READY: direction is supported for an intent-only review; implementation remains unverified.
4. READY FOR HUMAN DECISION: applicable evidence, coverage and technical prerequisites are sufficient. Not approval.

Separate execution status, technical recommendation and human disposition. Distinguish technical prerequisites from subsequent human review or merge controls according to project policy. Never assume unknown policies allow approval. Keep mandatory independent review, outstanding controls and risk acceptance explicit. Record grouped human decisions only with explicit scope and rationale; never infer them from silence.

## Result-first brief

1. Completion label, change/revision, plain-language recommendation and decisive reason. Show human decision status separately.
2. Material findings in priority order as compact vertical blocks. Show every blocker and counts of remaining issues. Keep refuted candidates in the audit record. No findings means none in the inspected scope, not defect-free.
3. Intent and material system delta; include relevant method evidence once, near the claim. Distinguish executed, supplied and missing checks with references.
4. Compact planned vs actual coverage, mode, actual isolation, significant changes, unresolved risks and mandatory checks. Retain full matrices, commands, provenance and method details for inspection or export.
5. End with the interaction protocol's single reader action line.
