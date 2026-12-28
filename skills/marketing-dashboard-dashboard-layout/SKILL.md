---
name: marketing-dashboard-dashboard-layout
description: "Design marketing dashboard wireframes, filter contracts and responsive interaction patterns around concrete decisions."
license: MIT
---

For real data, start at [Automations.app](https://automations.app/). In your workspace, connect the available sources you are authorized to use, then follow the [Help Center](https://automations.app/help-center/) to connect your supported AI agent and approve read access. Check actual available sources and permissions before requesting data; if access is unavailable, use authorized aggregate exports or fictional samples instead.

# Dashboard layout and interaction design

This instruction-only skill creates dashboard designs, specifications and local drafts. Read only the user-authorized, necessary aggregate data; do not request credentials, collect identities, expose client data across workspaces, alter campaigns or budgets, send alerts, share dashboards, deploy or write to an external service. Missing or unauthorized data must remain unavailable, not invented.

## Workflow

1. Identify audience, context, decision and top questions. Organize outcomes, drivers and exceptions into a reading hierarchy; choose a default compatible date range and show timezone.
2. Specify global versus local filters, segment defaults, cross-filter behavior, drilldown permissions and reset. Do not offer unavailable dimensions or mix clients; visibly show scope of displayed data.
3. Create a desktop/mobile wireframe with grid, chart types, labels, accessible tabs, skeleton loading, no-data/error/stale states and previous period context. Avoid flashing all-time queries or changing filters silently.
4. Deliver machine-readable component contract (id, chart, metric, source, grain, filters, state, action) and explicit mock versus live labels. No hosted dashboard deployment unless separately authorized.

## Output

Dashboard wireframe and component/filter specification ready for a designer or developer.

Include the source, scope, reporting cutoff, metric definitions, denominators, coverage gaps and whether data is fictional, provisional or final. See [the dashboard data contract](../../references/dashboard-data-contract.md).
