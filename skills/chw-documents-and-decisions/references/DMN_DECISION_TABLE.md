# DMN Decision Table (`CUSTOM.dmnDecisionTable`)

Evaluates a DMN-style decision table against each item and writes the outputs back to the item. Type `CUSTOM.dmnDecisionTable`, typeVersion 1. No credential.

This is a table adapter with a limited expression language. It is not a FEEL engine and it does not follow chained decisions. Each decision is evaluated alone against the item JSON.

## Table sources

| `tableSource` | Where the table lives | Per-item input values | Notes |
|---|---|---|---|
| `manual` | Node UI collections (`inputs`, `outputs`, `rules`) | Input `value` can be an expression (`{{ $json.order.total }}`) | Hit policy and aggregation are node parameters. Defaults come from `defaultOutputs`. |
| `json` | `tableJson` parameter | Static `value` only | Resolved once from the first item. |
| `dmnXml` | `dmnXml` parameter, decision chosen by `decisionId` | None | Import from DMN 1.x XML (Camunda Modeler). |

### JSON table shape

```json
{
  "hitPolicy": "FIRST",
  "inputs": [{ "name": "orderTotal", "type": "number", "expression": "order.total" }],
  "outputs": [{ "name": "shippingService", "type": "string" }],
  "rules": [
    {
      "description": "Free shipping",
      "inputEntries": [{ "inputName": "orderTotal", "expression": ">= 100" }],
      "outputEntries": [{ "outputName": "shippingService", "value": "free" }]
    }
  ],
  "defaultOutput": { "shippingService": "review" },
  "aggregation": "NONE",
  "outputPriorities": { "shippingService": ["free", "standard"] },
  "decisionId": "shippingDecision",
  "version": "1.0"
}
```

- `hitPolicy` is required in JSON. Omitting it fails. XML defaults to `UNIQUE` and manual tables default to `FIRST`.
- Input `expression` is a dotted path into item JSON (`order.total`). Without it the input name is a top-level key.
- Input `value` is a static constant. It wins over the item lookup. `null`, `""` and a missing key fall back to the lookup. `0` and `false` still apply.
- `outputPriorities` maps an output name to values ranked best first. Needed for PRIORITY and OUTPUT ORDER.
- `decisionId` and `version` may be set in the JSON. Otherwise the node parameters `decisionId` and `tableVersion` apply.

### Manual collection shape

Manual collections use n8n's wrapper objects, which is why the parameter JSON looks nested:

| Collection | Wrapper | Rows |
|---|---|---|
| `inputs` | `definitions` | `{ name, type, value }` |
| `outputs` | `definitions` | `{ name, type }` |
| `rules` | `entries` | `{ description, inputEntries: { values: [{ inputName, expression }] }, outputEntries: { values: [{ outputName, value }] } }` |
| `defaultOutputs` | `definitions` | `{ outputName, value }` |

Empty collections (`{}`) are valid. A malformed populated collection is an error, not a wildcard. Every rule must supply every declared output.

### DMN XML

- Paste DMN 1.x XML. Default-namespace and `dmn:`-prefixed documents both work. DOCTYPE declarations are rejected. Limit 5,000,000 characters.
- `decisionId` matches the decision `id` or `name`. Blank selects the first decision.
- Only `decisionTable` decisions are supported.
- Input `expression` text becomes the item path, so `order.total` reads `item.json.order.total`.
- Cells are positional. Each rule needs exactly one `inputEntry` per input and one `outputEntry` per output. An empty cell is a wildcard.
- XML does not carry default output entries. Set the `defaultOutput` parameter separately.
- Computed input expressions are rejected.

## Hit policies

| Policy | Result |
|---|---|
| `FIRST` | First matching rule in table order. Stops evaluating later rules. |
| `UNIQUE` | Exactly one match allowed. More than one is an error. |
| `ANY` | Many matches allowed if all their outputs are identical. Otherwise an error. |
| `PRIORITY` | Best-ranked match by `outputPriorities`. Without priorities it behaves like FIRST. |
| `COLLECT` | One list per output, or an aggregate (`SUM`, `COUNT`, `MIN`, `MAX`) per output column. |
| `RULE ORDER` | One list per output, in rule order. |
| `OUTPUT ORDER` | One list per output, ordered by output priority. Without priorities it behaves like RULE ORDER. |

Aggregation is set with `collectAggregation` (manual) or `aggregation` (JSON). `COUNT` counts matching output entries. String `MIN` and `MAX` compare lexicographically.

## Cell expressions

Input cells (`expression` in manual rules, JSON `inputEntries`, and XML `inputEntry`):

| Form | Examples | Matches when |
|---|---|---|
| Wildcard | empty, `-`, `any` | Always. |
| Equality | `"gold"`, `gold`, `42`, `true` | Value equals the literal. Input string `'true'` matches boolean `true`. |
| Explicit null | `null` | Input is null or undefined only. |
| Comparison | `> 0`, `>= 100`, `< 18`, `<= 5`, `=`, `==`, `!= "x"`, `<> "x"` | Numbers with numbers, ISO dates with dates, `HH:MM` with times. Mixed types never match. |
| Range | `[18..64]`, `(0..10)`, `[0..10)`, `(0..10]` | Square bracket includes the bound, round bracket excludes it. |
| List | `"a","b"` or `["a","b"]`, `>5, <1` | Any option matches. Each option can be a full test. |
| Negation | `not("x")`, `not([1..5])`, `not(>= 10)` | Inverts the inner test. |
| Date | `date("2026-01-01")`, `date(2026-01-01)` | Wraps one scalar literal. |
| Time | `time("09:00")` | Wraps one scalar literal. |
| Date and time | `date and time("2026-01-01T09:00")`, `datetime("...")` | Wraps one scalar literal. |
| Escapes | `\"`, `\'`, `\\` inside quoted strings | Literal quote or backslash. |

Rules for the syntax:

- Unquoted FEEL keywords (`and`, `or`, `in`, `between`, `some`, `every`, `if`, `then`, `else`, `for`, `return`, `instance of`) are rejected. Quote the text to match it literally: `"Bronze and Silver"`.
- Function-like text is rejected unless quoted: `!= foo(bar)` throws, `!= "foo(bar)"` matches the text.
- Comparison operands, range bounds and constructor arguments must be one literal. Computed arguments and nested calls throw.
- Limits: 100,000 characters and 64 nesting levels per cell.

Output values (`value` in manual rules, JSON `outputEntries`, and `defaultOutputs`) are parsed as JSON, except `string` and `date` outputs also accept bare text. `null` works for any type. A value that does not fit its declared type throws. Write number outputs as text that parses as a number (`"0"`, as the bundled examples do).

## Worked example

The bundled `examples/dmn-eligibility.json` uses this table. Input `applicantAge` (number), outputs `program` (string) and `fee` (number), hit policy `UNIQUE`, default `program: "review"`, `fee: null`.

| Rule | Description | `applicantAge` | `program` | `fee` |
|---|---|---|---|---|
| 1 | Seniors | `>= 65` | `seniors` | `0` |
| 2 | Minors | `< 18` | `youth` | `0` |
| 3 | Adults | `[18..64]` | `standard` | `25` |

| `applicantAge` | Matching rules | Result (`single` mode, key `decision`) |
|---|---|---|
| `70` | 1 | `{ "program": "seniors", "fee": 0 }` |
| `12` | 2 | `{ "program": "youth", "fee": 0 }` |
| `40` | 3 | `{ "program": "standard", "fee": 25 }` |
| `"n/a"` | none (string never matches a numeric comparison) | `{ "program": "review", "fee": null }` |

Hit policy effect on one input that matches two rules: `grade >= 60` gives `"A"` with fee `10`, and `grade >= 65` gives `"B"` with fee `20`.

| Policy | Result |
|---|---|
| `FIRST` | `{ "grade": "A", "fee": 10 }` |
| `UNIQUE` | Error: two rules matched |
| `ANY` | Error: matches disagree on outputs |
| `RULE ORDER` | `{ "grade": ["A", "B"], "fee": [10, 20] }` |
| `COLLECT`, aggregation `COUNT` | `{ "grade": 2, "fee": 2 }` |
| `PRIORITY` with `outputPriorities: { "grade": ["B", "A"] }` | `{ "grade": "B", "fee": 20 }` |

## Output modes and result shape

| `outputMode` | Result |
|---|---|
| `merge` (default) | Outputs spread into the item. `resultKey` ignored. |
| `single` | Outputs nested under `resultKey`. |
| `envelope` | `{ decisionId, tableVersion, data: {...outputs} }` nested under `resultKey`. |

An empty `resultKey` always merges, whatever the mode. A `resultKey` replaces an existing item field of the same name.

Multi-hit results are one array per output, not a list of row objects. Use JSON `null` in a rule to keep arrays aligned.

## No-match behavior

| `noMatchBehavior` | Result |
|---|---|
| `default` (Use Default Output) | Default output. Empty default produces no output fields. |
| `null` (Null Outputs) | Every declared output set to `null`. |
| `error` (Throw Error) | Item fails. Recoverable with Continue On Fail. |

Defaults are resolved per item. Manual tables read `defaultOutputs`, then the `defaultOutput` parameter, then the table's embedded default. JSON and XML read `defaultOutput`, then matching `defaultOutputs` entries, then the embedded default. Default entries must name declared outputs, each once.

## Limitations and pitfalls

- No arithmetic, general functions, FEEL contexts, or substring/regex matching. Compute the value in an upstream Set or Code node, then compare it here. For text, classify first and pass the category into the table.
- DMN outputs data. It does not route the workflow. Follow it with IF or Switch on the output field.
- Chained decisions and decision requirements are not followed.
- With `UNIQUE`, shared boundaries overlap. `[18..65]` and `[65..80]` both match 65 and fail at runtime. Use `[18..65)` and `[65..80]`.
- Table structure errors fail before the item loop, even under Continue On Fail. Per-item expression errors honor Continue On Fail and produce `{ "error": "..." }` paired to the item. Expression error messages cite the rule number and input name.
- Under FIRST, rules after the match are not evaluated, so a bad cell expression in a later rule throws only for items that reach it. Structural errors are still caught up front. Test each rule with an item that reaches it.
- Per-item JSON expressions inside a JSON `value` freeze for the whole batch. Use manual Input `value` for per-item data.
- Input `expression` in manual tables does not exist. Nested reads use the Input `value` expression, for example `{{ $json.order.total }}`.
- Manual `type` fields are informational. Matching does not coerce by type, except for the documented string/number/boolean leniency.

Full docs: https://bcgov.github.io/common-hosted-workflow/community-nodes/dmn-decision-table , https://bcgov.github.io/common-hosted-workflow/community-nodes/dmn-decision-table/node-operations , https://bcgov.github.io/common-hosted-workflow/community-nodes/dmn-decision-table/table-source-examples
Source: https://github.com/bcgov/common-hosted-workflow/tree/main/community-nodes/nodes/DmnDecisionTable
Example: `examples/dmn-eligibility.json`
