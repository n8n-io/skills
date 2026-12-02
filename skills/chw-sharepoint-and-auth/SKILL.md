---
name: chw-sharepoint-and-auth
description: Use when reading or writing SharePoint list items, document library files, lists, or site users in a BC Gov tenant from n8n, or when getting an OAuth2 or OIDC access token (client credentials or password grant from Keycloak or another IdP), decoding or verifying a JWT, or passing a bearer token to an HTTP Request. Covers CUSTOM.siteSelectedSharepoint ("Site Selected SharePoint", Microsoft Graph under Sites.Selected, credential siteSelectedSharepointOAuth2Api) and CUSTOM.oidcToken ("OIDC Token", credential oidcToken). Triggers on SharePoint create/update/upsert/get many item, column mapping, person or lookup column, LookupId, ensureUser, Graph 403, Sites.Selected, app registration, document library upload, Keycloak token, client_credentials, JWT verify, access_token, Authorization Bearer header. Prefer over the core Microsoft SharePoint node, which needs broader permissions than BC Gov grants.
---

# CHW SharePoint and OIDC Token

## Non-negotiables

- Use `CUSTOM.siteSelectedSharepoint` for SharePoint in BC Gov tenants. The core Microsoft SharePoint node and HTTP Request chains need broader Graph permissions, and these tenants grant `Sites.Selected` only.
- Each site needs its own grant to the app. A 403 on a site means that grant is missing, and no node setting fixes it. `Sites.Selected` cannot list sites, so address the site by URL, host and path, or composite ID, or leave Site blank for the credential's Default Site URL.
- Call `get_node_types` with `resource` and the operation parameter before configuring either node. Parameter names in these references match the source at the time of writing, and the live node is authoritative.
- `CUSTOM.oidcToken` makes one token request per input item and caches nothing. Feed a single item into it when one token is enough.
- Keep client secrets, passwords and tokens out of node parameters. Credentials hold secrets. Reference a token from an earlier node as `$json.access_token`.

## Operations at a glance

| Node | Resource parameter | Operation parameter, values |
|---|---|---|
| Site Selected SharePoint | `resource`: `item` | `itemOperation`: `create`, `createOrUpdate`, `update`, `get`, `getMany`, `delete`, `getColumnMap` |
| Site Selected SharePoint | `resource`: `file` | `fileOperation`: `upload`, `download`, `get`, `getMany`, `listFolder`, `update`, `delete` |
| Site Selected SharePoint | `resource`: `list` | `listOperation`: `get`, `getMany` (the `get` list picker is `listResourceId`, not `list`) |
| Site Selected SharePoint | `resource`: `user` | `userOperation`: `getLookupId`, `getByLookupId`, `getMany` |
| OIDC Token | none | `grantType`: `client_credentials`, `password`. `processingMode`: `none`, `decode`, `verify` |

## Decision tree

```
SharePoint list items, files, lists or users?
  -> CUSTOM.siteSelectedSharepoint   references/SITE_SELECTED_SHAREPOINT.md
     Person or lookup column?         same file, "Person and lookup columns"
     403, 401, or setting up access?  references/SHAREPOINT_CREDENTIALS.md

Access token from Keycloak or another OIDC IdP?
  -> CUSTOM.oidcToken                 references/OIDC_TOKEN.md
     Verify a JWT signature or claims? Processing Mode Verify, same file
     Call an API with the token?       HTTP Request, Authorization header, same file

Need something these nodes do not expose (site enumeration, $orderby)?
  -> Check "Known limitations" in the reference, then WebFetch the public docs.
```

## Pointers

- Operations, parameters, field coercion, person and lookup recipe, filters, errors: `references/SITE_SELECTED_SHAREPOINT.md`.
- Azure app registration, per-site grant, credential fields, credential test: `references/SHAREPOINT_CREDENTIALS.md`.
- OIDC credential, grant types, processing modes, verify checks, output fields, HTTP header recipe, errors: `references/OIDC_TOKEN.md`.
- Workflow JSON, import shape: `references/examples/sharepoint-create-list-item.json` (Manual Trigger, then item create with site, list and mapped fields) and `references/examples/oidc-token-then-http.json` (Manual Trigger, OIDC Token, HTTP Request with a bearer header). Replace every `REPLACE_*` value and set the credential IDs.
- Public docs, when a detail is missing here. WebFetch these:
  - https://bcgov.github.io/common-hosted-workflow/community-nodes/site-selected-sharepoint
  - https://bcgov.github.io/common-hosted-workflow/community-nodes/site-selected-sharepoint/node-operations
  - https://bcgov.github.io/common-hosted-workflow/community-nodes/site-selected-sharepoint/credentials
  - https://bcgov.github.io/common-hosted-workflow/community-nodes/oidc-token
  - https://bcgov.github.io/common-hosted-workflow/community-nodes/oidc-token/node-operations
  - https://bcgov.github.io/common-hosted-workflow/community-nodes/oidc-token/credentials
  - https://bcgov.github.io/common-hosted-workflow/community-nodes/oidc-token/architecture
- Related skills: `using-chw-custom-nodes` for the `CUSTOM.` prefix and the node catalog, `n8n-expressions-official` for `$json` and `$()` syntax, `n8n-credentials-and-security-official` for credential handling.

## Anti-patterns

- Using the core Microsoft SharePoint node or a chain of Graph HTTP Request nodes for a BC Gov site.
- Reading `$json.fields.*` after a Get with Simplify on. Simplify moves `fields` to the root.
- Sending a Person column a display name or an ID. Send the email. For Lookup columns, send the target item's text, not its integer.
- Using Simple filter on a person column. Use OData with `fields/<Internal>LookupId`.
- Treating the credential's save-time test as proof of access to other sites.
- Running OIDC Token once per item when one token would do.
- Choosing Verify with only a Token Endpoint and no JWKS URI. Setup fails before any token request.
- Using the Password grant for a new integration. The docs say OAuth 2.1 deprecates it.
- Assuming Decode checks the signature or `exp`. Only Verify does.
