# Pattern A: CHEFS Event Subscription

CHEFS calls an endpoint on each submission. The endpoint starts a Webhook execution for a fresh submission, or resumes a waiting CHEFS Resubmit Wait for a resubmission of the same submission. Use it for forms submitters fill in on CHEFS itself.

## Endpoint routing

| CHEFS call | What the platform does |
|---|---|
| Body has no `formId` or `submissionId` (form publish or unpublish) | Rejected with `400` by request validation. No run. Expected. |
| `subscriptionEvent` other than `eventSubmission` | Acknowledged `200`, ignored. |
| `eventSubmission`, and a CHEFS Resubmit Wait registered this form and submission | Forwarded to that execution's resume URL. The registration is then deleted. |
| `eventSubmission`, nothing registered | Forwarded to `/webhook/<webhookPath>`, starting a new execution at the Webhook node. |

The endpoint does not check the key. It passes headers through, and the Header Auth credential on the Webhook (and on CHEFS Resubmit Wait) rejects a wrong or missing key. CHEFS receives the same status code back.

## Step 1: credentials

| Credential | Type | Set it to |
|---|---|---|
| Event key | Header Auth (`httpHeaderAuth`) | Name: `x-n8n-chef-key` (must match CHEFS **Key**). Value: a long random secret (CHEFS **Endpoint Token**). |
| Form access | CHEFS Form Authentication (`chefsFormAuth`) | Form ID and API key of this form. Used by the extractor. |

Save the Header Auth credential in the project that owns the workflow, with a clear name such as `CHEFS Event Key, Trip Plan`. The same Header Auth credential goes on both the Webhook and CHEFS Resubmit Wait.

## Step 2: build the workflow

Minimum shape:

```
Webhook (POST, path "trip-plan", Header Auth)
  → CHEFS Submission Extractor (Submission ID = {{ $json.body.submissionId }})
  → your logic
```

### Webhook output

The Webhook puts the CHEFS payload under `body`:

```json
{
  "headers": { "x-n8n-chef-key": "...", "...": "..." },
  "params": {},
  "query": {},
  "body": {
    "formId": "00000000-0000-0000-0000-000000000000",
    "formVersion": "00000000-0000-0000-0000-000000000000",
    "subscriptionEvent": "eventSubmission",
    "submissionId": "00000000-0000-0000-0000-000000000000"
  }
}
```

CHEFS sends only IDs. The extractor fetches the answers.

| Webhook setting | Value |
|---|---|
| HTTP Method | `POST` |
| Path | Readable and unique, for example `trip-plan`. This is `<webhookPath>`. |
| Authentication | Header Auth (`authentication: "headerAuth"`) |
| Respond | Immediately (default) |

### Fetch once, straight after the event

Put the extractor directly after the Webhook. Reference its output later with `{{ $('Extract Submission').item.json }}`, or store it in a Data Table for long cases. Do not fetch again later in the run (see non-negotiable 5 in SKILL.md).

## Step 3: configure CHEFS

1. Publish the form.
2. In CHEFS, go to **Manage Form → Form Settings → Edit**, tick **Allow event subscription**, save.
3. Fill the Event Subscription panel:

| CHEFS field | Value |
|---|---|
| Endpoint URL | Platform URL below |
| Key | Header Auth Name, for example `x-n8n-chef-key` |
| Endpoint Token | Header Auth Value |

### Which Endpoint URL

| Endpoint URL | Use when |
|---|---|
| `https://<host>/rest/custom/v1/chefs/<webhookPath>` (recommended) | Always. **Required** whenever the workflow has a CHEFS Resubmit Wait. |
| `https://<host>/webhook/<webhookPath>` (direct) | No Resubmit Wait. Every submission and every resubmission starts a new run, so the workflow must tell them apart (for example by storing `submissionId` in a Data Table and checking it at the start, or by checking the status with the CHEFS node: a submission that went through `REVISING` was resubmitted). |

Form publish and unpublish events also reach the direct webhook and start runs with no `submissionId`. Put an If node on `{{ $json.body.subscriptionEvent }}` equal to `eventSubmission` before the extractor.

Production host is `https://workflow.digital.gov.bc.ca`. Dev uses a different host with the same path. Keep the path, change the host.

## Step 4: activate and test

1. Activate (publish) the workflow. Endpoint URLs reach the production `/webhook/<path>`, so an open editor canvas is not called. To debug, use **Listen for test event** on the Webhook and temporarily point the CHEFS Endpoint URL at the test webhook URL.
2. Submit the CHEFS form.
3. Check Executions: one run should start at the Webhook.

## Resubmission loop (CHEFS Resubmit Wait)

Use when the submitter must correct the same submission and the same case then continues.

1. A reviewer decides changes are needed (for example Request Changes in a WIL action).
2. The workflow emails the submitter a view link: `https://<chefs-host>/app/user/view?s=<submissionId>`.
3. The run reaches CHEFS Resubmit Wait. Before pausing, it registers `(formId, submissionId) → resume URL` with the platform.
4. The submitter clicks **Recall Submission**, edits, and clicks **Submit**. CHEFS sends `eventSubmission` for the same `submissionId`.
5. The platform calls the resume URL. Execution continues after the wait node. No new run starts.
6. Re-extract the submission with the extractor (Submission ID = `{{ $json.body.submissionId }}`, since resume output also carries the payload under `body`) and continue.

Recall only appears if the form owner enabled recall, and only for the submitter's own submission. A submission that is Assigned, Completed or Deleted in CHEFS cannot be recalled.

### CHEFS Resubmit Wait settings

| Parameter | Value |
|---|---|
| `formId` | `{{ $('CHEFS Event').first().json.body.formId }}` or any expression that resolves to the CHEFS form ID |
| `submissionId` | `{{ $('CHEFS Event').first().json.body.submissionId }}` or any expression resolving to the ID |
| Authentication | Header Auth, same credential as the Webhook (see the open question in CHEFS_NODES.md) |
| `limitWaitTime` | Optional. Resume after a deadline if the submitter never resubmits. |

Limitations:
- Only one waiting execution per form and submission. A second registration replaces the first.
- Saving a draft while revising does not resume. Only Submit does.
- After a `limitWaitTime` timeout, the registration stays. A later resubmission is forwarded to a resume URL that no longer waits, and CHEFS receives an error. Start a fresh submission in that case.
- The node fails before pausing if the runtime lacks `N8N_BASE_URL` or `INTERNAL_AUTH_TOKEN` (see TROUBLESHOOTING.md).

## Sample workflow

`references/examples/event-subscription-review-loop.json` (import with Workflows, Import from File). Shape:

```
CHEFS Event (Webhook) → Extract Submission → Build Review Context
  → Reviewer Decision (WIL createAndWait, group "Reviewer", Approve / Request Changes)
  → Approved?
      true  → Email: Approved
      false → Email: Request Changes → CHEFS Resubmit Wait → Re-extract Submission → Build Review Context
```

After import:
1. Select credentials: Header Auth on CHEFS Event and CHEFS Resubmit Wait, CHEFS Form Authentication on both extractors, Workflow Interaction Layer API on Reviewer Decision, SMTP on both emails.
2. Change the Webhook Path if `trip-plan` is taken, and use the same value in the Endpoint URL.
3. In Build Review Context, replace `submission.data.fullName` and `submission.data.email` with your form's field API names.
4. In Reviewer Decision, set Actor ID and Actor Type.
5. Activate, then configure CHEFS as in Step 3.

Node types in the sample use the `CUSTOM.` prefix. If your instance loads them differently, the nodes show as unknown. Fix the prefix before importing.

The sample reads `$json.option` from the Reviewer Decision output to branch. Confirm that field name with `chw-human-in-the-loop`.

Full docs:
- https://bcgov.github.io/common-hosted-workflow/integrations/chefs/event-subscription
