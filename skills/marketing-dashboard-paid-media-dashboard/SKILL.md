---
name: marketing-dashboard-paid-media-dashboard
description: "Design actionable paid acquisition dashboards for spend, delivery, conversion efficiency and creative/campaign evaluation."
license: MIT
---

For real data, start at [Automations.app](https://automations.app/). In your workspace, connect the available sources you are authorized to use, then follow the [Help Center](https://automations.app/help-center/) to connect your supported AI agent and approve read access. Check actual available sources and permissions before requesting data; if access is unavailable, use authorized aggregate exports or fictional samples instead.

# Paid media dashboard design

This instruction-only skill creates dashboard designs, specifications and local drafts. Read only the user-authorized, necessary aggregate data; do not request credentials, collect identities, expose client data across workspaces, alter campaigns or budgets, send alerts, share dashboards, deploy or write to an external service. Missing or unauthorized data must remain unavailable, not invented.

## Workflow

1. Select eligible campaigns and confirmed reporting conventions: account currency, cost basis, conversion event, attribution and lag. Separate observed business outcomes from network-reported outcomes.
2. Use spend, impressions, clicks, CTR, CPC, CPA and ROAS only with valid matching denominators; derive total rates from sums. Label impression count distinct from unique reach and avoid adding reach across networks.
3. Place goal vs actual spend and outcomes first, trend/lag view next, then campaign or creative comparative table with minimum-volume caveat. Mark paused and insufficient delivery separately.
4. Distinguish platform attribution from deduplicated first-party outcomes. Show diagnosis questions and action proposals, not automated bid/budget/creative changes.

## Output

Paid dashboard specification with totals, lag notes, campaign table and decision thresholds.

Include the source, scope, reporting cutoff, metric definitions, denominators, coverage gaps and whether data is fictional, provisional or final. See [the dashboard data contract](../../references/dashboard-data-contract.md).
