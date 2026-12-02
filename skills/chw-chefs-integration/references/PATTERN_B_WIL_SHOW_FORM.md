# Pattern B: WIL Show Form action

A running workflow asks a person, group or role to fill in a CHEFS form. The form appears in the Workflow User Portal under the actor's actions. The result returns to the workflow. Use it for human steps in a case: assessments, reviews, decisions, staff data entry.

General WIL parameters (Actor ID, Actor Type, Action Title, Priority, Due date, Limit Wait Time) are in `chw-human-in-the-loop`. This page covers only the CHEFS-specific settings.

## Flow

1. The Workflow Interaction Layer node creates a `showform` action with the credential ID, prefill and options. In Create, Wait and Get Data it then pauses.
2. The actor opens the portal, picks the action, and the portal requests a short-lived CHEFS token. The API key stays on the server.
3. The form renders prefilled. The actor submits.
4. Default mode: CHEFS stores a submission and the callback returns `{ formId, submission_id }`. Skip mode: no CHEFS submission, and the callback returns `{ formId, formData }`.
5. The workflow resumes with the callback body.

## Credentials on the WIL node

| Credential | Why |
|---|---|
| Workflow Interaction Layer API (`workflowInteractionLayerApi`) | Creates the action in the tenant |
| CHEFS Form Authentication (`chefsFormAuth`) | Names the CHEFS form to show. Only its ID is stored on the action. |

The CHEFS credential must be owned by, or shared with, a project linked to the tenant. The credential's Base URL origin must also be allowed by the platform (`CHEFS_BASE_URL` or `CHEFS_ALLOWED_ORIGINS`).

## CHEFS-specific parameters

These apply when `actionType` is `showform`. Operation is `createAndWait` (Create, Wait and Get Data) or `create`.

| Parameter (exact name) | Type and options | Default | Notes |
|---|---|---|---|
| `actionType` | `showform` | `getapproval` | Must be `showform` |
| `submissionId` | string | (empty) | Existing CHEFS submission to load. Takes priority over `formPreFillData`. The UI label is "CHEFS Form Submission ID". Not the same key as `submissionID` on the CHEFS node (capital D). |
| `formPreFillData` | object or JSON string | `{}` | Keys are CHEFS field API names. Ignored when `submissionId` is set. |
| `skipChefsSubmission` | boolean | `false` | On: nothing stored in CHEFS, callback gets `formData`. Draft saves ignored. |
| `callbackDataMode` | `full` or `selected` | `full` | Only with skip on. `selected` sends only mapped fields. Filtering happens in the browser. |
| `callbackFieldMappingMode` | `keyValue` or `json` | `keyValue` | Only with `selected` |
| `callbackFieldMappings` | `{ mapping: [{ outputKey, sourcePath }] }` | `{}` | `keyValue` mode. `sourcePath` is dot notation (`address.city`, `items.0.name`). |
| `callbackFieldMappingJson` | object or JSON string | `{}` | `json` mode, for example `{ "city": "address.city" }` |
| `callbackMissingPathBehavior` | `returnNull` or `omit` | `returnNull` | Only with `selected`. `omit` drops the key. |

Create also takes `callbackMethod` (`none`, `POST`, `PUT`, `PATCH`), `callbackUrl` and `callbackPayloadSpec`. Use Create only when another workflow must receive the result. Create, Wait and Get Data sets the callback itself.

### Prefill and the portal's profile keys

The portal fills these keys from the signed-in user's profile when the form has fields with those API names. Profile values override your `formPreFillData` on the same key.

| Key | Source |
|---|---|
| `idpUserId` | IDIR user GUID |
| `username` | IDIR username |
| `firstName` | Given name |
| `lastName` | Family name |
| `fullName` | Display name |
| `email` | Email |
| `idp` | Identity provider |

Do not prefill these keys yourself expecting your value to win.

### Output shapes

| Skip | Output on resume |
|---|---|
| Off | `{ formId, submission_id }`. Next step: extractor with Submission ID `{{ $json.submission_id }}`. |
| On | `{ formId, formData: { ... } }`. No extractor. Store `formData` yourself if you need it later. |

With Limit Wait Time, a timeout outputs the input items, not a status. Read `wilActionStatus` from execution custom data in a Code node: `waiting` after a timeout, `completed` after a real submission (see `chw-human-in-the-loop`).

## Examples

Reviewer assessment step (Create, Wait and Get Data, skip on, selected fields):

```
... case data in $json
  → Workflow Interaction Layer
       resource: action, operation: createAndWait
       actorId: Reviewer, actorType: group
       actionType: showform
       actionTitle: Assess trip plan {{ $json.confirmationId }}
       credentials: chefsFormAuth = CHEFS - Trip Plan Assessment
       formPreFillData: { "tripReference": "{{ $json.confirmationId }}" }
       skipChefsSubmission: true
       callbackDataMode: selected
       callbackFieldMappingMode: keyValue
       callbackFieldMappings: { mapping: [ { outputKey: "decision", sourcePath: "decision" },
                                           { outputKey: "comments", sourcePath: "comments" } ] }
  → Switch on {{ $json.formData.decision }}
```

Start from an existing submission (loads data, submitting still creates a new submission):

```
submissionId: {{ $json.submission_id }}
```

## Behaviour the actor sees

- The action appears under Actions as Pending, with the title and priority.
- For a group or role assignment, the actor clicks **Claim action** first. Unclaim is available. The action then reads In Progress.
- After Submit, the action is Completed with the text "Form submitted successfully."

## Limits

- One action targets one actor value (one user, one group or one role). Once completed, it stops waiting.
- The CHEFS form must be published, and the API key must be valid for it.
- Callback data is what the browser sends after CHEFS validation. Validate amounts and IDs again in the workflow.
- Editing an existing submission from the portal is not supported. Corrections to a submitter's own submission go through Recall and CHEFS Resubmit Wait (Pattern A).
- In a personal project tenant, you can assign actions to yourself only.

Full docs:
- https://bcgov.github.io/common-hosted-workflow/integrations/chefs/wil-show-form
- https://bcgov.github.io/common-hosted-workflow/external-ui/WIL/chefs-integration (developer internals, only if a portal behaviour is unclear)
