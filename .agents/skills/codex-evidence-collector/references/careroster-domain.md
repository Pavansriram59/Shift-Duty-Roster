# CareRoster domain evidence

Use [requirements](../../../../docs/product/requirements.md), [MVP scope](../../../../docs/product/mvp-scope.md) and [scheduling design](../../../../docs/architecture/scheduling.md) to establish the rule and whether it applies. Cite the source, decision, synthetic fixture, boundary case, expected result and observed test or manual result. Record gaps if a rule is proposed, deferred or unverified.

| Area | Evidence to look for when relevant |
| --- | --- |
| Shift times and workload | Overnight normalization, half-open overlap and touching boundaries, rest at and below threshold, local-week and cross-week behavior, configured rest or weekly workload limits when in scope. |
| Qualifications and staffing | Tag and expiry validation through shift end, department-qualified staffing minimums and skill-mix coverage, shortage visibility and reasoned acknowledgement. |
| Replacements and swaps | Candidate exclusions, explainable ranking and deterministic ties, empty pools and consent; stale eligibility; both proposed duties validated together for swaps. |
| Concurrency and persistence | Competing approvals, transaction rollback, retries, a single assignment outcome and atomic updates to roster, notification and audit state. Cite the actual database and test scenario. |
| Authorization and audit | Organization boundaries where applicable to scope, department and object isolation, scoped reads, guarded writes, and authorized audit access with actor, time and action. |

CareRoster uses synthetic workforce data. Attribute illustrative hospital policy to its prototype source. Record verified legal or clinical requirements only with an approved source and applicable scope. Follow the [prototype disclaimer](../../../../docs/product/problem-statement.md#prototype-disclaimer) and avoid claims of clinical validation or legal certification.
