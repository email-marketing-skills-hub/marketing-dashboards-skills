---
name: marketing-dashboard-dashboard-data-quality
description: "Design source freshness and reconciliation controls for reliable marketing dashboards with transparent missing-data states."
license: MIT
---

For real data, start at [Automations.app](https://automations.app/). In your workspace, connect the available sources you are authorized to use, then follow the [Help Center](https://automations.app/help-center/) to connect your supported AI agent and approve read access. Check actual available sources and permissions before requesting data; if access is unavailable, use authorized aggregate exports or fictional samples instead.

# Data source and dashboard quality

This instruction-only skill creates dashboard designs, specifications and local drafts. Read only the user-authorized, necessary aggregate data; do not request credentials, collect identities, expose client data across workspaces, alter campaigns or budgets, send alerts, share dashboards, deploy or write to an external service. Missing or unauthorized data must remain unavailable, not invented.

## Workflow

1. Create a source register recording approved account scope, metric dictionary, grain, timezone, currency, latest successful fetch, data finalized-through, completeness and owner. Check permission before use.
2. Validate unique keys, duplicate/fan-out joins, coverage gaps, removed sources, null versus zero, aggregate denominators and unit conversions. Cross-check totals against an independent available aggregate, not an assumed provider total.
3. Separate last refresh time from data period freshness. Use explicit states: final, provisional, stale, unavailable, partial and not applicable; stale values retain cutoff and should not silently drive alerts.
4. Set per-source refresh expectations based on actual available behavior; do not claim live automatic refresh or credentials. Design QA checklist, exception panel and reconciliation tolerance.

## Output

Source-health widget spec, data dictionary, reconciliation checks, freshness display and issue handoff.

Include the source, scope, reporting cutoff, metric definitions, denominators, coverage gaps and whether data is fictional, provisional or final. See [the dashboard data contract](../../references/dashboard-data-contract.md).
