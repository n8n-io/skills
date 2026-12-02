---
name: chw-human-in-the-loop
description: Use when building human steps in CHW (Common Hosted Workflow) n8n workflows on BC Gov. Covers approvals, sign-offs, reviewer decisions, portal actions and messages, the Workflow User Portal, actors (user, role, group), tenants, WIL Trigger buttons or forms that start a workflow, and waits for one response or several callbacks. Trigger on "Workflow Interaction Layer", "WIL", "CUSTOM.workflowInteractionLayer", "CUSTOM.wilTrigger", "CUSTOM.multiWebhookWait", "Create, Wait and Get Data", "createAndWait", "getapproval", "waitonevent", "Show Form action", "WIL Trigger", "Multi Webhook Wait", "approval step", "wait for reviewer", "wait for N approvals", "fan-in", "portal button", "start workflow from portal", "WorkflowInteractionLayerApi", "CSTAR group or role". Do not use for building or submitting CHEFS forms (use chw-chefs-integration) or for plain n8n Wait nodes unless choosing between them.
---

# CHW human-in-the-loop

Call `get_node_types` with the resource, operation, or mode discriminators before configuring any CHW node. The parameter names in these references match the nodes at the time of writing, and the nodes change.

## Non-negotiables

- Choose the mechanism with the decision tree below. Core Wait and Multi Webhook Wait do not create a portal task for a person. WIL `createAndWait` does.
- Set the tenant only in the `WorkflowInteractionLayerApi` credential (Tenant ID). The node has no tenant parameter. The API checks that the tenant maps to a project, not that the user belongs to the CSTAR tenant.
- Use `actorType` `user`, `role`, or `group` for human work. `system` and `other` do not match the portal's documented query, so no person sees them.
- Expect one callback per `createAndWait`. It pauses the whole execution and processes only the first input item.
- Multi Webhook Wait needs `N8N_BASE_URL` (or `WEBHOOK_URL`) and `INTERNAL_AUTH_TOKEN` on the instance. It takes no credential, and it fails at run time when either is missing.

## Decision tree: which mechanism

```
Does a person act inside this run?
|- No, the person starts the run from the portal -> WIL Trigger (references/WIL_TRIGGER.md)
|- No, notify or record only -> WIL message create, or WIL action create with Callback Method "none"
|- No, time only -> core Wait (no actor, no portal task)
`- Yes, the run must pause until a response
   |- One response from one actor, role, or group -> WIL action "Create, Wait and Get Data" (createAndWait)
   `- N distinct responses, all required (fan-in) -> WIL action create per actor, callback to the
      resume URL plus a query param, then Multi Webhook Wait (references/MULTI_WEBHOOK_WAIT.md)
```

Timeouts:

| Mechanism | Turn timeout on | Detect the timeout |
|---|---|---|
| createAndWait | Limit Wait Time | Read `$execution.customData` `wilActionStatus` in a Code node. Do not read the node output. |
| Multi Webhook Wait | Limit Wait Time | Branch on `status === 'complete'`, then run a downstream Clear operation. |

Show Form is an action type of WIL, but the form itself belongs to `chw-chefs-integration`.

## Actor targeting

| actorType | Matches in the portal | Use for |
|---|---|---|
| `user` | Session email, then OIDC subject | One named person |
| `role` | CSTAR role names the user holds in the tenant | Position-based duty |
| `group` | CSTAR group names the user belongs to in the tenant | Team queue |
| `system`, `other` | Not in the documented portal query | Automation records, not human tasks |

`actorId` is at most 50 characters. Read `references/ACTORS_AND_TENANTS.md` before targeting a role or group in a personal project.

## What resumes the run

| Mechanism | Resumes when | Next node receives |
|---|---|---|
| createAndWait | The portal posts the response to the execution's resume URL | The callback body, such as `{ "option": "Approve" }` |
| Multi Webhook Wait | The last expected call arrives | `{ status: "complete", calls: {...} }` |
| Either, with Limit Wait Time | The timer fires | The node's input, unchanged. Read `customData` (createAndWait) or check `status === 'complete'` (Multi Webhook Wait). |
| WIL Trigger | A user fires the button or form | `{ source, trigger, actor, input, firedAt }` |

Callback bodies by action type, and the Code node that reads timeout state, are in `references/WORKFLOW_INTERACTION_LAYER.md`.

## Pointers

- All WIL operations, action types, payloads, callback bodies, and portal behavior: `references/WORKFLOW_INTERACTION_LAYER.md`
- WIL Trigger parameters, output, and firing rules: `references/WIL_TRIGGER.md`
- Multi Webhook Wait operations, callback URLs, and timeout handling: `references/MULTI_WEBHOOK_WAIT.md`
- Actor types, tenant and project mapping, personal projects, trust limits: `references/ACTORS_AND_TENANTS.md`
- Approval with createAndWait and a branch: `references/examples/approval-action-and-wait.json`
- Trigger that starts a workflow from a button: `references/examples/wil-trigger-start.json`
- If a reference does not answer the question, WebFetch the "Full docs" URL at the end of that reference.

## Anti-patterns

- Building an approval from core Wait and a hand-made resume URL. No portal task exists and no actor is targeted.
- Completing a createAndWait action with Action > Update. Update sets the status only and does not call the callback URL, so the execution stays paused until its timeout.
- Using Multi Webhook Wait for a single callback. createAndWait does the same job in one node.
- Branching on `$json.status === 'timeout'` after createAndWait or Multi Webhook Wait. That value does not survive a timer resume.
- Returning sensitive data from a WIL Trigger with Respond set to "When Last Node Finishes". WIL returns the last node's output to the caller.
- Treating the `actor` object on a WIL Trigger item as authenticated identity. WIL passes it as data, and the run uses the workflow owner's credentials.
- Hardcoding tenant IDs, API keys, form IDs, or action IDs in workflow JSON.
