# Visualization Selection Guide

**Language:** **English (US)** | [Português (Brasil)](visualization-selection-guide.pt-BR.md)

## 1. Purpose and scope

This guide complements the [dashboard design guidelines](dashboard-design-guidelines.md) and extends the panel selection
introduced in [LAB 01](../labs/01-grafana-dashboard-design-fundamentals/README.md). Its purpose is to select
visualizations according to the question, data shape, and intended audience. Grafana visualization names remain in
English to help locate them in the interface.

The recommendations cover existing and future exercises. Check the Grafana version, data-source capabilities, and
supported input formats before applying each visualization. Examples in this guide do not establish implementation or
validation in the laboratories.

## 2. Selection process

1. Define the question, intended audience, and action or decision supported by the panel.
2. Identify whether the data represents a current value, time series, categories, distribution, states, location, or
   relationships.
3. Confirm query semantics, unit, granularity, aggregation, and dimensions.
4. Select the simplest visualization that answers the question without hiding relevant information.
5. Configure titles, scales, legends, reductions, thresholds, and missing-data handling.
6. Verify the result against reference data and applicable criteria in the
   [review checklist](dashboard-review-checklist.md).

## 3. Selection matrix

| Visualization | Suitable data | Example use | When to avoid |
|---|---|---|---|
| Stat | One reduced value or status | Current availability, latest memory usage, request rate | When the time evolution or distribution is essential |
| Gauge | A numeric value within a meaningful range | CPU utilization or remaining capacity with justified limits | Unbounded counts or a value without a meaningful range |
| Bar gauge | Comparable numeric values relative to a range | Filesystem utilization by mount point | Incompatible units, unequal scales, or a time history |
| Time series | Timestamped measurements | CPU, network throughput, request latency, error rate over time | Unordered categories or data without meaningful timestamps |
| Bar chart | Discrete categories and comparable numeric values | Requests by endpoint or incidents by severity for a defined period | Dense continuous time histories or too many categories |
| Table | Rows with detailed fields | Host, filesystem, usage, and available bytes | A dense numeric table used as the only overview of a trend |
| Pie chart | Nonnegative, mutually exclusive parts of a whole | Share of requests by response class for a defined period | Independent percentages, overlapping categories, negative values, or precise close comparisons |
| Histogram | Distribution of numeric observations across value buckets | Distribution of individual request durations | Pre-averaged values presented as the distribution of individual requests |
| Heatmap | Distribution across value buckets over time | Changes in request latency distribution | A single scalar trend or a matrix with no meaningful bucket interpretation |
| State timeline | Discrete states with transition times or intervals | Host availability or service state transitions | Continuous numeric measurements or inferred state during unobserved gaps |
| Status history | Periodic discrete state observations | Recurring health-check results across hosts | Continuous values or exact transition durations not captured by sampling |
| Geomap | Geospatial data with valid locations | Site availability or regional network indicators | Data without reliable geographic meaning or coordinates |
| XY chart | Paired numeric coordinates | Relationship between load and latency for paired observations | A time trend better shown as Time series, or unrelated unpaired measurements |
| Logs | Timestamped log records with context | Application errors and related request identifiers | Aggregate health indicators without a need to inspect individual events |
| Traces | Trace and span data with relationships | Request path, span durations, dependency investigation | An aggregate latency metric without trace data |
| Node graph | Nodes and edges with meaningful relationships | Service dependencies from supported graph data | A topology inferred solely from unrelated metrics or trace counts |
| Text | Explanatory text or supported markup | Dashboard purpose, metric definitions, runbook references | Replacing measurable status with a manually maintained claim |

## 4. Important distinctions

### 4.1 Stat, Gauge, and Bar gauge

A Stat quickly answers a question about a reduced value. Document whether the reduction is the latest value, mean,
maximum, or another operation. A Gauge adds the relationship to a meaningful range. Bar gauge helps compare multiple
quantities with compatible scales and units. A reduced value does not replace a time series when peaks or changes
matter.

### 4.2 Time series, Bar chart, and Pie chart

Use Time series to preserve temporal order and Bar chart to compare discrete categories. Prefer bars to slices when
small differences or precise comparisons matter. For bars encoding magnitude by length, use a zero baseline unless an
exception is explicitly justified and clearly communicated. Do not stack overlapping series as if they were additive
parts.

### 4.3 Histogram, Heatmap, and percentiles

Histogram represents a distribution across value ranges; Heatmap can show distributions over time. Distinguish raw
observations from pre-bucketed data. In classic Prometheus histograms, series with the `_bucket` suffix are cumulative
by upper bound; preserve bucket boundaries and use the appropriate query and format configuration to avoid double
counting. Do not build a distribution of individual requests from interval averages.

A time series of P50, P95, and P99 is a complementary view, not a full distribution. Identify the percentile, unit, and
observation window. Do not average percentiles from separate groups to obtain an overall percentile.

### 4.4 State timeline and Status history

Choose State timeline when transitions and state intervals are the focus. Choose Status history when the sequence of
periodic discrete observations is the primary information. Define value mappings, the meaning of each state, and
behavior during collection gaps. Sampling resolution limits transition-time accuracy; an absent sample does not
automatically mean failure or success.

### 4.5 Geomap, XY chart, Logs, Traces, and Node graph

Use Geomap only with valid locations and relevant geographic granularity. Use XY chart for comparable paired
observations; visual association does not establish causation. Logs and Traces support event and request investigation
when corresponding data is available. Node graph requires nodes and edges with defined relationships, not an assumed
topology. Do not expose sensitive coordinates, personal identifiers, or confidential content in public dashboards.

## 5. LAB 02 application examples

The suggestions below use queries from the
[LAB 02 PromQL reference](../labs/02-linux-infrastructure-dashboard/queries/promql.md). They are design proposals, not
evidence of completed panels.

| Question or indicator | Suggested visualization | Reference query | Consideration |
|---|---|---|---|
| Availability now | Stat | `up{job="node-exporter"}` | Latest sample by host; 1 means scrape success, not full service availability. |
| CPU utilization history | Time series | LAB 02 query 7 | Percent over time; use a consistent rate window and distinguish hosts. |
| Memory utilization now | Gauge or Stat | LAB 02 query 20 | Use 0–100 for the percentage returned by the query; justify any threshold. |
| Filesystem comparison | Bar gauge or Table | LAB 02 queries 27–30 | Compare utilization using the same unit and identify each mount point. |
| Network throughput history | Time series | LAB 02 queries 40–43 | Choose bytes/s or bits/s consistently; distinguish receive and transmit. |

## 6. Configuration and error prevention

- Verify query output before changing panel appearance; display options do not correct incorrect calculations.
- Use consistent units and scales. Distinguish 0–1 ratios from 0–100 percentages.
- Document time windows, reduction functions, and grouping semantics. Do not combine incompatible data merely to
  populate a chart.
- Use colors with consistent meaning and readable labels; do not rely on color alone to indicate status.
- Preserve missing data, zero values, and query errors as distinct conditions. Verify behavior during gaps, stale data,
  and state changes.
- Limit cardinality, category count, and series density according to the question and environment capacity. Measure
  performance before claiming improvement.

## 7. Review and evidence

Apply criteria B-01 through B-08, C-01 through C-05, and D-01 through D-05 of the
[review checklist](dashboard-review-checklist.md) as appropriate to scope. Verify data-format compatibility,
presentation of known values, and behavior at boundaries. Record queries, units, configuration, versions, test
conditions, and associated evidence. The presence of a panel type or screenshot does not establish metric correctness.

## 8. References

- [Executive dashboard principles](executive-dashboard-principles.md)
- [Dashboard design guidelines](dashboard-design-guidelines.md)
- [Naming conventions](naming-conventions.md)
- [Project roadmap](../roadmap.md)
- [Grafana visualizations](https://grafana.com/docs/grafana/latest/visualizations/panels-visualizations/visualizations/)
- [Introduction to histograms and heatmaps](https://grafana.com/docs/grafana/latest/fundamentals/intro-histograms/)
- [Grafana standard options](https://grafana.com/docs/grafana/latest/visualizations/panels-visualizations/configure-standard-options/)
