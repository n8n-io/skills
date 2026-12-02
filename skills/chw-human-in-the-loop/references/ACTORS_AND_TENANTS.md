# Actors and tenants

Read this before targeting a role or group, or before running a workflow in a personal project.

## Actor types

| actorType | actorId is | Portal matching (documented query) |
|---|---|---|
| `user` | Email, or the OIDC subject (`sub`) | Session email first. The docs disagree on whether the subject is a fallback retry or part of one query. Use the email. |
| `role` | CSTAR role name | Users who hold that role in the tenant |
| `group` | CSTAR group name | Members of that group in the tenant |
| `system` | Any string | Not in the portal query. Not shown to people. |
| `other` | Any string | Same as `system` |

- `actorId` max 50 characters (actions and messages).
- Role and group values are compared to CSTAR names in the selected tenant. A name that exists in another tenant does not match.
- The portal filter is tenant-scoped, so an action only shows under the tenant it was created in.

## How a request is scoped

Every WIL request carries `X-TENANT-ID` (the credential's Tenant ID for node calls, and the browser's selected tenant for the portal). The backend:

1. Checks that the value is a UUID.
2. Looks up the projects linked to that tenant in `tenant_project_relation`. No row means 403.
3. Limits all queries to those projects.
4. Applies the actor filter.

Known limit: step 2 trusts the mapping table. The helper has a TODO to verify tenant membership with CSTAR, so the tenant header alone is not proof that the user belongs to that tenant. The actor filter and project scope still apply.

Node calls also need the API key's user to have n8n access to the linked project. Otherwise the intersection is empty and the call returns 403.

## Tenant types

| Project type | Tenant ID source | Meaning |
|---|---|---|
| Team project synced from CSTAR | CSTAR tenant UUID | Real tenant. Authoritative for roles and groups. |
| Personal project | UUID generated locally by CHWF when the user is granted a role | Pseudo-tenant. Not a CSTAR tenant. Not evidence of ministry membership. |

The tenant list (`GET /ui-api/wil/tenants`) combines CSTAR tenants with the user's personal pseudo-tenant. Do not assume every tenant in a list is a CSTAR tenant.

## Personal project limits

- Personal pseudo-tenants have no CSTAR membership. Roles and groups come from CSTAR, so the docs imply that `role` and `group` actions do not match for a personal tenant. Not tested against a live instance.
- Use `user` actors for personal-project flows. Email is the reliable identity.
- The owner of a personal-project tenant counts as a tenant manager, so can bind WIL triggers in that tenant.
- A personal tenant's UUID is local. Do not use it to look up anything in CSTAR.

## What WIL trusts

- WIL Trigger runs use the workflow owner's credentials. The firing user is passed as data.
- Only WIL's actor checks decide who sees and responds to an action. The documented callback bodies have no identity field, so the workflow does not learn who responded from the callback.

Full docs:
- https://bcgov.github.io/common-hosted-workflow/external-ui/WIL/authentication-and-tokens
- https://bcgov.github.io/common-hosted-workflow/external-ui/wil-tenant-source-and-limitations
- https://bcgov.github.io/common-hosted-workflow/platform/personal-project-tenant-mapping
- https://bcgov.github.io/common-hosted-workflow/external-hooks/workflow-interaction-layer
