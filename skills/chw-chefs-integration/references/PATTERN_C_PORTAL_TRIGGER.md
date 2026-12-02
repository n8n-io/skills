# Pattern C: Portal CHEFS Form trigger

A tenant manager publishes a CHEFS form as a trigger in the Workflow User Portal. Allowed users open it from the Triggers list, submit it, and the submission starts a workflow at a WIL Trigger node. The run starts inside n8n, so there is no webhook URL to protect.

Use it when signed-in staff start a case and you do not want to give them the n8n editor or a webhook.

General WIL Trigger parameter depth (Button triggers, Input Source details) is in `chw-human-in-the-loop`. This page covers the CHEFS Form trigger.

## Three pieces

| Piece | Where it is set | Holds |
|---|---|---|
| CHEFS Form Authentication credential | Portal or n8n | Form ID, API key, Base URL, Form Name |
| WIL Trigger node | n8n workflow | Display label, accepted sources, respond mode |
| CHEFS Form trigger | Portal, Workflow Interaction, Triggers, Create Trigger | Credential, workflow, allowed actors, skip setting |

## Step 1: the CHEFS credential

Create it in either place. Both produce the same n8n credential.

- **Portal**: Workflow Interaction, pick the tenant, Triggers, Create Trigger, Trigger Type CHEFS Form, then add a new CHEFS credential. Fields: Credential name, Form name, CHEFS base URL (for example `https://<chefs-host>/app/api/v1`), Form ID, API key (leave blank when editing to keep the stored key).
- **n8n**: create a CHEFS Form Authentication credential in a project linked to the tenant. It then appears in the portal picker for anyone who can read it. Use Test to check it.

The credential lives in the tenant's n8n project. Without permission to create credentials there, the portal does not offer the create option.

## Step 2: the WIL Trigger node

| Parameter (exact name) | Value for a CHEFS trigger |
|---|---|
| `displayLabel` | Name in the portal's workflow dropdown, for example `Start trip plan` |
| `description` | Optional help text next to the workflow |
| `acceptedSources` | Must include `chefs-form`. Default is `["chefs-form","button"]`. |
| `inputSource` | `passthrough` (default, "Accept Any Input") |
| `respondMode` | `immediately` (recommended) or `lastNode` |
| `responseTimeoutSec` | `lastNode` only. How long to wait before answering "still running". Default 30. The run continues either way. |

Publish the workflow. Only published workflows owned by the tenant's projects appear in the portal. `CUSTOM.wilTrigger` has no Tool variant.

In `lastNode` mode the last node's output goes back to the portal user. Do not output data the allowed actors should not see.

## Step 3: create the trigger in the portal

| Field | Value |
|---|---|
| Trigger Type | CHEFS Form (cannot change later) |
| CHEFS credential | Step 1 credential. Its form name, form ID and base URL show for checking. |
| Workflow | The published workflow and its WIL Trigger node |
| Allowed Actors Type | `all`, `role`, `group` or `user` |
| Allowed Actors | Role names, group names or user emails. Not needed for `all`. |
| Send Form Data to Workflow (Skip CHEFS Submission) | Off: CHEFS stores the submission, the workflow gets the ID. On: nothing stored in CHEFS, the workflow gets the answers. Stored as `metadata.skipChefsSubmission`. |

In a personal project tenant, Allowed Actors Type is fixed to `user`, and Allowed Actors to your own email. Only you can run it.

Users see the trigger under Workflow Interaction, Triggers, with a Run button. Run opens the form. Submit starts the workflow and shows a confirmation.

## Step 4: the item the workflow receives

```json
{
  "source": "wil",
  "trigger": { "id": "...", "type": "chefs-form", "name": "Start trip plan" },
  "actor": { "email": "user@example.gov.bc.ca", "tenantId": "...", "roles": [], "groups": [] },
  "input": { "formId": "00000000-0000-0000-0000-000000000000", "submission_id": "00000000-0000-0000-0000-000000000000" },
  "firedAt": "2026-01-01T00:00:00.000Z"
}
```

| Skip CHEFS Submission | `$json.input` | Next step |
|---|---|---|
| Off | `{ formId, submission_id }` | CHEFS Submission Extractor, Submission ID `{{ $json.input.submission_id }}` |
| On | Flat object of field values keyed by API name, plus `submit` (button) and `freshSubmission` (CHEFS flag) | Use `{{ $json.input.email }}` directly. Store it if you need it later. |

Field selection (sending only some fields) is not available for triggers. Pick the fields in the workflow.

`actor` is information, not proof. The platform checks that the user may use the trigger before the run starts. Do not use `actor` to grant extra permissions inside the workflow.

## Example

```
WIL Trigger (acceptedSources: chefs-form)
  → CHEFS Submission Extractor (Submission ID = {{ $json.input.submission_id }}, JSON mapping)
  → Workflow Interaction Layer (createAndWait, actionType showform, group "Approver")   ← Pattern B
  → ...
```

## Status and changes

| Portal status | Meaning | Fix |
|---|---|---|
| (no badge) | Live | None |
| Unpublished | Workflow no longer published | Publish again |
| Node removed | WIL Trigger deleted or disabled | Restore the node, or edit the trigger to point at another workflow |

Renaming the workflow or node does not break the trigger, because the portal stores IDs. Firing an unavailable trigger returns `409 WIL_TARGET_UNAVAILABLE`.

The platform team can turn the whole feature off (`WIL_N8N_NODE_TRIGGERS_ENABLED=false`). Then the workflow dropdown is empty and firing returns `503`.

Full docs:
- https://bcgov.github.io/common-hosted-workflow/integrations/chefs/portal-chefs-form-trigger
- https://bcgov.github.io/common-hosted-workflow/external-ui/WIL/trigger-targets (API and trust model)
