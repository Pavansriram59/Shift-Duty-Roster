# Scheduling and explanation contract

The engine receives ordinary Python domain values and returns decisions. A recommendation can explain a vacancy without reserving a person or promising a safe assignment at confirmation.

| Pure operation | Inputs | Output |
| --- | --- | --- |
| resolve_occurrence | template wall times, local start date, end-day offset, IANA zone | Two UTC instants or a time validation error |
| evaluate | staff, slot, policy, explicit decision instant, proposed schedule after removals, qualification and block evidence | Eligible flag and all applicable hard reason codes in table order |
| rank | eligible staff and their published history, vacancy kind, policy and history window | Sorted candidates, numerical inputs, window completeness and rule version |
| coverage | required slots, assignments and evaluation results | Required, qualified-filled and missing counts plus slot IDs and causes |
| assess_swap | two current assignments, hypothetical exchange and same snapshot | Two decisions keyed by destination slot. Throw away the proposal if either fails. |

The persistence adapter loads an organization's evidence for the needed date range across all departments. Services supply the actor and control which fields can be returned. The engine consumes immutable snapshots, has no query methods and never mutates a roster. Use the same evaluation for manual assignment, generation checks, publication, offer and confirmation.

## What counts as work

1. Interpret weeks in the configured IANA zone, Monday to the next Monday. A shift belongs to its local start week. Resolve the end on the local start date plus the template's end-day offset **before** converting either endpoint to UTC. Reject nonexistent or ambiguous wall times with `LOCAL_TIME_INVALID`. Keep the entered values for correction. Seed a non-DST zone.
2. Use minute-aligned endpoints in the MVP. A shift occupies `[s,e)`. Two intervals overlap when `s1 < e2 && s2 < e1`. Subtract UTC instants for elapsed work and rest. Split a duty by intersection when summing hours in a window, including a duty that starts before the window. Adjacency passes overlap but still has to pass rest.
3. For a published action, load assigned rows on the current published revisions across the organization. For a draft, substitute that draft for the publication of the same department/week, preserving every other publication and including the other assignments in the draft. Ignore unrelated drafts. Remove the old assignment for an edit and both originals for a swap. Validate each destination against the **entire proposed result**. At publication, validate all assignments together, including neighbors just outside the roster week. An assignment under test never conflicts with itself.
4. At evaluation, require the profile, department and all mandatory evidence to cover the full duty. An expiry equal to the exclusive shift end passes. A date-only “valid through” entry resolves to the next local midnight as the exclusive end. Resolve ambiguous local boundaries explicitly or reject. Revoked evidence covers only the interval preceding revocation.
5. Vacancy actions target a future published slot. A sudden absence withdraws the current assignment and records an absence block for that nurse and interval. Earlier absentees remain ineligible even if subsequent replacement attempts fail.

## Hard eligibility

| Stable code | Condition for exclusion | Supervisor-facing explanation |
| --- | --- | --- |
| EMPLOYMENT_INACTIVE | Inactive staff or employment interval does not contain the duty | Employment does not cover this duty. |
| DEPARTMENT_UNAUTHORIZED | No active effective membership in the duty department | Department authorization does not cover this duty. |
| QUALIFICATION_MISSING | Any required tag has no attestation | Required qualification missing. Show permitted tag labels. |
| QUALIFICATION_EXPIRED | Evidence exists but does not cover the full interval | A required qualification is outside its validity period. |
| ABSENT_ASSIGNEE | Recorded absence for the person at this slot or overlapping duty | Staff member was recorded absent for this duty. |
| UNAVAILABLE | Declared or approved unavailability intersects | Unavailable during this duty. |
| APPROVED_LEAVE | Approved leave block intersects | Approved time away overlaps the duty. |
| SHIFT_OVERLAP | Any resulting committed duty intersects | Conflicting duty. Show times only within the reader's scope. |
| REST_TOO_SHORT | Elapsed gap before or after a non-overlapping neighbor is below policy minimum | Show permitted actual and required rest in minutes. |
| WORKLOAD_LIMIT | Resulting scheduled minutes exceed a configured weekly cap in any touched local week | Projected weekly minutes exceed the configured limit. |
| WORKLOAD_UNKNOWN | A cap is enabled and the required workload inputs are unavailable | Workload limit could not be verified. |

An active and authorized workforce provides the candidate pool. The manager's exclusion list may also include inactive/ended members already visible in that department. Never enumerate the whole organization's workforce to explain why other people are ineligible. Approved leave and approved unavailability create their respective block types, distinguished by the linked request's kind. Pending leave is advisory. Missing or failed snapshot queries fail the operation; an empty availability query that **succeeded** means there are no declared blocks. This negative-availability model does not establish a person's willingness to work. Staff acceptance supplies consent for a replacement.

## Configured policy and burden

A seed/setup operation installs a versioned policy per organization. The Phase 1 demo uses a fictional minimum rest of 600 minutes and a 28-local-day lookback. Validate nonnegative rest, a positive lookback, positive weekly cap when present, and a known ranking rule version. Use a Monday week and phase-one ordering for this release. Store these choices as policy data, including shift-kind order keys. An organization can configure a weekly limit in elapsed minutes; leave it unset in the Phase 1 fixture until an owner supplies one. An unset cap disables that check and is labeled in policy details. Never infer a contractual ceiling or a healthcare standard. Changes are an audited setup operation, with a new immutable policy version. A manager policy editor is deferred.

The cap evaluates the sum of scheduled elapsed minutes of the **resulting** duties intersecting each touched Monday week, across departments. Exactly the limit passes. Configured limits always bind manual assignment, publishing, offers, confirmation and both halves of a swap. Current roster records are the scope of this prototype. Completeness for a cap requires a successful load of all applicable committed schedules and the candidate's proposed work; an unpublished future period has zero committed minutes until it is published and checked. External employment and unscheduled work are unknown.

For each candidate compute the interval from local midnight D minus N calendar days to local midnight D, where D is the vacancy's local start date and N is the organization's lookback. Count published night assignments whose local starts are in that interval. Sum intersecting scheduled minutes on current published assignments, excluding withdrawals. Preserve integer minutes for sorting and display hours only after sorting.

| Vacancy kind | Ascending comparison tuple | Explanations shown |
| --- | --- | --- |
| Night | prior night count, prior scheduled minutes, stable staff UUID | FEWER_NIGHTS, FEWER_SCHEDULED_MINUTES, STABLE_ID_TIEBREAK |
| Day or evening | prior scheduled minutes, prior night count, stable staff UUID | FEWER_SCHEDULED_MINUTES, FEWER_NIGHTS, STABLE_ID_TIEBREAK |

Use unsigned UUID byte order for the final key. For the first candidate show the ordering rule and inputs. For each later candidate identify the first differing key against the preceding candidate. Record the effective policy, evaluation instant, window, observed inputs, completeness, selected rank and any departure reason at offer time. Re-evaluate hard eligibility at confirmation using current policy. A changed rank alone does not revoke consent. Weekend counts, FTE normalization and explicit staff preferences are possible later soft keys and have no effect on the MVP order. Hard failures never enter ranking.

Calculate history completeness by local calendar day, checking current publications for the staff member's effective department memberships. A published empty week provides evidence of zero scheduled work. Missing weeks or membership history yield an incomplete flag and observed-day count. Mark partial results prominently and rank on observed inputs as the prototype rule specifies. For workload analytics, report the selected department's scheduled work only, per person for the preceding window. For replacement ranking, incorporate all authorized work internally and disclose aggregate scheduling inputs only. Avoid interpreting lower scheduled hours as greater capacity or a clinical fairness measure.

**Fictional Friday example.** Ward A's 22:00–06:00 shift has a charge slot and a general slot. After the charge assignee reports absent, coverage is 1/2. A duty ending at 16:00 leaves 360 minutes of rest and fails a configured 600-minute threshold. Priya has one prior night and 4,800 minutes. Sam has three and 3,840. Priya ranks first on nights. Choosing Sam requires a non-sensitive selection reason. An accepted offer still leaves coverage at 1/2. A confirmed assignment restores 2/2 only if both assignments qualify. If Priya becomes unavailable after acceptance, confirmation returns her current exclusion code, closes the stale offer and leaves 1/2 visible.

## Boundary fixtures for implementation

| Case | Expected observation |
| --- | --- |
| Sun 22:00–Mon 06:00 with a Mon 05:00 duty in another ward | Overlap even across two roster weeks. Authorized reader gets a redacted conflict. |
| Adjacent intervals, actual rest equal to minimum, minimum minus one minute | Adjacency passes overlap. Rest passes at equality and fails one minute short. Check both neighbors. |
| Template wall time falls in DST gap or repeated hour | Generation fails atomically. Unambiguous overnight endpoints spanning a clock change use actual elapsed minutes. |
| Two tags, one expires mid-duty; unavailable interval starts exactly at duty end | Qualification fails. Touching block does not exclude. |
| Weekly cap reached exactly; overnight duty straddles Monday | Exact limit passes. Attribute each minute to the correct local week. |
| Identical night and minute counts, reordered input, partial loaded history | Stable order, explicit UUID tie-break, partial-history label. |
| No eligible candidate or two competing vacancies for one person | Vacancy remains visible. Second serialized confirmation re-evaluates the first assignment. |
| Swap passes for the first nurse only | Neither assignment changes. Both staff see the terminal outcome. |
