## PRD Review: Register an existing VMaaS workload cluster at runtime

**Baseline:** VMaaS target configuration happens during installation → one
provider-admin runtime registration increment.

### Rubric Scores

| Criterion | Score | Notes |
|-----------|-------|-------|
| WHAT (clear need) | 2/2 | Provider-admin registration of one VMaaS target is clear. |
| WHY (justification) | 2/2 | Installation reruns delay tenant VM capacity; the stories explain the operational impact. |
| User-Facing Focus | 1/2 | In Scope prescribes UI and CLI routing through an API. |
| Right-Sized | 1/2 | In Scope repeats two User Stories as requirements. |
| Testability | 2/2 | Registration, errors, and credential updates are observable. |
| **Total** | **8/10** | **PASS** |

### Verdict: PASS

The increment is coherent, but In Scope needs to state its boundary once.

### Findings

#### Critical (must fix — zero-scored criteria)

None.

#### Important (should fix)

1. In Scope repeats readiness, actionable errors, and credential updates from
   User Stories. Keep the first coverage bullet and remove these duplicates.
2. "The UI and CLI route registration through the workload-cluster API"
   prescribes implementation. Move routing to the design EP.

#### Suggestions (nice to have)

None.

### Criterion Details

The single-target and outside-ACM boundaries add coverage information.
Registration, errors, and credential updates are justified and testable in
User Stories. Their repetition lowers Right-Sized; API routing lowers
User-Facing Focus.
