<p align="center">
    <img src="docs/images/grafana_lab_overview_11_27_36.png">
</p>

# Grafana Dashboard Engineering Lab

**Idioma:** [English (US)](README.md) | **Português (Brasil)**

Laboratório prático de engenharia de dashboards Grafana operacionais, técnicos, executivos e voltados a clientes, utilizando Prometheus, OpenTelemetry, APIs, bancos de dados SQL, exporters e múltiplas fontes de dados.

Consulte o [roadmap do projeto](roadmap.pt-BR.md) para conhecer a trilha de aprendizagem planejada e o escopo dos laboratórios.

Comece pelo [Lab 01 — Fundamentos de design de dashboards Grafana](labs/01-grafana-dashboard-design-fundamentals/README.pt-BR.md) e prossiga para o [Lab 02 — Dashboard de infraestrutura Linux](labs/02-linux-infrastructure-dashboard/README.pt-BR.md).

Consulte as [diretrizes de engenharia de dashboards](docs/dashboard-design-guidelines.pt-BR.md) para conhecer as recomendações de design e revisão e o [checklist de revisão de dashboards](docs/dashboard-review-checklist.pt-BR.md) para garantia de qualidade.

Consulte as [convenções de nomenclatura](docs/naming-conventions.pt-BR.md) para padronizar identificadores e nomes de artefatos.

Consulte o [guia de seleção de visualizações](docs/visualization-selection-guide.pt-BR.md) para escolher painéis e evitar erros comuns de interpretação.

Consulte os [princípios de dashboards executivos](docs/executive-dashboard-principles.pt-BR.md) para indicadores orientados a decisões, objetivos de serviço e contexto de negócio.

Utilize o [template de requisitos de dashboards](templates/dashboard-requirements-template.pt-BR.md) para definir o escopo pretendido e os critérios de aceitação, e o [template de README dos laboratórios](templates/lab-readme-template.pt-BR.md) para documentar a implementação e a validação.

Utilize o [template de revisão de dashboards](templates/dashboard-review-template.pt-BR.md) para registrar resultados, evidências e ações corretivas.

Utilize o [template de resumo executivo](templates/executive-summary-template.pt-BR.md) para comunicar indicadores, riscos e decisões sustentados por evidências.

Para contribuições, utilize o [template de pull requests](.github/pull_request_template.pt-BR.md) para registrar o escopo, os testes, as evidências e as limitações das alterações. A versão em inglês permanece como template padrão do GitHub.

---

## Estrutura do repositório

```markdown

grafana-dashboard-engineering-lab/
│
├── README.md
├── README.pt-BR.md
├── roadmap.md
├── roadmap.pt-BR.md
├── LICENSE
├── .gitignore
│
├── docs/
│   ├── dashboard-design-guidelines.md
│   ├── dashboard-design-guidelines.pt-BR.md
│   ├── dashboard-review-checklist.md
│   ├── dashboard-review-checklist.pt-BR.md
│   ├── naming-conventions.md
│   ├── naming-conventions.pt-BR.md
│   ├── visualization-selection-guide.md
│   ├── visualization-selection-guide.pt-BR.md
│   ├── executive-dashboard-principles.md
│   ├── executive-dashboard-principles.pt-BR.md
│   ├── repository-architecture.md
│   └── repository-architecture.pt-BR.md
│
├── templates/
│   ├── lab-readme-template.md
│   ├── lab-readme-template.pt-BR.md
│   ├── dashboard-requirements-template.md
│   ├── dashboard-requirements-template.pt-BR.md
│   ├── dashboard-review-template.md
│   ├── dashboard-review-template.pt-BR.md
│   ├── executive-summary-template.md
│   └── executive-summary-template.pt-BR.md
│
├── shared/
│   ├── provisioning/
│   ├── datasources/
│   ├── dashboards/
│   ├── sample-data/
│   └── scripts/
│
├── labs/
│   ├── 01-grafana-dashboard-design-fundamentals/
│   │   ├── README.md
│   │   ├── images/
│   │   │   ├── dashboard-overview.png
│   │   │   ├── panel-comparison.png
│   │   │   └── final-dashboard.png
│   │   ├── dashboards/
│   │   │   └── dashboard.json
│   │   ├── provisioning/
│   │   │   ├── dashboards.yml
│   │   │   └── datasources.yml
│   │   ├── queries/
│   │   ├── sample-data/
│   │   ├── scripts/
│   │   └── docker-compose.yml
│   │
│   └── 02-linux-infrastructure-dashboard/
│       ├── README.md
|       │
|       ├── images/
|       |   └── .gitkeep
|       │
|       ├── dashboards/
|       │   └── linux-infrastructure-dashboard.json
|       │
|       ├── prometheus/
|       │   └── prometheus.yml
|       │
|       └── queries/
|           ├── promql.md
|           └── promql.pt-BR.md
│
└── .github/
    ├── ISSUE_TEMPLATE/
    ├── pull_request_template.md
    ├── pull_request_template.pt-BR.md
    └── workflows/
        ├── validate-dashboard-json.yml
        └── markdown-lint.yml

```

---

## Estrutura interna de cada laboratório

Cada laboratório funcionará como um projeto independente. A seguir, um exemplo:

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
│   └── promql-examples.md
├── alerting/
│   └── alert-rules.yml
├── scripts/
│   └── generate-load.sh
└── docker-compose.yml

```

---

---

## Arquitetura

Consulte o [guia de arquitetura do repositório](docs/repository-architecture.pt-BR.md) para conhecer as responsabilidades dos componentes, a organização dos laboratórios e a distinção entre o escopo planejado e os artefatos existentes.

```mermaid
flowchart TB
    subgraph Sources["Fontes de dados"]
        NE["Node Exporter"]
        SNMP["SNMP Exporter"]
        API["REST / JSON APIs"]
        CE["Exporters personalizados"]
        PG["PostgreSQL"]
        ORA["Oracle Database"]
        MYSQL["MySQL"]
        MSSQL["Microsoft SQL Server"]
        LOGS["Logs de aplicações e sistemas"]
        OTELAPP["Aplicações instrumentadas com OpenTelemetry"]
    end

    subgraph Collection["Coleta e processamento"]
        PROM["Prometheus"]
        OTEL["OpenTelemetry Collector"]
        LOKI["Loki"]
        TEMPO["Tempo"]
        ALLOY["Grafana Alloy"]
        INFINITY["Fonte de dados Infinity"]
    end

    subgraph Visualization["Visualização e análise"]
        GRAFANA["Grafana"]
        OPS["Dashboards operacionais"]
        TECH["Dashboards de gestão técnica"]
        EXEC["Dashboards executivos e para clientes"]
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

## 📈 Métricas do repositório

<p align="center">

<a href="https://info.flagcounter.com/fvOS"><img src="https://s01.flagcounter.com/count/fvOS/bg_FFFFFF/txt_000000/border_CCCCCC/columns_8/maxflags_100/viewers_0/labels_1/pageviews_1/flags_0/percent_0/" alt="Contador de visitantes" border="0"></a>

</p>
