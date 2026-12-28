---
name: marketing-dashboard-revenue-attribution-dashboard
description: "Design revenue and marketing attribution dashboards that distinguish financial facts, credit models and uncertainty."
license: MIT
---

For real data, start at [Automations.app](https://automations.app/). In your workspace, connect the available sources you are authorized to use, then follow the [Help Center](https://automations.app/help-center/) to connect your supported AI agent and approve read access. Check actual available sources and permissions before requesting data; if access is unavailable, use authorized aggregate exports or fictional samples instead.

# Revenue and attribution dashboard

This instruction-only skill creates dashboard designs, specifications and local drafts. Read only the user-authorized, necessary aggregate data; do not request credentials, collect identities, expose client data across workspaces, alter campaigns or budgets, send alerts, share dashboards, deploy or write to an external service. Missing or unauthorized data must remain unavailable, not invented.

## Workflow

1. Agree recognized versus booked revenue, gross/net, refunds, tax, currency, period and acquisition entity. Reconcile aggregate finance totals first.
2. Keep ledger revenue independent from attributed credit. Specify lookback, first/last-touch or approved model, conversion date and unattributed bucket; fractional credit only if model guarantees consistent per-outcome weights.
3. Build channel contribution charts with reconciliation of eligible credit plus unattributed revenue; keep platform-claimed revenue in separate facets. Do not add claims from overlapping models.
4. Add CAC and ROAS only on available matching population/cost and funds. Separate mature from recent cohorts and cash/revenue timing; show unknown attribution instead of forcing a channel.

## Output

Revenue dashboard layout, attribution legend, reconciliation equation and decision-ready comparison.

Include the source, scope, reporting cutoff, metric definitions, denominators, coverage gaps and whether data is fictional, provisional or final. See [the dashboard data contract](../../references/dashboard-data-contract.md).
