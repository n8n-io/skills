---
name: chw-chefs-integration
description: Use when connecting CHEFS (Common Hosted Form Service) forms to n8n workflows on the Common Hosted Workflow (CHW) platform. Covers the Event Subscription webhook from CHEFS (external-hooks route /rest/custom/v1/chefs/), resubmission with CHEFS Resubmit Wait, the Workflow Interaction Layer Show Form action, the Portal CHEFS Form trigger with WIL Trigger, the CHEFS Submission Extractor, the Common Hosted Form Service (CHEFS) node, and the CHEFS Form Authentication and CHEFS API credentials. Trigger on "CHEFS", "chefs", "Common Hosted Form Service", "CUSTOM.chefs", "CUSTOM.chefsResubmitWait", "CUSTOM.chefsSubmissionExtractor", "CHEFS Resubmit Wait", "CHEFS Submission Extractor", "Show Form", "Event Subscription", "Endpoint URL", "Recall Submission", "Skip CHEFS Submission", "CHEFS Form trigger", "submission ID", "formId", "x-n8n-chef-key", "Header Auth" with CHEFS, or a request to get form data into a workflow, send a form to a reviewer in the portal, or let staff start a workflow from a form.
---

# CHEFS integration on CHW

CHEFS forms reach a CHW workflow in three ways. Pick one per form-to-step connection, then read the matching reference. Combine them as needed (A to B, C to B).

## Non-negotiables

1. **Point CHEFS at the external-hooks route, not the raw webhook.** Use `https://<host>/rest/custom/v1/chefs/<webhookPath>`. The raw `/webhook/<path>` URL starts a new execution for every resubmission, and it never resumes a CHEFS Resubmit Wait. The route forwards a fresh submission to the Webhook and a resubmission to the waiting execution. Its `<webhookPath>` must equal the Webhook node's Path.
2. **One CHEFS Form Authentication credential per form and environment.** Each CHEFS form has its own API key. The Form ID is the Basic username and the API key is the password, so a mismatched pair fails with an upstream auth error. Never reuse one credential for two forms.
3. **The CHEFS form must be published.** Event Subscription only appears after publishing, and Show Form actions and portal triggers cannot render an unpublished form.
4. **The credential must be visible to the tenant.** For patterns B and C, the CHEFS credential must be owned by or shared with an n8n project linked to the tenant. The portal lists only credentials the signed-in user can read, and an unshared credential returns `Not authorized to use this CHEFS credential`.
5. **Read the submission once, right after the event or resume, then reuse it.** After a submitter clicks Recall, CHEFS returns their in-progress draft, and no API call returns the version they had submitted. Later fetches in the same run can return the wrong data.

Get the node type and parameter list from `get_node_types` (with discriminators) before configuring any CHEFS or WIL node, because the nodes change. Parameter names in the references were checked against the type dumps at writing time.

## Decision tree

```
Does the form start a new case?
├─ Yes: do submitters use CHEFS directly (public, external)?
│   ├─ Yes → Pattern A (Event Subscription)
│   └─ No, staff sign in to the portal → Pattern C (Portal CHEFS Form trigger, WIL Trigger)
└─ No, it is a step in a running case → Pattern B (WIL Show Form action)

Does the submitter need to correct their own submission and the case resume?
└─ Yes → Pattern A with CHEFS Resubmit Wait (the platform URL is mandatory)

Do you need the answers?
├─ Pattern A/B/C with CHEFS stored (default) → CHEFS Submission Extractor, Submission ID from the pattern's output
├─ Pattern B/C with Skip CHEFS Submission on → no extractor, the form data is in the output
└─ Only status codes or status history → Common Hosted Form Service (CHEFS) node (production CHEFS only)

Is the CHEFS form on dev or test?
└─ Use the CHEFS Submission Extractor (its credential has a Base URL). The CHEFS node is production only.
```

Typical combinations: A to B (public applicant submits, then a reviewer group gets a Show Form action), C to B (staff starts a request from the portal, a second person approves it with a form).

## Pointers

| For | Read |
|---|---|
| Pattern A: Event Subscription, Webhook, Resubmit Wait loop, sample | `references/PATTERN_A_EVENT_SUBSCRIPTION.md` |
| Pattern B: WIL Show Form action, prefill, skip, callback shapes | `references/PATTERN_B_WIL_SHOW_FORM.md` |
| Pattern C: portal CHEFS Form trigger, WIL Trigger node, actors | `references/PATTERN_C_PORTAL_TRIGGER.md` |
| Every parameter of the three CHEFS nodes | `references/CHEFS_NODES.md` |
| Which credential goes where, and how to get the key | `references/CREDENTIALS.md` |
| Symptom to cause to fix | `references/TROUBLESHOOTING.md` |
| Importable workflow (Pattern A review loop) | `references/examples/event-subscription-review-loop.json` |

WIL and WIL Trigger parameter depth (Actor ID, Create vs Create Wait, limits, Button triggers) lives in `chw-human-in-the-loop`. The references here give only the CHEFS-specific settings for patterns B and C.

Full docs (WebFetch when a detail is missing here):
- https://bcgov.github.io/common-hosted-workflow/integrations/chefs
- https://bcgov.github.io/common-hosted-workflow/integrations/chefs/event-subscription
- https://bcgov.github.io/common-hosted-workflow/integrations/chefs/wil-show-form
- https://bcgov.github.io/common-hosted-workflow/integrations/chefs/portal-chefs-form-trigger
- https://bcgov.github.io/common-hosted-workflow/integrations/chefs/credentials-and-nodes
- https://bcgov.github.io/common-hosted-workflow/community-nodes/chefs

## Anti-patterns

- Putting `/webhook/<path>` in the CHEFS Endpoint URL on a flow that uses CHEFS Resubmit Wait. Resubmissions then restart the workflow.
- Using one `chefsFormAuth` credential for two forms, or pasting the API key into a Set node, Code node, `formPreFillData`, or an action title. Only the credential ID belongs in workflow JSON.
- Fetching the submission again later in the run to "refresh" it. After Recall you get the draft.
- Treating `actor` (pattern C) or a callback `formData` (pattern B) as verified input. Validate amounts and IDs again in the workflow.
- Returning sensitive fields in a WIL Trigger `Last Node` response. Allowed users see that output.
- Expecting a Show Form action to edit an existing submission. It always creates a new one.
- Setting Limit Wait Time on CHEFS Resubmit Wait and assuming a late resubmission still resumes. The stale registration then points at a finished execution.
- Assuming CHEFS sends an event on draft saves. It sends one only on Submit.
