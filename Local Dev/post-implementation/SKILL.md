---
name: post-implementation
description: Use after implementation work is complete and before handoff, merge, or release, especially when verifying automated tests, updating AGENTS.md, cleaning changes, opening or reviewing a pull request, running browser QA with screenshots, or producing a final HTML implementation report.
---

# Post-Implementation

## Overview

Use this skill after implementation is complete and before the work is handed to a human reviewer. The goal is to make the branch pull-request ready, review it with fresh context, run browser QA from the pre-implementation test plan, and produce a final HTML report.

Do not treat the work as complete until tests pass, QA evidence is captured, the pull request exists, and the HTML report is written.

## Workflow

Move through these stages in order:

1. Pre-Commit
2. Pull Request Review
3. QA
4. Report

If any required stage fails, stop and report the blocker instead of silently skipping it.

## Step 1: Pre-Commit

Prepare the implementation branch for review.

### 1.1 Automated Tests

Verify that automated tests were created for the implemented work.

Do the following:

- Compare the implementation against the planning and pre-implementation artifacts.
- Check whether automated tests cover every newly implemented behavior, edge case, and regression risk.
- If tests are missing, create them before continuing.
- Run the new tests and the relevant existing test suite.
- Fix failures until all required automated tests pass.

Do not continue to cleanup or pull-request creation while required automated tests are missing or failing.

### 1.2 Update AGENTS.md

Keep `AGENTS.md` up to date.

Do the following:

- Find the applicable `AGENTS.md` files for the repository and changed areas.
- Update them when the implementation introduces durable workflow rules, setup instructions, commands, conventions, architecture notes, or project-specific requirements that future Codex sessions need.
- Keep entries concise and actionable.
- Do not add temporary implementation notes or one-off PR commentary to `AGENTS.md`.

### 1.3 Cleanup

Review every change before opening the pull request.

Do the following:

- Inspect the full diff, including staged, unstaged, untracked, generated, and asset files.
- Remove debug logs, temporary files, dead code, unused imports, obsolete comments, accidental formatting churn, and leftover TODOs that should not ship.
- Keep necessary comments only when they explain non-obvious behavior.
- Verify no secrets, credentials, local-only paths, or unrelated files are included.
- Run formatting, linting, type checks, builds, and relevant project verification commands.
- If the repository uses Husky or pre-commit hooks, install/setup dependencies as needed and run the hooks through the normal commit path.

### 1.4 Open Pull Request

Open the pull request only after the branch is clean and automated verification passes.

Do the following:

- Commit the intended changes using the repository's normal workflow.
- Push the branch.
- Open a pull request against the correct base branch.
- Include a concise PR description with implementation summary, automated test results, QA plan status, and any known caveats.
- Record the pull request URL for the final report.

If the environment cannot open a PR, stop and report the exact blocker and the commands already run.

## Step 2: Pull Request Review

Review the opened pull request with a fresh mind.

Do the following:

- Identify the base branch used by the PR.
- Inspect the codebase as it existed before this implementation using the base branch, merge base, or relevant git history.
- Research existing solutions, patterns, architecture, and conventions in the pre-implementation codebase.
- Review the PR diff against that context.
- Look for correctness bugs, missing tests, behavior regressions, architecture mismatches, security issues, accessibility issues, performance issues, and maintainability risks.
- Prioritize findings by severity and file/line reference.
- Fix confirmed issues before moving to QA, then rerun affected tests.

If a finding cannot be fixed within the current scope, document it as a caveat or follow-up in the final report.

## Step 3: QA

Run browser QA from the pre-implementation test plan.

The pre-implementation skill creates browser E2E QA tests at:

```text
implementation assets/qa-e2e-tests.json
```

Use that file as the required QA source of truth. It should contain the browser end-to-end tests derived from the planning report's user stories.

Do the following:

- Locate `implementation assets/qa-e2e-tests.json` in the current worktree.
- Read every QA test case from that JSON file.
- Run every QA test in the browser. Do not replace browser QA with shell-only checks.
- Capture at least one screenshot for each QA test, and capture additional screenshots for important intermediate states when useful.
- Save screenshots under the implementation assets folder, preferably in `implementation assets/qa-screenshots/`.
- Update the QA evidence with pass/fail status, notes, and screenshot paths.
- Fix any failed QA behavior when it is in scope, then rerun the failed browser test and capture fresh screenshots.

Do not write the final report until browser QA is complete or an explicit blocker is documented.

## Step 4: Report

Create the final post-implementation report as HTML.

Before writing the report, read `assets/post-implementation-report-template.html` and follow its structure.

Reports created with this skill must always be HTML. Produce a complete, standalone `.html` document. Do not produce the final report as Markdown, plain text, JSON, or any other format unless the user explicitly overrides this requirement.

Create the report at:

```text
implementation assets/post-implementation-report.html
```

The report must include:

- Pull request link at the top.
- What was done during implementation: a high-level overview of everything implemented.
- How it was implemented: what changed, where it changed, why it changed, and how the new behavior works.
- Decisions made during implementation.
- Anything that remained unclear from the plan, including assumptions, deviations, and deferred decisions.
- Automated tests created, with a short description of what each test verifies.
- Browser end-to-end QA tests run from `implementation assets/qa-e2e-tests.json`, with screenshots attached or linked for each test.
- Problems, caveats, blockers, reviewer notes, or follow-ups worth calling out for the human reviewer.

Keep the report concrete enough that a reviewer can understand the implementation and verification evidence without rereading the full conversation.

## Handoff Rules

- Include the PR URL and report path in the final handoff message.
- Mention whether automated tests passed.
- Mention whether browser QA passed.
- Mention where QA screenshots were saved.
- Do not claim the implementation is ready for review unless the pull request exists, automated tests pass, browser QA is complete, and the HTML report exists.
