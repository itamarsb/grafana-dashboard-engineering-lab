# Guia de seleção de visualizações

**Idioma:** [English (US)](visualization-selection-guide.md) | **Português (Brasil)**

## 1. Finalidade e escopo

Este guia complementa as [diretrizes de engenharia de dashboards](dashboard-design-guidelines.pt-BR.md) e amplia a
seleção de painéis introduzida no [LAB 01](../labs/01-grafana-dashboard-design-fundamentals/README.pt-BR.md). O objetivo
é selecionar visualizações conforme a pergunta, a estrutura dos dados e o público-alvo. Os nomes de visualizações do
Grafana permanecem em inglês para facilitar sua localização na interface.

As recomendações abrangem exercícios existentes e futuros. Verifique a versão do Grafana, as capacidades da fonte de
dados e os formatos de entrada suportados antes de aplicar cada visualização. Os exemplos deste guia não comprovam sua
implementação ou validação nos laboratórios.

## 2. Processo de seleção

1. Defina a pergunta, o público-alvo e a ação ou decisão apoiada pelo painel.
2. Identifique se os dados representam um valor atual, uma série temporal, categorias, distribuição, estados,
   localização ou relacionamentos.
3. Confirme a semântica da consulta, unidade, granularidade, agregação e dimensões.
4. Selecione a visualização mais simples capaz de responder à pergunta sem ocultar informações relevantes.
5. Configure títulos, escalas, legendas, reduções, limiares e tratamento de dados ausentes.
6. Verifique o resultado com dados de referência e os critérios aplicáveis do
   [checklist de revisão](dashboard-review-checklist.pt-BR.md).

## 3. Matriz de seleção

| Visualização | Dados adequados | Exemplo de aplicação | Quando evitar |
|---|---|---|---|
| Stat | Um valor reduzido ou status | Disponibilidade atual, utilização de memória mais recente, taxa de requisições | Quando a evolução temporal ou a distribuição for essencial |
| Gauge | Um valor numérico dentro de uma faixa significativa | Utilização de CPU ou capacidade restante com limites justificados | Contagens sem limite definido ou valores sem uma faixa significativa |
| Bar gauge | Valores numéricos comparáveis em relação a uma faixa | Utilização de sistemas de arquivos por ponto de montagem | Unidades incompatíveis, escalas diferentes ou histórico temporal |
| Time series | Medições com timestamps | CPU, vazão de rede, latência de requisições, taxa de erros ao longo do tempo | Categorias não ordenadas ou dados sem timestamps significativos |
| Bar chart | Categorias discretas e valores numéricos comparáveis | Requisições por endpoint ou incidentes por severidade em um período definido | Históricos temporais contínuos densos ou categorias em excesso |
| Table | Linhas com campos detalhados | Host, sistema de arquivos, utilização e bytes disponíveis | Uma tabela numérica densa como única visão geral de uma tendência |
| Pie chart | Partes não negativas e mutuamente exclusivas de um todo | Participação das requisições por classe de resposta em um período definido | Porcentagens independentes, categorias sobrepostas, valores negativos ou comparações próximas que exigem precisão |
| Histogram | Distribuição de observações numéricas em intervalos de valores | Distribuição das durações de requisições individuais | Valores previamente agregados por média apresentados como distribuição das requisições individuais |
| Heatmap | Distribuição em intervalos de valores ao longo do tempo | Mudanças na distribuição da latência de requisições | Uma única tendência escalar ou matriz sem interpretação significativa dos intervalos |
| State timeline | Estados discretos com instantes de transição ou intervalos | Disponibilidade de hosts ou transições de estado de serviços | Medições numéricas contínuas ou estado inferido em lacunas sem observação |
| Status history | Observações periódicas de estados discretos | Resultados recorrentes de verificações de saúde de hosts | Valores contínuos ou durações exatas de transição não capturadas pela amostragem |
| Geomap | Dados geoespaciais com localizações válidas | Disponibilidade de instalações ou indicadores regionais de rede | Dados sem significado geográfico ou coordenadas confiáveis |
| XY chart | Pares de coordenadas numéricas | Relação entre carga e latência de observações pareadas | Tendência temporal mais bem representada por Time series ou medições não relacionadas e não pareadas |
| Logs | Registros de log com timestamp e contexto | Erros de aplicação e identificadores de requisições relacionadas | Indicadores agregados de saúde sem necessidade de inspecionar eventos individuais |
| Traces | Dados de traces e spans com relacionamentos | Caminho de uma requisição, durações de spans, investigação de dependências | Uma métrica agregada de latência sem dados de traces |
| Node graph | Nós e arestas com relacionamentos significativos | Dependências de serviços obtidas de dados de grafo suportados | Topologia inferida apenas de métricas não relacionadas ou contagens de traces |
| Text | Texto explicativo ou marcação suportada | Finalidade do dashboard, definições de métricas, referências a runbooks | Substituição de status mensurável por uma afirmação mantida manualmente |

## 4. Distinções importantes

### 4.1 Stat, Gauge e Bar gauge

Um Stat responde rapidamente a uma pergunta sobre um valor reduzido. Documente se a redução representa o último valor, a
média, o máximo ou outra operação. Um Gauge acrescenta a relação com uma faixa significativa. Bar gauge é útil para
comparar várias grandezas com escala e unidade compatíveis. Um valor reduzido não substitui uma série temporal quando
picos ou mudanças são importantes.

### 4.2 Time series, Bar chart e Pie chart

Utilize Time series para preservar a ordem temporal e Bar chart para comparar categorias discretas. Prefira barras a
setores quando diferenças pequenas ou comparações precisas forem importantes. Em barras que representam magnitude por
comprimento, utilize uma origem zero, salvo uma justificativa explícita e claramente comunicada. Não empilhe séries
sobrepostas como se representassem partes aditivas.

### 4.3 Histogram, Heatmap e percentis

Histogram representa uma distribuição em intervalos de valores; Heatmap permite acompanhar distribuições ao longo do
tempo. Diferencie observações brutas de dados previamente agrupados em buckets. Em histogramas clássicos do Prometheus,
as séries com sufixo `_bucket` são cumulativas por limite superior; preserve os limites e use a configuração de consulta
e formato apropriada para evitar contagem duplicada. Não construa uma distribuição de requisições individuais a partir
de médias por intervalo.

Um gráfico temporal de P50, P95 e P99 é uma visão complementar, não uma distribuição completa. Identifique o percentil,
a unidade e a janela de observação. Não calcule a média de percentis de grupos distintos para obter um percentil global.

### 4.4 State timeline e Status history

Escolha State timeline quando o interesse está nas transições e intervalos de estados. Escolha Status history quando a
sequência de observações discretas periódicas é a informação principal. Defina mapeamentos de valores, o significado de
cada estado e o comportamento em lacunas de coleta. A resolução da coleta limita a precisão do instante de transição;
ausência de amostra não equivale automaticamente a falha nem a sucesso.

### 4.5 Geomap, XY chart, Logs, Traces e Node graph

Utilize Geomap somente com localização válida e granularidade geográfica pertinente. Utilize XY chart para pares de
observações comparáveis; associação visual não comprova causalidade. Logs e Traces apoiam a investigação de eventos e
requisições quando os dados correspondentes estão disponíveis. Node graph exige nós e arestas com relacionamentos
definidos, não uma topologia presumida. Não exponha coordenadas sensíveis, identificadores pessoais ou conteúdo
confidencial em dashboards públicos.

## 5. Exemplos de aplicação no LAB 02

As sugestões abaixo utilizam consultas da
[referência PromQL do LAB 02](../labs/02-linux-infrastructure-dashboard/queries/promql.pt-BR.md). São propostas de
design, não evidências de painéis já construídos.

| Pergunta ou indicador | Visualização sugerida | Consulta de referência | Consideração |
|---|---|---|---|
| Disponibilidade atual | Stat | `up{job="node-exporter"}` | Última amostra por host; 1 significa sucesso da coleta, não disponibilidade integral do serviço. |
| Histórico da utilização de CPU | Time series | Consulta 7 | Porcentagem ao longo do tempo; utilize uma janela de taxa consistente e diferencie hosts. |
| Utilização atual de memória | Gauge ou Stat | Consulta 20 | Utilize 0–100 para a porcentagem retornada pela consulta; justifique qualquer limiar. |
| Comparação de sistemas de arquivos | Bar gauge ou Table | Consultas 27–30 | Compare a utilização com a mesma unidade e identifique cada ponto de montagem. |
| Histórico de vazão de rede | Time series | Consultas 40–43 | Escolha bytes/s ou bits/s de forma consistente; diferencie recepção e transmissão. |

## 6. Configuração e prevenção de erros

- Verifique a saída da consulta antes de alterar a aparência do painel; opções de exibição não corrigem cálculos
  incorretos.
- Utilize unidades e escalas consistentes. Diferencie proporções de 0–1 e porcentagens de 0–100.
- Documente janelas temporais, funções de redução e significado dos agrupamentos. Não combine dados incompatíveis apenas
  para preencher um gráfico.
- Utilize cores com significado consistente e rótulos legíveis; não dependa exclusivamente de cores para indicar status.
- Preserve dados ausentes, valores zero e erros de consulta como condições distintas. Verifique o comportamento em
  lacunas, dados desatualizados e mudanças de estado.
- Limite a cardinalidade, o número de categorias e a densidade de séries conforme a pergunta e a capacidade do ambiente.
  Meça o desempenho antes de afirmar uma melhoria.

## 7. Revisão e evidências

Aplique os critérios B-01 a B-08, C-01 a C-05 e D-01 a D-05 do
[checklist de revisão](dashboard-review-checklist.pt-BR.md), conforme o escopo. Verifique a compatibilidade de formatos
de dados, a apresentação de valores conhecidos e o comportamento nos casos de fronteira. Registre consultas, unidades,
configurações, versões, condições de teste e evidências associadas. A existência de um tipo de painel ou de uma captura
de tela não comprova a precisão das métricas.

## 8. Referências

- [Princípios de dashboards executivos](executive-dashboard-principles.pt-BR.md)
- [Diretrizes de engenharia de dashboards](dashboard-design-guidelines.pt-BR.md)
- [Convenções de nomenclatura](naming-conventions.pt-BR.md)
- [Roadmap do projeto](../roadmap.pt-BR.md)
- [Visualizações do Grafana](https://grafana.com/docs/grafana/latest/visualizations/panels-visualizations/visualizations/)
- [Introdução a histogramas e heatmaps](https://grafana.com/docs/grafana/latest/fundamentals/intro-histograms/)
- [Opções padrão do Grafana](https://grafana.com/docs/grafana/latest/visualizations/panels-visualizations/configure-standard-options/)
