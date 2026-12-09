# Diretrizes de engenharia de dashboards

**Idioma:** [English (US)](dashboard-design-guidelines.md) | **Português (Brasil)**

## 1. Finalidade e escopo

Este guia estabelece recomendações de design para os dashboards operacionais, técnicos, executivos e voltados a clientes
do Grafana Dashboard Engineering Lab. Ele amplia os seis princípios de design introduzidos no
[LAB 01](../labs/01-grafana-dashboard-design-fundamentals/README.pt-BR.md) e prepara para os exercícios do
[roadmap do projeto](../roadmap.pt-BR.md).

Estas são diretrizes de design e revisão, não evidências de que todos os laboratórios as implementam. Aplique-as
progressivamente, conforme o escopo de cada laboratório.

## 2. Público-alvo e decisão

Utilize o [template de requisitos de dashboards](../templates/dashboard-requirements-template.pt-BR.md) para registrar o
escopo pretendido, definições de indicadores, requisitos funcionais e não funcionais e critérios de aceitação antes da
implementação, quando aplicável.

Defina o público-alvo, a pergunta que o dashboard deve responder, a decisão ou ação que ele apoia e o horizonte temporal
relevante antes de selecionar métricas ou construir painéis.

| Público-alvo | Pergunta principal | Informações típicas |
|---|---|---|
| Operações | O que está falhando ou requer atenção agora? | Saúde atual, erros, utilização, recursos afetados |
| Gestão técnica | Onde estão os gargalos e riscos de capacidade? | Tendências, dependências, saturação de recursos, comparações |
| Executivos | Qual é o impacto, o risco ou o progresso em relação aos objetivos? | Indicadores-chave, tendências, exceções, impacto no negócio |
| Clientes | O nível de serviço acordado está sendo entregue? | Disponibilidade, desempenho, incidentes relevantes, período do relatório |

Cada painel deve responder a uma pergunta específica. Remova painéis que não contribuam para a decisão pretendida. Não
equipare uma métrica técnica a um impacto no negócio sem uma relação documentada.

## 3. Hierarquia da informação e layout

Organize as informações da visão geral aos detalhes:

1. Contexto: finalidade do dashboard, ambiente ou serviço selecionado e intervalo de tempo.
2. Saúde: indicadores de status e exceções mais importantes.
3. Tendências: mudanças no desempenho, na utilização ou no comportamento dos serviços.
4. Detalhes: desdobramentos por recurso, rota ou outra dimensão relevante.

Agrupe painéis relacionados em linhas, alinhe suas bordas e utilize tamanhos consistentes para indicadores comparáveis.
Mantenha as informações críticas próximas ao topo. Evite densidade excessiva, painéis decorativos e gráficos
redundantes. Verifique a legibilidade no tamanho de tela esperado.

## 4. Seleção de visualizações

Selecione a visualização de acordo com a pergunta e a estrutura dos dados, não com sua aparência.

| Pergunta | Visualização no Grafana | Consideração de design |
|---|---|---|
| Qual é o valor ou status atual? | Stat | Apresente a unidade e o contexto temporal. |
| Quão próximo o valor está de um limite relevante? | Gauge | Defina a faixa e limiares justificados. |
| Como vários valores se comparam? | Bar gauge | Utilize unidades e escalas comparáveis. |
| Como o valor mudou ao longo do tempo? | Time series | Utilize um intervalo de tempo e uma resolução relevantes. |
| Quais são os valores detalhados? | Table | Selecione colunas, ordenação e unidades relevantes. |
| Como um todo se divide entre categorias? | Pie chart | Utilize partes não negativas do mesmo todo e poucas categorias. |

Evite gráficos de setores para valores independentes, categorias sobrepostas ou tendências temporais. Não utilize um
Gauge quando não houver uma faixa ou um limite significativo. Utilize os nomes reais dos painéis do Grafana nas
instruções dos laboratórios quando ajudarem o leitor a localizar controles da interface.

## 5. Semântica das métricas, unidades e tempo

Verifique o significado e a origem de cada métrica antes de projetar o painel. Documente a agregação, as dimensões, a
janela temporal e a unidade sempre que afetarem a interpretação.

- Utilize títulos informativos, como CPU Usage (utilização de CPU), HTTP Request Rate (taxa de requisições HTTP) ou API
  Response Time (tempo de resposta da API).
- Diferencie contadores de gauges. Para contadores do Prometheus, utilize uma taxa ou um incremento apropriado em um
  intervalo documentado, em vez de tratar o valor acumulado bruto como uma taxa instantânea.
- Diferencie uma porcentagem na escala de 0–100 de uma proporção na escala de 0–1. Evite multiplicar por 100 tanto na
  consulta quanto na visualização.
- Diferencie bytes de bits, unidades de armazenamento SI de IEC e segundos de milissegundos. Configure a unidade de
  exibição conforme a saída da consulta.
- Utilize intervalos de tempo e janelas de agregação consistentes nas comparações. Informe o fuso horário quando afetar
  a interpretação.
- Preserve a distinção entre zero, dados ausentes, dados desatualizados e erros de consulta. Não substitua medições
  ausentes por zero, a menos que a semântica da métrica justifique essa substituição.

Para a latência em percentis, identifique o percentil e a janela de observação; não calcule a média de percentis de
grupos distintos como se fossem aditivos.

Consulte a [referência PromQL do LAB 02](../labs/02-linux-infrastructure-dashboard/queries/promql.pt-BR.md) para
exemplos de consultas de infraestrutura Linux.

## 6. Limiares, cores e acessibilidade

Os limiares devem representar um limite operacional documentado, uma restrição de capacidade, um objetivo de serviço ou
um exemplo de laboratório claramente identificado. Especifique a direção do risco e o fundamento de cada limiar. Valores
mais altos nem sempre são piores: utilização elevada de CPU e espaço de armazenamento disponível reduzido são casos
diferentes.

Utilize significados visuais consistentes para condições normais, de alerta e críticas. Não dependa exclusivamente de
vermelho e verde: inclua rótulos, valores ou outros sinais distinguíveis. Mantenha contraste legível e evite cores
desnecessárias. Utilize a mesma escala e semântica de cores ao comparar painéis equivalentes.

A cor de um limiar não é uma regra de alerta. Um limiar ilustrativo não é um SLO ou SLA de produção. Valide o
comportamento nos limites antes de apresentar um limiar como critério de aceitação.

## 7. Variáveis, navegação e acesso aos dados

Utilize variáveis para selecionar ambientes, hosts, regiões ou serviços de forma relevante. Forneça nomes claros e
valores padrão apropriados. Verifique seleções de valor único, múltiplos valores e All (todos), quando suportadas, e
teste seleções vazias.

Utilize links de dashboards, links de dados ou referências a runbooks para apoiar a investigação quando pertinente.
Preserve o intervalo de tempo e o contexto pretendidos durante a navegação. Verifique se os links apontam para destinos
existentes.

Aplique controles de acesso na fonte de dados ou no limite do serviço apropriado; uma variável de dashboard não é um
controle de autorização. Nunca incorpore credenciais, tokens ou dados sensíveis de clientes em dashboards exportados ou
evidências públicas.

## 8. Custo das consultas e desempenho dos dashboards

Escolha frequências de atualização adequadas ao intervalo de coleta e às necessidades do público-alvo. Evite intervalos
de tempo desnecessariamente amplos, agrupamentos de alta cardinalidade, consultas sem limites e painéis repetidos que
gerem carga excessiva de consultas.

Comece com um escopo limitado e inspecione o impacto de cada painel, variável, transformação ou fonte de dados
adicional. Meça os tempos de consulta e carregamento do dashboard sob uma carga representativa antes de afirmar
melhorias de desempenho. Este guia não impõe uma meta universal de latência nem um limite de quantidade de painéis.

## 9. Revisão, evidências e controle de versão

Antes de classificar um dashboard como validado, verifique os critérios aplicáveis no laboratório em execução:

- Os painéis respondem às perguntas pretendidas e utilizam as fontes de dados corretas.
- Consultas, unidades, janelas de agregação e limiares correspondem ao significado documentado.
- Casos normais, de fronteira e de ausência de dados são distinguíveis.
- Variáveis, navegação e permissões se comportam conforme o esperado.
- Layout, rótulos, cores e legendas permanecem legíveis para o público-alvo.
- O JSON exportado do dashboard pode ser revisado e reproduzido com a configuração documentada.

Armazene as definições revisadas dos dashboards no diretório `dashboards/` do laboratório, exemplos de consultas em
`queries/`, quando aplicável, e capturas de tela relevantes em `images/`. Mantenha segredos e informações sensíveis fora
do Git. Registre as condições em que a validação foi realizada e identifique as verificações que permanecem pendentes.

Um arquivo JSON ou um design planejado, isoladamente, não comprova a validação operacional.

## 10. Documentação relacionada

- [Princípios de dashboards executivos](executive-dashboard-principles.pt-BR.md)
- [Guia de seleção de visualizações](visualization-selection-guide.pt-BR.md)
- [Convenções de nomenclatura](naming-conventions.pt-BR.md)
- [Checklist de revisão de dashboards](dashboard-review-checklist.pt-BR.md)
- [Arquitetura do repositório](repository-architecture.pt-BR.md)
- [LAB 01 — Fundamentos de design de dashboards Grafana](../labs/01-grafana-dashboard-design-fundamentals/README.pt-BR.md)
- [LAB 02 — Dashboard de infraestrutura Linux](../labs/02-linux-infrastructure-dashboard/README.pt-BR.md)
- [Roadmap do projeto](../roadmap.pt-BR.md)
