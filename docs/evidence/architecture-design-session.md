# Architecture and experience design · 2026-12-05

Starting revision `a2b06792f1b7c0f1540b2f119e2862376f884da8` on the local work branch. Scope covers FR-01–10, NFR-01–06, US-01–10 and risks R-01–10. User-confirmed model, reasoning effort and external review are pending. The [phase log](phase-log.md) records the phase commit after it exists.

## Task prompt

```text
Act as a senior software architect, database designer,\
API architect, and healthcare SaaS UX designer.\
\
Follow AGENTS.md, the approved product requirements,\
and the implementation plan.\
\
Design CareRoster as a modular monolith suitable for\
a solo developer and a one-month MVP.\
\
BACKEND ARCHITECTURE\
\
Separate API routers, schemas, domain models, business\
services, persistence, authentication, scheduling rules,\
and tests.\
\
Keep the scheduling engine independent of FastAPI and\
the frontend so it can be tested in isolation.\
\
DATABASE DESIGN\
\
Design entities and relationships for:\
\
\- Organizations.\
\- Departments.\
\- Users and staff profiles.\
\- Roles.\
\- Qualifications and staff qualifications.\
\- Shift templates.\
\- Rosters and shift instances.\
\- Staffing requirements.\
\- Shift assignments.\
\- Staff availability.\
\- Leave requests.\
\- Swap requests.\
\- Replacement requests.\
\- Organization scheduling policies.\
\- Notifications.\
\- Audit logs.\
\
Define primary keys, foreign keys, constraints, indexes,\
ownership, status transitions, and deletion behavior.\
\
Support organization isolation even though the MVP\
demonstrates one organization.\
\
Use timezone-aware timestamps and explicit organization\
timezones. Account for overnight shifts that cross midnight.\
\
SCHEDULING ARCHITECTURE\
\
Separate hard eligibility constraints from soft\
ranking preferences.\
\
Hard constraints should include:\
\
\- Active employment.\
\- Correct qualifications.\
\- Authorization to work in the department.\
\- Staff availability.\
\- Approved leave.\
\- Overlapping shifts.\
\- Configured rest periods.\
\- Workload limits.\
\
Soft preferences may include:\
\
\- Workload balance.\
\- Night-duty distribution.\
\- Weekend-duty distribution.\
\- Staff preferences.\
\
Design deterministic tie-breaking and explanation codes.\
\
All illustrative policy values must be configurable\
rather than presented as universal healthcare or\
legal standards.\
\
API DESIGN\
\
Define versioned REST endpoints, request and response\
schemas, filtering, pagination, validation errors,\
authorization rules, and concurrency protections.\
\
Define state machines for:\
\
\- Draft and published rosters.\
\- Leave requests.\
\- Shift swaps.\
\- Replacement requests.\
\
UI/UX DESIGN\
\
Design a professional healthcare SaaS interface with:\
\
\- Desktop manager sidebar and dashboard.\
\- Weekly interactive roster.\
\- Staff and department management.\
\- Leave and swap approval queues.\
\- Coverage alerts.\
\- Replacement recommendation panel.\
\- Fairness analytics.\
\- Notification center.\
\- Mobile-first staff dashboard.\
\- Upcoming shifts and request screens.\
\
Include responsive layouts, loading states, empty states,\
validation errors, keyboard interactions, and accessibility.\
\
Never rely on color alone to convey staffing shortages.\
\
DELIVERABLES\
\
Create the following under docs/architecture and docs/design:\
\
\- System architecture documentation.\
\- Mermaid architecture diagrams.\
\- Entity relationship diagram.\
\- API contracts.\
\- State machine diagrams.\
\- Frontend route map.\
\- Screen descriptions.\
\- UI wireframes.\
\- Architecture decision records.\
\
Document trade-offs and explain why this architecture\
fits the project scope.\
\
Do not implement application features yet.\
\
Review the design for unnecessary complexity, unsafe\
scheduling assumptions, and missing requirements.
```

## Artifacts and review

The cloud terminal and repository inspection established the scope and baseline. Edits add a system overview, data model and ER diagram, scheduling specification, workflow diagrams, API contract and OpenAPI file, ADRs and a design review under `docs/architecture`. The engineering baseline links to the new index. `docs/design` contains the route/screen specification and self-contained HTML wireframes. Evidence edits include this session, the phase log, traceability and model decisions.

The project owner requested organization isolation, configurable policy values, workload checks and documentation-only delivery. Solo design review selected an organization writer lock, open-vacancy lineage protection, a cross-ward leave impact preview with redaction, and local-week caps when configured. These are design choices awaiting implementation and stakeholder review. [Review findings and planned verification](../architecture/design-review.md)

## Observed verification

Working directory for the checks was the repository root. Inputs were the design files and synthetic wireframe data. Temporary validation tools and output were kept outside the checkout. No build dependencies were added.

- Validated `docs/architecture/openapi.yaml` with `@apidevtools/swagger-parser` 12.1.0 using `node -e "require('/workspace/work/node_modules/@apidevtools/swagger-parser').validate('docs/architecture/openapi.yaml').then(s=>console.log(s.info.title,s.openapi,'valid')).catch(e=>{console.error(e);process.exitCode=1})"`. Exit 0, OpenAPI 3.0.3 valid.
- Ran `python /workspace/work/check_design.py`. The check resolved 58 local Markdown links and their anchors; inspected unique operation IDs, path parameters, mutation headers and the JSON error example; and rendered all nine Mermaid blocks using Mermaid 11.12.2. It loaded the HTML in Chromium 156.0.8078.79 at widths 360, 768 and 1440, checked page width, section links, keyboard navigation to the vacancy, explicit shortage text and the roster/agenda breakpoint. The contract contained 47 paths, 57 operations and 64 schemas. Exit 0 after recovery described below.
- The first npm setup attempt could not write to the default cache. Installing into the temporary workspace with a writable cache succeeded. The first browser check rendered the diagrams but the managed browser blocked direct file URLs. Loading the same local HTML into the headless page with Playwright succeeded. Desktop and phone screenshots were visually reviewed.
- Git whitespace checks for tracked and staged changes used `git diff --check` and `git diff --cached --check`. Both exited 0.
- Application build, database migrations and concurrency suite, service permission tests, Playwright application journeys, PWA installation/offline verification, accessibility audit and performance benchmarks are unrun pending scaffolding. Wireframe checks exercise a design artifact only. Human review of policy defaults and clinical workflow remains pending.
