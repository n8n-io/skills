# WIL Trigger (CUSTOM.wilTrigger)

Type `CUSTOM.wilTrigger`, typeVersion 1, trigger node (`maxNodes: 1`, no inputs). No credential. No Tool variant.

The node listens for nothing. WIL stores the workflow ID and node ID, and when a user fires a button or submits a CHEFS form trigger, WIL starts the run at this node. There is no webhook URL.

Publish the workflow first. Only published workflows appear in the WIL trigger dropdown.

## Parameters

| Parameter | Type, default | Notes |
|---|---|---|
| `displayLabel` | string, empty | Name in the WIL dropdown. The node name is used when empty. |
| `description` | string | Help text shown next to the workflow in WIL |
| `acceptedSources` | multiOptions, `["chefs-form", "button"]` | Values `button`, `chefs-form`. Limits which trigger types may select this workflow. |
| `inputSource` | `passthrough` (default), `workflowInputs` | `workflowInputs` declares named, typed fields |
| `workflowInputs.values[]` | `name` (required), `type` (default `string`) | `type` is `array`, `boolean`, `number`, `object`, or `string`. Shown to the person configuring a button. |
| `respondMode` | `immediately` (default), `lastNode` | `lastNode` waits for the run and returns the last node's output to WIL |
| `responseTimeoutSec` | number, 30 (min 1, max 120) | Only with `lastNode`. On timeout WIL answers "still running" and the run continues. |

Parameter names and defaults are shared with the external-hooks service. n8n leaves default values out of saved JSON, and the backend re-applies the defaults. Do not rename parameters.

## Output

One item per fire:

```json
{
  "source": "wil",
  "trigger": { "id": "...", "type": "button", "name": "Approve" },
  "actor": { "email": "user@example.gov.bc.ca", "tenantId": "...", "roles": [], "groups": [] },
  "input": { "requestId": "abc-123" },
  "firedAt": "2026-10-06T19:00:00.000Z"
}
```

- Button: `input` holds the configured input values (`metadata.inputValues`).
- CHEFS form: `input` holds the submitted form values. With "Skip CHEFS Submission" on, it is a flat object of field values. With it off, it is `{ formId, submission_id }`.
- With `workflowInputs`, declared fields the caller did not send are `null`. Undeclared extras are kept after the declared fields.
- Editor "Execute step" emits a sample item built from the declared fields, with `trigger.id` set to `sample-trigger-id`.

## Who runs and who is the actor

- The run uses the workflow owner's credentials. The firing user is in `actor` as data. WIL does not sign it, and it is not an n8n identity.
- Do not treat `actor` as proof of identity beyond what WIL already checked.
- `respondMode: lastNode` returns the last node's output to the caller. Do not output data that the allowed actors should not see.

## Binding and firing rules

- Anyone who manages the tenant (`project:editor` in the tenant, or the owner of a personal-project tenant) can bind a trigger to any published WIL Trigger workflow owned by the tenant's projects.
- Anyone who can publish a workflow containing a WIL Trigger node exposes it to every manager of the tenant. `acceptedSources` is the only per-workflow gate.
- The trigger stores only `(workflowId, nodeId)`. Renaming the node or workflow does not break it.
- Unpublishing the workflow shows the trigger as Unpublished. Deleting the node shows Node removed. Firing either returns 409 `WIL_TARGET_UNAVAILABLE`.
- Changing a trigger's type is not allowed after creation (PUT rejects `triggerType`).
- Who may fire a trigger is set by `allowedActorsType` and `allowedActors` on the WIL trigger record. The docs show only the example `"all"` with `["*"]` and do not list other values.

## Callback endpoint statuses (for debugging a fire)

| Outcome | HTTP | Body |
|---|---|---|
| Started, or `lastNode` timed out | 202 | `{ success, executionId }` |
| Finished within timeout (`lastNode`) | 200 | `{ success, executionId, result }` |
| Unpublished, node removed, or source not accepted | 409 | `details.code = WIL_TARGET_UNAVAILABLE` |
| Run failed | 502 | `{ error: { message, executionId } }` |
| Workflow failed to start | 502 | `{ error: { message } }` |
| Feature disabled, or n8n internals not found after upgrade | 503 | |
| Caller not allowed, or tenant has no linked project | 403 | |
| Unknown trigger ID | 404 | |
| Missing or invalid `X-TENANT-ID` | 400 | |

A `lastNode` run still waiting (for example at a Wait node) also returns 202, and `result` is omitted when the last node produced no output.

Creating or editing a trigger with input values that do not match declared fields returns 422 with `details.errors`.

## Platform switches

- `WIL_N8N_NODE_TRIGGERS_ENABLED=false` disables the feature: the dropdown is empty and firing returns 503. Read at startup, so a restart is needed.
- `WIL_TRIGGER_NODE_TYPES` overrides the accepted node type strings. Default `CUSTOM.wilTrigger,community-nodes.wilTrigger`.
- Runs start with execution mode `trigger` and count as normal executions in the execution list.

## Gotchas

- Two WIL trigger types exist in the docs: Button and CHEFS Form. Other trigger types are not documented.
- A CHEFS Form trigger with Skip CHEFS Submission on sends no CHEFS submission, so no submission record exists. The workflow is the only record of the response.
- Field mappings (choosing a subset of fields) are not supported for triggers. The workflow selects the fields it needs.
- Use `passthrough` only when the workflow reads a known shape. Declared fields give nulls for missing input and a stable schema for downstream expressions.

Full docs:
- https://bcgov.github.io/common-hosted-workflow/community-nodes/wil-trigger
- https://bcgov.github.io/common-hosted-workflow/external-ui/WIL/trigger-targets

Source: https://github.com/bcgov/common-hosted-workflow/tree/main/community-nodes/nodes/WilTrigger
