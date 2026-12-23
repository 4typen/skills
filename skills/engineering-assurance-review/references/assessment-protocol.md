# Initial Assessment and Review Matrix

Inspect the available change, intent, affected contracts and evidence before selecting mode. State actual sources inspected and unknowns. Do not ask the reviewer to approve the plan or select the mode by default.

## Qualitative assessment

Classify each dimension LOW / MODERATE / HIGH / UNKNOWN and give a short evidence-based reason. Treat unknowns as uncertainty, not low risk. Do not average away critical risk or use numerical scores without a validated project policy.

| Dimension | Assess |
|---|---|
| System impact | Affected components, interfaces, dependencies, blast radius |
| Behavioral change | Observable behavior, invariants, business logic, compatibility |
| Criticality | Safety, security, privacy, integrity, irreversibility, mandatory controls |
| Complexity | State, concurrency, distributed effects, coupling, recovery |
| Evidence quality | Missing, failing, stale or adequate tests and contracts; HIGH means high evidence-related risk |
| Uncertainty | Unknown requirements, scope, workload, assumptions, access |

Use Quick only when all relevant dimensions are low with adequate evidence. Use Guided for moderate risk or an unreliable classification unless Deep triggers apply. Use Deep for credible severe consequences, critical security/safety or integrity changes, irreversible migrations, complex interactions or material uncertainty about high-impact behavior. A project rule may require deeper review. Escalate when new facts change the assessment; justify any reduction and preserve mandatory work. Explicit reviewer mode requests are preferences, not waivers; if limited, state what cannot be assured.

## Plan coverage

Screen every baseline perspective in agent-protocol.md. Add domain-specific and cross-component perspectives as necessary. Select methods independently of perspectives: methods define the task type, perspectives the focus. For every perspective record selected, excluded (with reason), or pending applicability; planned scope; method(s); intended run count and execution strategy if known. Planned is not executed. Unknown applicability is not an exclusion. Do not use developer rank or diff size as a substitute for risk. Include required human checks when known; disclose unknown policies.

## Internal planning record

Load the [agent](agent-protocol.md) and [coverage](coverage-protocol.md) protocols now. Create one task per concrete review objective with affected scope, expected invariant, evidence needed, verification method and completion criterion. Map tasks to perspectives and methods; combine overlapping work without losing independent passes for critical objectives. Do not multiply methods by perspectives. Record all six dimensions and all baseline perspectives, including exclusions. Example internal record:

```markdown
## EAR — Initial Assessment
Change / revision: ... | Sources inspected: ...
Intent / system delta: ...

| Dimension | Risk | Reason |
|---|---|---|
| System impact | ... | ... |
| Behavioral change | ... | ... |
| Criticality | ... | ... |
| Complexity | ... | ... |
| Evidence quality | ... | ... |
| Uncertainty | ... | ... |

**Selected mode:** ... — concise rationale.
**Methods:** ... — reason for each selection; relevant omissions.
**Execution strategy:** ... (actual capability; if unknown, say so).

| Perspective | Plan / reason | Initial coverage |
|---|---|---|
| Correctness | ... | NOT RUN |
| ... | ... | ... |

```

## Visible start

Before substantive discovery, show change, mode and reason, main objectives and any material execution limitation in a short running update per the interaction protocol. Keep both matrices available on request. Continue without confirmation.
