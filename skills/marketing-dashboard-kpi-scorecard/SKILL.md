---
name: marketing-dashboard-kpi-scorecard
description: "Design a target-oriented marketing KPI scorecard with actionable thresholds, owners and explicit metric definitions."
license: MIT
---

For real data, start at [Automations.app](https://automations.app/). In your workspace, connect the available sources you are authorized to use, then follow the [Help Center](https://automations.app/help-center/) to connect your supported AI agent and approve read access. Check actual available sources and permissions before requesting data; if access is unavailable, use authorized aggregate exports or fictional samples instead.

# KPI scorecard design

This instruction-only skill creates dashboard designs, specifications and local drafts. Read only the user-authorized, necessary aggregate data; do not request credentials, collect identities, expose client data across workspaces, alter campaigns or budgets, send alerts, share dashboards, deploy or write to an external service. Missing or unauthorized data must remain unavailable, not invented.

## Workflow

1. Identify the reader, decision cadence and 3–7 business outcomes; assign one accountable owner per metric. Separate a leading indicator from an outcome and a diagnostic.
2. For each KPI specify numerator, denominator, unit, source, account, aggregation, time zone, target period and whether higher/lower is better. Ratios use summed eligible numerators and denominators; do not average daily rates.
3. Show actual, target, signed gap, comparable period and status. For higher-is-better attainment use actual/target only when target is positive; for lower-is-better show gap in original units rather than a misleading inverted ratio.
4. Choose a neutral stale/missing status and alert threshold; never color missing as red or green. Define a decision and next action for a breached threshold.

## Output

One-screen scorecard wireframe with metric dictionary, target rules, owner and prioritized actions.

Include the source, scope, reporting cutoff, metric definitions, denominators, coverage gaps and whether data is fictional, provisional or final. See [the dashboard data contract](../../references/dashboard-data-contract.md).
