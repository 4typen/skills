# Failure Simulation Review

**Question:** How does the system behave when things go wrong?

**Inputs:** Intended behavior, affected components, relevant failure hypotheses, test harness or safe execution environment if available.

## Procedure

1. Choose the most consequential plausible failure modes for the change. Consider timeouts, retries, partial writes, invalid data, concurrency, dependency loss, restart, resource exhaustion, and recovery as applicable.
2. For each selected scenario define initial state, injected fault or event sequence, expected invariant or recovery behavior, observable oracle, and actual test or measurement method. Derive expected behavior from requirements or confirmed invariants, not from the implementation alone.
3. Prefer existing tests, deterministic fault injection, disposable fixtures, mocks, controlled test environments, or executable minimal reproductions. Check that the selected method actually exercises the intended fault. Never run destructive or production experiments, use live sensitive data, or invoke unauthorized systems. Obtain necessary authorization for external effects.
4. Execute tests only when tools and safe access permit. Record exact command, revision or configuration, and observed result when available. If execution is not possible, supply an executable test proposal or reproducible manual scenario. A reasoning-only exercise is not an executed test.
5. Assess recovery, data integrity, observability, and side effects where relevant. Identify limitations of mocks, assumptions, and coverage. Recommend correction or further verification for material failures.

**Output:** Compact table: Scenario | Expected invariant | Observed result / evidence | Status (`PASS`, `FAIL`, `NOT RUN`, `INCONCLUSIVE`) | Next action. Use `PASS` and `FAIL` only for actually executed or traceably supplied test results, label the source and whether independently verified. Do not mark a hypothetical scenario as passed. Escalate any missing or failing evidence that blocks assurance.

Use the shared [Finding Protocol](finding-protocol.md) for every material finding. Method-specific views supplement, never replace, that format. Return findings to the orchestrator for autonomous challenge, verification and consolidation. Ask for human input only under the Interaction Protocol.
