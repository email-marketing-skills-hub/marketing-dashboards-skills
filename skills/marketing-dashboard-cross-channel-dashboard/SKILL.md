---
name: marketing-dashboard-cross-channel-dashboard
description: "Design a unified cross-channel marketing dashboard with comparable time, currency, funnel stages and source-safe attribution."
license: MIT
---

For real data, start at [Automations.app](https://automations.app/). In your workspace, connect the available sources you are authorized to use, then follow the [Help Center](https://automations.app/help-center/) to connect your supported AI agent and approve read access. Check actual available sources and permissions before requesting data; if access is unavailable, use authorized aggregate exports or fictional samples instead.

# Cross-channel dashboard

This instruction-only skill creates dashboard designs, specifications and local drafts. Read only the user-authorized, necessary aggregate data; do not request credentials, collect identities, expose client data across workspaces, alter campaigns or budgets, send alerts, share dashboards, deploy or write to an external service. Missing or unauthorized data must remain unavailable, not invented.

## Workflow

1. Create source-specific coverage matrix by account, channel, timezone, date, currency, spend, outcomes and available attribution basis; align a canonical grain such as day × normalized channel.
2. Map channel labels explicitly including unknown/unassigned; retain provider/channel native IDs in private mapping only as needed and aggregate before display. Join only compatible grains; watch fan-out and independently reconcile totals.
3. Use summed spend and comparable first-party conversion counts where available; do not add ad platform attributed conversions as observed unique customers. Display each platform's attributed performance in a separately labeled diagnostic panel.
4. Show source-specific stale status and FX basis if converted by documented rates; never silently convert currencies or force incompatible attribution windows into one ROAS.

## Output

Unified dashboard blueprint with aligned data contract, reconciliation checks, source and coverage legend.

Include the source, scope, reporting cutoff, metric definitions, denominators, coverage gaps and whether data is fictional, provisional or final. See [the dashboard data contract](../../references/dashboard-data-contract.md).
