# CHEFS nodes: parameters, outputs, gotchas

Three nodes. Parameter names below match the live type dump. Call `get_node_types` with the discriminators before you configure one, because the nodes evolve.

| Display name | Type | typeVersion | Tool variant |
|---|---|---|---|
| Common Hosted Form Service (CHEFS) | `CUSTOM.chefs` | 1 | `CUSTOM.chefsTool` |
| CHEFS Submission Extractor | `CUSTOM.chefsSubmissionExtractor` | 1 | `CUSTOM.chefsSubmissionExtractorTool` |
| CHEFS Resubmit Wait | `CUSTOM.chefsResubmitWait` | 1.1 | `CUSTOM.chefsResubmitWaitTool` (exists, but the docs do not cover using a wait as an agent tool) |

Naming trap: the CHEFS node uses `submissionID` (capital D). The extractor, Resubmit Wait, and WIL use `submissionId`.

## Common Hosted Form Service (CHEFS), `CUSTOM.chefs`

Read-only calls to the CHEFS API. Always production CHEFS. For dev or test forms, use the extractor.

| Parameter | Type | Required | Applies to | Notes |
|---|---|---|---|---|
| `resource` | options: `submission`, `status` | yes | all | Fixed selection, no expressions |
| `operation` | see table below | yes | all | Fixed selection |
| `formID` | string | yes | all | CHEFS Form ID. Upstream Basic username. Expressions allowed. |
| `authorizationToken` | string (password) | yes | all | Local shared secret. Must equal the credential's Authorization Token byte for byte (case and whitespace included). Not sent to CHEFS. |
| `submissionID` | string | yes for two operations | `submission.get`, `status.includeAuthorizationHeaderStatuses` | Expressions allowed |
| `requestOptions` | collection | no | all | Batching, timeout, proxy, allowUnauthorizedCerts. Leave defaults. |

| Resource | Operation (`value`) | UI label | Request | Needs `submissionID` |
|---|---|---|---|---|
| `submission` | `get` | Get | `GET /submissions/{submissionID}` | yes |
| `status` | `getFormStatuses` | Get Form Statuses | `GET /forms/{formID}/statusCodes` | no |
| `status` | `includeAuthorizationHeaderStatuses` | Get Submission Statuses | `GET /submissions/{submissionID}/status` | yes |

The odd operation value `includeAuthorizationHeaderStatuses` is intentional. Use the UI label when you configure it.

Output: the CHEFS JSON response as-is, with no unwrapping. A submission comes back under `submission`, and its answers are under `submission.submission.data`. Status history is useful to detect `REVISING` (a resubmitted submission).

Gotchas:
- The `authorizationToken` check is local and runs before any HTTP call. A mismatch fails with `Authorization failed: Token mismatch`, which does not mean CHEFS rejected the key.
- `formID` plus the credential's API key authenticate upstream. A wrong pair gives an upstream authorization error, not a token error.
- Whitespace-only values are rejected even if both sides match.

## CHEFS Submission Extractor, `CUSTOM.chefsSubmissionExtractor`

Fetches one submission (`GET {baseUrl}/submissions/{submissionId}`) and returns the fields you map, or the whole submission.

| Parameter | Type | Default | Shown when | Notes |
|---|---|---|---|---|
| `submissionId` | string | (required) | always | Trimmed before use. Pattern A: `{{ $json.body.submissionId }}`. Pattern B: `{{ $json.submission_id }}`. Pattern C: `{{ $json.input.submission_id }}`. |
| `fieldMappingMode` | `keyValue`, `json`, `fullSubmission` | `keyValue` | always | UI label: UI Field Pairs, JSON, Get Full Submission Data |
| `draftDeletedHandling` | `process`, `stop`, `route` | `process` | always | UI labels: Process Normally, Stop (Output Nothing), Send to Draft / Deleted Output |
| `missingPathBehavior` | `returnNull`, `throwError` | `returnNull` | `keyValue`, `json` | `throwError` lists every missing path in one error |
| `includeSubmissionMeta` | boolean | `false` | `keyValue`, `json` | Adds `_createdBy`, `_createdAt`, `_updatedBy`, `_updatedAt` |
| `fieldMappings` | `{ mapping: [{ outputKey, sourcePath }] }` | `{}` | `keyValue` | At least one mapping required |
| `fieldMappingJson` | JSON object | `{}` | `json` | Flat object: output key to dot path. Values must be strings. |

Credential: `chefsFormAuth` (required).

### Output by mode

| Mode | Output fields |
|---|---|
| `keyValue` / `json` | Only the mapped keys (plus `_` metadata if enabled). Missing paths are `null` (returnNull) or an error (throwError). |
| `fullSubmission` | The whole inner object: `id`, `formVersionId`, `confirmationId`, `draft`, `deleted`, `submission` (with `submission.data` holding answers), `createdBy`, `createdAt`, `updatedBy`, `updatedAt`. Sample reads `{{ $json.id }}`, `{{ $json.confirmationId }}`, `{{ $json.submission.data.email }}`. |

### Draft and deleted handling

- A submission with `deleted: true` is treated as deleted, even if it also has `draft: true`.
- `process`: passes through like any submission. Nodes saved before this option existed behave this way.
- `stop`: no items for that input, so the run ends there and shows Succeeded.
- `route`: three outputs, in order Submission, Draft, Deleted. The Draft and Deleted outputs carry the same fields.
- Under `route`, an item that errors with Continue On Fail goes to the Submission output, not to a separate Error output. Adding Error output comes from node settings and appears after the three.
- Straight after an event the submission is never a draft (CHEFS notifies only on Submit). A draft appears later, after Recall.

Gotchas:
- Dot paths: numbers index arrays (`items.0.name`). A path that exists with a null value is returned as null, not treated as missing.
- Unmatched outputs with nothing connected end the run for those items.
- For AI tool use, the docs mark `route` as untested. Keep `process` for agents.

## CHEFS Resubmit Wait, `CUSTOM.chefsResubmitWait`

Extends n8n's native Wait node. Resume is locked to **On Webhook Call**, so the Resume selector, HTTP Method and Response Code are hidden (locked to `webhook`, `POST`, `200`).

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `formId` | string | yes | CHEFS form ID. Expressions allowed. |
| `submissionId` | string | yes | Submission to wait for. Expressions allowed. |
| `limitWaitTime` | boolean | no | Default `false`. Enables a deadline. |
| `limitType` | `afterTimeInterval`, `atSpecifiedTime` | no | Default `afterTimeInterval`, shown when `limitWaitTime` is on |
| `resumeAmount` | number | no | Default `1`, with `afterTimeInterval` |
| `resumeUnit` | `seconds`, `minutes`, `hours`, `days` | no | Default `hours` |
| `maxDateAndTime` | string | no | With `atSpecifiedTime` |
| `options` | collection | no | Inherited webhook options (for example `ipWhitelist`, `onlyRunIf`, `ignoreBots`, `webhookSuffix`). Leave defaults unless you need them. |

Credential: Header Auth (`httpHeaderAuth`). The dump also lists `httpBasicAuth` and `jwtAuth`. The docs and sample use Header Auth, the same credential as the Webhook.

Set `incomingAuthentication: "headerAuth"` with the same Header Auth credential as the Webhook (this is what the team sample uses). `get_node_types` lists only `basicAuth` and `none` behind a `resume: form` condition: that is an artifact of the hidden, locked `resume` field, so ignore it for this node.

### What happens at runtime

1. Before pausing, the node reads `formId` and `submissionId` and the execution's resume URL.
2. It POSTs `{ executionId, formId, submissionId, resumeUrl }` to `${N8N_BASE_URL}/rest/custom/v1/chefs/submissions/register` with `Authorization: Bearer ${INTERNAL_AUTH_TOKEN}`. Both variables live in the n8n runtime, not in the node.
3. If either variable is missing, or the POST fails, the node errors before waiting.
4. On resume the webhook must carry a non-empty body, query or params. An empty call fails with `CHEFS Resubmit Wait webhook received no request data`.
5. Resume output: the CHEFS payload under `body`, same as the Webhook, so `{{ $json.body.submissionId }}` works.

Gotchas:
- Only one waiting execution per form and submission. A second registration replaces the first.
- Use the platform URL as the CHEFS Endpoint URL, or the resume never fires (see Pattern A).
- With `limitWaitTime`, a timed-out registration stays in the database.

Full docs:
- https://bcgov.github.io/common-hosted-workflow/community-nodes/chefs (CHEFS node)
- https://bcgov.github.io/common-hosted-workflow/integrations/chefs/credentials-and-nodes (extractor and resume wait)
- https://github.com/bcgov/common-hosted-workflow/tree/main/community-nodes/nodes/CHEFSSubmissionExtractor (extractor README and source)
- https://github.com/bcgov/common-hosted-workflow/tree/main/community-nodes/nodes/CHEFSResubmitWait (resume wait source)
- https://github.com/bcgov/common-hosted-workflow/tree/main/community-nodes/nodes/CHEFS (CHEFS node source)
