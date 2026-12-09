# Dashboard Design Guidelines

**Language:** **English (US)** | [Português (Brasil)](dashboard-design-guidelines.pt-BR.md)

## 1. Purpose and scope

This guide establishes design recommendations for the operational, technical, executive, and customer-facing dashboards
in the Grafana Dashboard Engineering Lab. It extends the six design principles introduced in
[LAB 01](../labs/01-grafana-dashboard-design-fundamentals/README.md) and prepares for the exercises in the
[project roadmap](../roadmap.md).

These are design and review guidelines, not evidence that every laboratory implements them. Apply them progressively
according to the scope of each laboratory.

## 2. Audience and decision

Use the [dashboard requirements template](../templates/dashboard-requirements-template.md) to record the intended scope,
indicator definitions, functional and non-functional requirements, and acceptance criteria before implementation where
applicable.

Define the intended audience, the question the dashboard must answer, the decision or action it supports, and the
relevant time horizon before selecting metrics or building panels.

| Audience | Primary question | Typical information |
|---|---|---|
| Operations | What is failing or requires attention now? | Current health, errors, utilization, affected resources |
| Technical management | Where are the bottlenecks and capacity risks? | Trends, dependencies, resource saturation, comparisons |
| Executives | What is the impact, risk, or progress against objectives? | Key indicators, trends, exceptions, business impact |
| Customers | Is the agreed service level being delivered? | Availability, performance, relevant incidents, reporting period |

Every panel should answer a specific question. Remove panels that do not contribute to the intended decision. Do not
equate a technical metric with business impact without a documented relationship.

## 3. Information hierarchy and layout

Organize information from overview to detail:

1. Context: dashboard purpose, selected environment or service, and time range.
2. Health: the most important status indicators and exceptions.
3. Trends: changes in performance, utilization, or service behavior.
4. Details: breakdowns by resource, route, or other relevant dimension.

Group related panels in rows, align their edges, and use consistent sizes for comparable indicators. Keep critical
information near the top. Avoid excessive density, decorative panels, and redundant charts. Check readability at the
expected screen size.

## 4. Visualization selection

Select a visualization according to the question and the shape of the data, not its appearance.

| Question | Grafana visualization | Design consideration |
|---|---|---|
| What is the current value or status? | Stat | Show the unit and time context. |
| How close is the value to a meaningful limit? | Gauge | Define the range and justified thresholds. |
| How do several values compare? | Bar gauge | Use comparable units and scales. |
| How has the value changed over time? | Time series | Use a meaningful time range and interval. |
| What are the detailed values? | Table | Select relevant columns, sorting, and units. |
| How is a whole divided among categories? | Pie chart | Use nonnegative parts of the same whole and few categories. |

Avoid pie charts for independent values, overlapping categories, or time trends. Do not use a gauge when no meaningful
range or limit exists. Use the actual Grafana panel names in laboratory instructions when they help the reader locate
interface controls.

## 5. Metric semantics, units, and time

Verify the meaning and source of every metric before designing the panel. Document the aggregation, dimensions, time
window, and unit wherever they affect interpretation.

- Use informative titles such as CPU Usage, HTTP Request Rate, or API Response Time.
- Distinguish counters from gauges. For Prometheus counters, use an appropriate rate or increase over a documented
  interval instead of treating the raw cumulative value as an instantaneous rate.
- Distinguish a percentage on a 0–100 scale from a ratio on a 0–1 scale. Avoid multiplying by 100 both in the query and
  in the visualization.
- Distinguish bytes from bits, SI from IEC storage units, and seconds from milliseconds. Configure the display unit to
  match the query output.
- Use consistent time ranges and aggregation windows for comparisons. State the time zone when it affects
  interpretation.
- Preserve the distinction between zero, missing data, stale data, and query errors. Do not replace missing measurements
  with zero unless the metric semantics justify it.

For percentile latency, identify the percentile and observation window; do not average percentiles from unrelated groups
as if they were additive.

See the [LAB 02 PromQL reference](../labs/02-linux-infrastructure-dashboard/queries/promql.md) for Linux infrastructure
query examples.

## 6. Thresholds, colors, and accessibility

Thresholds should represent a documented operational limit, capacity boundary, service objective, or clearly labeled
laboratory example. Specify the direction of risk and the basis for each threshold. Higher values are not always worse:
high CPU utilization and low available storage are different cases.

Use a consistent visual meaning for normal, warning, and critical conditions. Do not depend on red and green alone:
include labels, values, or other distinguishable cues. Maintain readable contrast and avoid unnecessary colors. Use the
same scale and color semantics when comparing equivalent panels.

A threshold color is not an alert rule. An illustrative threshold is not a production SLO or SLA. Validate boundary
behavior before presenting a threshold as an acceptance criterion.

## 7. Variables, navigation, and data access

Use variables for meaningful selection of environment, host, region, or service. Provide clear names and sensible
defaults. Verify single-value, multi-value, and All selections when supported, and test empty selections.

Use dashboard links, data links, or runbook references to support investigation where relevant. Preserve the intended
time range and context across navigation. Verify that links point to existing destinations.

Apply access controls at the appropriate data source or service boundary; a dashboard variable is not an authorization
control. Never embed credentials, tokens, or sensitive customer data in exported dashboards or public evidence.

## 8. Query cost and dashboard performance

Choose refresh rates appropriate to the collection interval and the audience's needs. Avoid unnecessarily broad time
ranges, high-cardinality groupings, unbounded queries, and repeated panels that generate excessive query load.

Start with a bounded scope and inspect the impact of each additional panel, variable, transformation, or data source.
Measure query and dashboard load times under a representative workload before claiming performance improvements. No
universal latency target or panel-count limit is imposed by this guide.

## 9. Review, evidence, and version control

Before marking a dashboard as validated, verify the applicable checks in the running laboratory:

- The panels answer the intended questions and use the correct data sources.
- Queries, units, aggregation windows, and thresholds match the documented meaning.
- Normal, boundary, and no-data cases are distinguishable.
- Variables, navigation, and permissions behave as intended.
- Layout, labels, colors, and legends remain readable for the target audience.
- The exported dashboard JSON can be reviewed and reproduced with the documented configuration.

Store reviewed dashboard definitions in the laboratory's `dashboards/` directory, query examples in `queries/` where
applicable, and relevant screenshots in `images/`. Keep secrets and sensitive information out of Git. Record the
conditions under which validation was performed and identify checks that remain pending.

A JSON file or a planned design alone does not establish operational validation.

## 10. Related documentation

- [Executive dashboard principles](executive-dashboard-principles.md)
- [Visualization selection guide](visualization-selection-guide.md)
- [Naming conventions](naming-conventions.md)
- [Dashboard review checklist](dashboard-review-checklist.md)
- [Repository architecture](repository-architecture.md)
- [LAB 01 — Grafana Dashboard Design Fundamentals](../labs/01-grafana-dashboard-design-fundamentals/README.md)
- [LAB 02 — Linux Infrastructure Dashboard](../labs/02-linux-infrastructure-dashboard/README.md)
- [Project roadmap](../roadmap.md)
