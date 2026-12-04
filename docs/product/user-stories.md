# CareRoster user stories

P0 builds the end-to-end roster and replacement workflow. P1 completes the MVP after that workflow is stable. Stories are ordered within each priority.

## P0 · Roster and replacement

### US-01 · Sign in and view authorized data (FR-01, NFR-01)

As a nurse, I want to see my published duties and requests so I can plan my week.

- **Given** I have a valid staff session and a duty appears only in a draft, **when** I open my roster, **then** I see my published duties and the draft duty is absent.
- **Given** my staff session or a manager session for another department, **when** I directly request a restricted record or mutation, **then** the server denies it without disclosing the record or changing state.

### US-02 · Set up a department (FR-02, FR-03)

As a supervisor, I want to maintain membership, qualifications and templates so each duty has explicit staffing requirements.

- **Given** I manage Ward A, **when** I save a night template requiring two slots, one with charge qualification, and generate a week, **then** each selected night has two distinct required slots with the saved profiles.
- **Given** a nurse has prior published duties, **when** I deactivate the nurse, **then** history remains visible and future eligibility checks exclude them.

### US-03 · Review and publish a roster (FR-03, FR-04, FR-10)

As a supervisor, I want to check assignments and publish a weekly roster so staff get a dependable schedule.

- **Given** an overnight duty intersects an assignment in the next week, **when** I try to assign the same staff member, **then** CareRoster rejects the assignment and identifies the conflict.
- **Given** a draft contains a hard conflict after data changes, **when** I publish it, **then** publication fails and the latest published roster remains intact.
- **Given** a draft has one vacant required slot and no hard assignment conflicts, **when** I acknowledge the shortage with a reason and publish, **then** the shortage stays visible, the reason appears in audit history, and affected staff receive notifications. Without an acknowledgement, publication is blocked.

### US-04 · Open a sudden absence vacancy (FR-05, FR-10)

As a supervisor, I want to record a sudden absence so I can start finding coverage.

- **Given** a future published duty has an assignee, **when** I record their absence for the duty, **then** the assignment is withdrawn, the required slot is vacant, and the roster, shortage count and audit history reflect the change.

### US-05 · Compare eligible replacements (FR-06, FR-09)

As a supervisor, I want to see why candidates qualify and how they rank so I can explain my choice.

- **Given** a night vacancy and two eligible nurses with unequal recent night counts, **when** I request recommendations, **then** the nurse with fewer nights ranks first even if they have more scheduled hours, and the result displays both inputs and the lookback window.
- **Given** candidates with expired qualifications, unavailable intervals, overlaps or insufficient rest, **when** recommendations are generated, **then** those candidates are excluded with the applicable reasons. If all are excluded, no offer can be created and the vacancy remains visible.
- **Given** identical ranking inputs and an unchanged roster, **when** I repeat the request, **then** both responses use the same stable tie-break.

### US-06 · Offer, accept and confirm coverage (FR-07, FR-10)

As a nurse, I want to accept a replacement offer before a supervisor confirms my assignment.

- **Given** a manager sends me a valid offer, **when** I accept, **then** the offer awaits confirmation and the slot remains vacant until the manager confirms.
- **Given** my acceptance and continued eligibility, **when** the manager confirms, **then** my duty appears on the roster, the shortage count decreases by one, and a notification and audit record capture the outcome.
- **Given** I become unavailable before confirmation, **when** the manager confirms, **then** the update fails with a current explanation and the vacancy remains open.
- **Given** concurrent confirmation attempts for the same accepted offer, **when** both requests finish, **then** the roster contains one replacement and exactly one confirmation audit event and notification for the recipient.

## P1 · Complete the MVP

### US-07 · Request time away (FR-05, FR-10)

As a nurse, I want to submit leave or unavailability and see the decision.

- **Given** I request time intersecting a future published duty, **when** the supervisor opens the request, **then** they see the affected duty and the roster remains intact while the request is pending.
- **Given** the supervisor approves the request, **when** the decision commits, **then** the requested interval blocks assignments, every intersecting future published duty opens a vacancy, and I see the decision. If the supervisor denies the request, duties are preserved.

### US-08 · Request a duty swap (FR-08, FR-10)

As a nurse, I want to trade duties with a consenting colleague and receive a clear decision.

- **Given** we each hold a future duty and my colleague consents, **when** the supervisor approves and both proposed assignments pass validation, **then** both assignees change in one transaction and both staff receive the result.
- **Given** one resulting assignment fails the rest check, **when** the supervisor tries to approve, **then** both original assignments remain and the failure reason is visible.

### US-09 · Review workload and history (FR-09, FR-10)

As a supervisor, I want to review scheduled burden and changes so I can understand the roster over time.

- **Given** published history covers only part of the preceding 28 days, **when** I open analytics, **then** I see each staff member's scheduled hours and night counts, the date window, and an incomplete-history indicator.
- **Given** a replacement was confirmed, **when** I review the department's history, **then** I can identify the actor, affected slot, timestamp and prior and resulting assignee.

### US-10 · Use CareRoster on a phone (NFR-03, NFR-04)

As a nurse, I want to open CareRoster from my phone and know when connectivity prevents an action.

- **Given** a supported mobile browser and secure origin, **when** I install the app and open it at 360 px width, **then** I can navigate to my duties and offers without page-level horizontal scrolling.
- **Given** I previously signed in and lose connectivity, **when** I reopen the app, **then** I see an offline state, roster and offer data are absent from the offline cache, and writes are unavailable until reconnection and a fresh authenticated fetch.
