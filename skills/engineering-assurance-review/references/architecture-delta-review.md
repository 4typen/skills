# Architecture Delta Review

**Question:** How does the system change?

**Inputs:** Base and proposed design or implementation, relevant architecture documentation, dependencies, contracts, configuration, deployment context. Use actual artifacts where available.

## Procedure

1. Identify affected components, boundaries, interfaces, data flows, persistent state, dependencies, and deployment or operational changes.
2. Compare before and after. Distinguish added, changed, removed, unchanged, and unknown elements. Separate intended architecture from observed implementation; label inferred relationships.
3. Show only material changes with a compact diagram or table. Use a legend (`+` added, `~` changed, `-` removed). Label significant edges and trust boundaries; avoid rendering the entire system.
4. Trace effects on callers, downstream services, compatibility, ownership, failure propagation, observability, security, and relevant architecture rules. Inspect contracts and relevant implementation to confirm consequential claims.
5. Identify missing context or evidence, migration or rollback risks, and decisions for the human reviewer. Use Failure Simulation Review for important failure paths.

**Output:** Before/after or delta view; affected contracts and system behavior; material risks and evidence; open decisions. If no material delta is observed, say so and state the inspected scope. Do not claim no impact when the baseline is missing.

Use the shared [Finding Protocol](finding-protocol.md) for every material finding. Method-specific views supplement, never replace, that format. Return findings to the orchestrator for autonomous challenge, verification and consolidation. Ask for human input only under the Interaction Protocol.
