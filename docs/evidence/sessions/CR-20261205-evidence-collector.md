# Establish the CareRoster evidence collector

## Session information

| Field | Record |
| --- | --- |
| Session ID | `CR-20261205-evidence-collector` |
| Stable task reference | Create repository-level `codex-evidence-collector` and integrate it with the existing Git skill |
| Date | 2026-12-05 |
| Development phase | Repository workflow and Foundation preparation |
| Lifecycle stage | Deployment and automation · provisional mapping, workflow preparation only |
| Objective | Capture and maintain source-backed evidence for significant tasks across the competition lifecycle |
| Requirement, story and risk IDs | Repository workflow task. See [product traceability](../traceability-matrix.md) for unchanged application requirements and verification status |

Sanitized prompt summary. The user requested an instruction-only collector created with `$skill-creator`, the initial evidence structure, incremental tracking for all five criteria, evidence-first Git handoff, root instructions, usage and verification. The user asked to preserve historical evidence and existing Git checks and required explicit authorization for committing and pushing. The full conversation remains the source prompt.

## Model configuration

| Model | Reasoning effort | Model and effort rationale | Changes and observed effects |
| --- | --- | --- | --- |
| Awaiting user confirmation. | Awaiting user confirmation. | Source unavailable | Setting changes and model-specific outcomes unavailable |

## Codex capabilities used

| Capability | Why it fit | Contribution and tangible outcome | Supporting evidence | Limitations |
| --- | --- | --- | --- | --- |
| Repository understanding and AGENTS.md | Preserve product scope and the established workflow | Located the existing Git skill on the published work branch and extended its evidence handoff while preserving safeguards | [Root instructions](../../../AGENTS.md), [Git skill](../../../.agents/skills/git-commit-push/SKILL.md) | No application implementation in this checkout |
| Custom skills | Use the official authoring and validation workflow | Initialized and validated the collector and applied the Cloud Runtime guidance to repository discovery | [Collector](../../../.agents/skills/codex-evidence-collector/SKILL.md), verification below | Repository skill discovery in a fresh Codex session has not been exercised |
| Multi-file editing | Keep invocation, evidence schema and trackers consistent | Added the skill and evidence files, expanded the session template and connected the Git handoff | [Evidence index](../README.md), [Pack](../CODEX-EVIDENCE-PACK.md) | Documentation changes |
| Terminal and Cloud execution | Resolve the repository revision and check the deliverables against it | Inspected Git and ran the skill and repository structure checks in the selected Cloud checkout | Verification and Git evidence below | Verification covers this checkout and documentation |

## Implementation evidence

- Created the collector, its Codex interface metadata and tracking and domain references under `.agents/skills/codex-evidence-collector/`.
- Created the evidence pack, capability matrix, lifecycle tracker, judging matrix, session record, and placeholders for screenshots and all six report categories. Updated the evidence index, session template, phase log, model decisions and traceability.
- Updated the root instructions and Git skill to define evidence-first task completion and separate evidence ownership from authorized Git operations.
- Kept the instruction-only workflow and adopted a stable session ID for follow-ups. The scoped changes introduce no application dependencies, schema, API or business-rule changes. No scoped files were removed.

## Verification evidence

| Command or procedure | Environment | Observed result |
| --- | --- | --- |
| Official `quick_validate.py` on both skill directories | CareRoster Cloud checkout, OpenAI skill-creator | Passed for both skills |
| Repository documentation check | CareRoster Cloud checkout, temporary Python validator | Passed for 23 scoped files and 116 relative Markdown links, including anchors, task identity, rubric weights, and legacy evidence preservation |
| `git diff --check` and `git diff --cached --check` | CareRoster Cloud checkout | Both exited 0. The index was empty and the documentation check included the new files |
| Targeted credential pattern review before publication | CareRoster Cloud checkout | Passed for all 23 scoped files |
| Application build, lint, type-checking, tests, application security scans and deployment checks | Foundation scaffolding pending | Unrun for this documentation and skill task |

| Acceptance criterion | Status | Evidence |
| --- | --- | --- |
| Instruction-only repository skill and references | Verified | [Collector](../../../.agents/skills/codex-evidence-collector/SKILL.md) and official validation |
| Evidence structure, templates and initial populated pack | Verified | [Evidence index](../README.md), [Pack](../CODEX-EVIDENCE-PACK.md) |
| Mandatory triggers and evidence review before authorized Git delivery | Verified by document review | [Root instructions](../../../AGENTS.md#mandatory-evidence-collection) and [Git skill](../../../.agents/skills/git-commit-push/SKILL.md) |
| Preserve prior evidence and application scope | Verified by scoped diff review | [Phase log](../phase-log.md), [traceability](../traceability-matrix.md) and Git evidence below |

## Debugging evidence

No application defect was investigated. The initial checkout did not contain the Git skill. Reading the published work branch located its existing implementation. The checkout was then fast-forwarded to that branch's published revision.

## Human contribution and review

The user specified the scope, skill paths, rubric, acceptance criteria and publication constraint. Codex selected the provisional mapping, session ID and reference layout and performed a self-review. Independent review and model confirmation are missing.

## Git evidence

- Repository `Pavansriram59/Shift-Duty-Roster`, branch `work`.
- Initial checkout `a2b0679`. Working base `71c7bb73524168c8b549cb59a1c04e0a0f9d2916` after fast-forwarding to the already published work branch. These revisions predate this task's changes.
- Planned title `docs(evidence): establish the CareRoster evidence collector`. The user authorized the Git handoff with `$git-commit-push`. This record describes the pre-commit review. A result commit, push, PR and CI run were unavailable at that point.

## Outcome

The collector and its handoff are ready for a significant CareRoster task in a supported Codex session. The workflow supplies lifecycle, capability and engineering documentation evidence. It creates places to track model discipline and problem value as those outcomes become observable. Official lifecycle stages, actual model and effort, independent review, fresh-session invocation and runtime artifacts remain open. Phase and application gates remain pending.

Recommended next step. Use this workflow for the first Foundation slice and attach observed application verification.
