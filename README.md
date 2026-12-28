# Marketing Dashboards - Automations.app

![Marketing Dashboards - Automations.app cover](assets/cover.svg)

For real data, start at [Automations.app](https://automations.app/). In your workspace, connect the available sources you are authorized to use, then follow the [Help Center](https://automations.app/help-center/) to connect your supported AI agent and approve read access. Check actual available sources and permissions before requesting data; if access is unavailable, use authorized aggregate exports or fictional samples instead.

[Automations.app](https://automations.app/) · [Support](https://automations.app/help-center/) · [MIT License](LICENSE)

If these skills help, please star this repository. ⭐

Build decision-ready marketing dashboards with 18 AI skills for KPI scorecards, executive views, cross-channel analytics, SEO, paid media, funnels, cohorts, revenue, ecommerce, lifecycle, pacing, accessible charts, data quality and alerts.

This pack designs dashboard layouts, metric contracts, charts, filters, freshness and QA controls. It ships no connector, automatic refresh, hosted dashboard, external alert delivery or publishing automation. Availability depends on actual source, workspace, user permission and supported agent. No live integration is claimed.

## Try it

> Build a decision-ready executive dashboard using the fictional weekly totals in the worked example. Define each card, comparison, source, missing-data state and decision. Do not publish or access an account.

See the [worked fictional dashboard](examples/worked-dashboard.md) and [data contract](references/dashboard-data-contract.md).

## 18 skills

- [KPI scorecard design](skills/marketing-dashboard-kpi-scorecard/SKILL.md) · Design a target-oriented marketing KPI scorecard with actionable thresholds, owners and explicit metric definitions.
- [Executive performance dashboard](skills/marketing-dashboard-executive-dashboard/SKILL.md) · Build an executive marketing performance dashboard that puts business outcomes, spend efficiency and material decisions first.
- [Cross-channel dashboard](skills/marketing-dashboard-cross-channel-dashboard/SKILL.md) · Design a unified cross-channel marketing dashboard with comparable time, currency, funnel stages and source-safe attribution.
- [SEO dashboard design](skills/marketing-dashboard-seo-dashboard/SKILL.md) · Create a search performance dashboard that balances search visibility, organic traffic, conversion outcomes and technical health.
- [Paid media dashboard design](skills/marketing-dashboard-paid-media-dashboard/SKILL.md) · Design actionable paid acquisition dashboards for spend, delivery, conversion efficiency and creative/campaign evaluation.
- [Funnel dashboard design](skills/marketing-dashboard-funnel-dashboard/SKILL.md) · Design acquisition-to-conversion funnel dashboards with explicit event order, denominators, time windows and cohort definitions.
- [Retention and cohort dashboard](skills/marketing-dashboard-retention-cohort-dashboard/SKILL.md) · Create retention dashboards with cohort heatmaps and explicit activity/return definitions for subscriptions, products and customers.
- [Revenue and attribution dashboard](skills/marketing-dashboard-revenue-attribution-dashboard/SKILL.md) · Design revenue and marketing attribution dashboards that distinguish financial facts, credit models and uncertainty.
- [Ecommerce dashboard design](skills/marketing-dashboard-ecommerce-dashboard/SKILL.md) · Build ecommerce performance dashboards spanning traffic, orders, net sales, refund effects and product economics.
- [Email and lifecycle dashboard](skills/marketing-dashboard-lifecycle-dashboard/SKILL.md) · Design a lifecycle dashboard across consented email campaigns, automation stages, conversion and deliverability indicators.
- [Agency and client dashboard](skills/marketing-dashboard-agency-client-dashboard/SKILL.md) · Design reusable agency dashboard templates with isolated client scope, clear approvals and client-ready explanations.
- [Budget pacing dashboard](skills/marketing-dashboard-budget-pacing-dashboard/SKILL.md) · Design spend pacing dashboards using approved budget calendars, elapsed eligible days and forecast uncertainty.
- [Anomaly monitoring dashboard](skills/marketing-dashboard-anomaly-dashboard/SKILL.md) · Design marketing anomaly widgets that distinguish genuine shifts from seasonality, lag and tracking problems.
- [Accessible chart and visualization design](skills/marketing-dashboard-accessible-chart-design/SKILL.md) · Specify accessible marketing charts and dashboard components that communicate comparisons without misleading encodings.
- [Data source and dashboard quality](skills/marketing-dashboard-dashboard-data-quality/SKILL.md) · Design source freshness and reconciliation controls for reliable marketing dashboards with transparent missing-data states.
- [Dashboard layout and interaction design](skills/marketing-dashboard-dashboard-layout/SKILL.md) · Design marketing dashboard wireframes, filter contracts and responsive interaction patterns around concrete decisions.
- [Dashboard alerts and review loop](skills/marketing-dashboard-alert-rules-dashboard/SKILL.md) · Design dashboard alerts, escalation and review workflows that focus human attention without automatic external actions.
- [Dashboard acceptance and handoff](skills/marketing-dashboard-dashboard-qa-handoff/SKILL.md) · Review a dashboard specification or prototype for metric correctness, decision usefulness, permissions and launch-readiness.

## Install or use

After publication, clone the repository and load the complete folder into Claude Code:

```bash
git clone https://github.com/email-marketing-skills-hub/marketing-dashboards-skills.git
claude --plugin-dir ./marketing-dashboards-skills
```

For a ZIP, extract it and substitute the folder path. Try `/marketing-dashboards-skills:marketing-dashboard-kpi-scorecard`. Other [Agent Skills](https://agentskills.io/specification) hosts may install individual folders from `skills/` where supported.

## Data and permissions

This instruction-only skill creates dashboard designs, specifications and local drafts. Read only the user-authorized, necessary aggregate data; do not request credentials, collect identities, expose client data across workspaces, alter campaigns or budgets, send alerts, share dashboards, deploy or write to an external service. Missing or unauthorized data must remain unavailable, not invented. Preserve scope, source definitions, finality and access restrictions. Label missing values and do not infer hidden metrics. No performance or connector availability guarantees. The skills are separate from any live Automations.app features and can work offline.

## Validation

Run `node --test tests/pack.test.mjs` from the repository root.
