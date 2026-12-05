# Routes, screens and accessible interactions

The manager starts with the wards and time period they supervise. A nurse starts with the next published duty and anything awaiting their consent. Use the organization name and zone consistently, especially on shared devices. The [wireframe sheet](wireframes.html) shows sample layouts with fictional data. The [API contract](../architecture/api-contract.md) defines the source and authorization of each view.

## Frontend route map

```mermaid
flowchart TD
    Entry[Sign in] --> Session{Current capabilities}
    Session --> Manager[Manager overview]
    Session --> Staff[Staff home]
    Manager --> Planning[Weekly roster and coverage]
    Manager --> Directory[Departments, staff and templates]
    Manager --> Queue[Leave and swap approvals]
    Manager --> Insight[Workload and audit]
    Planning --> Detail[Duty and slot detail]
    Detail --> Panel[Replacement recommendations and offer]
    Staff --> Upcoming[Upcoming duties]
    Staff --> Requests[My requests and offers]
    Requests --> Consent[Offer response or swap consent]
    Manager --> Inbox[Notification center]
    Staff --> Inbox
```

| Route | Main content, action and response |
| --- | --- |
| `/sign-in` | Organization, login and password with proper autocomplete, generic invalid-credentials message, [prototype disclaimer](../product/problem-statement.md#prototype-disclaimer). On success choose an authorized landing view. A dual-role user can switch workspaces. |
| `/manage` | Desktop sidebar, department filter, this week's coverage, unfilled qualified slots, open offers and approval queues. Show a count only when computed over the entire scoped result. Otherwise show a short recent list and “View all”. Each item opens the affected slot or request. |
| `/manage/rosters?department=&week=&view=` | Previous/next week, week picker, zone, Draft/Published selector, template generation and review/publish. Day headers, shift rows and per-profile slots. Click a slot or its text button to open details. A draft editor can assign or clear. Staff visibility and publication timestamp are explicit. |
| `/manage/rosters/:revisionId/slots/:slotId` | Detail drawer with dated start/end, time zone, requirements, assignee and coverage. On a published duty use “Record absence”, preview the withdrawal, then confirm. On a vacancy use “Find replacement”. The drawer becomes a full page on a phone. |
| `/manage/coverage` | Sorted gap list by week, department and publication state, with required profile, missing count, duty time and current offer state. Open the exact affected slot. Historic acknowledged shortages retain their label. |
| `/manage/slots/:slotId/replacement` | Show current coverage, eligibility counts, policy and window, then eligible rank, nights, scheduled hours and incomplete history. Expand permitted exclusion codes. Any eligible candidate can be selected. Below rank one require a controlled reason. Preview, send offer, then show awaiting response or awaiting confirmation. Confirmation always uses a fresh server check. |
| `/manage/departments`, `/manage/departments/:departmentId` | Select an authorized department. Edit name and archive status, review active memberships, browse templates and their required slots. Show staffing impact before archive. Setup provisions new departments and access grants. |
| `/manage/staff`, `/manage/staff/:staffId` | Search department roster, filter active/ended, open profile with employment, job, scope, attested qualifications/expiry and explicit availability blocks. Show which department membership can be edited. Reconfirm immediate unavailability and deactivation with their effect on future duties. Keep history readable. |
| `/manage/departments/:departmentId/templates` | List and edit shift kind, local start/end and “Ends next day”, qualification profiles and minimum counts. Show expanded slot preview and first/last date. Surface ambiguous time errors on generation. |
| `/manage/approvals?tab=leave\|swaps`, `/manage/approvals/:kind/:id` | Queue with age, interval, consent and state. Leave detail lists affected future duties, a count of additional duties outside scope, draft impacts and explicit approval consequence. Swap detail shows both before/after assignments with peer consent. Approve/deny uses a deliberate button and inline result. |
| `/manage/workload` | Department and as-of date. Show preceding local date window, scheduled hours, night-duty count and observed days per person. Accessible sortable table with text sort direction. Missing history gets “Partial · 15 of 28 days” or equivalent actual values. Link to the policy that defines ordering. |
| `/manage/audit` | Filter authorized department, time interval and action. A timeline item shows actor, UTC instant with local display, duty, controlled reason and changed values. Link to the current duty if still accessible. |
| `/staff`, `/staff/shifts` | Mobile home shows next published duty first, overnight end date and time zone, actionable requests and offers. Shifts is a grouped-by-date list of own upcoming work. Buttons open leave or start a same-department trade. |
| `/staff/requests`, `/staff/requests/new/:kind`, `/staff/requests/:kind/:id` | Tabs for leave, swaps and offers. Leave form selects type and interval. Swap form starts from an owned duty, shows the coworker name and future duty details permitted in that ward, then previews the trade. Offer detail shows duty, deadline, Accept/Decline and “Manager confirmation required”. Display every terminal result with its safe reason. |
| `/notifications` | Recipient inbox with unread text and timestamp. Open a permitted destination, mark read, handle revoked access with an unavailable message. Use generic text outside authenticated views. |
| `/offline` | Public shell with reconnect control. Discard protected screens from memory on disconnect. Resume via fresh session and authorized view reads. No queued mutations. |

Angular route guards select a workspace for convenience. Refreshing a bookmarked URL, following a notification or guessing an ID must pass the same API authorization. Preserve authorized filters in the URL, including local roster week. The back button closes a deep-linked detail view and returns to its filtered list. On a direct deep link, offer an explicit return to the appropriate list.

## Screen behavior

**Roster.** At desktop width, show all seven days and a sticky day header. Display the actual start and end date in detail and “+1 day” on overnight cells. Group by shift then required profile. Every shortage has text such as “Short 1 · Charge · 1/2 filled”, an icon with a text equivalent and a solid border. The cell opens a labeled action menu. Use a button-based assign flow. Staff views never offer a draft toggle. The publication review lists hard conflicts separately from acknowledgeable vacant slot IDs. Require a new review if the server reports that the version or shortage set changed.

**Replacement.** Keep the vacancy and count in the panel header while comparing candidates. Show the ordering in plain language. “1 night · 80 scheduled hours” explains why Priya leads on a night duty. After sending, replace the action with “Awaiting staff response”. Acceptance changes it to “Accepted · manager confirmation required”. The confirmation result refreshes the grid, detail, coverage and inbox. On a stale decision keep the panel open with the current failure and “Refresh candidates”. When no candidate qualifies, show the exclusions and “Vacancy remains open”; the supervisor can follow their existing escalation process.

**Mobile.** Target 360 px without page-level horizontal scrolling. Use a single-column daily agenda with day selector for the manager roster at narrow widths. Label week and status above it. On tablets collapse the sidebar to a menu and put detail below the roster or in a full-height drawer. On staff phones keep Home, Shifts, Requests and Inbox in reachable navigation with text labels. Place time, department, status and decision deadline before secondary detail. Keep accepting an offer distinct from receiving a confirmed duty. Use 44 px touch targets as a design target and avoid drag-only gestures.

**Forms and asynchronous state.** Reserve space for the next duty or list heading during loading. Mark the region busy and announce “Loading week…” once. On empty data distinguish “No published duties this week”, “No pending approvals”, “No open shortages” and “No eligible candidates”. Offer an action appropriate to the empty view. On network error keep unsent in-memory input while online and provide Retry. After an uncertain submit, retry with the same key. Show a conflict inline with the latest state and refresh button. Missing permission returns to a scoped view. On 401 clear protected data and restore only an authorized destination after sign-in. Never display a success toast until the command commits.

**Keyboard and assistive technology.** Use a skip link, landmarks, one primary heading, labelled fields, proper table headers and visible focus. Tab to roster controls, then a single roving cell button in the interactive grid. Arrow keys move across days and profiles, Home/End move to first/last day in the row, Enter or Space opens the slot. Provide the same actions in a conventional agenda list for screen-reader and touch users. Escape closes menus or dialogs, restores focus to their invoker and leaves unsaved data available where safe. CDK dialog traps focus, labels its title and describes the consequence. Error summary receives focus after a failed submit, links to fields and sets aria-invalid/describedby. Use a polite live region for committed status, an alert for blocking errors, and text plus icon/pattern for shortages, selection and unread state. Target WCAG AA contrast and respect reduced motion. Verify with keyboard, zoom and a screen reader during implementation.

**PWA.** Supply install manifest and icons, HTTPS or localhost and a versioned public-shell cache. Exclude authenticated API traffic from service-worker data groups and browser storage. An installed app that opens offline starts with the empty offline shell. Clear account-specific Signals, list caches and pending HTTP responses on logout or account switch. The next authenticated account fetches its own data.
