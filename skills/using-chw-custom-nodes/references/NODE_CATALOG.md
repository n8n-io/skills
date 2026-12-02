# CHW node catalog

Each card gives the type, discriminators, credential, I/O and the gotchas a builder hits. Confirm parameter names and option values with `get_node_types` before configuring. Public docs are the `Docs` line; source is the `Source` line.

## CDOGS (`CUSTOM.cdogs`, v1)

- **Owner:** chw-documents-and-decisions. **Credential:** `cdogsOAuth2Api` (OAuth2, extends the n8n OAuth2 API).
- **Operations (`operation`):** `checkTemplate`, `generateFromExisting`, `generateFromInline`, `healthCheck` (default), `removeTemplate`, `uploadTemplate`.
- **Input:** one item per render. Template or data comes from a binary field (`binaryPropertyName`, default `data`) or from parameters.
- **Output:** one item per input. Generate operations return a binary field named by `outputBinaryPropertyName`.
- **Gotchas:** `baseUrl` must match the environment of the OAuth2 token endpoint. `convertTo` choices come from the live `GET /fileTypes` of that base URL, so they change per environment.
- **Docs:** https://bcgov.github.io/common-hosted-workflow/community-nodes/cdogs-document-generator
- **Source:** https://github.com/bcgov/common-hosted-workflow/tree/main/community-nodes/nodes/CDOGSDocumentGenerator

## Common Hosted Form Service (CHEFS) (`CUSTOM.chefs`, v1)

- **Owner:** chw-chefs-integration. **Credential:** `chefsApi` (fields `authorizationToken`, `apiKey`).
- **Discriminators:** `resource: submission`, `operation: get`; `resource: status`, `operation: getFormStatuses` (label "Get Form Statuses"); `resource: status`, `operation: includeAuthorizationHeaderStatuses` (label "Get Submission Statuses").
- **Parameters:** `formID`, `submissionID` (capital ID, unlike the other CHEFS nodes), `authorizationToken`.
- **Input:** one item per call. Submission routes need `formID` and `submissionID`. Form status needs only `formID`.
- **Output:** one main output with the upstream JSON response. No custom transform.
- **Gotchas:** read-only. `authorizationToken` must equal the credential token exactly, including case and whitespace. `formID` is the upstream Basic auth username even for submission routes.
- **Docs:** https://bcgov.github.io/common-hosted-workflow/community-nodes/chefs
- **Source:** https://github.com/bcgov/common-hosted-workflow/tree/main/community-nodes/nodes/CHEFS

## CHEFS Resubmit Wait (`CUSTOM.chefsResubmitWait`, v1.1)

- **Owner:** chw-chefs-integration. **Credential:** `httpHeaderAuth` (`incomingAuthentication: "headerAuth"`), the same Header Auth credential as the Pattern A Webhook. It wraps the native Wait node.
- **Parameters:** `formId`, `submissionId` (not `formID` and `submissionID` as on the CHEFS node), `resume`, `httpMethod`, `responseCode`, plus the inherited Wait options. The webhook settings are locked by the node.
- **Input:** one item. Before the workflow pauses, the node registers a pending CHEFS submission webhook with the external-hooks service.
- **Output:** main output, emitted when the CHEFS resubmit callback resumes the execution.
- **Gotchas:** pattern A only (a CHEFS event drives the resume). Registration goes through the external-hooks service, so the wait fails if that service is not available. Use it in place of a plain Wait node for resubmission.
- **Docs:** https://bcgov.github.io/common-hosted-workflow/integrations/chefs/credentials-and-nodes#chefs-resubmit-wait
- **Source:** https://github.com/bcgov/common-hosted-workflow/tree/main/community-nodes/nodes/CHEFSResubmitWait

## CHEFS Submission Extractor (`CUSTOM.chefsSubmissionExtractor`, v1)

- **Owner:** chw-chefs-integration. **Credential:** `chefsFormAuth` (Form ID as Basic username, API key as password).
- **Parameters:** `submissionId`, `fieldMappingMode` (`keyValue` = UI pairs, `json`, `fullSubmission`), `draftDeletedHandling` (`process` default, `stop`, `route`), `missingPathBehavior` (`returnNull` or `throwError`), `includeSubmissionMeta`, `fieldMappings`, and the JSON mapping.
- **Input:** one item per submission ID. Dot-path mappings read from the submission data.
- **Output:** one main output for `process` and `stop`. With `route`, three outputs: Submission, Draft, Deleted. An Error output is added after them when On Error continues.
- **Gotchas:** a submission that is both draft and deleted counts as deleted. Recall in CHEFS turns a submission back into a draft, so a later fetch can return draft data. Fetch once right after the event and reuse the result. An AI tool call may return an empty result for a draft or deleted submission when `route` is set.
- **Docs:** https://bcgov.github.io/common-hosted-workflow/integrations/chefs/credentials-and-nodes#chefs-submission-extractor
- **Source:** https://github.com/bcgov/common-hosted-workflow/tree/main/community-nodes/nodes/CHEFSSubmissionExtractor (has its own README)

## Workflow Interaction Layer (`CUSTOM.workflowInteractionLayer`, v1)

- **Owner:** chw-human-in-the-loop. **Credentials:** `workflowInteractionLayerApi` (always). `chefsFormAuth` is also required only when the action type is `showform`.
- **Discriminators:** `resource: message`, `operation`: `create`, `getByActor`, `list`. `resource: action`, `operation`: `create`, `createAndWait`, `get`, `getByActor`, `list`, `update`.
- **Action types** (set on create): `getapproval`, `showform`, `waitonevent` (label "Wait on Event").
- **Input:** one item. `workflowId` and `workflowInstanceId` fill in from the execution context.
- **Output:** one main output. `createAndWait` pauses the execution and resumes when the actor completes the action through the WIL callback.
- **Gotchas:** the resume URL appears in the waiting tooltip (`$execution.resumeUrl`). Actors are users, roles or groups scoped to the tenant. Tool variant exists.
- **Docs:** https://bcgov.github.io/common-hosted-workflow/community-nodes/workflow-interaction-layer (node operations at `/node-operations`)
- **Source:** https://github.com/bcgov/common-hosted-workflow/tree/main/community-nodes/nodes/WorkflowInteractionLayer

## WIL Trigger (`CUSTOM.wilTrigger`, v1)

- **Owner:** chw-human-in-the-loop. **Credential:** none. **Tool variant:** none.
- **Parameters:** `displayLabel` (defaults to node name), `description`, `acceptedSources` (`button`, `chefs-form`), `inputSource` (`passthrough` or `workflowInputs`), `workflowInputs` (typed fields: String, Number, Boolean, Array, Object), `respondMode` (`immediately` or `lastNode`), `responseTimeoutSec` (default 30, max 120, only with `lastNode`).
- **Input:** none. This is the trigger.
- **Output:** one item per fire: `{ source: "wil", trigger: {id, type, name}, actor: {email, tenantId, roles, groups}, input, firedAt }`. Declared fields that were not supplied are `null`.
- **Gotchas:** the workflow must be published before the node appears in WIL. The run uses the workflow owner's credentials, and the triggering user is passed as data, not impersonated. Runs appear as trigger-started executions. The default accepted type strings are `CUSTOM.wilTrigger` and `community-nodes.wilTrigger`, set by `WIL_TRIGGER_NODE_TYPES`. Write `CUSTOM.wilTrigger` in new workflows anyway.
- **Docs:** https://bcgov.github.io/common-hosted-workflow/community-nodes/wil-trigger
- **Source:** https://github.com/bcgov/common-hosted-workflow/tree/main/community-nodes/nodes/WilTrigger

## Multi Webhook Wait Node (`CUSTOM.multiWebhookWait`, v1)

- **Owner:** chw-human-in-the-loop. **Credential:** none. Reads env vars `N8N_BASE_URL` (or `WEBHOOK_URL`) and `INTERNAL_AUTH_TOKEN`, which the deployment sets.
- **Operations (`operation`):** `wait`, `clear`.
- **Parameters (wait):** `useStaticExpectedCalls` (static list of `queryParam` / `queryValue` pairs, or `expectedCallsDynamic` from a previous node's JSON), `limitWaitTime`, `timeoutAmount`, `timeoutUnit`, `enableNotify`, `notifyUrl`, `additionalData`.
- **Input:** one item. `wait` registers one callback URL per expected call and pauses.
- **Output:** one main output. Resumes when all expected callbacks arrive. Duplicate callbacks are ignored. `clear` returns the completion status and removes the stored state.
- **Gotchas:** state is in PostgreSQL, so it survives restarts. Wire the timeout branch to `clear` to get an accurate partial report.
- **Docs:** https://bcgov.github.io/common-hosted-workflow/community-nodes/multi-webhook-wait
- **Source:** https://github.com/bcgov/common-hosted-workflow/tree/main/community-nodes/nodes/MultiWebhookWait

## Notify (`CUSTOM.notify`, v1)

- **Owner:** chw-notifications. **Credential:** `notifyApi` (`baseUrl`, `apiKey`). Health needs only `baseUrl`.
- **Discriminators:** `send`: `sendNotification`, `sendEmail`, `sendSms`, `cancelOrReschedule`. `notificationStatus`: `listNotificationRequests`, `listDeliveryRecords`, `getDeliveryRecords`. `templates`: `listTemplates`, `createTemplate`, `getTemplate`, `updateTemplate`, `deleteTemplate`, `previewTemplate`. `webhooks`: `registerCallback`, `updateCallback`, `deleteCallback`. `service`: `checkHealth`.
- **Input:** one item per call. Sends accept a `Preview` toggle (`?preview=true`) that renders without sending.
- **Output:** one main output with the upstream API response. A send returns `202` with a `notifyId`.
- **Gotchas:** `202` means accepted, not delivered. Follow up with notification status (the `notifyId` is the `id` there). Template create, update and delete need the `NOTIFY_TEMPLATE_EDITOR` role on the key. SMS sends return `403` for tenants without SMS. Sends have side effects, so test with preview first.
- **Docs:** https://bcgov.github.io/common-hosted-workflow/community-nodes/notify (credentials at `/notify/credentials`)
- **Source:** https://github.com/bcgov/common-hosted-workflow/tree/main/community-nodes/nodes/Notify

## DevX Message Connector (`CUSTOM.devXMessageConnector`, typeVersion 0.1)

- **Owner:** chw-notifications. **Credential:** `devXConnector` (field: Teams Channel Link).
- **Parameters:** `type` (`template`, `text`, `html`, `card`), `source` (only with `template`: `rocket-chat`, `github`, `backup-container`, `sysdig`, `status-cake`, `uptime-com`, `generic`), `mode` (`send` or `preview`), plus payload fields.
- **Input:** one item. Template sources expect that vendor's webhook payload. `generic` takes a payload you shape.
- **Output:** one main output. `send` posts to the Teams channel. `preview` calls the preview endpoint and posts nothing.
- **Gotchas:** this is the Teams path. Do not call the channel proxy with HTTP. Run `preview` first to check the rendered message.
- **Docs:** https://bcgov.github.io/common-hosted-workflow/community-nodes/devx-message-connector/workflow-guide
- **Source:** https://github.com/bcgov/common-hosted-workflow/tree/main/community-nodes/nodes/DevXMessageConnector

## DMN Decision Table (`CUSTOM.dmnDecisionTable`, v1)

- **Owner:** chw-documents-and-decisions. **Credential:** none.
- **Parameters:** `tableSource` (`manual`, `json`, `dmnXml`), `decisionId` (XML), `tableVersion`, `hitPolicy`, no-match behavior (default output, null outputs, or throw), result key and output mode (merge, single key, envelope).
- **Input:** one item per evaluation. Inputs are read by name from item JSON or set per item.
- **Output:** one main output. Outputs are written into the item (merge, single result key, or envelope with metadata).
- **Gotchas:** not a full FEEL engine. Arithmetic, general functions and chained decisions are unsupported. The table is read from the first item in the batch. XML imports default to UNIQUE when `hitPolicy` is missing. Multi-hit outputs are arrays per output.
- **Docs:** https://bcgov.github.io/common-hosted-workflow/community-nodes/dmn-decision-table
- **Source:** https://github.com/bcgov/common-hosted-workflow/tree/main/community-nodes/nodes/DmnDecisionTable

## Document Text Extractor (`CUSTOM.documentTextExtractor`, v1)

- **Owner:** chw-documents-and-decisions. **Credential:** none.
- **Parameters:** `mode` (`auto` = Automatic, `text` = Embedded Text Only, `ocr` = OCR All Pages), `binaryPropertyName` (default `data`), `language`, `pageSegmentationMode`, `maxPages`, `renderScale`, `password`, `destinationField` (default `documentText`), `keepBinary`.
- **Input:** one binary item holding a PDF or image.
- **Output:** the item JSON with `documentText` (or the configured destination): `text`, `method`, `pages[]` (each with `method` and `confidence`), `pageCount`, `processedPageCount`, `truncated`.
- **Gotchas:** images always use OCR. In Automatic mode, only pages below the minimum non-whitespace length are OCRed. Limits: 25 MB input, 100 PDF pages. OCR language data may download on first use, so workers need outbound access.
- **Docs:** https://bcgov.github.io/common-hosted-workflow/community-nodes/document-text-extractor
- **Source:** https://github.com/bcgov/common-hosted-workflow/tree/main/community-nodes/nodes/DocumentTextExtractor

## Key Value Store (`CUSTOM.keyValueStore`, v1)

- **Owner:** chw-documents-and-decisions. **Credential:** `keyValueStore` (a `Pairs` collection of unique `Key` and `Value` strings).
- **Parameters:** `outputFormat` (`both` default, `object`, `array`).
- **Input:** one item per input. Read-only, with no write, lookup or TTL.
- **Output:** one item per input with `values` (object) and/or `pairs` (array of `{name, value}`). Input JSON and binary are replaced, not merged.
- **Gotchas:** credential values become downstream execution data, so later nodes can read, store or send them. Password masking does not stop that. Use it for config, not secrets you would not pass onward.
- **Docs:** https://bcgov.github.io/common-hosted-workflow/community-nodes/key-value-store
- **Source:** https://github.com/bcgov/common-hosted-workflow/tree/main/community-nodes/nodes/KeyValueStore

## OIDC Token (`CUSTOM.oidcToken`, v1)

- **Owner:** chw-sharepoint-and-auth. **Credential:** `oidcToken` (OIDC issuer, token endpoint, JWKS URI, client ID and secret, username and password).
- **Parameters:** `grantType` (`client_credentials` or `password`), `processingMode` (`none`, `decode`, `verify`), `scope`, `clockTolerance`, and for verify `expectedIssuer` and `expectedAudience`.
- **Input:** one item. Fetches the token from the credential endpoints.
- **Output:** the token response. `decode` adds `decodedToken` and `tokenClaims`. `verify` checks the signature against the JWKS URI.
- **Gotchas:** the password grant uses the credential's username and password. Verify needs the JWKS URI on the credential. Use this node for tokens instead of an HTTP Request.
- **Docs:** https://bcgov.github.io/common-hosted-workflow/community-nodes/oidc-token (credentials at `/oidc-token/credentials`)
- **Source:** https://github.com/bcgov/common-hosted-workflow/tree/main/community-nodes/nodes/OidcToken

## Site Selected SharePoint (`CUSTOM.siteSelectedSharepoint`, v1)

- **Owner:** chw-sharepoint-and-auth. **Credential:** `siteSelectedSharepointOAuth2Api` (tenant ID, client ID and secret, Graph base URL, default site URL, metadata cache TTL, max retries, grant type, token URL).
- **Resource and operation parameter pairs:** `resource: item` uses `itemOperation` (`create`, `createOrUpdate`, `delete`, `get`, `getColumnMap`, `getMany`, `update`). `resource: file` uses `fileOperation` (`delete`, `download`, `get`, `getMany`, `listFolder`, `update`, `upload`). `resource: list` uses `listOperation` (`get`, `getMany`). `resource: user` uses `userOperation` (`ensureUser`, `getByLookupId`, `getLookupId`, `getMany`).
- **Input:** one item. Site defaults to the credential's default site URL.
- **Output:** one main output. Item get and getMany flatten `fields` and map internal names back to display names by default (Simplify).
- **Gotchas:** app-only Sites.Selected access must already be granted on the site. Person fields take an email and resolve to a lookup ID. `ensureUser` also needs SharePoint REST permission. Files over 4 MB upload in chunks. Metadata is cached for 15 minutes by default.
- **Docs:** https://bcgov.github.io/common-hosted-workflow/community-nodes/site-selected-sharepoint (credentials at `/site-selected-sharepoint/credentials`)
- **Source:** https://github.com/bcgov/common-hosted-workflow/tree/main/community-nodes/nodes/SiteSelectedSharepoint

Full docs: each node card above links its own page under https://bcgov.github.io/common-hosted-workflow/community-nodes/<node>
