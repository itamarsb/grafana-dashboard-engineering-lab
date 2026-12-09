# Arquitetura do repositório

**Idioma:** [English (US)](repository-architecture.md) | **Português (Brasil)**

## Finalidade e escopo

O Grafana Dashboard Engineering Lab organiza exercícios práticos para dashboards operacionais, técnicos, executivos e
voltados a clientes. Este guia consolida o modelo arquitetural descrito no [README principal](../README.pt-BR.md), no
[roadmap do projeto](../roadmap.pt-BR.md) e na documentação dos laboratórios existentes.

A arquitetura geral do repositório representa o projeto de uma trilha de aprendizagem, não uma única plataforma
implantada. Cada laboratório é um projeto independente e introduz os componentes necessários ao seu próprio escopo.

## Camadas arquiteturais

| Camada | Responsabilidade | Tecnologias da trilha de aprendizagem |
|---|---|---|
| Fontes de dados | Fornecer dados de infraestrutura, aplicações ou negócios | Node Exporter, SNMP Exporter, exporters personalizados, APIs REST/JSON, bancos de dados SQL, logs de aplicações e sistemas |
| Coleta e processamento | Coletar, processar, armazenar ou disponibilizar dados para consultas, conforme a fonte | Prometheus, OpenTelemetry Collector, Loki, Tempo, Grafana Alloy, Infinity |
| Visualização e análise | Consultar fontes de dados e organizar informações para o público-alvo | Grafana |

O fluxo lógico do exercício de monitoramento Linux é:

```mermaid
flowchart LR
    HOST["Host Linux"] --> NE["Node Exporter"]
    NE -->|"/metrics"| PROM["Prometheus"]
    PROM -->|"PromQL"| GRAFANA["Grafana"]
    GRAFANA --> DASH["Dashboard de infraestrutura"]
```

Outros exercícios utilizam fontes e integrações diferentes. Os bancos de dados SQL podem ser consultados diretamente
pelo Grafana, enquanto APIs, logs e traces seguem as integrações descritas no README principal e no roadmap. As
tecnologias listadas acima descrevem o escopo pretendido; sua inclusão não comprova que estejam implantadas ou
validadas.

## Organização do repositório

| Caminho | Responsabilidade |
|---|---|
| `docs/` | Diretrizes gerais de engenharia e imagens de apoio |
| `templates/` | Templates reutilizáveis de documentação e revisão |
| `shared/` | Local reservado para provisionamento, fontes de dados, dashboards, dados de exemplo e scripts reutilizáveis |
| `labs/` | Projetos de laboratório independentes, com instruções e artefatos próprios |
| `.github/` | Automação do repositório e arquivos relacionados a contribuições |

Dentro de cada laboratório, diretórios como `dashboards/`, `images/`, `provisioning/`, `queries/`, `sample-data/` e
`scripts/` organizam os artefatos relevantes para o exercício. Um laboratório inclui uma configuração do Docker Compose
ou do Prometheus quando apropriada à abordagem documentada. Nem todos os laboratórios exigem todos os diretórios ou
arquivos.

## Artefatos dos laboratórios existentes

| Laboratório | Artefatos versionados | Escopo |
|---|---|---|
| [LAB 01 — Fundamentos de design de dashboards Grafana](../labs/01-grafana-dashboard-design-fundamentals/README.pt-BR.md) | [Configuração do Docker Compose](../labs/01-grafana-dashboard-design-fundamentals/docker-compose.yml), [definições de dashboards](../labs/01-grafana-dashboard-design-fundamentals/dashboards/), [provisionamento](../labs/01-grafana-dashboard-design-fundamentals/provisioning/), [capturas de tela](../labs/01-grafana-dashboard-design-fundamentals/images/) | Ambiente local do Grafana e fundamentos de design de dashboards |
| [LAB 02 — Dashboard de infraestrutura Linux](../labs/02-linux-infrastructure-dashboard/README.pt-BR.md) | [Configuração do Prometheus](../labs/02-linux-infrastructure-dashboard/prometheus/prometheus.yml), [diretório reservado ao dashboard](../labs/02-linux-infrastructure-dashboard/dashboards/), [referência PromQL](../labs/02-linux-infrastructure-dashboard/queries/promql.pt-BR.md) | Monitoramento progressivo de infraestrutura Linux com Node Exporter, Prometheus e Grafana |

O LAB 02 está documentado como em andamento. Seu README identifica a Etapa 1 (arquitetura, preparação do ambiente e Node
Exporter) como a etapa atual. A configuração do Prometheus e a referência PromQL estão versionadas, mas sua execução não
está comprovada. O diretório do dashboard está reservado para a implementação; nenhum JSON importável está versionado
para o LAB 02. O arquivo vazio anterior foi retirado para não ser tratado como um dashboard. O LAB 01 contém duas
exportações JSON sintaticamente válidas (Classic e V2 Resource); a importação ou o provisionamento bem-sucedido de ambos
os formatos não foi comprovado pela inspeção estática.

## Controle de versão e evidências

Utilize o [template de README dos laboratórios](../templates/lab-readme-template.pt-BR.md) como ponto de partida para a
documentação de novos laboratórios, adaptando-o ao escopo e às evidências reais.

As definições JSON dos dashboards, consultas, configurações de provisionamento e instruções dos laboratórios devem ser
versionadas para permitir revisão e reutilização. As capturas de tela dos laboratórios documentam marcos relevantes. O
estado de execução e validação deve se basear nas evidências de cada laboratório, e não apenas na presença de um arquivo
de configuração ou de um item planejado no roadmap.

Consulte o [roadmap do projeto](../roadmap.pt-BR.md) para conhecer a trilha de aprendizagem completa e o
[README principal](../README.pt-BR.md) para visualizar o diagrama conceitual geral do repositório.
