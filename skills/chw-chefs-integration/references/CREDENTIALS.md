# CHEFS credentials

Three different credentials look similar. They do different jobs, and only one of them belongs on each node.

| Credential | Type name | Holds | Used by |
|---|---|---|---|
| CHEFS Form Authentication | `chefsFormAuth` | Form Name, Base URL, Form ID, API Key (per form) | CHEFS Submission Extractor, WIL Show Form action, WIL CHEFS Form trigger (portal) |
| CHEFS API | `chefsApi` | Authorization Token (local), API Key (per form) | Common Hosted Form Service (CHEFS) node only |
| Header Auth | `httpHeaderAuth` (n8n built-in) | Header Name and secret | Webhook (Pattern A), CHEFS Resubmit Wait (Pattern A). Not a CHEFS credential. |
| Workflow Interaction Layer API | `workflowInteractionLayerApi` | WIL API access | Workflow Interaction Layer node (not CHEFS, but needed for B) |

## CHEFS Form Authentication (`chefsFormAuth`)

One per CHEFS form and environment.

| Field | Notes |
|---|---|
| Form Name | Label for pickers. Not sent to CHEFS. |
| Base URL | CHEFS API base. Default `https://submit.digital.gov.bc.ca/app/api/v1`. Use the dev or test CHEFS URL for non-prod forms. |
| Form ID | Sent as the Basic auth username |
| API Key | Sent as the Basic auth password. Stored encrypted. Password-masked. |

How the request is built: `Authorization: Basic base64(formId:apiKey)`. Test calls `POST {Base URL without /api/v1}/gateway/v1/auth/token/forms/{formId}`. A successful test proves the form ID and key pair works for that base URL.

Rules:
- The Base URL origin must be allowed by the platform (`CHEFS_BASE_URL` or `CHEFS_ALLOWED_ORIGINS`). Otherwise the portal rejects the credential. Ask the platform team to add dev or test origins.
- For portal use (B and C), the credential must be owned by or shared with the workflow's project linked to the tenant.
- The API key never reaches the browser or an action payload. Only the credential ID is stored.
- After rotating a key in CHEFS, update the credential. Existing actions and triggers reference the credential, so they keep working.

## CHEFS API (`chefsApi`)

Used only by the Common Hosted Form Service (CHEFS) node.

| Field | Notes |
|---|---|
| Authorization Token | Local shared secret. The node's `authorizationToken` must match it exactly (UTF-8 bytes, case and whitespace). Checked locally, never sent to CHEFS. |
| API Key | The form's API key, sent as the Basic password |

The node also needs `formID` (the form ID) on the node itself. The base URL is fixed to production.

## Header Auth (pattern A)

This is n8n's generic Header Auth, not a CHEFS type. It checks the shared key that CHEFS sends with each event.

| Field | Value |
|---|---|
| Name | `x-n8n-chef-key` (must match CHEFS **Key**) |
| Value | Random secret (CHEFS **Endpoint Token**) |

Attach the same credential to the Webhook and to CHEFS Resubmit Wait. Name it clearly, for example `CHEFS Event Key, Trip Plan`.

## Getting the form ID and API key

1. You need a published form, and you must be its owner or a form designer.
2. In CHEFS, go to **Manage Form → API Key**. Each form has its own key.
3. Use the form ID with that key in the credential. Create it in n8n, or in the portal from the CHEFS Form trigger screen.

CHEFS's own steps for generating keys: https://developer.gov.bc.ca/docs/default/component/chefs-techdocs/Capabilities/Data-Management/Generating-API-keys/

## Decision: which credential on which node

| Node | Credential |
|---|---|
| CHEFS Submission Extractor | `chefsFormAuth` |
| WIL (Show Form) | `workflowInteractionLayerApi` and `chefsFormAuth` |
| WIL Trigger (CHEFS portal trigger) | `chefsFormAuth` is attached in the portal, not on the WIL Trigger node |
| Webhook (A) | Header Auth |
| CHEFS Resubmit Wait (A) | Header Auth |
| Common Hosted Form Service (CHEFS) | `chefsApi` |

Full docs:
- https://bcgov.github.io/common-hosted-workflow/integrations/chefs/credentials-and-nodes
- https://bcgov.github.io/common-hosted-workflow/community-nodes/chefs/credentials
