---
name: using-chw-custom-nodes
description: Use when building, editing, importing or debugging an n8n workflow on the BC Gov Common Hosted Workflow (CHW) platform, or when the user mentions any CHW node or product by name. Triggers include "CUSTOM." node types, CHEFS, CHEFS Resubmit Wait, CHEFS Submission Extractor, WIL, Workflow Interaction Layer, WIL Trigger, Workflow User Portal, Multi Webhook Wait, Notify, DevX Message Connector, Teams message, CDOGS, document generation, Document Text Extractor, OCR, DMN Decision Table, decision table, Key Value Store, OIDC Token, Site Selected SharePoint, Sites.Selected, CSTAR tenant, personal project, "our custom nodes", or "the CHW node for X". Routes to the chw-chefs-integration, chw-human-in-the-loop, chw-notifications, chw-documents-and-decisions and chw-sharepoint-and-auth skills.
---

# Using CHW Custom Nodes

CHW custom nodes are the BC Gov nodes that n8n workflows use for forms, approvals, notifications, documents, decisions, and SharePoint. This skill is the entry point: it holds the rules that apply to every CHW node and routes to the detail skills. Generic n8n rules live in the `*-official` skills.

## Non-negotiables

1. **Type strings use the `CUSTOM.` prefix.** Write `CUSTOM.chefs`, `CUSTOM.notify`, and so on. The package-style names in each node's `.node.json` metadata (for example `n8n-nodes-notify` or `community-nodes.notify`) are not the type to write in a workflow. Use the wrong form and the node imports as unknown.
2. **Call `get_node_types` with the discriminators before configuring any CHW node.** The tables here map nodes and operations; they are not schemas. Parameter names vary between nodes (CHEFS uses `formID`, CHEFS Resubmit Wait uses `formId`), and the SharePoint operation parameter depends on the resource (`itemOperation`, `fileOperation`, `listOperation`, `userOperation`).
3. **Use the CHW node instead of HTTP Request whenever one exists.** CHEFS, CDOGS, Notify, Teams (via DevX), SharePoint (via Sites.Selected), OIDC tokens, and WIL each have a node. The node owns auth, retries and payload shapes, which an HTTP Request node would have to reimplement by hand.
4. **Credentials only through the n8n credential system.** Never put a token, API key or password in a parameter, Set node or expression. Create the credential type named in the catalog and select it on the node.
5. **Load the official skills alongside this one.** Use `n8n-workflow-lifecycle-official`, `n8n-node-configuration-official`, `n8n-expressions-official`, `n8n-error-handling-official` and `n8n-credentials-and-security-official`. This skill and its children add only CHW-specific facts.

## Platform context

- A team project synced from CSTAR maps to a real CSTAR tenant UUID. A personal project gets a generated tenant ID that is local to CHW and is not a CSTAR tenant. Only you are in a personal project, so a flow that needs other people must use a team project. Source: `docs/platform/personal-project-tenant-mapping.md`.
- The Workflow User Portal shows the actions, messages and triggers for the tenant you select. It only sees workflows and credentials in the project it is scoped to, so place the workflow and its credentials in that project or the portal will not show them. Source: `docs/integrations/chefs/README.md`.
- A tenant ID in the portal can be a personal pseudo-tenant. Do not assume it is CSTAR-backed. Tenant scoping trusts the local tenant-to-project mapping and does not call CSTAR to check membership. Source: `docs/external-ui/wil-tenant-source-and-limitations.md`.

## Decision tree

```
Task needs a CHW capability?
+-- CHEFS form (intake, a single submission, field extraction, resubmit)  -> chw-chefs-integration
+-- Human step: approval, form for a reviewer, portal trigger, wait for N callbacks  -> chw-human-in-the-loop
+-- Email, SMS, delivery status, Teams message                             -> chw-notifications
+-- Document generation, PDF or image text, OCR, decision rules, config   -> chw-documents-and-decisions
+-- SharePoint list/file/user, Graph call, OIDC or OAuth token           -> chw-sharepoint-and-auth
Then: get_node_types (discriminators) -> configure -> validate_workflow -> get_workflow_details to check connections
```

| Skill | Use when (trigger phrases) | Nodes |
|---|---|---|
| `chw-chefs-integration` | "CHEFS", "form submission", "submission ID", "form status", "resubmit", "event subscription", "extract form fields" | CHEFS, CHEFS Resubmit Wait, CHEFS Submission Extractor |
| `chw-human-in-the-loop` | "approval", "Show Form", "action", "Workflow User Portal", "WIL", "wait for callbacks", "portal trigger", "button trigger", "multi sign-off" | Workflow Interaction Layer, WIL Trigger, Multi Webhook Wait |
| `chw-notifications` | "send email", "SMS", "Notify", "template", "delivery status", "Teams", "channel message", "adaptive card" | Notify, DevX Message Connector |
| `chw-documents-and-decisions` | "CDOGS", "generate PDF", "template", "Document Text Extractor", "OCR", "DMN", "decision table", "Key Value Store", "config value" | CDOGS, Document Text Extractor, DMN Decision Table, Key Value Store |
| `chw-sharepoint-and-auth` | "SharePoint", "list item", "document library", "Sites.Selected", "Graph", "OIDC", "access token", "client credentials", "JWT" | Site Selected SharePoint, OIDC Token |

## Node catalog

Credential names are the `name` field of each credential class. Full per-node cards are in `references/NODE_CATALOG.md`.

| Display name | Type | typeVersion | Credential type | Use when | Skill |
|---|---|---|---|---|---|
| Common Hosted Form Service (CHEFS) | `CUSTOM.chefs` | 1 | `chefsApi` | Read a submission, form status codes, or submission status history | chw-chefs-integration |
| CHEFS Resubmit Wait | `CUSTOM.chefsResubmitWait` | 1.1 | `httpHeaderAuth` (n8n built-in, validates the CHEFS key on resume) | Pause until the same CHEFS submission is resubmitted | chw-chefs-integration |
| CHEFS Submission Extractor | `CUSTOM.chefsSubmissionExtractor` | 1 | `chefsFormAuth` | Fetch one submission and pick fields by dot-path | chw-chefs-integration |
| Workflow Interaction Layer | `CUSTOM.workflowInteractionLayer` | 1 | `workflowInteractionLayerApi` (+ `chefsFormAuth` for Show Form) | Create messages and actions for portal actors, or create an action and wait | chw-human-in-the-loop |
| WIL Trigger | `CUSTOM.wilTrigger` | 1 | none | Start a workflow from a portal Button or CHEFS Form trigger | chw-human-in-the-loop |
| Multi Webhook Wait Node | `CUSTOM.multiWebhookWait` | 1 | none (env vars) | Wait until N webhook callbacks arrive, then resume | chw-human-in-the-loop |
| Notify | `CUSTOM.notify` | 1 | `notifyApi` | Send email or SMS, check delivery, manage templates and callbacks | chw-notifications |
| DevX Message Connector | `CUSTOM.devXMessageConnector` | 0.1 | `devXConnector` | Post text, HTML, an adaptive card or a templated payload to a Teams channel | chw-notifications |
| CDOGS | `CUSTOM.cdogs` | 1 | `cdogsOAuth2Api` | Render a document from an inline or cached template; manage templates | chw-documents-and-decisions |
| Document Text Extractor | `CUSTOM.documentTextExtractor` | 1 | none | Extract embedded PDF text, OCR scanned pages or images | chw-documents-and-decisions |
| DMN Decision Table | `CUSTOM.dmnDecisionTable` | 1 | none | Evaluate a decision table (manual, JSON or DMN XML) against each item | chw-documents-and-decisions |
| Key Value Store | `CUSTOM.keyValueStore` | 1 | `keyValueStore` | Load reusable config pairs from a credential into workflow data | chw-documents-and-decisions |
| OIDC Token | `CUSTOM.oidcToken` | 1 | `oidcToken` | Get an OAuth2 token (client credentials or password), optionally decode or verify it | chw-sharepoint-and-auth |
| Site Selected SharePoint | `CUSTOM.siteSelectedSharepoint` | 1 | `siteSelectedSharepointOAuth2Api` | Read or write SharePoint items, files, lists and users under Sites.Selected | chw-sharepoint-and-auth |

**Tool variants.** Nearly every node also exists as `CUSTOM.<name>Tool` (for example `CUSTOM.chefsSubmissionExtractorTool`) for an AI Agent's tool slot. Use the base type in the main flow. `CUSTOM.wilTrigger` has no Tool variant.

## CHW checks

- **Publish the workflow that holds a WIL Trigger.** Only a published workflow appears in the WIL dropdown. Unpublishing it, or deleting the node, makes the trigger fail with `409 WIL_TARGET_UNAVAILABLE`. Renaming either one is safe because WIL stores IDs.
- **Match the CDOGS environment.** The CDOGS Base URL must be the environment of the OAuth2 token endpoint on the credential. A mismatch fails authentication.
- **Match the CHEFS token exactly.** The node's Authorization Token must equal the `chefsApi` credential token, including case and whitespace.
- **Count the outputs.** CHEFS Submission Extractor with draft/deleted routing has three outputs (Submission, Draft, Deleted), and an Error output when On Error continues. Wire each one.
- **Treat Key Value Store values as data.** Credential values flow into downstream node data and can reach any later node, so the sensitive-output marking does not hide them.

## Pointers

- Per-node cards (operations, credentials, inputs and outputs, gotchas, doc and source URLs): read `references/NODE_CATALOG.md`.
- Output shapes, error behavior, continue-on-fail, naming and wait-node mechanics: read `references/CONVENTIONS.md`.
- Depth not in the references (full parameter semantics, error tables, setup steps): WebFetch the public page for the node. Public site: `https://bcgov.github.io/common-hosted-workflow/`. Map the repo path by dropping `docs/` and `.md`, and a `README.md` maps to its folder. Examples: `docs/community-nodes/notify/node-operations.md` becomes `https://bcgov.github.io/common-hosted-workflow/community-nodes/notify/node-operations`. `docs/integrations/chefs/README.md` becomes `https://bcgov.github.io/common-hosted-workflow/integrations/chefs`.
- Key entry pages: `community-nodes/<node>` for each node (for example `community-nodes/chefs`, `community-nodes/workflow-interaction-layer`), `community-nodes/conventions-and-patterns`, `integrations/chefs` (pattern guide), `integrations/chefs/credentials-and-nodes` (CHEFS Resubmit Wait and Submission Extractor), `platform/personal-project-tenant-mapping`, `external-ui/wil-tenant-source-and-limitations`.
- The live instance wins over docs. If a page and `get_node_types` disagree, trust the tool.

## Anti-patterns (red flags)

| Thought | Action |
|---|---|
| "I'll call the CHEFS API with an HTTP Request node" | Load `chw-chefs-integration`. Use the CHEFS node, or the Submission Extractor to pick fields. |
| "I'll use `n8n-nodes-base.microsoftSharePoint`" | Load `chw-sharepoint-and-auth`. Use Site Selected SharePoint with the Sites.Selected credential. |
| "I'll post to Teams via HTTP to the channel proxy" | Load `chw-notifications`. Use the DevX Message Connector node. |
| "I'll use a Wait node with a webhook for an approval" | Load `chw-human-in-the-loop`. Use WIL Create and Wait for a portal actor, or Multi Webhook Wait for N callbacks. |
| "I'll hard-code environment config in a Set node" | Load `chw-documents-and-decisions` and use a Key Value Store credential. |
| "The type is `n8n-nodes-community...` or `community-nodes.xxx`" | Rewrite it as `CUSTOM.<name>`. |
| "I know the parameter names, I'll skip `get_node_types`" | Call `get_node_types` with the discriminators first. Names differ between nodes. |
| "The docs say this parameter exists, so I'll set it" | Check the live schema. Docs can lag the released node. |
| "The portal shows nothing, so the trigger or action is broken" | Check that the workflow and its credentials are in the project the portal is scoped to. |
| "I'll attach `CUSTOM.wilTriggerTool` to the agent" | No such node exists. WIL Trigger has no Tool variant. |
| "Notify returned 202, so the message was delivered" | 202 means accepted, not delivered. Check notification status. |
| "I'll paste the Notify API key into the node" | Create a `notifyApi` credential and select it. |
