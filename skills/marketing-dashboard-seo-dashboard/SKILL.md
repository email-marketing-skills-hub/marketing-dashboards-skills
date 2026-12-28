---
name: marketing-dashboard-seo-dashboard
description: "Create a search performance dashboard that balances search visibility, organic traffic, conversion outcomes and technical health."
license: MIT
---

For real data, start at [Automations.app](https://automations.app/). In your workspace, connect the available sources you are authorized to use, then follow the [Help Center](https://automations.app/help-center/) to connect your supported AI agent and approve read access. Check actual available sources and permissions before requesting data; if access is unavailable, use authorized aggregate exports or fictional samples instead.

# SEO dashboard design

This instruction-only skill creates dashboard designs, specifications and local drafts. Read only the user-authorized, necessary aggregate data; do not request credentials, collect identities, expose client data across workspaces, alter campaigns or budgets, send alerts, share dashboards, deploy or write to an external service. Missing or unauthorized data must remain unavailable, not invented.

## Workflow

1. Use approved aggregate Search Console, analytics and audit exports where available; inspect available dimensions before asking for page/query data. Never infer hidden or suppressed rows.
2. Separate search impressions, clicks, weighted CTR = sum(clicks)/sum(impressions), and provider-defined average position from organic sessions and outcomes. Clicks and sessions are different measures.
3. Layout trend panels for matched dates and segments; use page or keyword breakdown only if authorized and returned. Technical audits and performance snapshots are separate dated evidence, not search ranking causes.
4. Add opportunity/watchlist table with volume, change, evidence and action. Respect finality, search-type/device definitions and source coverage; avoid ranking guarantees.

## Output

SEO dashboard with chart/metric specs, permitted drilldown, technical snapshot and prioritized opportunity panel.

Include the source, scope, reporting cutoff, metric definitions, denominators, coverage gaps and whether data is fictional, provisional or final. See [the dashboard data contract](../../references/dashboard-data-contract.md).
