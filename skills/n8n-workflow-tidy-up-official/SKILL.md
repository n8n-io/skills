---
name: n8n-workflow-tidy-up-official
description: Use when an n8n workflow canvas is hard to follow, sticky notes overlap nodes, or a workflow needs layout and documentation for handoff. Preserve execution order while arranging existing nodes.
---

# Tidy up a workflow

## Before moving nodes

Read the saved workflow or ask for an export. Record each branch, its connections, and the positions of sibling branches. In v1 execution order, n8n runs branches from top to bottom, then left to right when they start at the same height. Moving siblings past each other can change which operation runs first.

Keep executable node IDs, names, parameters, credentials, connections, and workflow settings intact. Expressions can refer to a node by name even when there is no direct connection to it.

## Lay out the canvas

1. Trace the workflow from its trigger. Give each stage a concrete purpose, such as “Validate orders” or “Send receipts.” Keep existing groups when they already describe the stages.
2. Arrange the main path left to right. Keep a branch beside its decision node and AI tools near their parent. Leave space for long node labels and for connections when a flow wraps to another row.
3. Use a sticky note for a decision or setup requirement that a node name cannot explain. If a note covers a stage, leave a clear band for its text above the nodes. Put shared setup instructions in one place.
4. Apply the layout to a draft. Read it back and compare executable nodes, connections, settings, and branch order with the original. If working from an export, return the revised JSON for review.

When the canvas is available, inspect it at fit-to-view and at reading zoom. Check for clipped notes, labels under nodes, and lines crossing text. Report a JSON-only check as such. Layout verification does not require publishing or executing the workflow.

Adapted from [Michael Frostbutter’s canvas guide](https://github.com/Mfrostbutter/n8n-workflow-harness/tree/6cbb8e09b5b16ee01f0d5734dc512f8748e730b2/.agents/skills/n8n-canvas-docs). See the [original MIT notice](references/LICENSE.md).
