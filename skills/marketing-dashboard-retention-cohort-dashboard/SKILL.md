---
name: marketing-dashboard-retention-cohort-dashboard
description: "Create retention dashboards with cohort heatmaps and explicit activity/return definitions for subscriptions, products and customers."
license: MIT
---

For real data, start at [Automations.app](https://automations.app/). In your workspace, connect the available sources you are authorized to use, then follow the [Help Center](https://automations.app/help-center/) to connect your supported AI agent and approve read access. Check actual available sources and permissions before requesting data; if access is unavailable, use authorized aggregate exports or fictional samples instead.

# Retention and cohort dashboard

This instruction-only skill creates dashboard designs, specifications and local drafts. Read only the user-authorized, necessary aggregate data; do not request credentials, collect identities, expose client data across workspaces, alter campaigns or budgets, send alerts, share dashboards, deploy or write to an external service. Missing or unauthorized data must remain unavailable, not invented.

## Workflow

1. Define cohort start event, recurrence event, elapsed bucket (week/month), entity and time zone. Separate repeat purchases, active-user retention and subscriber retention; each has its own population.
2. Each cohort cell = eligible returning cohort members / initial eligible members; only compare cohorts at equal age, keep not-yet-matured cells blank and mark missing separately. Never substitute revenue retention for customer retention.
3. Use heatmap with count and percentage tooltip; add cohort size and weighted overall curve only on cohorts with same completed ages. Show renewal, churn, and reactivation separately.
4. Explain potential cohort-mix shifts and incomplete evidence. For net/gross revenue retention use verified start recurring revenue, expansion, contraction and churn excluding new customers; do not impose it on one-time sales.

## Output

Cohort dashboard design with heatmap spec, denominators, completeness and companion retention trend.

Include the source, scope, reporting cutoff, metric definitions, denominators, coverage gaps and whether data is fictional, provisional or final. See [the dashboard data contract](../../references/dashboard-data-contract.md).
