# EAR Finding Protocol

Use one format across all five methods and all modes. A finding is an evidence-backed unit of investigation or decision, not a required human interaction. Investigate and challenge candidates autonomously before presenting them. Assign stable session IDs (EAR-001, EAR-002...). Combine duplicate findings and retain all relevant methods and sources. Do not reuse IDs for different issues.

## Default finding blocks (Markdown)

Use consistent localized labels in all modes. Keep internal status codes in the ledger; show severity, plain-language assessment, blocker status and any recorded human decision separately. Display each finding as its own vertical text block. Never render findings or their navigator as a table, ASCII grid, fenced code or pipe-delimited row. Follow the [Interaction Protocol](interaction-protocol.md) for milestone updates and human checkpoints.

Compact block (orientation, overview and summary):

```markdown
### EAR-001 — Finding title
**High impact · Plausible risk · Blocks readiness**

**Observation:** One or two factual sentences.

**Impact:** Consequence for system behavior or a requirement.

**Evidence:** Traceable source and what remains uncertain.

**Correction or follow-up:** Owner and concrete next step.

**For the developer (only if unresolved):** Specific question and why it matters.
```

Never invent a question for an established defect. Put required reviewer input only in the final checkpoint block. Keep blocks brief; shorten individual fields rather than omit evidence or uncertainty. Mark blockers and provisional severity explicitly. Separate blocks with blank lines or horizontal rules. Sort by decision relevance; preserve IDs. Show every known blocker, and if numerous summarize non-blockers by count when necessary and retain the full ledger for optional inspection. Optional focused detail uses the same block with contributing methods and relevant evidence details, counterarguments, verification and reviewer decision/rationale when available. Do not repeat unchanged blocks on each turn. No separate table of findings, including in the final brief.

## Classification

Type: DEFECT (established deviation from required behavior), RISK (plausible adverse behavior), QUESTION (unresolved decision), EVIDENCE GAP (necessary evidence missing), OPPORTUNITY (material improvement, not required correction). Reclassify as evidence changes. No cosmetic or generic recommendations.

Severity describes the consequence if the issue applies, not AI confidence. CRITICAL: severe safety/security, irreversible integrity loss or similarly unacceptable consequence; HIGH: major functional, reliability, security or integrity impact; MEDIUM: material bounded impact; LOW: limited impact. Use applicable project definitions first. Mark provisional severity and explain if impact is uncertain. Separately flag a blocker when mandatory criteria or material uncertainty prevent a ready recommendation, even if severity is unknown or lower.

Evidence status: VERIFIED (claim established by traceable direct evidence); SUPPORTED (specific evidence supports a claim but does not establish the full conclusion); UNVERIFIED (hypothesis, supplied claim not checked, or missing evidence). A missing test is not evidence that behavior fails. If a gap itself is established, label the gap VERIFIED, not the underlying behavior. Never infer test execution from a proposal. State source limitations.

## Exploration and decisions

On request expand evidence details, execution paths, relevant code excerpts, architecture, counterarguments, simulation results and investigation history. Challenge the finding before recommending an adverse conclusion. Update the same ID when new evidence changes classification, severity or recommendation; briefly state what changed. Keep an audit trail within available session context, not a claim of durable storage.

Reviewer states: OPEN (default); RESOLVED (evidence or correction addresses the issue); DISMISSED (reason establishes it does not apply or is not material); DEFERRED (explicit follow-up, owner and condition/date where available); ACTION REQUIRED (correction or verification still needed). ACTION REQUIRED and DEFERRED are not evidence of resolution. Record AI assessment (PENDING / SUPPORTED / VERIFIED / REFUTED) separately from reviewer state. A refuted candidate can leave the active finding list with evidence and audit history; do not label it reviewer-dismissed. Do not request individual disposition unless needed; accept explicit grouped decisions. Record reviewer decision and concise rationale; require rationale for dismissal or deferral. Risk acceptance must follow applicable authority and policy; do not infer acceptance from deferral. Reopen when evidence or revision invalidates the rationale. Keep AI recommendation separate from reviewer decision.

## Example (fictional)

### EAR-001 — Duplicate transactions on retry
**High impact · Plausible risk · Blocks readiness**

**Observation:** A timeout repeats the original request without a visible idempotency key.
**Impact:** A committed transaction with a lost response could execute twice.
**Evidence:** `RetryHandler.cs:42–58` (illustrative); downstream duplicate detection is not established.
**Follow-up:** Developer to provide the missing downstream contract.
**For the developer:** Which guarantee prevents a second transaction after a lost response? The available contract does not specify retry behavior.

The example is not an executed analysis or test.

## Provenance (expand on demand)

Record contributing perspectives, run IDs, actual isolation strategy, revision and source references. Record discovery frequency only among comparable completed runs (e.g. 2 of 3); otherwise state not comparable or unknown. Record challenge status (NOT RUN / UNRESOLVED / REFUTED / SURVIVED), counterevidence and verification result separately. SURVIVED is not VERIFIED. Preserve minority findings until evidence and reviewer disposition justify closure. Keep provenance out of the default compact view unless it affects the decision.
