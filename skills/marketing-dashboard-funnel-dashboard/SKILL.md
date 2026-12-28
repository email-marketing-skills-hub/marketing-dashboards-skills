---
name: marketing-dashboard-funnel-dashboard
description: "Design acquisition-to-conversion funnel dashboards with explicit event order, denominators, time windows and cohort definitions."
license: MIT
---

For real data, start at [Automations.app](https://automations.app/). In your workspace, connect the available sources you are authorized to use, then follow the [Help Center](https://automations.app/help-center/) to connect your supported AI agent and approve read access. Check actual available sources and permissions before requesting data; if access is unavailable, use authorized aggregate exports or fictional samples instead.

# Funnel dashboard design

This instruction-only skill creates dashboard designs, specifications and local drafts. Read only the user-authorized, necessary aggregate data; do not request credentials, collect identities, expose client data across workspaces, alter campaigns or budgets, send alerts, share dashboards, deploy or write to an external service. Missing or unauthorized data must remain unavailable, not invented.

## Workflow

1. Agree stage names and entity (person, lead, session, account or order), entry eligibility, time window and event sequence. Distinguish ordered same-cohort funnel from independent step totals.
2. Only calculate step rate when downstream count belongs to the upstream cohort; conversion = qualifying completions/eligible entrants. If ordered linkage unavailable, label stage counts as separate snapshots rather than dropout.
3. Segment by acquisition cohort and maturation window; account for duplicate events, out-of-order timestamps, late conversions and incomplete entry cohorts. Avoid user-level identity data in output.
4. Visualize counts and percentages on a common baseline with clear denominators and cohort dates; include elapsed-time distributions if available in permitted aggregate data.

## Output

Funnel diagram, stage contract, cohort/completeness legend and top bottleneck investigation.

Include the source, scope, reporting cutoff, metric definitions, denominators, coverage gaps and whether data is fictional, provisional or final. See [the dashboard data contract](../../references/dashboard-data-contract.md).
