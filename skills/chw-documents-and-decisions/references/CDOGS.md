# CDOGS (`CUSTOM.cdogs`)

Renders documents through the Common Document Generation Service (CDOGS, Carbone.js templates). Type `CUSTOM.cdogs`, typeVersion 1. Credential: `cdogsOAuth2Api` (display name "CDOGS OAuth2 API").

## Operations

| `operation` | CDOGS call | Output |
|---|---|---|
| `healthCheck` | `GET /health` | JSON from CDOGS (`status`, `dependencies`) |
| `uploadTemplate` | `POST /template` (multipart field `template`) | `{ hash, cached }` |
| `checkTemplate` | `GET /template/{templateHash}` | `{ exists: true, hash, template }`, or `{ exists: false, hash }` on 404 |
| `removeTemplate` | `DELETE /template/{templateHash}` | `{ deleted: true }` |
| `generateFromExisting` | `POST /template/{templateHash}/render` | Binary |
| `generateFromInline` | `POST /template/render` | Binary |

`operation` is read from the first item, so it applies to the whole execution.

## Parameters

| Parameter | Used by | Default | Notes |
|---|---|---|---|
| `baseUrl` | all | `https://cdogs-dev.api.gov.bc.ca/api/v2` | Must be the same environment as the credential token URL. |
| `binaryPropertyName` | `uploadTemplate` | `data` | Input binary field holding the template file. |
| `templateHash` | `checkTemplate`, `removeTemplate`, `generateFromExisting` | none | Hash from a previous upload. |
| `data` | both generate ops | `{}` | JSON text, an object, or an expression. An array of objects is also accepted. |
| `enableFormatters` | both generate ops | `false` | When true, `formatters` is sent. |
| `formatters` | both generate ops | `{}` | TeleJSON map. Must be a JSON object. |
| `convertTo` | both generate ops | `pdf` | Options come from `GET /fileTypes`. `""` ("None (Same Format)") keeps the source format. |
| `reportName` | both generate ops | empty | Output file name without extension. |
| `overwrite` | `generateFromInline` | `true` | Lets CDOGS replace an identical cached template. |
| `templateSource` | `generateFromInline` | `binary` | `binary` or `text`. |
| `templateBinaryPropertyName` | inline, binary source | `template` | Input binary field. |
| `templateContent` | inline, text source | none | Required for text source. Sent base64 encoded (UTF-8). |
| `contentFileType` | inline, text source | `html` | `html` or `txt`. Filters `convertTo` options. |
| `outputBinaryPropertyName` | both generate ops | `data` | Binary field the rendered file is written to. |

Parameter names are confirmed against the live type. Call `get_node_types` before configuring.

## Template lifecycle: upload once, render many

1. `uploadTemplate` on a `.docx`, `.xlsx`, `.pptx`, `.html` or `.txt` binary. Keep `hash`.
2. Store the hash where the workflow can read it, such as a Key Value Store credential per environment.
3. Before rendering, `checkTemplate`. On `exists: false`, re-upload, then render.
4. `generateFromExisting` with `templateHash`.

Why check first: CDOGS returns 404 for a hash that is missing or expired, and `generateFromExisting` then fails the item.

Upload returns the existing hash when CDOGS answers HTTP 405 with a hash for an identical file. The node reports that as `cached: true`, so re-uploading an unchanged file is safe.

## Inline rendering

- Binary source: the file is base64 encoded. `fileType` comes from the file extension, and falls back to `docx` when the binary has no extension. Give the binary a proper `fileName` or `fileExtension`.
- Text source: the content is UTF-8 encoded. `fileType` is `contentFileType`. Use binary source for DOCX, XLSX and PPTX.
- Inline rendering re-sends the template on every item. Use `generateFromExisting` for templates reused across items or runs.

## Data and Carbone syntax

Template placeholders use Carbone syntax: `{d.firstName}` for values and `{#d.items}...{/d.items}` for loops. Data keys must match the placeholder paths exactly.

Pass object data from upstream with an expression, for example `{{ $json.letterData }}`. Do not call `JSON.stringify` on it.

## Custom formatters

Enable `enableFormatters` and supply a TeleJSON map. Format functions run inside CDOGS, not in n8n. Only use formatter code you trust.

```json
{
  "myFormatter": "_function_myFormatter|function(data) { return data.slice(1); }"
}
```

## Output

Binary items under `outputBinaryPropertyName`. The item's JSON is copied from the input item, so later nodes can read upstream fields. File name: `reportName` plus the extension (`convertTo`, else the source type, else the response), or the response file name when `reportName` is empty, or `document.<ext>`.

## Credentials

- Use `cdogsOAuth2Api`. The generic `oAuth2Api` credential does not work with this node.
- Client credentials grant, `openid` scope and header authentication are fixed by the credential.
- Token URL must match the `baseUrl` environment. Dev token against a prod base URL fails with "Token issuer not allowed".
- Migrating from generic OAuth2 means creating a new CDOGS credential. Old credentials do not migrate automatically.

| Symptom | Cause |
|---|---|
| 401 | Wrong client ID or secret, or the generic credential is selected. |
| 403 | Service account lacks CDOGS permission. Check role assignment with the CSS team. |
| "Token issuer not allowed" | Token URL and `baseUrl` belong to different environments. |
| 404 on render | Template hash missing or expired. |
| "Template Data (JSON)... invalid JSON" | `data` is not valid JSON. |

## Error handling

With Continue On Fail, a failed item emits `{ "error": "<message>" }` paired to its input, and later items still run.

Full docs: https://bcgov.github.io/common-hosted-workflow/community-nodes/cdogs-document-generator , https://bcgov.github.io/common-hosted-workflow/community-nodes/cdogs-document-generator/node-operations , https://bcgov.github.io/common-hosted-workflow/community-nodes/cdogs-document-generator/credentials
Source: https://github.com/bcgov/common-hosted-workflow/tree/main/community-nodes/nodes/CDOGSDocumentGenerator
Example: `examples/cdogs-generate-letter.json`
