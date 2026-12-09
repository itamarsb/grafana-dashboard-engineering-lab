# Roadmap

**Idioma:** [English (US)](roadmap.md) | **Português (Brasil)**

## Estado de implementação

O roadmap define a trilha de aprendizagem pretendida, não um relatório de conclusão. Os estados abaixo descrevem
artefatos versionados, não um novo teste operacional.

| Laboratório | Estado | Evidências e limitações |
|---|---|---|
| LAB 01 | `IMPLEMENTED` | Compose, provisionamento, duas exportações JSON e 21 capturas de tela estão versionados; a validação operacional integral não foi comprovada nesta revisão. |
| LAB 02 | `IN_PROGRESS` | Instruções da Etapa 1, configuração do Prometheus e referência PromQL existentes; checklist de validação e evidências de captura de tela pendentes; diretório reservado ao dashboard; nenhum JSON importável. |
| LAB 03–35 | `PLANNED` | Não existem diretórios de laboratórios ou artefatos de implementação neste repositório. |

Consulte o [LAB 01](labs/01-grafana-dashboard-design-fundamentals/README.pt-BR.md) e o
[LAB 02](labs/02-linux-infrastructure-dashboard/README.pt-BR.md) para o escopo detalhado. Existem workflows de CI gerais
do repositório, mas eles não comprovam a conclusão do LAB 26.

## Fase 1 — Fundamentos de engenharia de dashboards

### LAB 01 — Fundamentos de design de dashboards Grafana

- hierarquia visual;
- seleção de painéis;
- unidades;
- limiares;
- variáveis;
- organização das informações;
- erros comuns;
- dashboards operacionais versus executivos.

### LAB 02 — Dashboard de infraestrutura Linux

- Node Exporter;
- Prometheus;
- CPU;
- memória;
- disco;
- rede;
- disponibilidade;
- capacidade.

### LAB 03 — Dashboard executivo de infraestrutura

Utilizando os mesmos dados do LAB 02, mas transformados em:

- índice geral de saúde;
- tendência de capacidade;
- riscos;
- disponibilidade;
- principais exceções;
- resumo executivo.

---

## Fase 2 — Redes, dispositivos e infraestrutura

### LAB 04 — Dashboard de redes com SNMP

- dispositivos;
- interfaces;
- utilização;
- erros;
- disponibilidade;
- latência;
- capacidade.

### LAB 05 — Dashboard de PDU inteligente e energia

- consumo;
- potência;
- demanda;
- densidade energética;
- eficiência;
- anomalias;
- custo estimado;
- capacidade disponível.

### LAB 06 — Dashboard de comparação de infraestrutura

Comparação entre dois ambientes:

- legado versus moderno;
- infraestrutura local (on-premises) versus nuvem;
- arquitetura centralizada versus distribuída;
- antes versus depois.

---

## Fase 3 — APIs e aplicações

### LAB 07 — Dashboard de APIs REST e JSON

- API pública ou personalizada;
- Infinity;
- autenticação;
- transformação de JSON;
- tratamento de dados ausentes;
- indicadores externos.

### LAB 08 — Dashboard de aplicação FastAPI

- requisições;
- latência P50/P95/P99;
- erros;
- taxa de processamento (throughput);
- disponibilidade;
- endpoints mais utilizados.

### LAB 09 — Exporter personalizado para Prometheus

- exporter em Python;
- métricas personalizadas;
- integração com Prometheus;
- visualização no Grafana.

### LAB 10 — Dashboard de aplicação com OpenTelemetry

- métricas;
- logs;
- traces;
- correlação entre sinais;
- visão técnica e visão executiva.

---

## Fase 4 — Bancos de dados e indicadores de negócio

### LAB 11 — Dashboard de negócios com PostgreSQL

- vendas, operações ou atendimento ao cliente;
- consultas SQL;
- indicadores por período;
- metas;
- tendências;
- comparações.

### LAB 12 — Dashboard com MySQL ou MariaDB

- fonte de dados relacional;
- consultas;
- variáveis;
- filtros;
- indicadores operacionais.

### LAB 13 — Dashboard com Microsoft SQL Server

- dados de negócio;
- indicadores departamentais;
- integração direta.

### LAB 14 — Integração de dashboards com Oracle

- integração com Oracle;
- particularidades do plugin;
- limitações de licenciamento;
- API ou exporter como alternativa.

---

## Fase 5 — Observabilidade completa

### LAB 15 — Logs com Loki

- logs de aplicações;
- logs de infraestrutura;
- filtros;
- correlação com métricas.

### LAB 16 — Rastreamento distribuído com Tempo

- traces;
- serviços;
- dependências;
- latência;
- identificação de gargalos.

### LAB 17 — Dashboard unificado de observabilidade

- Prometheus;
- Loki;
- Tempo;
- OpenTelemetry;
- Grafana;
- métricas, logs e traces correlacionados.

### LAB 18 — Dashboard de SLI, SLO e SLA

- disponibilidade;
- latência;
- taxa de erros;
- orçamento de erros (error budget);
- cumprimento dos objetivos;
- visão técnica;
- visão contratual;
- visão executiva.

---

## Fase 6 — Dashboards executivos avançados

### LAB 19 — Dashboard de saúde tecnológica para CIOs

- disponibilidade geral;
- riscos;
- capacidade;
- incidentes;
- custos;
- tendências;
- serviços críticos.

### LAB 20 — Dashboard de serviços voltado a clientes

- SLA;
- desempenho;
- disponibilidade;
- incidentes relevantes;
- tendências mensais;
- resumo executivo.

### LAB 21 — Dashboard de tecnologia para o conselho de administração

Neste laboratório, adotaremos uma abordagem diferente, construindo um dashboard deliberadamente simples:

- cinco a oito indicadores;
- linguagem não técnica;
- riscos;
- impacto;
- tendência;
- recomendações.

### LAB 22 — Dashboard executivo de benchmarking

- dois ambientes lado a lado;
- desempenho;
- custo;
- resiliência;
- consumo;
- segurança;
- recomendação executiva.

---

## Fase 7 — Ciclo de vida e automação de dashboards

### LAB 23 — JSON de dashboards e controle de versão

- exportação e importação;
- estrutura JSON;
- controle de versão;
- comparação de versões;
- revisão de alterações;
- reversão de alterações (rollback).

### LAB 24 — Provisionamento de dashboards

- arquivos `dashboards.yml`;
- provisionamento de fontes de dados;
- provisionamento de dashboards;
- organização por pastas;
- atualizações automáticas.

### LAB 25 — Grafana Git Sync

- sincronização com Git;
- branches;
- pull requests;
- histórico;
- fluxo de aprovação.

O Grafana oferece atualmente fluxos de trabalho de Observability as Code (observabilidade como código), provisionamento
baseado em arquivos e Git Sync, permitindo armazenar dashboards em repositórios e utilizar controle de versão e pull
requests.

### LAB 26 — Dashboard de CI/CD

- validação de JSON;
- linting;
- detecção de fontes de dados inexistentes;
- validação de UIDs;
- implantação automatizada;
- GitHub Actions.

### LAB 27 — Variáveis e dashboards reutilizáveis

- variáveis de consulta;
- variáveis personalizadas;
- variáveis de intervalo;
- variáveis encadeadas;
- painéis repetidos;
- linhas repetidas;
- seleção de ambiente, região, servidor e serviço.

### LAB 28 — Transformações e dashboards com múltiplas fontes

- junção (join);
- mesclagem (merge);
- organização de campos;
- cálculo de campos;
- redução (reduce);
- filtragem;
- combinação de informações de diferentes fontes.

As transformações permitem combinar, reorganizar e calcular resultados após o retorno dos dados pelas fontes.

### LAB 29 — Anotações e contexto operacional

- implantações;
- incidentes;
- atividades de manutenção;
- alterações de configuração;
- períodos de indisponibilidade;
- eventos de negócio.

As anotações permitem marcar eventos diretamente nas séries temporais, ajudando a correlacionar alterações e incidentes
com o comportamento das métricas.

### LAB 30 — Navegação entre dashboards e detalhamento (drill-down)

- links de dashboards;
- links de dados;
- links para logs;
- links para traces;
- links para runbooks;
- passagem de intervalos de tempo e variáveis.

O Grafana permite preservar o intervalo de tempo e as variáveis ao navegar entre dashboards, o que é importante para
criar uma experiência operacional integrada.

---

## Fase 8 — Alertas e resposta operacional

### LAB 31 — Fundamentos do Grafana Alerting

- regras de alerta;
- grupos de avaliação;
- pontos de contato;
- políticas de notificação;
- labels;
- anotações;
- estados Normal, Pending (pendente) e Firing (disparado).

### LAB 32 — Alertas multidimensionais

- alertas por servidor;
- alertas por endpoint;
- alertas por cliente;
- agrupamento;
- deduplicação;
- redução de ruído.

### LAB 33 — Dashboard de alertas e visão geral de incidentes

- alertas ativos;
- duração;
- severidade;
- serviço afetado;
- responsável;
- tendência;
- histórico.

O Grafana Alerting permite criar regras baseadas em métricas e logs de diversas fontes, organizar notificações e
acompanhar a resposta operacional.

### LAB 34 — Engenharia de desempenho de dashboards

- quantidade de consultas;
- intervalo mínimo;
- frequência de atualização;
- cardinalidade;
- consultas repetidas;
- cache;
- redução de séries;
- impacto das variáveis;
- tempo de carregamento.

### LAB 35 — Garantia de qualidade de dashboards

- validação visual;
- testes de variáveis;
- testes de períodos sem dados;
- testes de fuso horário;
- testes de limiares;
- testes de permissões;
- testes de links;
- revisão da adequação ao público-alvo.
