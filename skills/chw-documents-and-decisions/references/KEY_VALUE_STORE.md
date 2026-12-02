# Key Value Store (`CUSTOM.keyValueStore`)

Projects string key-value pairs from a `keyValueStore` credential into workflow data. Type `CUSTOM.keyValueStore`, typeVersion 1. Credential type `keyValueStore` (display name "Key Value Store").

It is read-only. There are no write, update, delete, key lookup or TTL operations, and no database is involved. To change the values, edit the credential and execute again.

## Credential

The credential holds a `pairs` collection of rows, each with `name` (the key) and `value` (a string).

| Rule | Behavior |
|---|---|
| Keys | Unique, nonblank, exact match. Case sensitive. Not trimmed, so `"region"` and `" region "` are different keys. |
| Reserved keys | `__proto__`, `constructor`, `prototype` (exact) fail validation. |
| Values | Must be strings. `""` is valid. Whitespace is preserved. |
| Blank row | Exactly `name` `""` and `value` `""` is ignored. Any other partly filled row is an error. |
| Duplicates | Repeated exact key fails in every output format. |
| Errors | Name the one-based row number. Messages never echo keys or values. |

Empty configurations are valid: no rows, or only blank placeholder rows, produce empty output.

## Output formats

Parameter `outputFormat`:

| UI label | Value | Output JSON |
|---|---|---|
| Both (default) | `both` | `{ "values": { "region": "BC" }, "pairs": [{ "name": "region", "value": "BC" }] }` |
| Object Only | `object` | `{ "values": { "region": "BC" } }` |
| Pairs Array Only | `array` | `{ "pairs": [{ "name": "region", "value": "BC" }] }` |

Reference a value downstream as `{{ $json.values.region }}` (Both or Object) or find it in `pairs` by name (Both or Array). `Object Only` keeps the `values` wrapper, and `Pairs Array Only` keeps the `pairs` wrapper. Neither puts keys at the root.

## Behavior that affects workflow design

- One output item per input item, paired by index. Zero input items produce zero outputs. Trigger the node from something that emits an item.
- The output JSON replaces the input JSON, and binary data is dropped. Upstream fields are not available after this node unless you re-read them with `$('Node Name').item.json` or merge them in a Set node.
- Credential is read once per execution. The same configuration is copied into each output, so changing one output does not change another.
- Setup errors (credential, validation, `outputFormat`) throw before any item is produced, even with Continue On Fail.
- Credential values become execution data. Password masking in the credential editor does not hide them from later nodes, from execution history, or from anything they are sent to.

## Do not store secrets here

Every value is readable by downstream nodes and stored in execution data. Use it for non-secret configuration: service base URLs, program years, routing labels, environment flags, lookup constants. Keep API tokens and client secrets in their own credential types (for example `cdogsOAuth2Api`).

## Per-environment configuration pattern

Create one `keyValueStore` credential per environment (dev, test, prod) with identical key names. The workflow references the key names, so the workflow JSON is the same in each environment and only the credential selection changes.

## When to use it

| Need | Use |
|---|---|
| Static, read-only settings that differ per environment | Key Value Store |
| Values edited by people at run time, or written by workflows | Data Tables (`n8n-data-tables-official` skill) |
| Per-run or per-item values | Upstream Set or Code node, or the input item itself |

The CHW sources do not compare Key Value Store with n8n variables. Check the official n8n docs before choosing variables for a new workflow.

Full docs: https://bcgov.github.io/common-hosted-workflow/community-nodes/key-value-store , https://bcgov.github.io/common-hosted-workflow/community-nodes/key-value-store/node-operations , https://bcgov.github.io/common-hosted-workflow/community-nodes/key-value-store/credentials , https://bcgov.github.io/common-hosted-workflow/community-nodes/key-value-store/release-notes
Source: https://github.com/bcgov/common-hosted-workflow/tree/main/community-nodes/nodes/KeyValueStore
