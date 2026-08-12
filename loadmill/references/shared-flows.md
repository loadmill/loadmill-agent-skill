# Shared Flows

Use this scenario to discover reusable published flows or manage the lifecycle of a shared-flow draft.

## Choose the Correct View

1. Use `search_shared_flows` to find published shared flows by keywords. Search covers descriptions and notes, and terms may match in any order.
2. Use `get_shared_flow` with the active view when incorporating a shared flow into a test. The active view is the published configuration that consuming tests execute.
3. Use `get_shared_flow` with `view: draft` before editing. Treat the returned complete draft configuration, edit metadata, protection state, and unpublished-change state as the editing baseline.
4. Do not infer draft behavior from the active configuration; the two may differ.

## Discovery and Reuse

1. Search with intent-oriented keywords describing the reusable behavior.
2. Review descriptions and notes before choosing a candidate.
3. Fetch the active configuration with `get_shared_flow`.
4. Verify parameters, outputs, side effects, and assumptions before referencing the flow from suite YAML.
5. Prefer a suitable shared flow over duplicating equivalent request logic.

## Create or Edit a Draft

1. For a new flow, call `create_shared_flow` with its description and optional notes. This creates an empty unpublished draft.
2. Capture the returned shared-flow id. If optional metadata updates partially fail, continue with that id and do not create a duplicate flow.
3. For an existing flow, fetch `get_shared_flow` with `view: draft` before editing.
4. Edit the complete draft configuration, not a partial patch.
5. Call `update_shared_flow_draft` with the complete configuration. This structurally validates and saves only the draft; it does not run, publish, or activate it.
6. Use `update_shared_flow_metadata` separately for description or notes.
7. Pass a protection-state change only when the user explicitly requests it.

## Trial Workflow

1. Explain that a trial makes real network requests and may mutate external systems.
2. Call `run_shared_flow_trial` only after the user explicitly asks for or approves the run.
3. Capture the returned `trialRunId`; the start call returns immediately.
4. Poll `get_shared_flow_trial` with the shared-flow id and the same trial id. Never start another trial merely to check status.
5. Inspect the returned status and, when available, the full result, including restored request and response details.
6. Use a bounded polling window. If the trial remains `RUNNING`, report the last status and trial id instead of polling forever; an infrastructure-level executor error can leave stored status non-terminal.
7. Update the draft and start a new trial only when the user approves another execution.

## Publish and Activate

1. Review the draft and trial evidence before publishing.
2. Before publishing the first version of a new shared flow, disclose that publication will automatically activate it and explicitly confirm that consequence with the user.
3. Call `publish_shared_flow_version` only after the user explicitly approves publication and any automatic first-version activation.
4. Provide a short version title and useful change description.
5. Expect a published version of an existing shared flow to remain inactive. The first version of a new shared flow becomes active automatically when no active version exists.
6. Use `list_shared_flow_versions` to inspect version ids, titles, notes, dates, and active state.
7. Call `activate_shared_flow_version` only after explicit user approval because activation changes what consuming tests execute.
8. Fetch the active view again and report the active version after activation.

## Failure Handling

1. Preserve the shared-flow id after partial create/update failures.
2. Report structural validation details from draft updates and fix the indicated configuration paths.
3. Do not publish a draft merely to test it; use the trial workflow.
4. Do not activate a version as an implicit part of editing or publishing an existing flow.
5. Do not bypass protection or change protection state without explicit instruction.

## Done Criteria

1. Report the shared-flow id and whether the active or draft view was used.
2. Report draft and metadata changes separately.
3. Report trial id, terminal or last observed status, and relevant failure evidence when a trial ran.
4. Report published version id and active state when publication occurred.
5. Report explicit activation or protection changes and their user approval.
