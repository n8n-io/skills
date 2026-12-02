# Notify node (`CUSTOM.notify`)

Node `notify`, typeVersion 1. Credential `notifyApi` (UI "Notify API"). Resources: `send`, `notificationStatus`, `templates`, `webhooks`, `service`.

Full docs: https://bcgov.github.io/common-hosted-workflow/community-nodes/notify (operations at `/notify/node-operations`, credentials at `/notify/credentials`).

## Credential

| Field | Property | Use |
|---|---|---|
| Base URL | `baseUrl` | Environment gateway, e.g. `https://notify-api.example.ca`. Every route resolves against it. |
| API Key | `apiKey` | Sent as `X-API-KEY` on versioned calls. Masked in the UI. |

- The node sends the key only on versioned routes. Health (`GET /api/health`) sends no key, but still needs `baseUrl`.
- Template writes need the key to carry the `NOTIFY_TEMPLATE_EDITOR` role. SMS needs tenant SMS enablement. The node does not check either; the API returns `403`.

## Operations

| Resource | Operation (value) | Method and path | Parameters |
|---|---|---|---|
| send | `sendNotification` | POST `/api/v1/notifysimple` | `payload`, `preview` |
| send | `sendEmail` | POST `/api/v1/notifysimple/email` | `emailPayload`, `preview` |
| send | `sendSms` | POST `/api/v1/notifysimple/sms` | `smsPayload`, `preview` |
| send | `cancelOrReschedule` | PATCH `/api/v1/notifysimple/{notificationId}` | `notificationId`, `action`, `scheduledTime` |
| notificationStatus | `listNotificationRequests` | GET `/api/v1/notification_request` | `page`, `limit`, `sort`, `filters` |
| notificationStatus | `listDeliveryRecords` | GET `/api/v1/notification_request/request_details` | none (tenant-wide) |
| notificationStatus | `getDeliveryRecords` | GET `/api/v1/notification_request/{id}/request_details` | `notificationId` |
| templates | `listTemplates` | GET `/api/v1/templates` | `page`, `limit`, `sort`, `filters` |
| templates | `createTemplate` | POST `/api/v1/templates` | `name`, `channelCode`, `subject`, `body`, `engineCode`, `bodyType`, `description` (role) |
| templates | `getTemplate` | GET `/api/v1/templates/{templateId}` | `templateId` |
| templates | `updateTemplate` | PATCH `/api/v1/templates/{templateId}` | `templateId` plus any create field (role) |
| templates | `deleteTemplate` | DELETE `/api/v1/templates/{templateId}` | `templateId` (role, `204`) |
| templates | `previewTemplate` | POST `/api/v1/templates/{templateId}/preview` | `templateId`, `params` |
| webhooks | `registerCallback` | POST `/api/v1/notify/registerCallback` | `url`, `channelType`, `trigger`, `secret`, `headers`, `active`, `webhookType` (`201`, returns `callbackId`) |
| webhooks | `updateCallback` | PATCH `/api/v1/notify/registerCallback/{callbackId}` | `callbackId` plus any callback field |
| webhooks | `deleteCallback` | DELETE `/api/v1/notify/registerCallback/{callbackId}` | `callbackId` (`204`) |
| service | `checkHealth` | GET `/api/health` | none |

Parameter gotchas:
- The email send parameter is `emailPayload`, not `payload`. `payload` belongs to `sendNotification`.
- `filters` is a fixedCollection. JSON form: `"filters": {"filter": [{"filter": "status:eq:QUEUED"}]}`. Entries are `field:operator:value`.
- `preview` appears only on the three send operations.
- `action` defaults to `cancel`. `scheduledTime` shows only for `reschedule`.
- On template update, blank fields are left unchanged. On callback update, `active` is always sent (default `true`), so set it on every update even when you change only the URL.

## Send payloads

The three send operations take different shapes. Mixing them is rejected locally.

| Operation | Body shape | Channel wrapper |
|---|---|---|
| `sendNotification` | Full request: `{email?, sms?, msgApp?, params?}` | Wrapped per channel |
| `sendEmail` | Bare email channel | None. A wrapped `{"email": {...}}` is rejected. |
| `sendSms` | `{sms: {...}, params?}` | Wrapped as `sms`. A bare channel is rejected. |

Channel `params` override top-level `params`.

**Email, inline content** (`sendEmail`):
```json
{
  "recipients": { "to": ["citizen@example.com"] },
  "content": {
    "subject": "Your permit application",
    "body": "# Hello {{firstName}}\n\nYour application has been received.",
    "bodyType": "markdown",
    "renderer": "handlebars"
  },
  "params": { "firstName": "Alice" }
}
```

**Email, template** (`sendEmail`). The sources say each channel takes `templateId` or inline content, never both, but do not show where `templateId` sits in the bare email body. The shape below is inferred. Confirm it with `preview: true` before a live send.
```json
{
  "recipients": { "to": ["reviewer@example.gov.bc.ca"] },
  "templateId": "00000000-0000-0000-0000-000000000000",
  "params": { "firstName": "Alice", "permitNumber": "PRM-0001" }
}
```

Recipients can also be `cc`, `bcc`, or `recipients.mergeArray` (mail merge). The email channel also accepts `attachments`, `delayedSend`, and `identityId`. The sources name these fields without showing their shapes.

**SMS** (`sendSms`). Numbers normalize to E.164.
```json
{
  "sms": {
    "recipients": { "to": ["+12505550123"] },
    "content": { "body": "Your appointment is confirmed for 09:00 tomorrow." }
  },
  "params": {}
}
```

## Preview

- `preview: true` on a send appends `?preview=true`. Response is `200` with rendered content. Nothing is sent.
- Attachments and `mergeArray` are not supported in preview.
- `previewTemplate` renders a stored template with `params`. Supply every placeholder the template uses.

## Scheduling and cancel

- Cancel: `cancelOrReschedule` with `notificationId` and `action: cancel`. Sends `{"action":"cancel"}`.
- Reschedule: `action: reschedule` with `scheduledTime`, sent as `{"scheduledTime": "..."}`. Use an ISO 8601 time with a `Z` suffix or numeric offset, in the future. Local validation rejects past, timezone-less, and unparsable values.
- `notificationId` is the `notifyId` returned by the send.
- A template update does not change sends already scheduled. The old version stays in history.

## Status follow-up

1. Store the `notifyId` from the `202` response. It means accepted.
2. Get per-recipient results with `getDeliveryRecords`, using that id as `notificationId`. Each record has `channelCode`, `status`, and `errorReason`.
3. To list recent requests, use `listNotificationRequests` with `sort` (e.g. `-createdAt`) and `filters`. The send's `notifyId` appears there as `id`.
4. To receive results without polling, register a callback (below) with `trigger` `success` or `failure`.

The sources show `QUEUED` as a status example but do not enumerate the status values. Check a real response before branching on a value.

## Templates

- `createTemplate`: `name` is unique per tenant. `channelCode` is `EMAIL` or `SMS`. `subject` is required for `EMAIL`, validated server-side. `engineCode` defaults to `handlebars`. `bodyType` accepts `markdown` only, which renders to HTML.
- Placeholders are `{{name}}` for both `handlebars` and `mustache`, filled from send-time `params`.
- `updateTemplate` stores a new version and keeps history.
- `deleteTemplate` is a soft delete. It returns `204`, and the template can no longer be used for new sends.

## Webhooks (callbacks)

- `url`: https only. Plain http fails locally.
- `channelType`: one or more of `email`, `sms`, `msgApp`. `trigger`: one or more of `success`, `failure`. At least one of each on register.
- `secret`: when set, each delivery carries an HMAC `X-Webhook-Signature` header. Deliveries retry with backoff.
- `headers`: JSON object sent with every delivery, e.g. `{"X-Environment": "dev"}`.
- `webhookType`: `generic` (raw JSON, default when omitted) or `teams` (Notify posts a Teams MessageCard). For alerts posted to a Teams channel, use DevX instead.
- Keep `secret` out of workflow JSON. Read it from an environment variable or a credential.

## Errors

Local errors fire before any request. Messages name the field and never echo a secret.

| Message or status | Meaning | Fix |
|---|---|---|
| `Base URL (baseUrl) must be set` / `must be an absolute http(s) URL` | Credential missing or relative. Also blocks Check Health. | Set the gateway URL with scheme. |
| `Credential API Key must be a nonblank string` | Key empty or whitespace. | Set the key. |
| `Notification/Template/Callback ID must be a nonblank string` | Required id blank. | Pass the id from the earlier step. |
| `Callback URL must be an https URL` | Plain http or invalid URL. | Use https. |
| Wrapped body on Send Email, or bare channel on Send Notification / Send SMS | Wrong body shape. | Reshape (see Send payloads). |
| `scheduledTime` past, unparsable, or no timezone | Bad reschedule time. | Use a future time with `Z` or an offset. |
| `202 Accepted` with `notifyId` | Send accepted, not delivered. | Follow up with status or a callback. |
| `200` | Preview render. Nothing sent. | Expected when `preview` is on. |
| `201` (register), `204` (delete) | Success. | Store `callbackId` from `201`. |
| `401` / `403` (general) | Wrong gateway or invalid key. | Verify `baseUrl` and the key. |
| `403` on template create, update, or delete | Key lacks `NOTIFY_TEMPLATE_EDITOR`. | Use a key with the role. |
| `403` on SMS | Tenant has no SMS. | Use email, or request SMS enablement. |
| `404` | Unknown id. | Check the id. |
| `422` | Template or safelist validation. The source does not say which check failed. A missing `EMAIL` subject is validated server-side. | Fix the template or recipient. |

Upstream errors follow normal n8n error settings. Continue On Fail pairs results only for transport failures.

Full docs: https://bcgov.github.io/common-hosted-workflow/community-nodes/notify/credentials

Examples: `examples/notify-email-template.json` (ships with `preview: true`, so a test run sends nothing; set `false` to send)
