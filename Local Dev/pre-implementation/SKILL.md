---
name: pre-implementation
description: Mandatory preparation before any implementation work. Use before every coding or file-changing task, including new features, bug fixes, refactors, UI work, tests, migrations, or behavior changes. This skill updates the base branch from GitHub, creates a git worktree and matching branch name, performs required setup, creates an implementation assets folder, writes failing automated tests first from the planning report, creates browser E2E QA JSON, and generates an HTML readiness report before implementation starts.
---

# Pre-Implementation

Use this skill before starting implementation. Do not write implementation code until the worktree is ready, required setup is complete, tests are prepared, and the HTML pre-implementation report is written.

If a required step fails, stop before implementation and report the blocker.

Use the exact folder name `implementation assets` for all task evidence created by this skill.

## Step 1: Create Worktree

1. Pull the latest changes from GitHub before creating the worktree.
2. Use `main` as the base branch unless the user, issue, or planning report explicitly specifies a different base branch.
3. Update that base branch from GitHub, for example:

```bash
git switch main
git pull --ff-only origin main
```

4. Choose one implementation name and use the same name for both:
   - The worktree directory.
   - The branch.
5. Create the worktree from the updated base branch.

## Step 2: Create Branch

Create the new branch in the worktree. The branch name must exactly match the worktree name unless the user explicitly requests otherwise.

Continue all setup, tests, and implementation from inside the new worktree.

## Step 3: Setup

Before implementation, prepare the worktree:

1. Copy any files that are mandatory for the project to install, run, build, or test but are not stored in GitHub. Examples may include `.env`, `.env.*`, local config files, credentials references, certificates, registry config, or other required ignored/untracked files.
2. Do not copy generated dependency/build/cache folders.
3. Install dependencies using the repository's package manager and documented setup command.
4. Set up Husky if the project uses it and verify that the pre-commit hook can run.
5. Run the existing automated test suite to confirm the worktree starts from a healthy baseline.
6. Create an `implementation assets` folder inside the worktree for screenshots, reports, JSON files, test evidence, and other files related to this implementation.

## Step 4: QA Tests

Use the planning report as the source of truth.

1. Code the automated tests listed in the planning report before writing implementation code.
2. Run those new tests and confirm they fail for the expected test-driven-development reason.
3. Create `implementation assets/qa-e2e-tests.json` with browser end-to-end QA tests derived from the planning report's user stories.

The E2E JSON should include test IDs, titles, user stories, steps, expected results, and `pending` status.

## Step 5: Generate HTML Report

Create `implementation assets/pre-implementation-report.html` before implementation starts.
Use `assets/pre-implementation-report-template.html` from this skill as the report template.

Reports created with this skill must always be HTML. Produce a complete, standalone `.html` document. Do not produce the pre-implementation report as Markdown, plain text, JSON, or any other format unless the user explicitly overrides this requirement.

Include:

1. Worktree path and link.
2. Branch name.
3. Base branch used and confirmation that latest GitHub changes were pulled first.
4. Setup results, including required non-GitHub files copied, dependency install, Husky/pre-commit status, baseline test results, and implementation assets folder.
5. Automated tests created and their expected failing result.
6. Browser E2E tests created in `implementation assets/qa-e2e-tests.json`.
7. Readiness status: either `Ready for implementation: yes` or `Ready for implementation: no` with blockers.

Only start implementation after the report says the worktree is ready.
