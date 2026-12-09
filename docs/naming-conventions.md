# Naming Conventions

**Language:** **English (US)** | [Português (Brasil)](naming-conventions.pt-BR.md)

## 1. Purpose and scope

Use these repository conventions to keep dashboards, queries, configuration, and evidence understandable and
maintainable across the 35 laboratories described in the [roadmap](../roadmap.md). They complement the
[design guidelines](dashboard-design-guidelines.md) and [review checklist](dashboard-review-checklist.md).

These are recommendations for new artifacts and reviewed changes. Existing names remain valid until a deliberate, tested
migration is approved. Examples identified as proposed are not evidence of an implemented dashboard or data source.

## 2. General conventions

Separate human-readable titles and labels from machine-readable identifiers. Use English (US) for new canonical
technical identifiers and dashboard titles in this repository. Brazilian Portuguese documentation may explain or
translate display text without changing the underlying identifiers.

| Artifact | Preferred convention | Example |
|---|---|---|
| Laboratory directory | Two-digit number and lowercase kebab-case | `02-linux-infrastructure-dashboard` |
| Dashboard title | Descriptive title case | Linux Infrastructure Dashboard |
| Dashboard JSON filename | Lowercase kebab-case | `linux-infrastructure-dashboard.json` |
| Dashboard identifier (when assigned by the project) | Stable lowercase kebab-case, subject to schema limits | `lab-02-linux-infrastructure` |
| Panel title | Specific metric or question | CPU Usage |
| Variable name | Lowercase snake_case | `hostname` |
| Data-source display name | Descriptive technology and scope | Prometheus — Linux Lab |
| Data-source UID (when configurable) | Stable lowercase kebab-case | `prometheus-linux-lab` |
| Custom Prometheus metric | Lowercase snake_case with appropriate unit/type suffixes | `lab_http_requests_total` |
| Custom Prometheus label key | Lowercase snake_case | `environment` |
| Dashboard tag | Lowercase kebab-case | `lab-01` |
| New evidence filename | Ordered, descriptive lowercase kebab-case | `01-node-exporter-metrics.png` |

The proposed identifier, data-source name and UID, custom metric, and evidence filename in the table are illustrative.
The other examples follow names or terminology already present in the repository.

## 3. Laboratories, files, and documentation

- Use the roadmap number as the laboratory identifier: `LAB 01`, `LAB 02`, and so on.
- Keep each laboratory's artifacts within its own directory; use shared directories only for intentionally reusable
  resources.
- Preserve conventional filenames such as `README.md`, `docker-compose.yml`, `prometheus.yml`, `dashboards.yml`, and
  `datasources.yml` where the existing tools or documentation expect them.
- Prefer descriptive filenames over generic names such as `dashboard.json` for new dashboard definitions. Do not rename
  existing files solely to match this guide.
- Keep English documentation in the original Markdown file and use the `.pt-BR.md` suffix for Brazilian Portuguese
  counterparts. For example, `README.md` and `README.pt-BR.md` share the same underlying technical artifacts.

## 4. Dashboards, panels, and identifiers

Use dashboard titles that describe the monitored scope and audience. Panel titles should identify the measurement,
status, or decision supported by the panel. Add a qualifier when needed to distinguish current values, rates,
percentiles, or breakdowns. Avoid vague titles such as Graph 1 or Metric.

Keep identifiers stable when display titles change. Do not use the JSON filename, display title, database-assigned ID,
and dashboard UID interchangeably.

| JSON model | Identity and display fields to distinguish |
|---|---|
| Classic | `uid` identifies the dashboard; `id` is its internal numeric ID; `title` is display text. Panel IDs identify panels within the dashboard. |
| V2 Resource | `metadata.name` identifies the resource in its namespace and is distinct from server-assigned `metadata.uid`. The display title belongs in `spec.title`; panel identity and references follow the resource schema. |

For new project-controlled identifiers, prefer a descriptive, stable name such as `lab-02-linux-infrastructure`, after
checking the target schema and uniqueness requirements. Preserve generated metadata when retaining an original export as
evidence; follow the supported export, import, or provisioning process when preparing a deployable definition.

Within a dashboard, preserve panel IDs and references such as query `refId` values when changing labels or titles.
Before changing identity, inspect dashboard links, panel links, provisioning, alert references, and dependent
automation.

The repository contains both
[a Classic JSON example](../labs/01-grafana-dashboard-design-fundamentals/dashboards/system_overview.json) and
[a V2 Resource export](../labs/01-grafana-dashboard-design-fundamentals/dashboards/grafana-dashboard-design-fundamentals.json).
Do not assume these formats have the same metadata structure or that both can be provisioned successfully in every
Grafana version.

## 5. Variables, data sources, tags, and legends

- Give new variables a concise name describing the filtered dimension, such as `environment` or `hostname`. Keep the
  variable name stable and use a readable display label.
- Do not rename a variable without checking dependent queries, chained variables, repeated panels, and links. A variable
  is not an authorization control.
- Separate a data-source display name from its type and UID. Use the actual provisioned or configured reference in
  dashboard queries, rather than assuming the display name is the UID.
- Use a small set of meaningful tags, such as `grafana`, `monitoring`, and `lab-01`. Keep tags consistent for related
  dashboards.
- Legends should identify relevant dimensions without unnecessary repetition. For Prometheus queries, a proposed legend
  such as `{{hostname}}` is appropriate only when the result contains that label.

The
[LAB 01 data-source provisioning file](../labs/01-grafana-dashboard-design-fundamentals/provisioning/datasources.yml)
declares `TestData`. Preserve this existing name; verify the actual data-source references when importing or
provisioning a dashboard.

## 6. Prometheus metrics and labels

For new custom Prometheus metrics, prefer a domain or application prefix, a descriptive quantity, a base unit when
applicable, and the appropriate type suffix. For example, `lab_http_requests_total` is an illustrative request counter
and `lab_http_request_duration_seconds` is an illustrative duration metric family.

- Prefer seconds and bytes as base units; express a ratio as a ratio and convert to a percentage only where required.
- Use `_total` for accumulating counters where appropriate; retain standard histogram or summary series suffixes
  produced by the instrumentation.
- Prefer bounded labels to separate metrics for each host or status. Avoid unbounded identifiers such as individual
  request IDs in metric labels.
- Preserve existing exporter metrics exactly, including case. Do not normalize `node_memory_MemAvailable_bytes` into a
  different spelling.
- Preserve actual label names and values in queries. Do not translate `job`, `environment`, `hostname`, `node-exporter`,
  or `lab` merely to localize documentation.
- Preserve the source schema of SQL, API, and OpenTelemetry data. Apply the relevant source-specific naming conventions
  rather than forcing Prometheus rules onto every technology.

The [LAB 02 configuration](../labs/02-linux-infrastructure-dashboard/prometheus/prometheus.yml) defines the job
`node-exporter` and labels `environment="lab"` and `hostname="linux-lab-01"`. The
[PromQL reference](../labs/02-linux-infrastructure-dashboard/queries/promql.md) includes this existing selector:

```promql
up{job="node-exporter"}
```

Consult the official [Prometheus metric and label naming guidance](https://prometheus.io/docs/practices/naming/) for new
instrumentation.

## 7. Evidence and review records

Use descriptive, ordered filenames for new screenshots, for example `01-node-exporter-metrics.png`. Record the
laboratory, test context, date, reviewed Git revision, and associated checklist ID in the accompanying documentation
where applicable.

Retain the original filenames of existing evidence, including `Grafana_LAB01_Clipboard_08-08-2026_01.jpg`. Do not
relabel historical evidence as proof of a later run. Remove sensitive information before publishing new evidence.

Use the stable check IDs and outcome identifiers in the [review checklist](dashboard-review-checklist.md), such as
`B-02`, `H-01`, `PASS`, `FAIL`, `PENDING`, and `N/A`. An identifier or filename does not establish that a check passed.

## 8. Compatibility and change review

Before introducing or changing a name:

- Check uniqueness and the relevant tool's schema or naming rules.
- Search for references in JSON, queries, provisioning, links, documentation, and automation.
- Update dependent references together when a migration is necessary; verify the resulting behavior in the target
  environment.
- Preserve the English and Brazilian Portuguese navigation and the meaning of shared technical identifiers.
- Record the scope, affected artifacts, compatibility impact, and evidence of the review.

Naming consistency alone does not establish operational validity. Apply the
[review checklist](dashboard-review-checklist.md) before claiming validation.

## 9. References

- [Repository architecture](repository-architecture.md)
- [Dashboard design guidelines](dashboard-design-guidelines.md)
- [Grafana dashboard JSON models](https://grafana.com/docs/grafana/latest/visualizations/dashboards/build-dashboards/view-dashboard-json-model/)
- [Grafana dashboard HTTP API](https://grafana.com/docs/grafana/latest/developer-resources/api-reference/http-api/dashboard/)
- [Prometheus metric and label naming](https://prometheus.io/docs/practices/naming/)
