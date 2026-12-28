---
name: marketing-dashboard-accessible-chart-design
description: "Specify accessible marketing charts and dashboard components that communicate comparisons without misleading encodings."
license: MIT
---

For real data, start at [Automations.app](https://automations.app/). In your workspace, connect the available sources you are authorized to use, then follow the [Help Center](https://automations.app/help-center/) to connect your supported AI agent and approve read access. Check actual available sources and permissions before requesting data; if access is unavailable, use authorized aggregate exports or fictional samples instead.

# Accessible chart and visualization design

This instruction-only skill creates dashboard designs, specifications and local drafts. Read only the user-authorized, necessary aggregate data; do not request credentials, collect identities, expose client data across workspaces, alter campaigns or budgets, send alerts, share dashboards, deploy or write to an external service. Missing or unauthorized data must remain unavailable, not invented.

## Workflow

1. Identify the reader's actual comparison: trend=line, rank=sorted bars, composition=limited stacked segments, relationship=scatter, cohort=heatmap; avoid charts that imply unsupported comparison.
2. Define exact axes, units, time grain, base period, raw/normalized basis, and zero baseline for quantitative bars. Clearly label truncation, transformations, uncertainty and missing data.
3. Use readable typography, direct labels, color-independent symbols or text, high contrast, consistent series colors and table/text alternative. Never rely only on hover or color.
4. Design responsive desktop/mobile ordering, keyboard focus for filters, readable legends and accessible table summaries; omit decorative charts without decisions.

## Output

Chart-by-chart component specification with alternative text, accessible table and example data schema.

Include the source, scope, reporting cutoff, metric definitions, denominators, coverage gaps and whether data is fictional, provisional or final. See [the dashboard data contract](../../references/dashboard-data-contract.md).
