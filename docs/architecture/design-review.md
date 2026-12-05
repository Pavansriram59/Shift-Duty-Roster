# Design review and verification gates

**Disposition.** The design supports the two-session absence-to-confirmation demonstration within the existing four-week plan. The highest-risk dependency is the shared transaction for eligibility, vacancy ownership and consent. Build and exercise it with real PostgreSQL connections in week two. This review evaluates the design only. Implementation results and stakeholder approval remain pending.

| Review finding | Design resolution | Evidence to collect at implementation |
| --- | --- | --- |
| A slot-level lock alone allows a nurse to fill two simultaneous vacancies. | All eligibility writers take the same organization lock, including leave, qualifications and publication. Check the candidate again inside it. | Confirm two vacancies for the same person concurrently; assert one eligible outcome, current coverage and exactly-once recipient events. |
| A new publication could erase a live absence, bypass an active offer or rewrite the past. | Compare the base live version, preserve started duties, and protect open live vacancy lineages on republish. A new revision invalidates consents tied to old physical rows. | Edit draft, record absence, attempt publish; rebuild then try to fill the live vacancy through draft publication. Both attempts must fail. |
| Approval of leave in one ward can expose another ward or leave its duty covered in error. | Review owner is the home department. Expose only permitted details and an additional count. Approve all mandatory withdrawals in one transaction. | Two-ward leave, changed impact token, injected failure on second notification and rollback of both withdrawals. |
| A hard conflict could be mistaken for an acknowledgeable gap. | Only vacant required slots may be acknowledged. Assigned hard conflicts block publication. Calculate coverage from qualified slots. | Expired qualification and one vacancy together; supplying a reason still fails publication. |
| Overnight shifts distort rest and workload at a local week boundary. | Use UTC elapsed minutes and half-open intervals. Include published neighbors, split weekly minutes and reject ambiguous template instants. | Exact rest, minute below, touching endpoints, DST gap/fold and Sunday overnight crossing Monday. |
| Published schedules measure scheduled burden only. Missing history and local policies can mislead. | Show range, completeness and both ranking inputs. Display policy version. The weekly cap is inactive until configured. | Verify the Phase 1 fixture, incomplete history, stable tie and cap just at/over its limit. |
| Approval can outlive consent, or a retry could issue a second notification. | Each command has a version and retry key. Both peer/manager guards and a current database clock apply at commit. | Stale and expired offers, withdrawn swap consent, replay after response loss, rollback on notification error. |
| A nurse may see a draft or another account's work through a shared phone. | Published-only self projections, server-side object authorization, empty offline shell, fresh fetch on reconnect and identity change. | Direct cross-organization, cross-ward and cross-user probes in API tests; logout and reopen PWA offline. |
| An excessive feature set would displace the core demonstration. | One deployment, one PostgreSQL database, one lock convention, bounded queries and read-time coverage. Use the same slot and rules for draft, offer and swap. | Deliver the P0 path by week two. Defer float pools, recurrence, alternate fairness weights, analytics warehouse, push, policy editor and automatic merging. |

## Coverage of the approved requirements

| Gate and requirements | Design artifact and acceptance target |
| --- | --- |
| Week 1 · FR-01, NFR-01/02/06, US-01 | Session and object-scoped projections in the [HTTP contract](api-contract.md). Pre-provision synthetic accounts, verify CSRF, direct access, clean bootstrap and migrations. |
| Week 1 · FR-02/03, US-02 | [Data model](data-model.md) and template/slot DTOs. Verify all-tag coverage, deactivation history and template snapshots. |
| Week 2 · FR-04/05/10, US-03/04 | [Revisions and workflows](state-machines.md). Publish with a reasoned shortage, preserve live duties while drafting and open the charge vacancy after absence. |
| Week 2 · FR-06/07, US-05/06 | [Pure rules](scheduling.md) and [wireframes](../design/wireframes.html). Rank Priya ahead of Sam, keep consent provisional, recheck on confirmation and handle zero eligible candidates. |
| Week 3 · FR-05/08, US-07/08 | Preview all affected duties and approve time away atomically. Check both sides of a swap with both original assignments removed. |
| Week 3 · FR-09/10, US-09 | Windowed burden, incomplete history, scoped before/after audit and per-recipient unread state. Review department-only and cross-department projections. |
| Week 3 · NFR-03/04, US-10 | [Screen behavior](../design/screens.md). Exercise 360 px, desktop keyboard, install, offline reopen, reconnect and shared-device identity change. |
| Week 4 · NFR-05/06 | Warm up then measure 30 recommendation requests on two wards, 50 staff, four weeks; report hardware and p95 against the under-two-second target. Rehearse the synthetic two-session workflow under two minutes three times. |

## Decisions requiring human validation

The nursing operations lead owns validation of qualification authority, coverage minima, workload limits, rest and escalation. Supervisors and nurses should review consent deadlines, the leave reviewer's cross-department side effects and the interpretation of partial history. IT and privacy reviewers own any future real retention or shared-device policy. The solo developer owns performance measurement, transactional fault injection, manual assistive-technology checks and clean-checkout verification at the gates above. The [risk register](../product/risk-register.md) and [prototype disclaimer](../product/problem-statement.md#prototype-disclaimer) apply throughout.
