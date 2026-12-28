---
name: marketing-dashboard-alert-rules-dashboard
description: "Design dashboard alerts, escalation and review workflows that focus human attention without automatic external actions."
license: MIT
---

For real data, start at [Automations.app](https://automations.app/). In your workspace, connect the available sources you are authorized to use, then follow the [Help Center](https://automations.app/help-center/) to connect your supported AI agent and approve read access. Check actual available sources and permissions before requesting data; if access is unavailable, use authorized aggregate exports or fictional samples instead.

# Dashboard alerts and review loop

This instruction-only skill creates dashboard designs, specifications and local drafts. Read only the user-authorized, necessary aggregate data; do not request credentials, collect identities, expose client data across workspaces, alter campaigns or budgets, send alerts, share dashboards, deploy or write to an external service. Missing or unauthorized data must remain unavailable, not invented.

## Workflow

1. Select a named owner and actionable metric; define threshold, direction, finalized window, volume gate and scope, including timezone and source condition.
2. Specify trigger as rule over verified values, with hysteresis or repeated breach when appropriate, dedupe key and cooldown, resolution condition and missing-data suppression.
3. Separate informational from actionable severity; present observed-versus-threshold and why it matters. Keep source failure alerts distinct from performance alerts; never treat no data as zero.
4. Draft alert card, acknowledgement/resolution state and handoff runbook. Do not schedule, send notifications, modify accounts or set up automation without separate explicit authorization.

## Output

Alert dashboard design with rule table, sample fired/resolved states, cooldown, owner and human response plan.

Include the source, scope, reporting cutoff, metric definitions, denominators, coverage gaps and whether data is fictional, provisional or final. See [the dashboard data contract](../../references/dashboard-data-contract.md).
