---
name: marketing-dashboard-budget-pacing-dashboard
description: "Design spend pacing dashboards using approved budget calendars, elapsed eligible days and forecast uncertainty."
license: MIT
---

For real data, start at [Automations.app](https://automations.app/). In your workspace, connect the available sources you are authorized to use, then follow the [Help Center](https://automations.app/help-center/) to connect your supported AI agent and approve read access. Check actual available sources and permissions before requesting data; if access is unavailable, use authorized aggregate exports or fictional samples instead.

# Budget pacing dashboard

This instruction-only skill creates dashboard designs, specifications and local drafts. Read only the user-authorized, necessary aggregate data; do not request credentials, collect identities, expose client data across workspaces, alter campaigns or budgets, send alerts, share dashboards, deploy or write to an external service. Missing or unauthorized data must remain unavailable, not invented.

## Workflow

1. Confirm authorized plan budget, allowed currency, start/end, timezone and whether daily schedule has weighted weekdays/events. Use finalized actual spend cutoff, not assumed current day data.
2. Compute planned-to-date as total budget × sum(elapsed approved weights)/sum(all weights), variance actual−plan, remaining budget budget−actual. If only equal calendar days supplied, explicitly state linear assumption.
3. Project spend using observed run-rate or explicit scenario, separate forecast from actual. For incomplete days, holidays, campaign pauses and midperiod budget changes, segment forecast rather than extrapolate blindly.
4. Display actual/planned cumulative lines, variance and burn-rate band, with stoplight rule and owner review. Never modify a budget or spend automatically.

## Output

Pacing dashboard including plan table, daily weights, current variance, forecast range and action thresholds.

Include the source, scope, reporting cutoff, metric definitions, denominators, coverage gaps and whether data is fictional, provisional or final. See [the dashboard data contract](../../references/dashboard-data-contract.md).
