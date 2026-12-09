<p align="center">
    <img src="docs/images/EN_grafana_lab_overview_11_27_36.png">
</p>



# Grafana Dashboard Engineering Lab

**Language:** **English (US)** | [Português (Brasil)](README.pt-BR.md)

Hands-on lab for engineering operational, technical, executive, and customer-facing Grafana dashboards using Prometheus, OpenTelemetry, APIs, SQL databases, exporters, and multiple data sources.

See the [project roadmap](roadmap.md) for the planned learning path and laboratory scope.

Start with [Lab 01 — Grafana Dashboard Design Fundamentals](labs/01-grafana-dashboard-design-fundamentals/README.md), then continue with [Lab 02 — Linux Infrastructure Dashboard](labs/02-linux-infrastructure-dashboard/README.md).

See the [dashboard design guidelines](docs/dashboard-design-guidelines.md) for design and review recommendations and the [dashboard review checklist](docs/dashboard-review-checklist.md) for quality assurance.

See the [naming conventions](docs/naming-conventions.md) for consistent identifiers and artifact names.

See the [visualization selection guide](docs/visualization-selection-guide.md) for choosing panels and avoiding common interpretation errors.

See the [executive dashboard principles](docs/executive-dashboard-principles.md) for decision-oriented indicators, service objectives, and business context.

Use the [dashboard requirements template](templates/dashboard-requirements-template.md) to define the intended scope and acceptance criteria, and the [laboratory README template](templates/lab-readme-template.md) to document implementation and validation.

Use the [dashboard review template](templates/dashboard-review-template.md) to record outcomes, evidence, and corrective actions.

Use the [executive summary template](templates/executive-summary-template.md) to communicate evidence-supported indicators, risks, and decisions.

For contributions, use the [pull request template](.github/pull_request_template.md) to record change scope, tests, evidence, and limitations. The English version remains the default GitHub template.

---

## Repository structure

Structure of version-controlled artifacts. For readability, `.gitkeep` files and the individual filenames of the 21 LAB 01 screenshots are omitted.

```text
grafana-dashboard-engineering-lab/
├── .github/
│   ├── ISSUE_TEMPLATE/
│   ├── pull_request_template.md
│   ├── pull_request_template.pt-BR.md
│   └── workflows/
│       ├── markdown-lint.yml
│       └── validate-dashboard-json.yml
├── .gitignore
├── LICENSE
├── README.md
├── README.pt-BR.md
├── docs/
│   ├── dashboard-design-guidelines.md
│   ├── dashboard-design-guidelines.pt-BR.md
│   ├── dashboard-review-checklist.md
│   ├── dashboard-review-checklist.pt-BR.md
│   ├── executive-dashboard-principles.md
│   ├── executive-dashboard-principles.pt-BR.md
│   ├── images/
│   │   ├── EN_grafana_lab_overview_11_27_36.png
│   │   └── grafana_lab_overview_11_27_36.png
│   ├── naming-conventions.md
│   ├── naming-conventions.pt-BR.md
│   ├── repository-architecture.md
│   ├── repository-architecture.pt-BR.md
│   ├── visualization-selection-guide.md
│   └── visualization-selection-guide.pt-BR.md
├── labs/
│   ├── 01-grafana-dashboard-design-fundamentals/
│   │   ├── README.md
│   │   ├── README.pt-BR.md
│   │   ├── dashboards/
│   │   │   ├── grafana-dashboard-design-fundamentals.json
│   │   │   └── system_overview.json
│   │   ├── docker-compose.yml
│   │   ├── images/
│   │   ├── provisioning/
│   │   │   ├── dashboards.yml
│   │   │   └── datasources.yml
│   │   ├── queries/
│   │   ├── sample-data/
│   │   └── scripts/
│   └── 02-linux-infrastructure-dashboard/
│       ├── README.md
│       ├── README.pt-BR.md
│       ├── dashboards/
│       │   └── linux-infrastructure-dashboard.json
│       ├── images/
│       ├── prometheus/
│       │   └── prometheus.yml
│       └── queries/
│           ├── promql.md
│           └── promql.pt-BR.md
├── roadmap.md
├── roadmap.pt-BR.md
├── shared/
│   ├── dashboards/
│   ├── datasources/
│   ├── provisioning/
│   ├── sample-data/
│   └── scripts/
└── templates/
    ├── dashboard-requirements-template.md
    ├── dashboard-requirements-template.pt-BR.md
    ├── dashboard-review-template.md
    ├── dashboard-review-template.pt-BR.md
    ├── executive-summary-template.md
    ├── executive-summary-template.pt-BR.md
    ├── lab-readme-template.md
    └── lab-readme-template.pt-BR.md
```


---


## Internal structure of each laboratory

Each laboratory operates as an independent project. The following illustrative target structure includes planned files and directories; it is not the current LAB 02 tree.

```markdown

labs/02-linux-infrastructure-dashboard/
├── README.md
├── images/
├── dashboards/
│   └── linux-infrastructure-dashboard.json
├── provisioning/
│   ├── dashboards.yml
│   └── datasources.yml
├── prometheus/
│   └── prometheus.yml
├── queries/
│   └── promql.md
├── alerting/
│   └── alert-rules.yml
├── scripts/
│   └── generate-load.sh
└── docker-compose.yml

```


---


---

## Architecture

See the [repository architecture guide](docs/repository-architecture.md) for component responsibilities, laboratory organization, and the distinction between planned scope and existing artifacts.


The diagram below represents the conceptual learning-path architecture; its integrations do not constitute a single deployed or validated platform.

```mermaid
flowchart TB
    subgraph Sources["Data Sources"]
        NE["Node Exporter"]
        SNMP["SNMP Exporter"]
        API["REST / JSON APIs"]
        CE["Custom Exporters"]
        PG["PostgreSQL"]
        ORA["Oracle Database"]
        MYSQL["MySQL"]
        MSSQL["Microsoft SQL Server"]
        LOGS["Application and System Logs"]
        OTELAPP["OpenTelemetry Instrumented Applications"]
    end

    subgraph Collection["Collection and Processing"]
        PROM["Prometheus"]
        OTEL["OpenTelemetry Collector"]
        LOKI["Loki"]
        TEMPO["Tempo"]
        ALLOY["Grafana Alloy"]
        INFINITY["Infinity Data Source"]
    end

    subgraph Visualization["Visualization and Analysis"]
        GRAFANA["Grafana"]
        OPS["Operational Dashboards"]
        TECH["Technical Management Dashboards"]
        EXEC["Executive and Customer Dashboards"]
    end

    NE --> PROM
    SNMP --> PROM
    CE --> PROM
    OTELAPP --> OTEL
    OTEL --> PROM
    OTEL --> LOKI
    OTEL --> TEMPO
    LOGS --> LOKI
    API --> INFINITY

    PG --> GRAFANA
    ORA --> GRAFANA
    MYSQL --> GRAFANA
    MSSQL --> GRAFANA

    PROM --> GRAFANA
    LOKI --> GRAFANA
    TEMPO --> GRAFANA
    ALLOY --> GRAFANA
    INFINITY --> GRAFANA

    GRAFANA --> OPS
    GRAFANA --> TECH
    GRAFANA --> EXEC

```

---

## 📈 Repository Metrics

<p align="center">

<a href="https://info.flagcounter.com/fvOS"><img src="https://s01.flagcounter.com/count/fvOS/bg_FFFFFF/txt_000000/border_CCCCCC/columns_8/maxflags_100/viewers_0/labels_1/pageviews_1/flags_0/percent_0/" alt="Flag Counter" border="0"></a>

</p>
