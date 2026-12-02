# Site Selected SharePoint credentials

Credential type `siteSelectedSharepointOAuth2Api` (display name "Site Selected SharePoint OAuth2 API"). It extends n8n's OAuth2 API and fixes the grant to client credentials, so n8n fetches, caches and refreshes the Graph token.

## Azure app registration (as documented)

1. Register an app in Microsoft Entra ID (Azure AD). Keep the application (client) ID, not the object ID. Create a client secret.
2. Add the Microsoft Graph **application** permission `Sites.Selected`. Optional, only for `ensureUser`: add `Sites.Selected` on the **Office 365 SharePoint Online** resource too.
3. A tenant admin grants admin consent for those permissions.
4. Grant the app access to each target site (below). `Sites.Selected` gives nothing until this step.

Portal navigation for steps 1 to 3 (API permissions, Add a permission, Application permissions, Grant admin consent) is general Entra knowledge. The CHW docs do not list it.

## Per-site grant

Each site needs its own grant. Use the composite site ID (`hostname,collection-guid,web-guid`), which `GET /sites/{hostname}:/{path}` returns.

```http
POST https://graph.microsoft.com/v1.0/sites/{siteId}/permissions
Content-Type: application/json

{
  "roles": ["write"],
  "grantedToIdentities": [{
    "application": {
      "id": "<client-id>",
      "displayName": "<integration display name>"
    }
  }]
}
```

- The CHW docs use `write`. Create, update and upload need write.
- The caller must be an admin identity that can manage site permissions.
- Repeat per site. Granting one site does not grant another.

## Credential fields

| Field | Required | Default | Notes |
|---|---|---|---|
| Tenant ID | yes | none | Tenant GUID or domain, for example `bcgov.onmicrosoft.com`. Drives the token URL. |
| Client ID | yes | none | App registration's application (client) ID. |
| Client Secret | yes | none | Password field. |
| Graph Base URL | yes | `https://graph.microsoft.com/v1.0` | Set `https://graph.microsoft.us/v1.0` for GCC High. |
| Default Site URL | no | none | Used when a node's Site is blank, and as the save-time test target. |
| Metadata Cache TTL (Min) | yes | `15` | `0` disables the metadata cache. |
| Max Retries | yes | `3` | Retries on 429 and 503. |

Hidden, fixed by the credential:

| Setting | Value |
|---|---|
| Grant type | `clientCredentials` |
| Authentication | `body` |
| Scope | `https://graph.microsoft.com/.default` |
| Access token URL | `https://login.microsoftonline.com/{tenantId}/oauth2/v2.0/token` |

Because the scope is fixed to Graph, the credential holds a Graph token. The `ensureUser` path calls SharePoint REST with that same credential (see the caveat below).

## Credential test

Saving runs `GET {graphBaseUrl}/sites/{hostname}:/{path}` for the Default Site URL. It does not call `/sites/root`, which returns 403 under `Sites.Selected` even for a valid credential.

A pass proves only the Default Site. Other sites need their own grant. The docs say the test is skipped when Default Site URL is blank. The code does not show that check, so confirm it on the live instance.

## Caveat: Ensure User

`onNotFound: ensureUser` posts to `https://<host><site-path>/_api/web/ensureuser` with the credential's token. That token is requested for the Graph scope. The code does not request a SharePoint token, so SharePoint REST may reject the call even with both grants. Check on the live instance before depending on it. A 403 from this path produces the "Sites.Selected on Office 365 SharePoint Online" message.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Save test fails with 404 | Default Site URL wrong | Open the URL in a browser. Use `https://<tenant>.sharepoint.com/sites/<SiteName>`. |
| 401 Unauthorized | Wrong tenant, client ID or secret, or no admin consent | Recheck the three values. Confirm admin consent. Recreate the credential to get a fresh token. |
| `invalid_client` from the token endpoint | Secret expired, or the object ID was used | Create a new secret. Use the application (client) ID. |
| 403 on one site | No grant on that site | Run the per-site grant for that site. |

Docs: use `Sites.Selected` in production. `Sites.ReadWrite.All` gives tenant-wide access and is for dev and test only. Moving a workflow from a dev tenant that used it to a production tenant needs the per-site grant.

## Environments

GCC High: set Graph Base URL to `https://graph.microsoft.us/v1.0`. The token URL follows the Tenant ID.

Full docs:
- https://bcgov.github.io/common-hosted-workflow/community-nodes/site-selected-sharepoint/credentials

Source: https://github.com/bcgov/common-hosted-workflow/blob/main/community-nodes/credentials/SiteSelectedSharepointOAuth2Api.credentials.ts
