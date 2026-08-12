# Test Generation

Use this scenario when creating a new suite or adding coverage that does not already exist.

## Intent and Scope

Apply this scenario for requests such as:
1. "Create a new suite for feature X."
2. "Add net-new flows for endpoint Y."
3. "Generate baseline coverage for a new module."
4. "Cover the behavior introduced by this PR."

Do not use this scenario when only patching existing flows. Route those requests to `test-maintenance.md`.

## Mandatory Decision Gate

Before writing test content, determine which path fits the request:
1. `Path A`: add new flow(s) to an existing suite.
2. `Path B`: create a brand new suite.

Always perform this decision process first:
1. Parse the user prompt for domain, feature, endpoint, and intent.
2. Scan existing files in `loadmill-suites/` for matching suites.
3. Use `search_test_suites` or `search_test_flows` when local files are insufficient or stale.
4. Propose the best target:
   - existing suite candidate(s), or
   - reason no suitable suite exists.
5. Ask the user to confirm the target path before creating tests.

Do not proceed with flow/suite creation until the user confirms the selected path.

## Input Checklist

Collect before implementation:
1. Suite purpose and target user journey/API domain.
2. Initial flow list and expected outcomes.
3. Required runtime parameters for execution.
4. Preferred branch name or branch naming pattern.
5. Whether Loadmill UI may contain unsynced changes for the target suite.

## Pre-Edit Sync Check

For Path A, call `check_test_suite_pending_changes` when the suite id is known and the user plans to sync back to Loadmill.

If pending UI changes exist:
1. Report the changed suite/flow ids and descriptions.
2. Explain that applying a Git checkout to Loadmill overwrites those unsynced UI changes.
3. Ask the user whether to continue, preserve the UI changes first, or choose a different target.

Do not apply a Git checkout with `apply_test_suite_sync` until the user explicitly confirms.

## Workflow - Path A (New Flows in Existing Suite)

1. Identify the best existing suite candidate by scanning `loadmill-suites/`.
2. Confirm the suite id from the filename or MCP search result.
3. Run the pre-edit sync check when sync risk matters.
4. Present rationale and ask user confirmation to add flows there.
5. Implement new flow(s) in the confirmed suite.
6. Keep flow ordering intentional because upstream flows can affect downstream flows.
7. Search for reusable published flows with `search_shared_flows`; fetch a candidate's active configuration with `get_shared_flow` before referencing it.
8. Validate the local file against the public Loadmill schema.
9. Fix local schema failures before moving forward.
10. When Git handoff, execution, or authoritative remote validation is requested and authorized, create a descriptive branch, commit, and push the changes.
11. For remote MCP after the push, call `validate_test_suite` with the suite `id`, pushed `branch`, and `platform`; fix failures, push the correction, and validate the new branch HEAD again. If push was not authorized, report authoritative validation as pending.
12. Ask for overrides in `key=value,key2=value2` format if execution is requested.
13. Run the suite from the feature branch using `run_test_suite` when branch-specific YAML must be tested.
14. Fetch status/details with `get_test_suite_run`.
15. If needed, inspect failing flow runs with `get_test_suite_flow_run`.
16. Share run link and concise pass/fail summary.
17. If the user wants Loadmill UI updated from Git, use `apply_test_suite_sync` only after the pending-change check and explicit confirmation.

## Workflow - Path B (New Suite)

1. Explain why no existing suite is a good fit and ask user confirmation.
2. Create a new empty suite with `create_new_test_suite`.
3. Capture the returned suite id.
4. Create `loadmill-suites/{suite_name}.{suite_id}.yaml`.
5. Implement initial flows and keep flow ordering intentional.
6. Validate the local file against the public Loadmill schema.
7. Fix local schema failures before moving forward.
8. When Git handoff, execution, or authoritative remote validation is requested and authorized, create a descriptive branch, commit, and push the changes.
9. For remote MCP after the push, call `validate_test_suite` with the new suite `id`, pushed `branch`, and `platform`; fix and re-push failures until the current branch HEAD passes. If push was not authorized, report authoritative validation as pending.
10. Ask for overrides in `key=value,key2=value2` format if execution is requested.
11. Run suite from the feature branch using `run_test_suite`.
12. Fetch status/details with `get_test_suite_run`.
13. If needed, inspect failing flow runs with `get_test_suite_flow_run`.
14. Share run link and concise pass/fail summary.
15. If the user wants Loadmill UI updated from Git, use `apply_test_suite_sync` after confirming the target branch and platform.

## Naming and Layout

1. Keep suite filename format exactly `{suite_name}.{suite_id}.yaml`.
2. Keep suite name clear and stable; avoid ambiguous abbreviations.
3. Search published shared flows and inspect their active configuration before duplicating logic.
4. Keep flows deterministic and explicit with assertions and extractions.
5. Use existing files in `loadmill-suites/` as formatting/style references.

## Validation and Quality Bar

1. Require both a local schema preflight and authoritative Loadmill validation before declaring completion.
2. Validate local YAML/JSON against `https://app.loadmill.com/assets/schema/loadmill-test-suite.schema.v1.json` when the client can read the workspace.
3. Use `validate_test_suite` with `path` only for a filesystem-sharing MCP server.
4. For remote MCP, commit and push first, then validate with `id`, `branch`, and `platform`; do not pass a client-local path.
5. Use `content` only for reasonably small direct payloads, not as the default remote workflow for large suites.
6. Treat schema, strict suite-content, server-side, file-access, Git-access, and schema-setup failures as blockers unless the user explicitly accepts the limitation.
7. Fix the precise configuration paths returned by strict validation.
8. Resolve parse/input errors first, then schema/server issues.
9. Ensure each new flow has clear success criteria.
10. Ensure user-approved target (existing suite vs new suite) is recorded before edits.

## Common Failure Modes

### Run returns not found

Cause:
1. Suite file is not committed/pushed on selected branch.
2. Wrong suite id or branch selected in run call.
3. New suite exists in Loadmill but the selected branch does not contain the expected YAML filename.

Fix:
1. Verify file exists with exact `{suite_name}.{suite_id}.yaml` naming.
2. Verify commit is on the selected branch.
3. Re-run using correct suite id and branch.

### Validation cannot read file

Cause:
1. MCP server runs in a different filesystem context.
2. Path is relative to a different working directory.

Fix:
1. Confirm whether MCP shares the client filesystem.
2. For remote MCP, validate locally, commit and push, then call `validate_test_suite` with `id`, `branch`, and `platform`.
3. Use `content` only when the suite is small enough to send directly.
4. Report `validationType: file-access` or `git-access` if it remains blocked.

### Validation passes locally but run still fails

Cause:
1. Runtime data/environment mismatch.
2. Missing/incorrect override parameters.

Fix:
1. Reconfirm required overrides with user.
2. Re-run with corrected overrides.

## Done Criteria

1. Suite YAML exists in `loadmill-suites/`.
2. Local schema preflight passes and authoritative validation returns `validationType: complete`.
3. Run result is shared when execution was requested.
4. Pending UI changes were checked before any Git checkout into Loadmill.
5. Next action is explicit: rerun, PR, merge follow-up, or Loadmill sync.
