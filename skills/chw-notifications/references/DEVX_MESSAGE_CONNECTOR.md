# DevX Message Connector (`CUSTOM.devXMessageConnector`)

Node `devXMessageConnector`, typeVersion 0.1. Credential `devXConnector` (UI "DevX Message Connector account"). Posts to a Microsoft Teams channel through the DevX Connector API.

Full docs: https://bcgov.github.io/common-hosted-workflow/community-nodes/devx-message-connector/workflow-guide
Teams transforms: https://bcgov.github.io/common-hosted-workflow/community-nodes/teams-message-transformation/rocket-chat-transformation and `/backup-container-transformation`

## Credential and runtime configuration

- Credential field `channelLink`: the full URL from Teams "Copy link to channel". A bare channel ID fails.
- The parser reads the channel ID from the `/l/channel/<id>/...` path and `groupId` from the query string. A link without both fails with `Invalid Microsoft Teams channel link provided`.
- The API key and API URL are not in the credential. The node reads two environment variables on the n8n host: `DEVX_CONNECTOR_API_KEY` and `DEVX_CONNECTOR_API_URL`. If either is missing, the run fails with `Missing DevX Connector configuration (API_KEY or BASE_URL)`. Ask the instance admin to set them. Do not add the key to a workflow.
- Requests go to `<API_URL>/api/v1/messages` for `send` and `<API_URL>/api/v1/messages/preview` for `preview`.

## Parameters

| Parameter | Values | Shown when | Notes |
|---|---|---|---|
| `type` | `template` (default), `text`, `html`, `card` | always | UI labels: Template, Text, HTML, Adaptive Card |
| `source` | `rocket-chat` (default), `github`, `backup-container`, `sysdig`, `status-cake`, `uptime-com`, `generic` | `type` is `template` | UI labels: Rocket.Chat, GitHub, Backup Container, Sysdig, Status Cake, Uptime.com, Generic |
| `payload` | string or object | always | Required. The UI label changes with `type` (Payload, Text, Html). |
| `mentions` | `{"mention": [{"email": "...", "name": "..."}]}` | `template`, `text`, `html` | Not shown for `card`. Both fields are required per entry. |
| `mode` | `send` (default), `preview` | always | `preview` calls the preview endpoint and posts nothing. |

Node output is the API response for each item. The sources do not document the preview response shape.

## Types

| `type` | `payload` expects | Processing |
|---|---|---|
| `text` | Plain string. A non-string value is JSON-stringified. | Sent as plain text. |
| `html` | HTML string. A non-string value is JSON-stringified. | Sanitized before send (see allowlist below). |
| `card` | Adaptive Card JSON with `"type": "AdaptiveCard"` | Passed through. Only the `type` value is checked. |
| `template` | JSON string or object in the shape of the chosen `source` | Transformed into a DevX template. |

Parse failure of a `template` or `card` payload throws `Failed to generate message content`. The parse error is logged to the n8n console.

### HTML allowlist

Tags: `h1` to `h6`, `blockquote`, `p`, `ul`, `ol`, `li`, `hr`, `br`, `div`, `span`, `pre`, `code`, `b`, `i`, `strong`, `em`, `u`, `s`, `a`, `table`, `thead`, `tbody`, `tr`, `th`, `td`, `img`.

Attributes: `a` (`href`, `title`, `target`), `img` (`src`, `alt`, `title`, `width`, `height`), `span`/`p`/`div` (`style`).

Schemes: `http`, `https`, `mailto`, `tel`. Inline style properties: `color`, `background-color`, `text-align`, `font-weight`. Any other tag or attribute is removed, so do not rely on `<style>`, `<script>`, or `class`.

## Sources (`type: template`)

Input is the raw vendor body unless noted. Use `{{ $json.body }}` from a Webhook node.

| `source` | Input | Key fields the node reads | Output |
|---|---|---|---|
| `rocket-chat` | Rocket.Chat message: `text`, optional `attachments[]` | Attachment: `title`, `title_link`, `text`, `color`, `image_url`, `thumb_url`, `fields[{title, value, short}]` | HTML. Attachment color becomes a left border (default grey). Images capped at 300px. Empty attachments yield the text only. |
| `github` | GitHub webhook body | `pull_request`: `action`, `pull_request.{title, user.login, html_url, body}`, `repository.full_name`. `workflow_run`: `action`, `workflow_run.{conclusion, name, head_branch, triggering_actor.login, html_url, head_sha, head_commit.message}`, `repository.full_name`. | DevX template. Any other event falls back to a text message containing the JSON body. It is not an error. |
| `backup-container` | `{statusCode, projectName, projectFriendlyName, message?}` | `statusCode` is `INFO`, `WARN`, or `ERROR` (case-insensitive) | Template. Status sets color and icon. |
| `sysdig` | Raw Sysdig alert webhook | `alert.severity` (0 to 7), `alert.name`, `alert.subject`, `alert.scope`, `alert.description`, `alert.editUrl`, `state` (`ACTIVE` or `OK`), `timestamp` (microseconds) | Template. Schema rejects severity outside 0 to 7. |
| `status-cake` | Raw StatusCake webhook (capitalized fields) | `Status`, `Name`, `URL`, `StatusCode`, `IP`, `Tags`, `Checkrate`, `TestID`, `Method` | Template. Any `Status` other than `up` is treated as down. |
| `uptime-com` | Raw Uptime.com alert | `data.alert.is_up`, `data.alert.created_at`, `data.service.display_name`, `data.links.alert_details` | Template. `is_up` true is up. |
| `generic` | Your own object | `title` (required, 1 to 200 chars), `body` (max 2000), `severity`, `url` (valid URL), `urlLabel`, `source` | Template. Unknown keys are rejected. |

`generic` severity: the docs list `critical`, `warning`, `info`, `success`. The code also accepts `error`, `debug`, `unknown`, `trace`. Stick to the four documented values unless you need the others.

Sysdig and Uptime.com timestamps are converted to ISO 8601 by the node. Pass the raw value.

### Generic example

```json
{
  "title": "Service degraded",
  "body": "The API error rate is above threshold.",
  "severity": "warning",
  "url": "https://example.com/incidents/123",
  "urlLabel": "Open incident",
  "source": "custom-monitor"
}
```

### Card example (shape only)

```json
{
  "type": "AdaptiveCard",
  "version": "1.5",
  "body": [{ "type": "TextBlock", "text": "Nightly backup finished", "wrap": true }]
}
```

## Preview first

Set `mode: preview` and run the workflow to see the transformed message. Switch to `send` once the output is right. Sends post to a live channel, so a test run in `send` mode posts to real people.

## Mentions

Each mention needs `email` and `name`. The node uses `email` as the mention id. Mentions are not sent for `card`.

## Errors

| Message | Cause |
|---|---|
| `Invalid Microsoft Teams channel link provided` | Credential link missing `groupId` or channel path. |
| `Missing DevX Connector configuration (API_KEY or BASE_URL)` | Environment variables not set on the n8n host. |
| `Failed to generate message content` | Template or card payload did not parse, or the transform returned nothing. |
| `The source "..." is not known!` / `The type "..." is not known!` | Stored parameter value not in the option list. Re-select in the UI. |
| Request error with a response | Upstream DevX error. Surfaced as a node API error. |
