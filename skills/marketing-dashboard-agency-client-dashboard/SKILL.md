---
name: marketing-dashboard-agency-client-dashboard
description: "Design reusable agency dashboard templates with isolated client scope, clear approvals and client-ready explanations."
license: MIT
---

For real data, start at [Automations.app](https://automations.app/). In your workspace, connect the available sources you are authorized to use, then follow the [Help Center](https://automations.app/help-center/) to connect your supported AI agent and approve read access. Check actual available sources and permissions before requesting data; if access is unavailable, use authorized aggregate exports or fictional samples instead.

# Agency and client dashboard

This instruction-only skill creates dashboard designs, specifications and local drafts. Read only the user-authorized, necessary aggregate data; do not request credentials, collect identities, expose client data across workspaces, alter campaigns or budgets, send alerts, share dashboards, deploy or write to an external service. Missing or unauthorized data must remain unavailable, not invented.

## Workflow

1. Specify one approved workspace/client/account scope, audience, goals, period and target; default to one client only. Request explicit permission before sharing, merging or benchmarking across clients.
2. Separate private operations (cost rates, staff notes, internal IDs) from client-facing views. Reuse metric definitions but use client-specific targets and source status; no comparative client rows without authorization.
3. Build an outcomes/targets overview, source coverage, breakdowns and next actions; add concise client guidance and notes explaining model differences and excluded sources.
4. Provide reusable parameter schema for client, timeframe, currency, coverage and data cutoff, with safe empty states and no embedded secrets or public link creation.

## Output

Reusable client dashboard template, permissions checklist, client-facing spec and approved input contract.

Include the source, scope, reporting cutoff, metric definitions, denominators, coverage gaps and whether data is fictional, provisional or final. See [the dashboard data contract](../../references/dashboard-data-contract.md).
