# Workflow Interaction Layer (CUSTOM.workflowInteractionLayer)

Type `CUSTOM.workflowInteractionLayer`, typeVersion 1, `usableAsTool: true`. Calls the WIL API at `<baseUrl>/rest/custom/v1`.

Credentials:

| Credential | Required | Used for |
|---|---|---|
| `workflowInteractionLayerApi` | Always | Every call |
| `chefsFormAuth` | Only for action type Show Form | Selects the CHEFS form. Its ID goes into the action payload as `chefsCredentialId`. Form details: `chw-chefs-integration`. |

## Credential fields (WorkflowInteractionLayerApi)

| Field | Parameter | Notes |
|---|---|---|
| Base URL | `baseUrl` | Instance base URL. The node appends `/rest/custom/v1`. |
| n8n API Key | `apiKey` | Sent as `X-N8N-API-KEY`. The key's user needs n8n access to the tenant's project, or calls return 403. |
| Tenant ID | `tenantId` | UUID sent as `X-TENANT-ID`. Must map to a project in `tenant_project_relation`. |

Instance environment variable `INTERNAL_AUTH_TOKEN` goes out as `Authorization: Bearer` on every node request. If it is unset, the node sends `mock-internal-token` and does not raise a config error, so expect a 401 from the API instead.

## Auto-injected fields

Create and Create, Wait and Get Data send `workflowId` (the current workflow) and `workflowInstanceId` (the current execution ID) automatically. Do not set them.

## Operations

| Resource | Operation value | UI name | Purpose |
|---|---|---|---|
| message | `create` | Create | Send a message to an actor |
| message | `getByActor` | Get Messages by Actor ID | Messages for one actor |
| message | `list` | Get Many | Messages, filtered |
| action | `create` | Create | Create an action, return immediately |
| action | `createAndWait` | Create, Wait and Get Data | Create an action and pause the execution until the callback |
| action | `get` | Get | One action by `actionId` |
| action | `getByActor` | Get Actions by Actor ID | Actions for one actor |
| action | `list` | Get Many | Actions, filtered |
| action | `update` | Update | Set status (PATCH). Does not call the callback. |

## Message parameters

| Operation | Parameter | Type, default | Notes |
|---|---|---|---|
| create | `actorId` | string, required | Max 50 characters |
| create | `actorType` | `user` (default), `group`, `role`, `system`, `other` | See ACTORS_AND_TENANTS |
| create | `title` | string, required | Max 255 characters |
| create | `body` | string, required | Plain text |
| create | `metadata` | JSON, `{}` | Not shown in the portal payload |
| getByActor | `actorId`, `since`, `limit` (50), `workflowInstanceId` | | `since` is an RFC 3339 timestamp |
| list | `returnAll` (false), `limit` (50), `actorId`, `workflowInstanceId`, `since` | | `returnAll` pages through `nextCursor` |

Messages have no update or delete operation.

## Action parameters: create and createAndWait

Shared by both operations unless marked.

| Parameter | Type, default | Applies to |
|---|---|---|
| `actorId` | string, required | Both |
| `actorType` | `user` | Both |
| `actionType` | `getapproval` (default), `showform`, `waitonevent` | Both |
| `actionTitle` | string | Both. Sent as top-level `actionTitle`, not in payload. |
| `approvalHtml` | string | getapproval, required |
| `approvalOptions.option[].label` | list, at least one | getapproval, required. Each label is a button and is the value sent back. |
| `submissionId` | string | showform |
| `formPreFillData` | JSON, `{}` | showform. Ignored when `submissionId` is set. |
| `skipChefsSubmission` | boolean, false | showform |
| `callbackDataMode` | `full` (default), `selected` | showform with skip on |
| `callbackFieldMappingMode` | `keyValue` (default), `json` | showform, selected |
| `callbackFieldMappings.mapping[].outputKey` / `.sourcePath` | list | showform, selected, keyValue mode |
| `callbackFieldMappingJson` | JSON, `{}` | showform, selected, json mode. Object of outputKey to sourcePath. |
| `callbackMissingPathBehavior` | `returnNull` (default), `omit` | showform, selected |
| `payload` | JSON, `{}` | waitonevent. Free-form. Example `{ "eventName": "clicked" }`. |
| `callbackMethod` | `POST` (default), `PUT`, `PATCH`, `none` | create only |
| `callbackUrl` | string | create only, required unless method is `none` |
| `callbackPayloadSpec` | JSON, `{}` | create only |
| `dueDate` | RFC 3339 string | Both |
| `priority` | `normal` (default), `critical` | Both |
| `checkIn` | RFC 3339 string | Both. Reminder time. |
| `metadata` | JSON, `{}` | Both |

createAndWait adds these wait parameters, and has no `callbackMethod`, `callbackUrl`, or `callbackPayloadSpec`:

| Parameter | Type, default | Notes |
|---|---|---|
| `limitWaitTime` | boolean, false | Resume without a response after the limit |
| `limitType` | `afterTimeInterval` (default), `atSpecifiedTime` | |
| `timeoutAmount` | number, 1 | With `afterTimeInterval` |
| `timeoutUnit` | `hours` (default), `days`, `minutes`, `seconds` | With `afterTimeInterval` |
| `maxDateAndTime` | string | Required with `atSpecifiedTime` |

## Action payload by action type

| actionType | Payload the node builds | Portal shows |
|---|---|---|
| `getapproval` | `{ "html": "...", "options": ["Approve", "Reject"] }` | Sanitized HTML, one button per option |
| `showform` | `{ "chefsCredentialId": "...", "submissionId"?, "formPreFillData"?, "skipChefsSubmission"?, "callbackFieldMappings"?, "callbackMissingPathBehavior"? }` | Embedded CHEFS form (see chw-chefs-integration) |
| `waitonevent` | The raw `payload` JSON | Single "Confirm Event" button |

The API key and form ID never enter the payload. The node reads the selected credential's ID from the node itself.

HTML rules for getapproval: no `<script>`, no event handler attributes, no `data-*`, no inline `style`. Allowed tags include `h1` to `h6`, `p`, `ul`, `ol`, `li`, `table`, `a`, `img`, `blockquote`, `code`, `pre`, `hr`. Allowed attributes include `href`, `src`, `alt`, `colspan`, `rowspan`, `class`, `id`. The UI applies the styling, so use semantic tags.

Show Form with skip on: the callback sends `formData` instead of a CHEFS submission ID. `callbackDataMode: selected` limits which fields leave the browser. Full details are in chw-chefs-integration.

## Callback and resume

Who calls back:

- createAndWait sets `callbackMethod` to POST and `callbackUrl` to `$execution.resumeUrl`. The WIL backend calls that URL when the actor responds, and the resume handler emits the callback body as the node output.
- create with a callback URL: the same portal path calls `callbackUrl`. With `callbackMethod` `none`, nothing is called and the action completes on the portal response.

Callback body the portal sends:

| Action type | Callback body (node output after createAndWait) |
|---|---|
| getapproval | `{ "option": "<label chosen>" }` |
| waitonevent | `{ "eventName": "clicked" }` |
| showform, skip off | `{ "formId": "...", "submission_id": "..." }` |
| showform, skip on, full | `{ "formId": "...", "formData": { ... } }` |
| showform, skip on, selected | `{ "formId": "...", "formData": { only mapped keys } }` |

Portal delivery rules (from the WIL backend docs):

- The backend forwards the body to `callbackUrl` with a 30 second timeout.
- A 2xx response marks the action `completed`.
- A non-2xx response or a timeout leaves the status unchanged, so the actor can retry. Upstream errors are returned to the portal.
- If the status update fails after a 2xx, the actor still sees success.

## createAndWait mechanics

- Pauses the whole execution, not just this node.
- Processes the first input item only. Other items are dropped without an error.
- The node's own return value (`{ status: 'timeout', ... }`) is discarded when a timer resumes. After a timer resume, the output is the node's input unchanged.
- Timeout detection: the node writes `customData` keys, which a Code node can read:

| Key | Value | When |
|---|---|---|
| `wilActionId` | Action ID | After creation, before the wait |
| `wilActionStatus` | `waiting` | After creation |
| `wilActionStatus` | `completed` | When the callback arrives |

Read it in a Code node, since plain expressions on downstream nodes may not resolve it:

```js
for (const item of $input.all()) {
  item.json.actionId = $execution.customData.get("wilActionId");
  item.json.actionStatus = $execution.customData.get("wilActionStatus");
}
return $input.all();
```

Then an IF on `{{ $json.actionStatus }}` not equal to `completed` is the timeout path. Set the action to `expired` with Update if the timeout path needs the portal to reflect it.

## Status and updates

| Status | Meaning |
|---|---|
| `pending`, `in_progress` | Actionable in the portal |
| `completed`, `cancelled`, `expired`, `deleted` | Terminal. The portal shows a read-only "Completed" view with no buttons. |

- Update (PATCH) sets `status` only. It does not call the callback, so do not use it to finish a createAndWait action.
- To delete an action, set `status` to `deleted`.
- Update default is `pending`. Options: `cancelled`, `completed`, `deleted`, `expired`, `in_progress`, `pending`.
- The docs do not say what a second callback does after the action is terminal or the execution has resumed. Design for one callback per action.

## Output

| Operation | Output |
|---|---|
| createAndWait | The callback body (see table above) |
| create, get, update | The action record from the API. `id` is the action ID used by get and update. |
| list, getByActor | Items from the API. `list` with `returnAll` false returns one page. |
| message create, getByActor, list | The message record, or the list |

## Portal behavior (what the actor sees)

- Two tabs: Actions and Messages. Tenant selector at the top.
- Actions can be filtered by status and by date. Pagination is "Load More".
- Selecting an action opens a detail pane. The pane chooses the view by action type and status.
- After a successful response the list refreshes after 1.5 seconds. The confirmation stays on screen.
- Messages are read-only in the portal.

## Gotchas

- `INTERNAL_AUTH_TOKEN` unset means the node sends `mock-internal-token`. Check the instance env first when POST calls return 401.
- The node processes only the first item in createAndWait. Split upstream data so one item reaches the node, or loop around it.
- Option labels are the values the workflow receives. Renaming a label changes the branch condition.
- Add a Code node before any branch that reads `customData`. Plain expressions may not resolve the key.
- Update cannot finish a createAndWait action.
- Show Form payload is built from the node's `chefsFormAuth` credential. Select it in the node's credentials section, or the node throws.
- Actions created by `actorType` `system` or `other` are not in the documented portal query.

## Tool variant

The node is `usableAsTool: true`, so it can attach to an AI Agent's tool slot. Check the exact tool type name with `get_node_types` before wiring it.

Full docs:
- https://bcgov.github.io/common-hosted-workflow/community-nodes/workflow-interaction-layer
- https://bcgov.github.io/common-hosted-workflow/community-nodes/workflow-interaction-layer/node-operations
- https://bcgov.github.io/common-hosted-workflow/external-ui/WIL
- https://bcgov.github.io/common-hosted-workflow/external-ui/WIL/action-handlers

Source: https://github.com/bcgov/common-hosted-workflow/tree/main/community-nodes/nodes/WorkflowInteractionLayer
