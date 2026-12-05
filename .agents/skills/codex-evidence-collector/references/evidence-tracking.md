# Evidence tracking guide

## Layout

Maintain the [evidence index](../../../../docs/evidence/README.md), the [main pack](../../../../docs/evidence/CODEX-EVIDENCE-PACK.md), the session template and the six trackers named in the index. Keep session records under `docs/evidence/sessions/`, screenshots under `docs/evidence/screenshots/`, and auxiliary reports under `docs/evidence/reports/{testing,debugging,security,code-review,deployment,automation}/`. Reuse existing files and links, including legacy sessions outside `sessions/`. Recreate a missing directory or tracker using the index and the field contracts below. Keep empty report directories with a placeholder until evidence is available.

## Identity and repeat runs

- Prefer an existing session ID or task identifier. Search the phase log, session files and legacy records for the stable task reference, scope and original revision. Use the starting revision to distinguish new work when needed. A branch or commit change during follow-up does not change session identity.
- For a new session, allocate `CR-YYYYMMDD-<task-slug>` using the observed session date, or `CR-undated-<task-slug>` if unavailable. Use lowercase hyphenated slugs and a numeric suffix only for a distinct task that would collide. Save it as `sessions/<ID>.md`. Record the stable task reference and starting revision inside the file. Keep the ID across retries, commit follow-ups and later corrections.
- Re-read affected records immediately before editing to preserve concurrent or user changes. Upsert by session ID, by stage for lifecycle, by requirement ID for traceability, and by session ID plus capability for the capability matrix. Keep earlier results and provenance when appending newer verification. Rerunning with unchanged inputs should produce no content change.
- Use the observed branch and sanitized repository identifier. Before commit, record the session ID and a planned imperative commit subject. Link a relevant existing SHA, PR or CI run only after observing it. Record the actual commit subject, full SHA and push verification after delivery in the same session and affected trackers. Never embed the SHA of a commit in that commit's contents.

## Trackers

| File | Fields and update rules |
| --- | --- |
| `phase-log.md` | Phase, observed status and artifacts, session links, commit or review. Separate task completion from the project phase gate. |
| `model-decisions.md` | Task ID, description, complexity, actual model and effort, confirmation source, rationale for each choice, any changes, observed outcome, limitations and evidence links. Use the session for detail. |
| `capability-matrix.md` | Actual capability, phase, task ID, why it fit, contribution and tangible outcome, evidence, files or commits, and limitations. Include only demonstrated capabilities. |
| `lifecycle-coverage.md` | Stage and mapping authority, objective, exit criteria, phases, completed and remaining work, capabilities, sessions, architecture and docs, implementation and tests, commits, and status. Link concrete artifacts and observed outcomes. Use Not started, In progress, Completed, Blocked, or Not applicable with justification. Verify each defined exit criterion before marking Completed. Preserve provisional mapping history when official stages arrive and remap by source. |
| `traceability-matrix.md` | Requirement ID, user story and criterion, phase, implementation files, related tests, observed results, session, Git links and current implementation status. Keep planning and design links distinct from runtime verification. Flag insufficient verification and preserve the existing planned coverage. |
| `judging-criteria-matrix.md` | The five official categories and weights, available supporting evidence with file links, gaps and recommended improvements. Update the affected categories only. Weights describe the rubric. Never assign scores or imply judging. |

Useful capability prompts include repository understanding, planning, multi-file editing, terminal execution, custom skills, applying AGENTS.md directives, test generation and execution, debugging, code review, image or screenshot analysis, parallel execution, Cloud execution, automation and deployment assistance. For each actual use, tie the reason and contribution to an observed outcome or artifact. Self-review and independent review require distinct attribution.

Use low reasoning effort for straightforward docs, formatting and isolated styling. Use medium for CRUD, ordinary tests and routine feature integration. Use high for architecture, database design, auth, scheduling, concurrency, difficult debugging and security review. Consider Extra High, when available, for particularly difficult unresolved engineering problems. These are selection recommendations. Record the actual settings, separate justifications and meaningful changes only when traceable to a source.

## Artifacts and pack

- Prefer descriptive names such as `<session-id>-replacement-confirmation.png` or `<session-id>-integration-results.md`. Link sanitized application screenshots, architecture diagrams, terminal output, build or regression reports, review findings, GitHub Actions, deployment verification and demo recordings when observed. Record the artifact's provenance and the result it supports. Keep security evidence focused on defensive findings, mitigations and verified outcomes.
- In the main pack, keep short summaries of the problem, differentiation, lifecycle, capabilities, model and effort, architecture, milestones, testing and debugging, security and review, deployment, automation, human contributions and limitations. Link the judging matrix and a supporting evidence index. Update relevant sections after every significant task. Keep detailed prompts and raw verification history in sessions or sanitized reports.
