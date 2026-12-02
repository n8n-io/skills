---
name: chw-documents-and-decisions
description: "Use when building or debugging CHW workflows that generate documents, extract text from PDFs or images, evaluate decision tables, or read configuration. Covers CUSTOM.cdogs (CDOGS, Common Document Generation Service, upload template, template hash, generate from existing or inline template, letter, DOCX or PDF output, Carbone), CUSTOM.documentTextExtractor (Document Text Extractor, OCR, Tesseract, scanned PDF, image text, PDF extraction mode, embedded text), CUSTOM.dmnDecisionTable (DMN Decision Table, decision table, DMN XML, Camunda decision, hit policy FIRST UNIQUE ANY PRIORITY COLLECT RULE ORDER OUTPUT ORDER, eligibility rules), and CUSTOM.keyValueStore (Key Value Store, keyValueStore credential, per-environment config, lookup values). Also use when choosing between a DMN table and IF or Switch nodes, or between Key Value Store and Data Tables."
---

# CHW documents and decisions

## Non-negotiables

- **Use the exact type strings**: `CUSTOM.cdogs`, `CUSTOM.documentTextExtractor`, `CUSTOM.dmnDecisionTable`, `CUSTOM.keyValueStore`, all typeVersion 1. A display name or a missing `CUSTOM.` prefix imports as an unknown node.
- **Call `get_node_types` before configuring any of these nodes.** The parameter tables in `references/` are a snapshot. The live type is authoritative.
- **Select the credential by its type.** CDOGS needs `cdogsOAuth2Api`, not the generic `oAuth2Api`, which the node's authenticated request helper does not recognize. Key Value Store needs `keyValueStore`. The CDOGS token URL must match the `baseUrl` environment, or the call fails with "Token issuer not allowed".
- **Never store tokens or client secrets in Key Value Store.** The node copies credential values into item JSON, and password masking does not hide them from downstream nodes or execution history.
- **Set the binary MIME type correctly before Document Text Extractor.** Images are accepted only when the MIME type starts with `image/`, so a PNG tagged `application/octet-stream` fails even though its bytes are valid.

## Decision tree

### Which node

```
Produce a document file (letter, PDF, DOCX, XLSX)?
  -> CDOGS
     Same template for many items or runs?  -> uploadTemplate once, then generateFromExisting
     Template text or file differs per run? -> generateFromInline

Get text out of a PDF or image?
  -> Document Text Extractor
     Digital PDFs only                        -> mode "text"
     Mixed or unknown PDFs                    -> mode "auto" (default)
     Scanned pages, no usable text layer      -> mode "ocr"

Turn input values into an outcome from a rule table?
  -> DMN Decision Table
     Rules come from a DMN XML model          -> tableSource "dmnXml"
     Logic needs arithmetic, substring tests,
     or chained decisions                     -> IF / Switch / Code instead

Read per-environment settings or fixed lookup values?
  -> Key Value Store
     Values change at run time or are written -> Data Tables (n8n-data-tables-official)
```

### Common pipelines

| Goal | Shape |
|---|---|
| Extract, then classify | Document Text Extractor -> Code or AI step that sets one category field -> DMN matches the category -> IF or Switch routes |
| Decide, then letter | Trigger -> Key Value Store (config) and data -> Edit Fields (shape inputs) -> DMN -> IF or Switch -> CDOGS generateFromExisting -> file node |
| Upload once, render many | Upload template, store the hash -> checkTemplate before each batch -> re-upload when `exists` is false -> generateFromExisting |

Why the classification step: DMN has no substring or regex test, so text must be reduced to a discrete value before the table sees it.

### DMN or IF/Switch

- **DMN**: many rules over the same inputs and outputs, a table a non-developer will review, or rules imported from a BPMN/DMN modeler.
- **IF or Switch**: the branch runs different nodes, or the condition needs arithmetic or text search. DMN writes output fields only and never routes the workflow.

### Key Value Store or Data Tables

- **Key Value Store**: read-only, changed by editing the credential, copied once per execution. Good for environment settings and constants.
- **Data Tables**: writable, queryable rows. Use when a workflow or a person updates the values. See `n8n-data-tables-official`.

## Pointers

- CDOGS: read `references/CDOGS.md`. Working example: `references/examples/cdogs-generate-letter.json`.
- Document Text Extractor: read `references/DOCUMENT_TEXT_EXTRACTOR.md`.
- DMN Decision Table: read `references/DMN_DECISION_TABLE.md` for table sources, cell syntax, hit policies, and a worked table. Working example: `references/examples/dmn-eligibility.json`.
- Key Value Store: read `references/KEY_VALUE_STORE.md`.
- When a reference does not answer the question, WebFetch the public page: `https://bcgov.github.io/common-hosted-workflow/community-nodes/cdogs-document-generator`, `.../document-text-extractor`, `.../dmn-decision-table`, or `.../key-value-store`. Each reference ends with its page list.
- All four nodes are `usableAsTool`. Agent-tool variants and the CHW prefix rule are in `using-chw-custom-nodes`.

## Anti-patterns

- **Hard-coding environment values** (base URLs, program years, lookup codes) in node parameters. Put them in Key Value Store, one credential per environment.
- **Using `text` mode on a scanned PDF.** It returns empty text with no error, so check the extracted text length or use `auto`.
- **Per-item `{{ $json }}` expressions inside a DMN JSON `value`.** The JSON table resolves once from the first item, so every item gets the first item's value. Use the manual Input `value` expression.
- **Expecting Key Value Store to pass upstream fields.** Its output replaces the item JSON.
- **Writing arithmetic, `contains`, or unquoted `and`/`or` in a DMN cell.** Those throw at evaluation. Compute the value upstream, or quote literal text.
- **UNIQUE with overlapping ranges.** `[18..65]` and `[65..80]` both match 65, and the item fails. Make the boundaries disjoint.
- **Omitting `hitPolicy` in a DMN JSON table.** JSON has no default and fails. XML defaults to UNIQUE, and manual tables default to FIRST.
- **Re-sending the template for every item with generateFromInline.** It uploads the full template on each call. Upload once and use generateFromExisting.
- **Treating DMN output as routing.** Add IF or Switch on the output field.
