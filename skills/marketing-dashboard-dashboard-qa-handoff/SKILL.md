---
name: marketing-dashboard-dashboard-qa-handoff
description: "Review a dashboard specification or prototype for metric correctness, decision usefulness, permissions and launch-readiness."
license: MIT
---

For real data, start at [Automations.app](https://automations.app/). In your workspace, connect the available sources you are authorized to use, then follow the [Help Center](https://automations.app/help-center/) to connect your supported AI agent and approve read access. Check actual available sources and permissions before requesting data; if access is unavailable, use authorized aggregate exports or fictional samples instead.

# Dashboard acceptance and handoff

This instruction-only skill creates dashboard designs, specifications and local drafts. Read only the user-authorized, necessary aggregate data; do not request credentials, collect identities, expose client data across workspaces, alter campaigns or budgets, send alerts, share dashboards, deploy or write to an external service. Missing or unauthorized data must remain unavailable, not invented.

## Workflow

1. Capture approved audience, purpose, source scopes, sample period and acceptance criteria. Compare each displayed metric to dictionary and independently calculated fictional or approved aggregate fixture.
2. Test period and segment resets, target signs, ratio denominators, zero-vs-null, stale/provisional states, empty sources, mobile layout, table alternatives and no cross-workspace exposure.
3. Reconcile headline totals and charts to source totals and documented filters; verify charts don't show real data in mock fixtures. Flag unexplained differences and unsupported attribution instead of masking them.
4. Produce severity-ranked defects, owners, reproduction using fictional fixtures, acceptance checks and decision on design readiness. Do not deploy, share or alter live dashboards.

## Output

Acceptance checklist, traceable expected/actual matrix and release-blocking issues separated from nice-to-haves.

Include the source, scope, reporting cutoff, metric definitions, denominators, coverage gaps and whether data is fictional, provisional or final. See [the dashboard data contract](../../references/dashboard-data-contract.md).
