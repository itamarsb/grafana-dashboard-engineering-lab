# Convenções de nomenclatura

**Idioma:** [English (US)](naming-conventions.md) | **Português (Brasil)**

## 1. Finalidade e escopo

Utilize estas convenções do repositório para manter dashboards, consultas, configurações e evidências compreensíveis e
de fácil manutenção nos 35 laboratórios descritos no [roadmap](../roadmap.pt-BR.md). Elas complementam as
[diretrizes de engenharia de dashboards](dashboard-design-guidelines.pt-BR.md) e o
[checklist de revisão](dashboard-review-checklist.pt-BR.md).

São recomendações para novos artefatos e alterações revisadas. Os nomes existentes permanecem válidos até que uma
migração deliberada e testada seja aprovada. Exemplos identificados como propostos não constituem evidência de um
dashboard ou uma fonte de dados implementados.

## 2. Convenções gerais

Separe títulos e rótulos legíveis por pessoas de identificadores utilizados por sistemas. Utilize inglês americano para
novos identificadores técnicos canônicos e títulos de dashboards deste repositório. A documentação em português
brasileiro pode explicar ou traduzir textos de exibição sem modificar os identificadores subjacentes.

| Artefato | Convenção preferencial | Exemplo |
|---|---|---|
| Diretório de laboratório | Número de dois dígitos e kebab-case em minúsculas | `02-linux-infrastructure-dashboard` |
| Título do dashboard | Título descritivo com capitalização em inglês | Linux Infrastructure Dashboard |
| Nome do arquivo JSON do dashboard | Kebab-case em minúsculas | `linux-infrastructure-dashboard.json` |
| Identificador do dashboard (quando atribuído pelo projeto) | Kebab-case estável em minúsculas, sujeito aos limites do esquema | `lab-02-linux-infrastructure` |
| Título do painel | Métrica ou pergunta específica | CPU Usage |
| Nome de variável | Snake_case em minúsculas | `hostname` |
| Nome de exibição da fonte de dados | Tecnologia e escopo descritivos | Prometheus — Linux Lab |
| UID da fonte de dados (quando configurável) | Kebab-case estável em minúsculas | `prometheus-linux-lab` |
| Métrica personalizada do Prometheus | Snake_case em minúsculas com sufixos de unidade e tipo apropriados | `lab_http_requests_total` |
| Chave de label personalizada do Prometheus | Snake_case em minúsculas | `environment` |
| Tag do dashboard | Kebab-case em minúsculas | `lab-01` |
| Nome de novo arquivo de evidência | Kebab-case descritivo em minúsculas e numerado | `01-node-exporter-metrics.png` |

O identificador, o nome e UID da fonte de dados, a métrica personalizada e o nome do arquivo de evidência propostos na
tabela são ilustrativos. Os demais exemplos seguem nomes ou terminologia já presentes no repositório.

## 3. Laboratórios, arquivos e documentação

- Utilize o número do roadmap como identificador do laboratório: `LAB 01`, `LAB 02` e assim por diante.
- Mantenha os artefatos de cada laboratório em seu próprio diretório; utilize diretórios compartilhados somente para
  recursos intencionalmente reutilizáveis.
- Preserve nomes convencionais como `README.md`, `docker-compose.yml`, `prometheus.yml`, `dashboards.yml` e
  `datasources.yml` quando as ferramentas ou a documentação existentes os exigirem.
- Prefira nomes descritivos a nomes genéricos como `dashboard.json` para novas definições de dashboards. Não renomeie
  arquivos existentes apenas para atender a este guia.
- Mantenha a documentação em inglês no arquivo Markdown original e utilize o sufixo `.pt-BR.md` para as versões em
  português brasileiro. Por exemplo, `README.md` e `README.pt-BR.md` compartilham os mesmos artefatos técnicos
  subjacentes.

## 4. Dashboards, painéis e identificadores

Utilize títulos de dashboards que descrevam o escopo monitorado e o público-alvo. Os títulos dos painéis devem
identificar a medição, o status ou a decisão apoiada. Acrescente um qualificador quando necessário para distinguir
valores atuais, taxas, percentis ou detalhamentos. Evite títulos vagos como Graph 1 ou Metric.

Mantenha os identificadores estáveis quando os títulos de exibição mudarem. Não utilize o nome do arquivo JSON, o título
de exibição, o ID atribuído pelo banco de dados e o UID do dashboard como se fossem equivalentes.

| Modelo JSON | Campos de identidade e exibição a distinguir |
|---|---|
| Classic | `uid` identifica o dashboard; `id` é seu ID numérico interno; `title` é o texto de exibição. Os IDs dos painéis identificam painéis dentro do dashboard. |
| V2 Resource | `metadata.name` identifica o recurso em seu namespace e é distinto de `metadata.uid`, atribuído pelo servidor. O título de exibição pertence a `spec.title`; a identidade e as referências dos painéis seguem o esquema do recurso. |

Para novos identificadores controlados pelo projeto, prefira um nome descritivo e estável, como
`lab-02-linux-infrastructure`, após verificar o esquema de destino e os requisitos de unicidade. Preserve os metadados
gerados ao manter uma exportação original como evidência; siga o procedimento suportado de exportação, importação ou
provisionamento ao preparar uma definição implantável.

Dentro de um dashboard, preserve os IDs de painéis e referências como os valores de `refId` das consultas ao alterar
rótulos ou títulos. Antes de alterar a identidade, inspecione links de dashboards, links de painéis, provisionamento,
referências de alertas e automações dependentes.

O repositório contém tanto
[um exemplo JSON Classic](../labs/01-grafana-dashboard-design-fundamentals/dashboards/system_overview.json) quanto
[uma exportação V2 Resource](../labs/01-grafana-dashboard-design-fundamentals/dashboards/grafana-dashboard-design-fundamentals.json).
Não presuma que esses formatos tenham a mesma estrutura de metadados ou que ambos possam ser provisionados com sucesso
em todas as versões do Grafana.

## 5. Variáveis, fontes de dados, tags e legendas

- Atribua às novas variáveis nomes concisos que descrevam a dimensão filtrada, como `environment` ou `hostname`.
  Mantenha o nome da variável estável e utilize um rótulo de exibição legível.
- Não renomeie uma variável sem verificar consultas dependentes, variáveis encadeadas, painéis repetidos e links. Uma
  variável não é um controle de autorização.
- Separe o nome de exibição da fonte de dados de seu tipo e UID. Utilize a referência efetivamente provisionada ou
  configurada nas consultas dos dashboards, em vez de presumir que o nome de exibição seja o UID.
- Utilize um conjunto reduzido de tags significativas, como `grafana`, `monitoring` e `lab-01`. Mantenha tags
  consistentes em dashboards relacionados.
- As legendas devem identificar dimensões relevantes sem repetição desnecessária. Para consultas do Prometheus, uma
  legenda proposta como `{{hostname}}` é apropriada somente quando o resultado contém esse label.

O
[arquivo de provisionamento de fontes de dados do LAB 01](../labs/01-grafana-dashboard-design-fundamentals/provisioning/datasources.yml)
declara `TestData`. Preserve esse nome existente; verifique as referências reais das fontes de dados ao importar ou
provisionar um dashboard.

## 6. Métricas e labels do Prometheus

Para novas métricas personalizadas do Prometheus, prefira um prefixo de domínio ou aplicação, uma grandeza descritiva,
uma unidade base quando aplicável e o sufixo de tipo apropriado. Por exemplo, `lab_http_requests_total` é um contador
ilustrativo de requisições e `lab_http_request_duration_seconds` é uma família ilustrativa de métricas de duração.

- Prefira segundos e bytes como unidades base; expresse uma proporção como proporção e converta-a em porcentagem somente
  quando necessário.
- Utilize `_total` para contadores acumulativos quando apropriado; preserve os sufixos padronizados das séries de
  histogramas ou summaries produzidos pela instrumentação.
- Prefira labels com cardinalidade limitada a métricas separadas para cada host ou status. Evite identificadores sem
  limite, como IDs de requisições individuais, em labels de métricas.
- Preserve exatamente as métricas existentes dos exporters, inclusive maiúsculas e minúsculas. Não normalize
  `node_memory_MemAvailable_bytes` para uma grafia diferente.
- Preserve os nomes e valores reais dos labels nas consultas. Não traduza `job`, `environment`, `hostname`,
  `node-exporter` ou `lab` apenas para localizar a documentação.
- Preserve o esquema original dos dados de SQL, APIs e OpenTelemetry. Aplique as convenções de nomenclatura específicas
  da fonte pertinente, em vez de impor as regras do Prometheus a todas as tecnologias.

A [configuração do LAB 02](../labs/02-linux-infrastructure-dashboard/prometheus/prometheus.yml) define o job
`node-exporter` e os labels `environment="lab"` e `hostname="linux-lab-01"`. A
[referência PromQL](../labs/02-linux-infrastructure-dashboard/queries/promql.pt-BR.md) inclui este seletor existente:

```promql
up{job="node-exporter"}
```

Consulte as
[orientações oficiais de nomenclatura de métricas e labels do Prometheus](https://prometheus.io/docs/practices/naming/)
para novas instrumentações.

## 7. Evidências e registros de revisão

Utilize nomes descritivos e numerados para novas capturas de tela, por exemplo, `01-node-exporter-metrics.png`. Registre
o laboratório, o contexto de teste, a data, a revisão Git analisada e o ID associado do checklist na documentação
correspondente, quando aplicável.

Mantenha os nomes originais das evidências existentes, incluindo `Grafana_LAB01_Clipboard_08-08-2026_01.jpg`. Não
reclassifique evidências históricas como comprovação de uma execução posterior. Remova informações sensíveis antes de
publicar novas evidências.

Utilize os IDs estáveis das verificações e os identificadores de resultado do
[checklist de revisão](dashboard-review-checklist.pt-BR.md), como `B-02`, `H-01`, `PASS`, `FAIL`, `PENDING` e `N/A`. Um
identificador ou nome de arquivo não comprova que uma verificação foi aprovada.

## 8. Compatibilidade e revisão de alterações

Antes de introduzir ou alterar um nome:

- Verifique a unicidade e as regras de nomenclatura ou o esquema da ferramenta pertinente.
- Busque referências em JSON, consultas, provisionamento, links, documentação e automações.
- Atualize as referências dependentes em conjunto quando uma migração for necessária; verifique o comportamento
  resultante no ambiente-alvo.
- Preserve a navegação em inglês e português brasileiro e o significado dos identificadores técnicos compartilhados.
- Registre o escopo, os artefatos afetados, o impacto na compatibilidade e as evidências da revisão.

A consistência de nomenclatura, isoladamente, não comprova a validade operacional. Aplique o
[checklist de revisão](dashboard-review-checklist.pt-BR.md) antes de declarar a validação.

## 9. Referências

- [Arquitetura do repositório](repository-architecture.pt-BR.md)
- [Diretrizes de engenharia de dashboards](dashboard-design-guidelines.pt-BR.md)
- [Modelos JSON de dashboards do Grafana](https://grafana.com/docs/grafana/latest/visualizations/dashboards/build-dashboards/view-dashboard-json-model/)
- [API HTTP de dashboards do Grafana](https://grafana.com/docs/grafana/latest/developer-resources/api-reference/http-api/dashboard/)
- [Nomenclatura de métricas e labels do Prometheus](https://prometheus.io/docs/practices/naming/)
