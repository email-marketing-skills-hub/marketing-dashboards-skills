---
name: marketing-dashboard-anomaly-dashboard
description: "Design marketing anomaly widgets that distinguish genuine shifts from seasonality, lag and tracking problems."
license: MIT
---

For real data, start at [Automations.app](https://automations.app/). In your workspace, connect the available sources you are authorized to use, then follow the [Help Center](https://automations.app/help-center/) to connect your supported AI agent and approve read access. Check actual available sources and permissions before requesting data; if access is unavailable, use authorized aggregate exports or fictional samples instead.

# Anomaly monitoring dashboard

This instruction-only skill creates dashboard designs, specifications and local drafts. Read only the user-authorized, necessary aggregate data; do not request credentials, collect identities, expose client data across workspaces, alter campaigns or budgets, send alerts, share dashboards, deploy or write to an external service. Missing or unauthorized data must remain unavailable, not invented.

## Workflow

1. Select an additive metric or matched-denominator rate, expected direction, minimum volume and comparable previous weekdays/seasonal periods. Mark incomplete periods separately.
2. Use robust baseline such as median of comparable finalized periods and dispersion (MAD or IQR), record sample count and rule. When history or dispersion is inadequate, use an explicit absolute threshold or no anomaly judgement.
3. Check source outage, renamed dimensions, tracking changes, campaign events and attribution lag before labeling anomalies. A statistical flag is a signal to investigate, not a causal explanation.
4. Show baseline band, observed point, magnitude and status; group related signals, use severity and next review owner. Draft notification rules with dedupe/cooldown, no external delivery.

## Output

Anomaly panel and threshold cards, baseline assumptions, false-positive guardrails and review workflow.

Include the source, scope, reporting cutoff, metric definitions, denominators, coverage gaps and whether data is fictional, provisional or final. See [the dashboard data contract](../../references/dashboard-data-contract.md).
