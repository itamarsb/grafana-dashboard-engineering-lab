# Executive Dashboard Principles

**Language:** **English (US)** | [Português (Brasil)](executive-dashboard-principles.pt-BR.md)

## 1. Purpose and scope

Executive dashboards translate trustworthy operational and business data into information that supports decisions about
service quality, risk, capacity, investment, and priorities. They should make the implications of technical measurements
understandable without removing the ability to investigate the underlying evidence.

This guide complements the [dashboard design guidelines](dashboard-design-guidelines.md) and supports the exercises
planned in the [roadmap](../roadmap.md), especially LAB 03, LAB 18, and LABs 19–22. Its recommendations and examples
describe intended design practices, not implemented or validated capabilities.

## 2. Audience and decisions

Design the dashboard around the decisions of its audience, not the number of available metrics.

| Audience | Primary decision | Useful context |
|---|---|---|
| Operational manager | Which issue requires intervention or escalation? | Affected service, current exceptions, owner, operational impact |
| Technical manager | Where should capacity, reliability, or engineering effort be improved? | Trends, bottlenecks, dependencies, resource headroom |
| CIO or technology director | Where should investment and risk mitigation be prioritized? | Critical services, reliability objectives, costs, capacity risks |
| Executive board | Which strategic risks or trade-offs require a decision? | Business impact, material exceptions, trends, recommendations |
| Customer | Is the agreed service level being delivered? | Contractual scope, reporting period, service performance, significant incidents |

Use different levels of detail for different audiences. Reuse verified definitions and data sources where possible
rather than creating competing versions of the same indicator. Customer-facing views must respect contractual scope,
confidentiality, and authorization.

## 3. Information hierarchy and executive narrative

An executive view should answer four questions in sequence:

1. What is the current situation?
2. How does it compare with the target, previous period, or approved baseline?
3. What material risk, exception, or impact requires attention?
4. What action or decision is recommended, and who is responsible?

Place the reporting context and the most important KPIs near the top, followed by trends, exceptions, and action items.
Provide links to more detailed technical dashboards and supporting reports where appropriate.

LAB 21 proposes five to eight indicators as a deliberate simplification exercise. Treat this as a design choice for that
laboratory, not a universal limit. Remove indicators that do not support a decision; do not hide critical exceptions to
meet a panel-count target.

Use plain language, consistent units, meaningful comparisons, and explicit reporting periods. Select panels according to
the [visualization selection guide](visualization-selection-guide.md).

## 4. KPI selection and definition

A key performance indicator (KPI) is a measure selected because it informs progress toward a defined objective. Not
every available metric is a KPI.

Document each KPI before presenting it to decision-makers:

| Definition field | Required context |
|---|---|
| Name and purpose | What is measured and which decision it supports |
| Scope | Service, population, environment, and applicable exclusions |
| Calculation | Formula, numerator, denominator, aggregation, and unit as applicable |
| Source and freshness | Authoritative data source, collection frequency, last valid update |
| Reporting period | Time window, time zone, and comparison baseline |
| Target and direction | Approved objective, warning criteria, and whether higher or lower values are preferable |
| Accountability | Responsible owner, escalation path, and expected response |
| Limitations | Missing data, assumptions, coverage gaps, and uncertainty |

Use the same KPI definition in technical, executive, and customer views unless a documented difference in scope or
calculation requires a distinct indicator. Do not silently redefine a KPI between reporting periods.

## 5. Reliability and service-level indicators

Keep the following concepts distinct:

- SLI (Service Level Indicator): a quantitative measurement of a specified aspect of service behavior.
- SLO (Service Level Objective): a target for an SLI over a defined measurement window.
- SLA (Service Level Agreement): an agreement specifying service commitments and applicable terms or consequences.

An infrastructure signal such as a successful Prometheus scrape indicates monitoring-target reachability, not
necessarily end-user service availability.

For a request-based availability SLI, an illustrative definition is:

```text
Availability (%) = 100 × good eligible requests / eligible requests
Allowed bad requests = eligible requests × (1 − SLO fraction)
Error budget consumed (%) = 100 × bad eligible requests / allowed bad requests
```

This model assumes each eligible request is classified as good or bad, the same population and window are used
throughout, and the target is expressed as a fraction between zero and one. If a denominator is zero or required
coverage is missing, report the result as undefined or unavailable rather than zero or success. Time-based availability
uses a different denominator and must not be mixed with request-based availability without an explicit definition.

Show the observed SLI, target, remaining budget when applicable, measurement window, and material exceptions.
Distinguish an illustrative laboratory target from an approved internal SLO or contractual SLA. Contractual reports must
follow the actual agreement, including measurement rules and exclusions.

## 6. Capacity, cost, risk, and business impact

| Dimension | Useful executive indicator | Interpretation boundary |
|---|---|---|
| Reliability | Availability against objective, incident trend, error-budget consumption | Use the defined service population and measurement window. |
| Capacity | Available headroom, utilization trend, projected exhaustion | Distinguish observed utilization from forecasts; disclose assumptions and uncertainty. |
| Cost | Actual cost, variance against budget, cost per defined unit | Use comparable currency, period, allocation scope, and accounting basis. |
| Energy | Energy consumption, demand, estimated electricity cost | Distinguish kWh from kW; estimated costs require documented tariffs and assumptions. |
| Risk | Material exceptions, exposed critical services, mitigation status | Use documented likelihood and impact criteria; avoid unsupported precision. |
| Business impact | Affected customers, failed transactions, lost service time | Use corroborated business data; distinguish measured impact from estimates. |

Do not infer revenue loss from latency, CPU utilization, or error counts alone. Any financial impact model requires a
documented relationship, assumptions, and relevant source data. Likewise, an infrastructure capacity trend is not a
guarantee of a future exhaustion date.

A composite health index, as proposed in LAB 03, requires documented component definitions, normalization, weights,
missing-data behavior, and interpretation. Display critical exceptions separately so that an average cannot conceal a
serious failure. Do not assign undocumented weights or present an illustrative index as an established business
standard.

## 7. Comparison and aggregation

Compare environments or periods only when their measurement definitions, scope, units, and workloads are sufficiently
comparable. Explain material differences such as service mix, traffic, capacity, currency, and collection coverage.

- Distinguish percentage-point change from relative percentage change.
- Aggregate request-based availability from good and eligible request counts; do not take an unweighted mean of service
  percentages unless equal weighting is an explicit requirement.
- Do not average P95 or P99 latency values to derive a global percentile; calculate the percentile from a suitable
  combined distribution.
- Distinguish totals from rates, actual costs from estimates, and observed values from forecasts.
- Report missing or stale information explicitly and do not silently exclude affected services from an overall result.

For benchmark dashboards such as LAB 22, disclose the compared environments, test conditions, measurement period, and
limitations. A recommendation must follow from comparable evidence rather than an attractive chart.

## 8. Illustrative executive scorecard

The following synthetic example demonstrates presentation and interpretation. All figures and targets are fictional, and
none represents a measured laboratory result, contractual commitment, or recommendation for a real organization.

| KPI | Current | Illustrative target | Previous period | Interpretation |
|---|---:|---:|---:|---|
| Request availability | 99.92% | 99.90% | 99.95% | Above target; decreased by 0.03 percentage points |
| P95 request latency | 240 ms | 300 ms maximum | 210 ms | Within target; slower than previous period |
| Storage utilization | 78% | 75% maximum | 70% | Above illustrative limit; review capacity trend |
| Monthly operating cost | 9,400 CU | 10,000 CU budget | 9,100 CU | Below budget; increased by 300 CU |
| Significant incidents | 2 | No more than 1 | 1 | Above illustrative limit; review incident causes |

CU denotes a fictional currency unit. Assume comparable complete reporting periods and definitions for this example. The
scorecard does not establish statistical significance, future trends, or root causes.

A useful executive summary would highlight the storage capacity exception and incident count, acknowledge the
deterioration in latency and availability despite meeting their targets, and recommend a capacity and incident review
with assigned owners and follow-up dates. Avoid claiming a root cause or financial impact not demonstrated by the data.

## 9. Governance, review, and evidence

Assign an owner to each KPI and document its definition, source, update cadence, and approved target. Record changes to
formulas, targets, and scope in version control and communicate changes that affect historical comparisons.

Before presenting a dashboard as validated:

- Verify the intended audience, decision, and indicator definitions.
- Reconcile representative values with authoritative sources using matching periods and dimensions.
- Confirm that targets, comparisons, and interpretations are justified, including missing-data cases.
- Review readability, accessibility, access controls, and confidentiality for the intended audience.
- Record the reviewed Git revision, evidence, limitations, and outstanding actions.

Apply the relevant criteria of the [dashboard review checklist](dashboard-review-checklist.md), especially A-01 through
A-04, B-01 through B-08, C-01 through C-05, D-01 through D-05, and F-01 through F-04. Do not mark unexecuted checks as
`PASS`. A visually polished dashboard is not, by itself, proof of correct calculations or operational validation.

## 10. Related documentation

- [Executive summary template](../templates/executive-summary-template.md)
- [Repository architecture](repository-architecture.md)
- [Dashboard design guidelines](dashboard-design-guidelines.md)
- [Visualization selection guide](visualization-selection-guide.md)
- [Naming conventions](naming-conventions.md)
- [Dashboard review checklist](dashboard-review-checklist.md)
- [Project roadmap](../roadmap.md)
