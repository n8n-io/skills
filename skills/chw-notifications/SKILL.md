---
name: chw-notifications
description: Use when sending notifications from a Common Hosted Workflow (CHW) n8n workflow. Covers BC Gov Notify email and SMS sends, Notify templates, scheduled sends and cancel, delivery status, Notify webhook callbacks, and posting messages or alerts to a Microsoft Teams channel through the DevX Message Connector. Triggers on "CUSTOM.notify", "Notify node", "BC Gov Notify", "notifyApi", "send email", "send SMS", "notifyId", "delivery records", "notification template", "templateId", "NOTIFY_TEMPLATE_EDITOR", "CUSTOM.devXMessageConnector", "DevX Message Connector", "devXConnector", "Teams channel", "Teams alert", "Adaptive Card", "ms-channel-proxy", and DevX sources such as Rocket.Chat, GitHub, Sysdig, StatusCake, Uptime.com, Backup Container, or generic payloads.
---

# CHW notifications

Two nodes cover CHW notifications. Pick by destination: Notify for people, DevX for Teams channels.

## Non-negotiables

- Call `get_node_types` for the node (with its `resource` or `mode` discriminator) before configuring `CUSTOM.notify` or `CUSTOM.devXMessageConnector`. The parameter names in the references match the current release, but the nodes change, and the live type definition wins.
- A Notify send that returns `202` means accepted, not delivered. Confirm delivery with Notification status operations or a registered callback.
- Teams channel messages go through `CUSTOM.devXMessageConnector`, not an HTTP Request node calling the ms-channel-proxy. The node owns the payload transformation, and its credential holds the Teams channel link.
- Preview before a live send: DevX `mode: preview`, or the `preview` toggle on Notify sends. Notify preview returns `200` with rendered content and sends nothing.
- Keep keys and links out of workflow JSON. Use credentials for the Notify key and base URL. The DevX API key and URL are not in its credential (see the DevX reference).

## Decision tree

| Need | Use | Read |
|---|---|---|
| Email or SMS to a citizen or staff member | `CUSTOM.notify`, resource `send` | `references/NOTIFY.md` |
| Reusable email body with placeholders | Notify `templates` (create once), then send with `templateId` | NOTIFY.md, Templates |
| Cancel or reschedule a scheduled send | Notify `send` / `cancelOrReschedule` | NOTIFY.md, Scheduling |
| Know whether an email or SMS was delivered | Notify `notificationStatus` operations, or a `webhooks` callback | NOTIFY.md, Status |
| Message or alert in a Teams channel | `CUSTOM.devXMessageConnector`, type `text`, `html`, or `card` | `references/DEVX_MESSAGE_CONNECTOR.md` |
| Teams post built from GitHub, Sysdig, StatusCake, Uptime.com, Backup Container, or Rocket.Chat | DevX type `template` with the matching source | DEVX, Sources |
| Message to an actor inside the WIL portal | Not a notification. Use `chw-human-in-the-loop`. | (sibling skill) |
| Notify unavailable in the environment | Core Send Email node | (no CHW reference) |

Platform context (node catalog, type prefix rule) lives in `using-chw-custom-nodes`. CHEFS-triggered flows live in `chw-chefs-integration`.

## Pointers

- Notify send, status, templates, webhooks, health, errors: read `references/NOTIFY.md`.
- DevX modes, types, sources, payload shapes, credential: read `references/DEVX_MESSAGE_CONNECTOR.md`.
- Import-ready examples (reference by path, do not inline): `references/examples/notify-email-template.json`, `references/examples/devx-teams-alert.json`.
- Detail the references lack: WebFetch the public docs. Notify operations at `https://bcgov.github.io/common-hosted-workflow/community-nodes/notify/node-operations`. DevX workflow guide at `https://bcgov.github.io/common-hosted-workflow/community-nodes/devx-message-connector/workflow-guide`. Rocket.Chat output at `https://bcgov.github.io/common-hosted-workflow/community-nodes/teams-message-transformation/rocket-chat-transformation`.

## Anti-patterns

- Treating a `202` from Notify as delivered.
- Wrapping a Send Email body in `{"email": {...}}`, or sending a bare channel to Send Notification or Send SMS. Both are rejected before any request is made.
- Building a Teams post with an HTTP Request node. You lose the source transforms and the credential handling.
- Pasting only the channel ID into the DevX credential. The node parses the full "Copy link to channel" URL.
- Sending SMS without confirming the tenant has SMS enabled. The API returns `403`.
- Using an `http://` callback URL. Notify accepts https only.
- Expecting tags outside the DevX allowlist to survive an `html` message. The node strips them.
- Creating, updating, or deleting templates with a key that lacks `NOTIFY_TEMPLATE_EDITOR`. Sends with that key still work, but template writes return `403`.
