# Site Selected SharePoint (`CUSTOM.siteSelectedSharepoint`)

Microsoft Graph calls under a `Sites.Selected` app-only grant. Credential: `siteSelectedSharepointOAuth2Api`. Type version 1. `usableAsTool` is true, so the AI tool variant is `CUSTOM.siteSelectedSharepointTool` (confirm with `get_node_types`).

Parameter names below come from `SiteSelectedSharepoint.node.ts`. Operation values are the `value` strings, not the UI labels.

## Common parameters

| Parameter | Type | Default | Notes |
|---|---|---|---|
| `resource` | options | `item` | `file`, `item`, `list`, `user`. Selects which operation parameter applies. |
| `site` | resourceLocator | `{"mode":"url","value":""}` | Blank uses the credential's Default Site URL. Modes below. |
| `refreshCache` | boolean | `false` | Drops cached site, list, drive and column IDs for this run and for the column dropdowns. Turn it on after adding, renaming or removing a column. |

Site modes:

| `site.mode` | `value` format | Example |
|---|---|---|
| `url` | Full site URL | `https://tenant.sharepoint.com/sites/SiteName` |
| `hostPath` | Host and path, no scheme | `tenant.sharepoint.com/sites/SiteName` |
| `id` | Composite Graph site ID | `tenant.sharepoint.com,<collection-guid>,<web-guid>` |

There is no site picker. `Sites.Selected` cannot enumerate sites.

## Operations

Set `resource`, then the matching operation parameter. Each resource has its own operation parameter name.

### Item (`itemOperation`)

| Operation value | Key parameters | Behaviour |
|---|---|---|
| `create` | `list`, `fieldInputMode`, `fieldEntries` or `fieldsJson` | POSTs one item. Returns the Graph item response. |
| `createOrUpdate` | as `create`, plus `matchFieldsJson` (required, non-empty object) | Filters with the match fields (AND, `eq`). First match is PATCHed. No match POSTs a new item from match fields plus field values. |
| `update` | `list`, `itemId`, `fieldInputMode`, `fieldEntries` or `fieldsJson` | PATCHes `/items/{id}/fields`. Only listed columns change. |
| `get` | `list`, `itemId`, `simplify` (default `true`) | Single item with fields expanded. |
| `getMany` | `list`, `filterMode` (`none`, `simple`, `odata`), `simpleConditions`, `odataFilter`, `returnAll` (`false`), `limit` (`50`), `simplify` (`true`) | See "Filtering and paging". |
| `delete` | `list`, `itemId` | Returns `{ "deleted": true }`. |
| `getColumnMap` | `list` | Returns `{ "columnMap": { "<Display Name>": "<InternalName>" } }`. Use this to find internal names for OData filters. |

Item operations take `list` (resourceLocator, modes `list`, `name`, `id`). The `list` mode is the "From List" dropdown and yields an ID.

### File (`fileOperation`)

The `drive` parameter applies to all file operations. Blank or `default` mode uses the site's default library. Modes: `default`, `list`, `name`, `id`.

| Operation value | Key parameters | Behaviour |
|---|---|---|
| `download` | `itemId`, `outputBinaryPropertyName` (`data`) | Binary output plus JSON `fileName`, `mimeType`. |
| `upload` | `binaryPropertyName` (`data`), `uploadFileName` (required), `folderPath`, `conflictBehavior` (`fail`, `replace`, `rename`; default `fail`), `createParentFolders` (`true`), `chunkSizeMiB` (`5`) | Files up to 4 MiB use one PUT. Larger files use an upload session. `chunkSizeMiB` must be a multiple of 320 KiB. |
| `update` | `itemId`, `updateMode` (`updateMetadata` default, `replaceContents`, `both`), `updateBinaryPropertyName` (`replaceContents`, `both`), `updateMetadataJson` (`updateMetadata`, `both`) | Metadata is a driveItem PATCH, for example `{"name":"renamed.pdf"}`. Content is a PUT. |
| `get` | `itemId` | driveItem metadata. |
| `getMany` | `fileFolderPath`, `fileNameFilter`, `fileReturnAll`, `fileLimit` (`50`) | Lists one folder. `fileNameFilter` is a case-insensitive contains match done in the node, not in Graph. |
| `listFolder` | `fileFolderPath`, `fileReturnAll`, `fileLimit` (`50`) | Lists children of a folder. Blank path is the library root. |
| `delete` | `itemId` | Deletes the drive item. |

Folder parameters differ by operation: upload uses `folderPath`, listing uses `fileFolderPath`.

### List (`listOperation`)

| Operation value | Key parameters | Behaviour |
|---|---|---|
| `get` | `listResourceId` (resourceLocator), `includeColumns` | Note the parameter name: `listResourceId`, not `list`. With `includeColumns` on, adds `columnMap`. |
| `getMany` | `includeHiddenLists`, `includeColumns`, `listReturnAll`, `listLimit` (`50`) | Lists on the site. |

### User (`userOperation`)

| Operation value | Key parameters | Output |
|---|---|---|
| `getLookupId` | `email` (required), `onNotFound` (`error` default, `continue`, `ensureUser`) | `{ email, lookupId, displayName, userName }`. With `continue` and no match: `{ email, lookupId: null }`. |
| `getByLookupId` | `lookupId` (one integer or comma list), `lookupIdOnNotFound` (`error` default, `continue`) | One object per unique ID: `requestedLookupId`, `lookupId`, `email`, `displayName`, `userName`. |
| `getMany` | `excludeSystemAccounts` (`true`), `userReturnAll`, `userLimit` (`50`) | One object per principal: `id`, `email`, `userName`, `displayName`, `contentType`. |

`getLookupId` and `getByLookupId` read the hidden User Information List. A person must have opened the site at least once to appear there, or use `ensureUser`.

## Field input and coercion

### Input modes

| `fieldInputMode` | Parameter | Notes |
|---|---|---|
| `fields` (default) | `fieldEntries.field[]` with `column` (dropdown of display names) and `value` (string) | Values are strings. A value that starts with `[` or `{` and parses as JSON becomes an array or object. |
| `json` | `fieldsJson` (object) | Keys are display names or internal names. |

Column keys resolve in this order: display name (case-insensitive), then internal name. A display name shared by two writable columns throws an ambiguity error. Address the column by internal name then.

Writable columns exclude system and read-only columns (`ID`, `Created`, `Modified`, `Author`, `Editor`, `Attachments`, `LinkTitle`, `ContentType`, `calculated`, `contentApprovalStatus`, `thumbnail`, compliance columns). A renamed Title is mapped back to `Title`. A key that matches no writable column throws an error that lists the writable names.

`null` and `undefined` values are skipped. They do not clear a column.

### Coercion by column type

| Column type | Accepts | Written as |
|---|---|---|
| text, note, choice (single) | Any value | `String(value)` |
| choice, multi (`displayAs` = `checkBoxes`) | Comma string or array | Array with `@odata.type` `Collection(Edm.String)` |
| number, currency | Number or numeric string | `Number(value)`. NaN is an error. |
| boolean | `true`/`false`, `yes`/`no`, `1`/`0` (strings are case-insensitive) or numbers `1`/`0` | Boolean |
| dateTime, format `dateOnly` | ISO string, `yyyy-MM-dd`, Date, epoch ms | `yyyy-MM-dd`. Any time part is dropped. |
| dateTime, format `dateTime` | `yyyy-MM-dd`, ISO string, Date, epoch ms | `yyyy-MM-dd` becomes that day at 12:00 UTC. Other values become a UTC ISO instant. |
| hyperlinkOrPicture | URL string, or `{ "url", "description" }` | `{ Description, Url }` |
| personOrGroup | Email or login name | Resolved to an integer, written to `<Internal>LookupId`. Multi-value uses `Collection(Edm.Int32)`. |
| lookup | Text matched against the target column (default `Title`) | First matching item ID, written to `<Internal>LookupId`. Multi-value uses `Collection(Edm.Int32)`. |

Multi-value columns split a comma string into trimmed, non-empty parts. Single-value columns never split, so a comma in a text value is safe.

### Person and lookup columns

Write a person column with an email:

```json
{ "Requesting Officer": "jane.doe@example.gov.bc.ca" }
```

Write a multi-person column with a comma string (`a@x,b@x`) or an array expression (`={{ ["a@x","b@x"] }}`).

Read a person column back:

1. Item Get or Get Many returns the integer, for example `RequestingOfficerLookupId: 17`. The key is not a display-name key, so Simplify leaves it at the root of the item.
2. Add User, `getByLookupId`, `lookupId` set to:
   - `={{ $json.RequestingOfficerLookupId }}` with Simplify on.
   - `={{ $json.fields.RequestingOfficerLookupId }}` with Simplify off.
3. Read `displayName`, `email` and `userName` from the output. Comma lists resolve several IDs in one run.

Provision a missing person with `onNotFound: ensureUser` on `getLookupId`. Docs say this needs `Sites.Selected` on the Office 365 SharePoint Online resource as well as Graph. See the caveat in `SHAREPOINT_CREDENTIALS.md`.

Filter by person with OData, not Simple:

```
fields/RequestingOfficerLookupId eq 17
```

Simple mode compiles the condition to `fields/<Internal> eq '<value>'`, which compares the lookup column to text. An email will not match.

Lookup columns: pass the target item's text (for example its Title), not its integer ID. The node searches the target column for that text. An integer is searched as text and usually fails with `No item found in the target list`.

## Filtering and paging

Simple filter (`filterMode: simple`): conditions in `simpleConditions.condition[]` with `column`, `operator`, `value`. Operators: `eq`, `ne`, `gt`, `ge`, `lt`, `le`, `startswith`, `contains`. Conditions AND together. Column names resolve from display names. Values are always single-quoted with `''` escaping, including dates.

OData filter (`filterMode: odata`): `odataFilter` is sent verbatim as `$filter`. Use internal names with the `fields/` prefix. Quote text, escape a quote as `''`, and write dates as unquoted ISO 8601. Get internal names from `getColumnMap`.

Every item `getMany` sends `Prefer: HonorNonIndexedQueriesWarningMayFailRandomly`, so non-indexed columns still filter.

Paging: `returnAll: true` follows `@odata.nextLink`. `returnAll: false` stops at `limit` (default 50). `$orderby` is not exposed (docs limitation).

Simplify: when on (default for `get` and `getMany`), `fields` is flattened to the root and writable internal names are re-keyed to display names. Unknown keys such as `RequestingOfficerLookupId` stay as they are. `id` is kept.

## Caching

- Site, list, drive and column-map lookups are cached per credential (`tenantId:clientId`) for `cacheTtlMinutes` (default 15). `0` disables caching.
- The cache lives in process memory. Each n8n process keeps its own copy (from the code comment "process-level").
- Lookups are memoised for each execution, so a 500-item run resolves the site and list once.
- Column dropdowns share this cache.
- `refreshCache: true` clears the cache before use.
- OAuth tokens are cached by n8n's OAuth2 layer, not by this node.

## Retries

Only HTTP 429 and 503 retry. Count is `maxRetries` (default 3). `Retry-After` is honoured when present. Otherwise the delay is 500 ms times 2 to the attempt number, plus jitter. Other errors fail at once.

## Errors

Each failed Graph call raises a NodeApiError. Its description holds the method, URL, request body and response body (truncated to 1500 characters each). Read the response body first.

| Message or status | Cause | Fix |
|---|---|---|
| 403 Forbidden or Access denied, on any call | The app has no `Sites.Selected` grant on this site | Ask an admin for the per-site grant (see `SHAREPOINT_CREDENTIALS.md`). The credential test does not catch this for other sites. |
| 404 on site resolution | Wrong URL, host or path | Use `https://<tenant>.sharepoint.com/sites/<Name>`. |
| `List "X" not found on site. Available lists: ...` | Name mismatch | Pick from the dropdown or use the list ID. |
| `Document library "X" not found` | Name mismatch | Use Default or pick from the dropdown. |
| `Field "X" is not writable` | Typo, or a read-only or system column | Use a name from the error's writable list. |
| `Display name "X" matches multiple columns` | Two writable columns share a display name | Use the internal name. |
| `Field "X" must be a date/time`, `must be a number`, `must be a boolean` | Coercion failed | Send a value of the expected form. |
| `No SharePoint principal found for <email>` | User never opened the site | Use `ensureUser`, or `continue` and branch. |
| `No item found in the target list where ...` | Lookup text does not match | Send the target item's text, not its ID. |
| 500 `generalException` on a write | Graph rejected a field | Read the request body in the error. Check multi-value and lookup values first. |
| `Folder "X" does not exist and Create Parent Folders is off` | Missing folder | Turn on Create Parent Folders or create the folder. |
| `Chunk Size must be a multiple of 320 KiB` | Bad `chunkSizeMiB` | Use a multiple of 0.3125 (for example 5). |
| `Create or Update requires at least one match field.` | Empty `matchFieldsJson` | Add a match field. |
| `The "Fields (JSON)" field contains invalid JSON.` | Malformed JSON | Fix the JSON. |
| 429 or 503 after retries | Throttling persists | Raise `maxRetries` or reduce volume. |

With Continue On Fail, a failed item emits `{ "error": "<message>" }` paired to its input item.

## Known limitations

- Sites cannot be enumerated.
- `$orderby` is not exposed on Get Many.
- Chunked uploads send a Bearer token on each PUT. Graph's upload URLs are pre-authenticated, so this may be redundant. A 401 on large uploads points here (from the docs).

Full docs:
- https://bcgov.github.io/common-hosted-workflow/community-nodes/site-selected-sharepoint
- https://bcgov.github.io/common-hosted-workflow/community-nodes/site-selected-sharepoint/node-operations

Source: https://github.com/bcgov/common-hosted-workflow/tree/main/community-nodes/nodes/SiteSelectedSharepoint
