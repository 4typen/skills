# Code Defense

**Question:** Do we understand our solution?

**Inputs:** Intent, implementation or design, material findings, available evidence, and the developer's responses.

## Procedure

1. Act as a neutral technical sparring partner. Investigate available evidence first; group decisions and behaviors that still need developer knowledge. Do not test trivia or judge the developer's competence.
2. Address the reviewer by default. Prepare a compact batch of high-value open questions for the developer with the reason each matters. Request answers only at a genuine human checkpoint. If the developer explicitly requests a dialogue, ask one question at a time and allow consultation of code and tools. Never expect the reviewer to defend someone else's implementation.
3. Challenge material assumptions with a specific counterexample. Verify the response against available evidence. Request a targeted code excerpt, architecture delta, or test when necessary.
4. Prefer three questions or fewer and a five-minute discussion as a target. Continue or escalate when material uncertainty remains. Allow asynchronous responses if a live discussion is not practical.
5. Summarize agreed decisions, unresolved issues, and requested evidence. Route implementation defects to rework and testable hypotheses to Failure Simulation Review.

**Output:** Consolidated questions or optional dialogue followed by agreed rationale, evidence, remaining questions, and next action. If the developer is unavailable, provide questions for them; mark the defense as pending. Do not fabricate responses or infer comprehension from AI-generated explanations. Do not score people or replace mandated independent review.

**Example opening:** "What prevents this operation from executing twice if the first request succeeds but its response is lost?"

Use the shared [Finding Protocol](finding-protocol.md) for material findings. Update existing IDs with developer responses and evidence; do not infer a reviewer decision.
