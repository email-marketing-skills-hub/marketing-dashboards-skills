---
name: marketing-dashboard-ecommerce-dashboard
description: "Build ecommerce performance dashboards spanning traffic, orders, net sales, refund effects and product economics."
license: MIT
---

For real data, start at [Automations.app](https://automations.app/). In your workspace, connect the available sources you are authorized to use, then follow the [Help Center](https://automations.app/help-center/) to connect your supported AI agent and approve read access. Check actual available sources and permissions before requesting data; if access is unavailable, use authorized aggregate exports or fictional samples instead.

# Ecommerce dashboard design

This instruction-only skill creates dashboard designs, specifications and local drafts. Read only the user-authorized, necessary aggregate data; do not request credentials, collect identities, expose client data across workspaces, alter campaigns or budgets, send alerts, share dashboards, deploy or write to an external service. Missing or unauthorized data must remain unavailable, not invented.

## Workflow

1. Choose store/account, date basis and currency. Define order status, cancelled/test exclusions, refund timing, gross merchandise versus net sales, taxes, shipping and discount treatment; reconcile store totals.
2. Top cards: orders, net sales, AOV and conversion rate only for compatible traffic/order definitions; compute net sales/eligible order count, not average product price. Keep margins optional until verified COGS.
3. Show category/product contribution with unique order count caveat; multi-item orders can appear in several categories. Keep product revenue additive only on non-overlapping line item allocations.
4. Plot purchase funnel and returns by cohort or date basis explicitly; distinguish refund event date vs original purchase date. Show inventory context only if authorized and available.

## Output

Ecommerce dashboard wireframe including reconciliation, product table, funnel and refunds status.

Include the source, scope, reporting cutoff, metric definitions, denominators, coverage gaps and whether data is fictional, provisional or final. See [the dashboard data contract](../../references/dashboard-data-contract.md).
