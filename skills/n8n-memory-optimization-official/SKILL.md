---
name: n8n-memory-optimization-official
description: Use when an n8n workflow runs out of memory, hits a JavaScript heap limit, or handles more records or binary data than fit in one execution. Diagnose where the data accumulates and verify a change against the original output.
---

# Reduce workflow memory use

## Find where the data grows

Read the workflow and the failed execution with the available n8n tools. If those are unavailable, ask for the workflow JSON and the error. Item counts, field sizes, and one example item are usually enough. Reading the entire failed output can repeat the same memory problem.

- **Only manual runs fail:** the editor needs a copy of execution data for display. Check production execution history before changing the workflow.
- **One large run fails:** start at the first node that fetches many items, reads large files, or gathers earlier results. A small item count can still mean a large payload.
- **Failures coincide with other runs:** check overlapping executions and available worker memory. A dropped connection alone does not establish an out-of-memory error.

## Choose a change

| Where memory grows | What to change |
|---|---|
| The source returns all records at once | Request one page at a time. A downstream Loop Over Items cannot shrink a response the source has already loaded. |
| Every item carries a large unused field | Drop the field after its last consumer. Check expressions in later nodes before removing it. |
| A Code node copies an entire collection | Use a built-in transformation if it produces the same output. Keep item pairing when downstream expressions depend on it. |
| A parent workflow collects every batch result | Process one bounded batch per sub-workflow execution. Return only what the caller uses, such as a record ID or a count. |
| A file becomes a large string | Pass the binary field directly to the destination when it accepts a file. |

## Verify the result

Compare outputs on the same representative input. If the user authorized a run, increase the sample within a known bound and record peak memory when a measurement is available. A lower item count alone cannot establish a memory saving.

If the remaining limit is instance capacity, report the evidence to the operator. Changing worker memory, heap settings, or a Cloud plan is a separate decision.

Source: [n8n’s memory troubleshooting guide](https://docs.n8n.io/deploy/host-n8n/configure-n8n/scaling/fix-memory-issues/).
