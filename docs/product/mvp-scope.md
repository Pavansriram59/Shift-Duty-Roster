# CareRoster MVP scope

## Feature boundaries

| Scope | Included |
| --- | --- |
| MVP | One hospital, nursing staff, two seeded departments, department-scoped manager and staff roles, qualification tags, availability and leave, weekly drafts and publication, overlap and rest checks, coverage shortages, explained replacement ranking, staff consent and manager confirmation, one-for-one swaps, 28-day workload summaries, in-app notifications, audit history, responsive installable PWA, and a reproducible synthetic demo. |
| Stretch | Cross-department float pools, configurable ranking and rest policies, recurring availability, FTE-normalized fairness views, export, and browser push. Pursue only after MVP verification and submission materials. |
| Out of scope | Automatic roster optimization or assignment, emergency override, cross-hospital tenancy, patient data, acuity-driven staffing, HR or payroll integrations, real credential verification, offline roster storage or writes, and production or compliance certification. |

Use one deployable web application and one relational database. Keep the scheduling and ranking rules in a testable domain module and enforce decisions server-side. Represent staff roles and qualifications independently so the model can later accommodate doctors or technicians. Use the same database engine locally and in the release to make transactional tests representative.

## Four-week delivery plan

| Week | Deliverable and exit check |
| --- | --- |
| 1 | Product analysis, policy decisions, repository guidance, synthetic data, identity and department isolation, templates and weekly draft. Verify managers and staff see the intended records. |
| 2 | Publication, coverage checks, late absence, recommendations, offers, and confirmation. Verify the P0 scenario end to end, including a stale confirmation. |
| 3 | Leave, swaps, workload summaries, audit review, notification inbox and PWA. Verify the core journey on mobile and desktop. |
| 4 | Freeze scope, run acceptance and concurrency checks, prepare the runnable release or live demo, rehearse the scenario and assemble evidence. Reserve the final two days for release fixes and documentation. |

Use vertical-slice commits that reviewers can follow. Add AGENTS.md before implementation for workflow, test commands and domain invariants. Publish the public repository and deliver a live URL or reproducible tagged release with setup and demo instructions. Capture evidence as work happens using sanitized prompts or excerpts, linked commits and verification results. Record the actual Codex model and reasoning effort when visible and mark unavailable values explicitly. Use deeper reasoning for rule design and concurrency, with a faster model or lower effort for routine edits when available.

| Judging weight from the brief | Planned evidence |
| --- | --- |
| Lifecycle coverage · 30 | Product decisions, architecture, implementation slices, tests, release and retrospective |
| Codex capabilities · 25 | Repository inspection, edits, test execution, failure diagnosis and a documented review loop |
| Model discipline · 20 | Actual model and effort per significant task, selection rationale, and examples of human verification |
| Engineering craft · 15 | Authorization tests, boundary tests, atomic updates and reproducible setup |
| Problem value and originality · 10 | Explained ranking, exclusion reasons and human approval in a timed staffing scenario |

## Success criteria

- Pass every P0 and P1 acceptance scenario in the release candidate. Verify one complete replacement, leave approval with a vacancy, and a two-party swap.
- Pass every case in a rules suite covering overnight overlaps, touching intervals, rest at and below the threshold, qualification expiry, unavailable staff, stable ties, stale offers, and empty candidate lists. Verify concurrent writes produce a single outcome.
- Complete the scripted absence-to-confirmation path in under two minutes in three consecutive rehearsals using seeded data and two authenticated sessions. Measure from saved absence to updated roster. This is a demo target. Report operational improvement only if compared with a measured baseline.
- Meet the response-time target in NFR-05 and run the mobile, keyboard, offline and clean-checkout checks in the requirements.
- Trace all five judging areas to specific artifacts and finish a public repository with meaningful commit history, AGENTS.md, a Codex Evidence Pack, and a live URL or runnable release.

## Demonstration scenario

Use a fictional Ward A and a Friday 22:00–Saturday 06:00 charge-qualified slot with a second, already covered general slot. The manager publishes the roster and records the charge nurse's sudden absence. Coverage drops from two of two to one of two. The recommendation list excludes candidates who lack the charge tag, have approved leave, overlap the duty, or ended a prior duty at 16:00 and fall short of 10 hours of rest.

Two candidates remain. Priya has one prior night and 80 scheduled hours. Sam has three prior nights and 64 hours. Priya ranks first because night count leads for a night vacancy. The manager offers Priya the duty, Priya accepts from the staff account, and the manager confirms. Show coverage restored to two of two, Priya's published duty and notification, and the audit trail. Reset the seed to demonstrate the alternate route by adding an unavailability interval after acceptance. Confirmation should then fail and the vacancy should remain open. Use committed automated cases to demonstrate repeatability of edge conditions.

## Open decisions for review

| Decision | Recommended prototype default | Validate with |
| --- | --- | --- |
| Coverage and shortage authority | Minimum qualified slots per shift. Manager can publish with a recorded acknowledgement. Show gaps until resolved. | Nursing operations lead and supervisors |
| Rest and working limits | Use a fictional 10-hour rest fixture. Defer contractual limits and emergency exceptions pending local policy. | Nursing operations lead |
| Qualification authority | Department manager attests tag and expiry. Require all slot tags through shift end. | Nursing operations lead |
| Candidate pool and consent | Same-department candidates, one active offer, staff opt-in, manager confirmation. Escalate an open vacancy through existing procedures. | Supervisors and staff |
| Fairness and part-time work | Report 28-day scheduled hours and night counts. Use the documented ranking and stable tie-break, and disclose incomplete history. | Staff and supervisors |
| Leave already on the roster | On approval, open affected future vacancies immediately and tell the manager before approval which duties are affected. | Supervisors and staff |
| Time and rota conventions | Monday start in one hospital time zone. Use a non-DST zone for demo data. Confirm calendar conventions and ambiguous-time handling before changing them. | Nursing operations lead |
| Data access and retention | Synthetic records, pre-provisioned accounts, narrow department and staff permissions, and resettable demo history. Define real deployment retention only after privacy review. | IT and privacy reviewers |
| Release path | Prefer a live synthetic demo once reset and access controls are reliable. Keep a runnable tagged release as the fallback. | Project owner |
