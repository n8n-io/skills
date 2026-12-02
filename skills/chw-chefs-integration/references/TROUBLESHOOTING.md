# CHEFS troubleshooting

Symptom, likely cause, fix. Rows marked (code) come from node error messages in the source; the rest come from the docs.

## Events and resubmission (pattern A)

| Symptom | Cause | Fix |
|---|---|---|
| CHEFS submits, no execution appears | Workflow not published; Webhook Path differs from the last segment of the Endpoint URL; Endpoint URL points at another environment | Publish, align the path, check the host |
| CHEFS reports `403` or an authorization error | Endpoint Token or Key does not match the Header Auth Value or Name on the Webhook (or Resubmit Wait) | Re-enter the Header Auth credential to match CHEFS exactly |
| CHEFS reports `400` for a form publish or unpublish | Expected. Those events have no `submissionId` and are not forwarded. | Ignore, or filter with an If node on `subscriptionEvent` |
| A resubmission starts a new execution instead of resuming | Endpoint URL is `/webhook/<path>` instead of `/rest/custom/v1/chefs/<path>`, or the run is not yet at CHEFS Resubmit Wait | Change the Endpoint URL. Check the run reached the wait. |
| Resubmit Wait fails with `N8N_BASE_URL is not configured` (code) | Runtime lacks `N8N_BASE_URL` | Platform team sets it |
| Resubmit Wait fails with `INTERNAL_AUTH_TOKEN is not configured` (code) | Runtime lacks `INTERNAL_AUTH_TOKEN` | Platform team sets it |
| Resubmit Wait fails with `Failed to register CHEFS submission webhook` (code) | POST to the register route failed | Check the external-hooks service is reachable and the token matches |
| Resume call errors with `CHEFS Resubmit Wait webhook received no request data` (code) | The resume call had no body, query or params | Resume with the CHEFS payload, not a bare GET |
| Resubmission after a Limit Wait Time timeout errors | The stale registration points at a finished execution | Start a fresh submission, or avoid time limits on Resubmit Wait |
| Submitter has no Recall Submission button | Recall disabled on the form, user is not the submitter, or submission is Assigned, Completed or Deleted | Enable recall in form settings, or accept the limitation |
| Run stops at the extractor with no output, shows Succeeded | Submission is a draft at fetch time (usually recalled). With `stop`, dropped. With `route`, it went to the unconnected Draft output. | Connect the Draft output, and reuse the output from straight after the event instead of fetching again |

## Extractor

| Symptom | Cause | Fix |
|---|---|---|
| Field comes back `null` | The source path does not match the field API name (nested containers, grids, `items.0.x`) | Run once with Get Full Submission Data to see the real structure |
| `The following fields do not exist on the submission: ...` (code) | `throwError` mode with missing paths | Fix the paths, or switch to `returnNull` |
| `Invalid field mapping JSON: ...` (code) | Malformed JSON in `fieldMappingJson` | Fix the JSON |
| `Field mapping JSON must be a flat object...` or `Field mapping value for "..." must be a string` (code) | Nested or non-string values in the mapping JSON | Map each output key to a string path |
| `At least one field mapping is required` (code) | No mappings in keyValue or json mode | Add a mapping, or use Get Full Submission Data |
| `Unexpected CHEFS API response structure: missing submission wrapper` or `...missing submission data` (code) | Response is not a CHEFS submission (wrong ID, or an error page) | Check the Submission ID and the credential's Base URL |
| `CHEFS credentials are incomplete: formId and apiKey are required` (code) | Credential missing Form ID or API Key | Fill both fields |
| `Submission ID is required and cannot be empty` (code) | Expression resolves to an empty string | Check the upstream node. For pattern C the value is `$json.input.submission_id`. |
| 401 or 403 from CHEFS (`NodeApiError`) | Form ID and API key pair wrong for this base URL | Run Test on the credential |
| 404 from CHEFS | Submission not found, or it belongs to another form | Check the ID and the form it came from |

## Credentials and the CHEFS node

| Symptom | Cause | Fix |
|---|---|---|
| `Authorization failed: Token mismatch` (code) | Node Authorization Token differs from the credential's, including case or whitespace | Make them identical (local check, no request was sent) |
| `Node Authorization Token must be a nonblank string` or `Credential Authorization Token must be a nonblank string` (code) | Empty or whitespace-only token | Set a real value on both sides |
| `Credential API Key must be a nonblank string` (code) | Empty API key | Enter the form's key |
| `Form ID (formID) must be a nonblank string` or `Submission ID (submissionID) must be a nonblank string` (code) | Empty identifier, or an expression returned empty | Check the expression |
| Upstream authentication error after the local check passes | Form ID and API key do not match, or the form lacks API access | Check the pair and the form's API access settings |
| Test passes in n8n but portal says `Cannot connect to CHEFS with the selected CHEFS credential` | Wrong base URL, form ID or key in the credential | Re-enter and Test again |
| Need status codes for a dev or test form | The CHEFS node calls production CHEFS only | Use the extractor for the submission, and a production form for status codes |

## Show Form action (pattern B)

| Symptom | Cause | Fix |
|---|---|---|
| Node error `Select a "CHEFS Form Authentication" credential` | Credential not selected on the WIL node | Select it in the node's Credentials section |
| Action opens with `Cannot connect to CHEFS with the selected CHEFS credential` | Wrong base URL, form ID or key | Test the credential in n8n, fix it |
| Action or trigger shows `Not authorized to use this CHEFS credential` | Credential not shared with a project linked to the tenant | Share the credential with the workflow's project |
| Form shows `Failed to load form` | CHEFS viewer script did not load (network or blocked origin) | Refresh. If it persists, ask the platform team. |
| Group or role action stays Pending | Nobody has claimed it. Group and role actions need a claim first. | An actor clicks Claim action. Unclaim returns it to the queue. |
| Action ends in "waiting" after a timeout | Limit Wait Time expired. Output is the input items, not a status. | Read `wilActionStatus` from execution custom data in a Code node |

## CHEFS Form trigger (pattern C)

| Symptom | Cause | Fix |
|---|---|---|
| Workflow missing from the trigger's dropdown | Not published; WIL Trigger's Accepted Sources lacks CHEFS Form; or the project is not linked to the tenant | Publish, fix the node, check the project |
| Trigger shows Unpublished | Workflow no longer published | Publish again |
| Trigger shows Node removed | WIL Trigger deleted or disabled | Restore it, or re-point the trigger |
| Firing returns `409 WIL_TARGET_UNAVAILABLE` | Same as unpublished or node removed | As above |
| Dropdown empty, firing returns `503` | Platform team turned triggers off | Ask the platform team |

Full docs for each area:
- https://bcgov.github.io/common-hosted-workflow/integrations/chefs/credentials-and-nodes (troubleshooting table in source)
- https://bcgov.github.io/common-hosted-workflow/integrations/chefs/event-subscription
- https://bcgov.github.io/common-hosted-workflow/integrations/chefs/wil-show-form
- https://bcgov.github.io/common-hosted-workflow/integrations/chefs/portal-chefs-form-trigger
