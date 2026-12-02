# CHW conventions for workflow builders

Behavior a builder relies on, drawn from `docs/community-nodes/conventions-and-patterns.md` and the node READMEs. Node-authoring rules are left out.

## Types and names

- The type is `CUSTOM.<name>`, where `<name>` is the node's camelCase `description.name`. Find nodes by type, because display names differ (display "Multi Webhook Wait Node" is type `CUSTOM.multiWebhookWait`).
- Set `typeVersion` from the catalog. Two nodes are not version 1: CHEFS Resubmit Wait (`1.1`) and DevX Message Connector (`0.1`).
- Parameter casing is not uniform. CHEFS uses `formID` and `submissionID`. CHEFS Resubmit Wait and CHEFS Submission Extractor use `formId` and `submissionId`. Confirm each name with `get_node_types`.
- Some nodes split the operation into one parameter per resource: Site Selected SharePoint uses `itemOperation`, `fileOperation`, `listOperation` and `userOperation`. Most other nodes use a single `operation`.
- Operation values are camelCase identifiers, and their UI labels can differ. For example, the CHEFS value `includeAuthorizationHeaderStatuses` is labeled "Get Submission Statuses".

## Errors and continue-on-fail

- Validation failures (a blank required field, an unusable credential) stop the item before any network call. The message names the bad field.
- HTTP failures where the upstream API responded surface the status and the response body, so the error text is the upstream reason.
- With the node set to continue on error, a failed item is emitted as `{ "error": "<message>" }`, paired to the input item that caused it. Later items still run. Branch on the `error` key downstream, because an error item sits in the same position as a success item.
- Shared configuration errors, such as a malformed decision table, fail before the item loop even when continue-on-error is on.
- The general error-branch rules (4xx for caller errors, 5xx for execution errors, an error branch on each fallible node) belong to `n8n-error-handling-official`.

## Output shapes

- One main output unless the catalog says otherwise. Each output item pairs with its input item.
- CHEFS and Notify are declarative. They return the upstream JSON unchanged, with no custom transform.
- Document Text Extractor writes the result to `documentText` (or the configured destination field), keeps the input JSON, and drops the binary unless Keep Input Binary is set.
- Key Value Store replaces the input JSON and binary with `values` and `pairs`. It does not merge.
- DMN Decision Table writes outputs by Output Mode: merged into the item, under a single result key, or inside an envelope with `decisionId`, `tableVersion` and `data`.
- CHEFS Submission Extractor has three outputs when draft or deleted handling is `route` (Submission, Draft, Deleted), plus an Error output when continue-on-error is set.
- CDOGS generate operations return a binary field named by the output binary property.

## Waiting nodes

- WIL Create and Wait, CHEFS Resubmit Wait and Multi Webhook Wait pause the execution. The editor's waiting tooltip shows `$execution.resumeUrl`.
- Multi Webhook Wait's `clear` operation returns the completion status and removes persisted state. Wire the timeout branch to it so the partial report is accurate.
- Duplicate callbacks to Multi Webhook Wait are ignored, so retries from the caller are safe.

## Configuration and secrets

- Put secrets in a credential. Credential fields marked as passwords are masked in the editor, but a value that a node outputs (see Key Value Store) is ordinary data after that.
- Base URLs vary by where the field lives. Notify and SharePoint take the base URL on the credential. CDOGS takes `baseUrl` as a parameter and must match the OAuth2 token endpoint. CHEFS uses a fixed base URL.
- Multi Webhook Wait reads `N8N_BASE_URL` (or `WEBHOOK_URL`) and `INTERNAL_AUTH_TOKEN` from the environment. The deployment sets these. A builder does not set them in the workflow.
- Notify sends use `202` to mean accepted. Delivery is a separate status check.

Full docs: https://bcgov.github.io/common-hosted-workflow/community-nodes/conventions-and-patterns
