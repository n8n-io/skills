# Multi Webhook Wait (CUSTOM.multiWebhookWait)

Type `CUSTOM.multiWebhookWait`, typeVersion 1, `usableAsTool: true`. No credential. Discriminator: `operation` (`wait` default, or `clear`).

Use it when N separate callers must each call back before the run continues. For one callback, use WIL createAndWait (see WORKFLOW_INTERACTION_LAYER.md).

## Environment

| Variable | Used by | Behavior when missing |
|---|---|---|
| `N8N_BASE_URL` (or `WEBHOOK_URL`) | Wait, Clear, and the callback handler | Wait and Clear throw "Cannot determine n8n base URL" |
| `INTERNAL_AUTH_TOKEN` | Wait, Clear, and the callback handler | Throws. Unlike the WIL node, there is no fallback value. |

State lives in PostgreSQL, managed by the external-hooks service (tables `multi_webhook_wait` and `multi_webhook_wait_call`, migration `0009`). It survives restarts and works in queue mode.

## Operation: wait

| Parameter | Type, default | Shown when |
|---|---|---|
| `useStaticExpectedCalls` | boolean, true | operation wait |
| `expectedCalls.calls[].queryParam` | string, `actor` | static mode |
| `expectedCalls.calls[].queryValue` | string, required | static mode |
| `expectedCallsDynamic` | JSON array, required | dynamic mode (`useStaticExpectedCalls` false). Expressions allowed. |
| `limitWaitTime` | boolean, false | wait |
| `timeoutAmount` | number, 1 (min 0) | limitWaitTime on |
| `timeoutUnit` | `hours` (default), `days`, `minutes`, `seconds` | limitWaitTime on |
| `enableNotify` | boolean, false | wait |
| `notifyUrl` | string, required | enableNotify on |
| `additionalData` | JSON, `{}` | enableNotify on |

Dynamic example, generating one call per approver from the previous node:

```
={{ $json.approvers.map(a => ({queryParam: "actor", queryValue: a})) }}
```

Each entry must have both `queryParam` and `queryValue`. Otherwise the node throws and does not wait. Zero entries also throw.

Without Limit Wait Time, the wait has no end time.

### Callback URLs

The node builds one URL per expected call: the execution's `$execution.resumeUrl`, then `?` or `&` (`&` when the URL already has a query), then the encoded `queryParam=queryValue`.

When you build callback URLs yourself (for WIL actions), apply the same separator rule. Appending `&actor=...` to a resume URL without a `?` produces a broken URL. Use:

```
={{ $execution.resumeUrl + ($execution.resumeUrl.includes('?') ? '&' : '?') + 'actor=' + encodeURIComponent($json.email) }}
```

Rules for callers:

- POST only. A GET does not match the route.
- The node finds the first expected call whose `queryParam` value equals the request's query value. Unmatched requests get a `rejected` response, and nothing is recorded.
- A duplicate callback from the same actor is ignored, and only the first counts (per the docs).
- The execution ID comes from the path `webhook-waiting/<id>`. A URL without that path makes the node use `unknown` as the ID, and the database update fails. Do not rewrite the resume URL path.
- The node adds no signature. The docs show a `signature` query parameter in example URLs, but the code does not create one. Anyone holding a callback URL can satisfy that call.

### Notify

With Notify External System on, the node POSTs `{ callback_urls, expected_calls, ...additionalData }` to `notifyUrl` before waiting. The body contains every callback URL, so any system that receives it can complete the waits. A failed notify throws and the node does not wait.

### Responses to callers

| Case | `webhookResponse.status` | Resumes the run? |
|---|---|---|
| No matching call | `rejected` | No |
| Matched, others pending | `accepted` (with `received`, `expected`, `pending`) | No |
| Matched, last one | `complete` | Yes |

On completion the run resumes with:

```json
{
  "status": "complete",
  "message": "All callbacks received (2/2). Execution resumed.",
  "expected": 2,
  "received": 2,
  "calls": {
    "actor=alice": { "body": { "decision": "approved" }, "query": { "actor": "alice" }, "receivedAt": "..." },
    "actor=bob": { "body": { "decision": "approved" }, "query": { "actor": "bob" }, "receivedAt": "..." }
  }
}
```

`calls` is keyed by `queryParam=queryValue`.

## Operation: clear

Reads the status for `$execution.id`, deletes its database rows, and returns a summary.

| Field | Value |
|---|---|
| `status` | `complete`, `partial`, or `not_found` |
| `expected` | Total calls |
| `completed` | Count received |
| `pending` | Count still pending |
| `completedCallbacks`, `pendingCallbacks` | Match keys |
| `calls` | Received payloads |

Clear returns `not_found` when no rows exist, for example when it runs twice. It does not error.

## Timeouts

When Limit Wait Time ends the wait, the node's own return value does not reach the next node. n8n disables the node and passes its input through unchanged. The `{ status: 'timeout' }` object in the code is never seen downstream.

Pattern:

```
Multi Webhook Wait (wait, Limit Wait Time on)
  -> IF  {{ $json.status === 'complete' && $json.calls !== undefined }}
       true  -> use $json.calls
       false -> Multi Webhook Wait (clear) -> process partial results
```

Gate on the positive signal (`status === 'complete'`). A clear operation after a real completion returns `not_found`, and the real `calls` are in the wait node's output.

Timer resumes are approximate. n8n polls for newly waiting executions every 60 seconds, so short limits (seconds) can resume much later than set.

Limit Wait Time offers only an amount and unit. It has no fixed-time option.

Full docs:
- https://bcgov.github.io/common-hosted-workflow/community-nodes/multi-webhook-wait

Source: https://github.com/bcgov/common-hosted-workflow/tree/main/community-nodes/nodes/MultiWebhookWait
