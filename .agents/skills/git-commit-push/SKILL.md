---
name: git-commit-push
description: "Complete a CareRoster development phase with scope and acceptance review, applicable checks, privacy review, reviewed Codex evidence, a Conventional Commit, and a verified push. Use when the user authorizes committing or pushing a CareRoster task, with pushes limited to an authorized feature branch, including when Codex Cloud GitHub access may block delivery."
---

# Git commit and push

Follow the repository instructions, the current phase gate, and the user's authorization. Treat committing, pushing, and opening a pull request as distinct actions. Use the authorized repository and feature branch. An upstream or the current branch alone does not establish that authorization.

## Inspect the checkout

- Identify the repository root, starting HEAD, current branch, upstream, and staged, unstaged and untracked paths. Inspect Git author identity, the intended push remote and its effective destination, and signing or hook configuration if relevant. Redact credentials embedded in URLs or configuration. Avoid dumping the entire Git configuration or environment.
- Resolve a detached HEAD, unexpected upstream, or ambiguous destination before pushing. A local work branch tracking the default branch must use an explicit destination. Inspect the base and remote feature branch when reachable. Determine the commits the push would introduce, including existing local commits. Exclude unrelated changes and commits. Use an isolated worktree when helpful, preserving the user's working tree and index.

## Validate the phase and review evidence

- Match the diff to the task, acceptance criteria, and applicable FR, NFR, story and risk IDs. Read the validation contract in `docs/planning/implementation-plan.md`. Run the relevant configured tests, lint, build and migration checks. For documentation-only phases, validate the affected artifacts and references. Resolve blocking findings. Record passed, failed, skipped and unrun checks and their reasons.
- Review the complete proposed change, including staged hunks, new files, binaries and outgoing commits. Use the configured secret scanner when available and supplement it with a targeted review of credentials, tokens, keys, environment files, logs, dumps, fixtures, screenshots and evidence. Keep patient information, real staff details and other sensitive healthcare data out of commits, messages and tool output. Use synthetic examples. If material is already in outgoing history, pause publication and report the affected path safely. Never discard user changes or rewrite history as part of this workflow.
- Confirm behavior and decision changes are reflected in the applicable requirements, architecture, runbooks or release notes. Use the reviewed evidence from `$codex-evidence-collector` for this task. If required evidence is missing or checks were rerun with materially different results, return to the task-completion sequence for collection and review before staging. The collector owns evidence files. Report actual commit and push results for any authorized evidence follow-up after the commit exists.

## Stage and commit

- Stage and commit only when authorized. If delivering an existing commit, verify its scope and checks before proceeding to push.

- Stage explicit paths using `git add -- <paths>` or select only relevant hunks in mixed files. Leave unrelated files and existing user staging intact. If unrelated staged changes would enter the commit, isolate the validated slice before committing. Review `git diff --cached --name-status`, the staged diff and `git diff --cached --check`. Recheck privacy and run any checks affected by edits made after validation.
- Use a Conventional Commit subject with an imperative summary, such as `docs(architecture): define replacement offer states`. Choose the type and optional scope to match the phase. Use the body for relevant intent and decisions. Keep required hooks and signing enabled.
- After committing, obtain the full SHA with `git rev-parse HEAD` and inspect the subject, changed paths, remaining status and branch. Confirm that the commit contains exactly the validated slice. If a commit cannot be verified, resolve that before pushing.

## Push and verify delivery

- When pushing is authorized, push only the reviewed commits to the authorized feature branch using an explicit remote and refspec, such as `git push <remote> HEAD:refs/heads/<feature-branch>`. Check the remote destination again before running it. Never force-push, bypass branch protection, or push directly to the default branch through this workflow. On a non-fast-forward rejection, inspect the divergence and preserve existing history. Revalidate before a retry if the commit range changed.
- Read the push result and verify the exact destination ref with `git ls-remote --heads <remote> refs/heads/<feature-branch>` or an authorized provider read. Compare the remote and local SHAs. If the branch advanced concurrently, verify that it contains the committed SHA and report both values. An inaccessible ref leaves delivery unverified even if Git reported success. Record actual branch, SHA and verification outcome.
- For a Codex Cloud GitHub access failure, follow the available Cloud Environment Runtime guidance. For an HTTPS 403, inspect environment status with the repository and denied login if supported. Use the returned GitHub installation access flow when offered, and recheck access before retrying. Distinguish transport failure, missing repository access, and a branch rules rejection. Keep the local commit and use only authorized access routes. Report the actual blocker and any remote state you could verify.
- If direct pushing is unavailable, prepare a PR title and body with the intended base and feature branch, local SHA, change summary, actual verification results, evidence links or paths, and remaining risks. Mark whether the head branch exists on the remote and state the required publication step when it does not. Open or update a pull request only with user authorization and a verified remote head. Report local commit and remote push status explicitly.
