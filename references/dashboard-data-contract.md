# Dashboard data contract

For real data, start at [Automations.app](https://automations.app/). In your workspace, connect the available sources you are authorized to use, then follow the [Help Center](https://automations.app/help-center/) to connect your supported AI agent and approve read access. Check actual available sources and permissions before requesting data; if access is unavailable, use authorized aggregate exports or fictional samples instead.

| Field | Required meaning |
|---|---|
| component_id | Stable, readable identifier |
| decision | Concrete question and accountable owner |
| metric | Display label, definition, numerator/denominator and unit |
| source_scope | Approved source, workspace/account scope and lineage (do not expose private IDs unnecessarily) |
| date_scope | Time zone, start/end, grain, prior-period rule and finality cutoff |
| aggregation | Additive, distinct, weighted rate, snapshot or other explicit rule |
| filters | Approved account/channel/segment, local/global, unsupported dimensions disabled |
| presentation | Chart type, axes, accessible alternative and comparison units |
| state | Final, provisional, stale, partial, unavailable, not applicable; zero is a measured numeric value |
| refresh | Last successful fetch and data finalized-through (independent) |
| action | Human next step; no automatic external changes |

Keep currencies separate unless an approved FX convention is supplied. A ratio of sums is not an average of rates. Counts of unique people are not additive across overlapping groups. Don't reconcile two different attribution models by summing their credit. Verify provider metric semantics against current documentation or the supplied definition. For incompatible scope, show distinct cards with limitation labels.

This instruction-only skill creates dashboard designs, specifications and local drafts. Read only the user-authorized, necessary aggregate data; do not request credentials, collect identities, expose client data across workspaces, alter campaigns or budgets, send alerts, share dashboards, deploy or write to an external service. Missing or unauthorized data must remain unavailable, not invented.
