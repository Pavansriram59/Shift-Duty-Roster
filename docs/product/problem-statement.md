# CareRoster problem statement

## Problem and opportunity

When a nurse becomes unavailable after a roster is published, the supervisor must find someone qualified and available, account for their existing duties, get consent, and communicate the change before the shift begins. Decisions spread across a roster, leave records, and messages are difficult to reconcile. The same gaps can surface during weekly planning as overlapping duties, uncovered slots, or uneven night-duty distribution.

CareRoster brings scheduling, requests, and coverage decisions into one workflow. Its central question is whether a supervisor can explain who was eligible for a vacancy, why the candidates were ordered that way, and who approved the final assignment.

## Evidence status

- **Established by the project brief.** The initial audience is nursing staff and supervisors at one hospital. The product should be responsive, support PWA installation, and use deterministic recommendations with human approval. The competition has a one-month solo development window and requires a public repository, evidence pack, and runnable deliverable. Competition details are taken from the brief.
- **Workflow hypotheses.** Spreadsheet or paper rosters, calls, and chat may be used together. Supervisors may duplicate checks across systems, staff may miss updates, and recent night duties may be hard to compare. Their frequency and impact at any particular hospital are unknown.
- **Proposed rules.** The thresholds, consent flow, qualification model, and ranking in these documents are prototype defaults. There has been no healthcare staff validation or measurement of operational outcomes.

## Stakeholders and personas

| Persona or stakeholder | Goal | Friction to validate |
| --- | --- | --- |
| Nursing supervisor, primary manager | Publish next week's ward roster and resolve gaps quickly | Has to reconcile availability, qualifications, and conflicting assignments while responding to interruptions |
| Ward nurse, primary staff user | Know the current duty schedule, request time away, and control whether to accept offered work | May receive multiple roster versions or have limited time to respond on a phone |
| Nursing operations lead, policy stakeholder | Ensure coverage rules are applied consistently and decisions can be reviewed | May need to reconcile department practices and escalation authority |
| Hospital IT and privacy reviewers, deployment stakeholders | Limit access and understand where workforce data is stored | Would need to assess identity, device access, retention, and deployment before any real use |

## Current workflow hypothesis

A supervisor gathers availability, checks qualifications and staffing needs, and builds a weekly roster. Staff receive a roster and report conflicts or leave through the usual ward channels. For a late absence, the supervisor searches for substitutes, contacts them, checks other commitments, confirms the replacement, and circulates the revised schedule. Swap requests follow a similar loop. Later reviews depend on recovering prior roster versions and communications. Validate the source of truth and owner at each step through an anonymized walkthrough.

## Proposed user journeys

| Journey | Trigger and steps | Outcome and exception path |
| --- | --- | --- |
| Plan and publish | Supervisor sets up staff, qualifications and staffing needs, instantiates templates, assigns slots, and reviews checks | Staff receive their published duties. Hard conflicts require correction. A shortage can be published with an acknowledgement and stays visible. |
| Request leave or unavailability | Nurse checks duties, submits a date range, and checks status. Supervisor reviews affected duties and decides. | Nurse sees the decision. Approval records the unavailable interval and opens vacancies on affected future duties. A denial preserves assignments. |
| Cover a sudden absence | Supervisor records the absence for a published duty, reviews ranked candidates and exclusion reasons, and sends an offer. Nurse checks the duty and accepts or declines. Supervisor revalidates and confirms. | A confirmed replacement updates the roster, coverage, notifications and audit history. No eligible candidate, a declined offer, or stale eligibility leaves the vacancy open for follow-up. |
| Swap duties | Nurse requests a trade with a colleague. The colleague consents and the supervisor checks both proposed assignments before approval. | Both duties change together on approval. A decline, rejection, or conflict preserves both assignments and returns the outcome to both nurses. |
| Review workload | Supervisor opens the department's rolling workload view and checks scheduled hours, night duties and available history. | Supervisor can investigate the distribution and see the factors that influenced a replacement. Incomplete history is visible. |

## Validation before any pilot

Walk through a recent roster cycle and a late vacancy with two supervisors and three nurses where feasible. Use fictional or anonymized examples. Ask who owns the roster, which qualifications and staffing minima matter, how consent and emergencies work, which burdens staff consider unfair, and which data each role may see. Observe a timed simulated replacement using their usual process, then use the same case for a prototype comparison. Record participant counts, measured timings, discrepancies, and decision changes. Treat this as exploratory feedback.

## Prototype disclaimer

CareRoster is a competition prototype for demonstration and evaluation with fictional workforce data. Use approved hospital processes for staffing decisions and emergencies. This prototype makes no claim of legal, regulatory, clinical, labor-policy, or security compliance and has not been validated for clinical operations. Do not enter patient information or real staff records.
