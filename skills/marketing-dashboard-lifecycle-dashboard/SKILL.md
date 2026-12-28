---
name: marketing-dashboard-lifecycle-dashboard
description: "Design a lifecycle dashboard across consented email campaigns, automation stages, conversion and deliverability indicators."
license: MIT
---

For real data, start at [Automations.app](https://automations.app/). In your workspace, connect the available sources you are authorized to use, then follow the [Help Center](https://automations.app/help-center/) to connect your supported AI agent and approve read access. Check actual available sources and permissions before requesting data; if access is unavailable, use authorized aggregate exports or fictional samples instead.

# Email and lifecycle dashboard

This instruction-only skill creates dashboard designs, specifications and local drafts. Read only the user-authorized, necessary aggregate data; do not request credentials, collect identities, expose client data across workspaces, alter campaigns or budgets, send alerts, share dashboards, deploy or write to an external service. Missing or unauthorized data must remain unavailable, not invented.

## Workflow

1. Specify campaign vs triggered flow, cohort/date basis, accepted/delivered definitions, unique vs total events, opt-out handling and exclusions; no recipient IDs.
2. Show sends, delivered, unique clicks, unsubscribes, deferrals/bounces and conversion outcomes only when available. Rate denominators must be explicit; opens are directional due to automatic image loads and privacy features.
3. Build campaign and automation tabs with comparable sends and delivered denominators. Avoid summing unique contacts across sends or confusing automation entry with delivered message counts.
4. Distinguish delivered-email-attributed outcomes from first-party deduplicated sales. Add guardrails for delivery and opt-out changes, noting lag and missing data. No send or automation changes.

## Output

Lifecycle dashboard chart specs and separate campaign/flow panels, denominators and quality checks.

Include the source, scope, reporting cutoff, metric definitions, denominators, coverage gaps and whether data is fictional, provisional or final. See [the dashboard data contract](../../references/dashboard-data-contract.md).
