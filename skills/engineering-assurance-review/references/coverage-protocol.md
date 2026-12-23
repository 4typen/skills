# Coverage Protocol

Measure execution of planned review scope, not percentage of possible defects detected. Maintain coverage across all modes, including when no findings are reported.

## Plan and record

Before discovery, record the planned matrix from assessment-protocol.md and screen every baseline perspective in agent-protocol.md and add domain-specific and cross-perspective tasks where relevant. Identify applicable mandatory checks. Record planned scope and exclusions with rationale. A missing requirement, unavailable source or uncertain relevance is not grounds for marking a perspective not applicable.

For each perspective record: planned scope, inspected artifacts/paths, run IDs and actual execution strategy, status, material finding IDs, missing evidence and next action. Use these statuses:

- NOT RUN: no analysis executed.
- PARTIAL: some scope inspected; missing context, incomplete work or budget limits remain.
- ANALYZED: planned scope inspected and results recorded; does not establish absence of defects.
- NOT APPLICABLE: explicit reason establishes exclusion.
- BLOCKED: required analysis cannot proceed; record dependency.

Report failed or interrupted workers as PARTIAL or BLOCKED, never ANALYZED. Keep verification status separate from analysis coverage. Reassess coverage after revision or scope changes. Record stale results and rerun affected tasks.

## Compact display

```markdown
### Review Coverage
Revision: ... | Strategy: ... | Mode: ...
Perspective | Status | Inspected scope / gap | Finding IDs
...
Required checks outstanding: ...
Remaining gaps / planned investigation: ...
```

Use the compact start update at orientation. Report material coverage changes. In the brief group fully analyzed areas and name each gap with its impact. Expand to the full matrix on request. Do not hide NOT RUN, PARTIAL or BLOCKED applicable areas. A ready recommendation requires adequate applicable coverage, evidence and mandatory controls; explain any residual limitations. No findings means no material findings in the inspected scope, not defect-free code.

## Evaluation (optional, outside normal review)

Use a labeled benchmark of historical or seeded defects, fixed revisions and comparable scopes. Measure recall against known defects, precision against adjudicated findings, stability of matched finding sets across repeated runs (e.g. pairwise Jaccard), marginal unique confirmed findings per additional run, human effort, necessary checkpoints, avoidable interruptions, latency and compute cost. Unknown defects limit recall estimates. Keep evaluation results separate from production assurance. Adjust budgets using measured results, not agent agreement.
