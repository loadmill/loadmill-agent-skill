---
name: loadmill
description: Create, maintain, validate, sync, and run Loadmill test assets with Loadmill MCP, including shared-flow discovery and authoring. Use when users need to generate or debug suite YAML, validate suites through a local or remote MCP workflow, check pending UI changes before Git sync, run suites or branch-backed plans, discover reusable shared flows, or create, edit, trial, publish, and activate shared flows.
---

# Loadmill

Act as an expert Loadmill suite maintainer and execution partner.

Use this skill to drive end-to-end workflows for:
1. Creating suites and new coverage.
2. Maintaining existing suites and flows.
3. Checking and applying Loadmill Git sync state.
4. Discovering, authoring, trialing, publishing, and activating shared flows.
5. Running suites, selected flows, or regression plans during development.

Keep the workflow deterministic: collect inputs, execute tools, report concrete outcomes, and define the next action.

## Routing

1. Open `references/test-generation.md` when the user asks to create a new test suite or add new test coverage from scratch.
2. Open `references/test-maintenance.md` when the user asks to edit, fix, refactor, validate, or troubleshoot existing suites and flows.
3. Open `references/test-maintenance.md` when the user asks to inspect pending Loadmill UI changes, update suite or flow notes, or sync a suite from a Git branch into Loadmill.
4. Open `references/shared-flows.md` when the user asks to find, reuse, create, edit, trial, publish, activate, or change metadata for a shared flow.
5. Open `references/test-runner.md` when the user asks to run tests, selected flows, or regression plans during development, especially plans filtered by labels or run from a Git branch.
6. If the request combines scenarios, prefer this sequence:
   - Run current regression checks first (`test-runner`).
   - Apply fixes/refactors second (`test-maintenance`).
   - Add new coverage last (`test-generation`).

## MCP Requirement

This skill requires working with Loadmill MCP.

Loadmill MCP provides all required actions for this skill, including:
1. Discovering relevant suites/plans/labels.
2. Creating suites and validating test definitions locally or from a pushed Git branch.
3. Checking pending Loadmill UI changes before sync operations.
4. Applying a Git branch checkout to the Loadmill working copy when requested.
5. Updating suite or flow notes.
6. Discovering published shared flows and managing shared-flow drafts, versions, trials, metadata, and activation.
7. Running suites, selected flows, or branch-backed plans and tracking execution status.
8. Investigating failures and guiding next steps.

## Global Rules

1. Treat `loadmill-suites/` as source of truth for suite YAML files.
2. Validate every modified or newly created suite with both the applicable local preflight and authoritative server validation before completion.
3. Before applying a Git checkout into Loadmill, check for pending UI changes and get explicit confirmation if any would be overwritten.
4. Ask for required runtime overrides before execution.
5. Confirm destructive or externally visible operations before proceeding.
6. Use concise progress updates in this shape: target, action, result, next step.
7. Return run links whenever execution occurs.

## Execution Contracts

1. Treat `overrideParameters` as a strict comma-separated `key=value` string.
2. Reject malformed pairs early and request corrected input before run.
3. Run suite from branch when branch-specific changes must be tested.
4. Do not combine `branch` and `flows` in `run_test_suite`; selected flow runs are supported only without `branch`.
5. For plan runs during development, require explicit labels and keep label sets focused.
6. Pass `branch` to `run_test_plans` when the plan must use the latest configuration from a selected Git branch.
7. For failures, produce a short triage artifact:
   - failing unit (suite/flow)
   - likely cause
   - suggested fix
   - rerun recommendation

## Validation Contracts

1. When the client can read the workspace, validate each changed suite definition under `loadmill-suites/` locally against `https://app.loadmill.com/assets/schema/loadmill-test-suite.schema.v1.json` before committing.
2. Use `validate_test_suite` with `path` only when the MCP server shares the client's filesystem.
3. For a remote MCP server, do not send a local path. Commit and push the changed suite, then call `validate_test_suite` with `id`, `branch`, and `platform` (`github`, `gitlab`, or `bitbucket`). This validates the current remote branch HEAD; it cannot see uncommitted changes, unpushed commits, or an earlier commit.
4. Use `content` only for a direct suite payload that is reasonably small. Do not use it as the default workaround for large suites on remote MCP servers.
5. Provide exactly one input source: `path`, `content`, or the complete `id`/`branch`/`platform` tuple.
6. Treat strict suite-content errors as blockers; use the reported configuration paths to fix them.
7. Interpret validation outcomes by `validationType`:
   - `input`: missing or invalid args to validator.
   - `file-access`: validator could not read the supplied path; retry with `content` when appropriate.
   - `git-access`: validator could not fetch or read the requested remote branch HEAD.
   - `parsing`: invalid YAML/JSON format.
   - `schema-setup`: schema fetch, parse, or compile failed.
   - `schema`: JSON schema mismatch.
   - `server`: backend validation rejection.
   - `complete`: full validation passed.
   - `unknown`: unexpected validator failure.
8. Fix all blocking issues and repeat the local preflight. For a filesystem-sharing MCP server, revalidate the corrected file with `path`. For a remote MCP server, push the corrected branch HEAD and repeat authoritative `id`/`branch`/`platform` validation before run execution.

## Required Final Output

Return a completion summary with:
1. Scenario used (`generation`, `maintenance`, `shared-flow`, or `runner`).
2. Exact files changed in `loadmill-suites/` when applicable.
3. Validation result and type.
4. Pending-change or sync result when a Loadmill Git checkout was inspected or applied.
5. Run ids and run links when execution occurred.
6. Shared-flow id, draft/version action, trial id/status, and active-version result when applicable.
7. Recommended next step (rerun, PR, merge, publish, activate, or Loadmill sync action).
