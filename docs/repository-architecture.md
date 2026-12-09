# Repository Architecture

**Language:** **English (US)** | [Português (Brasil)](repository-architecture.pt-BR.md)

## Purpose and scope

The Grafana Dashboard Engineering Lab organizes practical exercises for operational, technical, executive, and
customer-facing dashboards. This guide consolidates the architectural model described in the
[main README](../README.md), the [project roadmap](../roadmap.md), and the existing laboratory documentation.

The repository-wide architecture is a learning-path design, not a single deployed platform. Each laboratory is an
independent project and introduces the components required by its own scope.

## Architectural layers

| Layer | Responsibility | Technologies in the learning path |
|---|---|---|
| Data sources | Provide infrastructure, application, or business data | Node Exporter, SNMP Exporter, custom exporters, REST/JSON APIs, SQL databases, application and system logs |
| Collection and processing | Collect, process, store, or make data available for queries, depending on the source | Prometheus, OpenTelemetry Collector, Loki, Tempo, Grafana Alloy, Infinity |
| Visualization and analysis | Query data sources and organize information for the intended audience | Grafana |

The logical flow for the Linux monitoring exercise is:

```mermaid
flowchart LR
    HOST["Linux host"] --> NE["Node Exporter"]
    NE -->|"/metrics"| PROM["Prometheus"]
    PROM -->|"PromQL"| GRAFANA["Grafana"]
    GRAFANA --> DASH["Infrastructure dashboard"]
```

Other exercises use different sources and integrations. SQL databases can be queried directly by Grafana, while APIs,
logs, and traces follow the integrations outlined in the main README and roadmap. The technologies listed above describe
the intended scope; their inclusion does not establish that they are deployed or validated.

## Repository organization

| Path | Responsibility |
|---|---|
| `docs/` | Repository-wide engineering guidance and supporting images |
| `templates/` | Reusable documentation and review templates |
| `shared/` | Reserved location for reusable provisioning, data sources, dashboards, sample data, and scripts |
| `labs/` | Independent laboratory projects with their own instructions and artifacts |
| `.github/` | Repository automation and contribution-related files |

Within each laboratory, directories such as `dashboards/`, `images/`, `provisioning/`, `queries/`, `sample-data/`, and
`scripts/` organize the artifacts relevant to that exercise. A laboratory includes a Docker Compose configuration or a
Prometheus configuration where appropriate to its documented approach. Not every laboratory requires all directories or
files.

## Existing laboratory artifacts

| Laboratory | Version-controlled artifacts | Scope |
|---|---|---|
| [LAB 01 — Grafana Dashboard Design Fundamentals](../labs/01-grafana-dashboard-design-fundamentals/README.md) | [Docker Compose configuration](../labs/01-grafana-dashboard-design-fundamentals/docker-compose.yml), [dashboard definitions](../labs/01-grafana-dashboard-design-fundamentals/dashboards/), [provisioning](../labs/01-grafana-dashboard-design-fundamentals/provisioning/), [screenshots](../labs/01-grafana-dashboard-design-fundamentals/images/) | Local Grafana environment and dashboard design fundamentals |
| [LAB 02 — Linux Infrastructure Dashboard](../labs/02-linux-infrastructure-dashboard/README.md) | [Prometheus configuration](../labs/02-linux-infrastructure-dashboard/prometheus/prometheus.yml), [reserved dashboard directory](../labs/02-linux-infrastructure-dashboard/dashboards/), [PromQL reference](../labs/02-linux-infrastructure-dashboard/queries/promql.md) | Progressive Linux infrastructure monitoring with Node Exporter, Prometheus, and Grafana |

LAB 02 is documented as in progress. Its README identifies Stage 1 (architecture, environment preparation, and Node
Exporter) as the current stage. The Prometheus configuration and PromQL reference are versioned, but their execution is
not established. The dashboard directory is reserved for implementation; no importable LAB 02 JSON is versioned. The
former empty file was removed so it is not treated as a dashboard. LAB 01 contains two parseable JSON exports (Classic
and V2 Resource); successful import or provisioning of both formats has not been established by static inspection.

## Version control and evidence

Use the [laboratory README template](../templates/lab-readme-template.md) as a starting point for new laboratory
documentation, adapting it to the actual scope and evidence.

Dashboard JSON definitions, queries, provisioning configuration, and laboratory instructions belong in version control
so that they can be reviewed and reused. Laboratory screenshots document meaningful milestones. Execution and validation
status must be based on the evidence for each laboratory, not merely on the presence of a configuration file or a
planned item in the roadmap.

See the [project roadmap](../roadmap.md) for the full learning path and the [main README](../README.md) for the
repository-wide conceptual diagram.
