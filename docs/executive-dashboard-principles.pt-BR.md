# Princípios de dashboards executivos

**Idioma:** [English (US)](executive-dashboard-principles.md) | **Português (Brasil)**

## 1. Finalidade e escopo

Dashboards executivos transformam dados operacionais e de negócio confiáveis em informações que apoiam decisões sobre
qualidade de serviço, riscos, capacidade, investimentos e prioridades. Devem tornar compreensíveis as implicações das
medições técnicas, sem eliminar a possibilidade de investigar as evidências subjacentes.

Este guia complementa as [diretrizes de engenharia de dashboards](dashboard-design-guidelines.pt-BR.md) e apoia os
exercícios planejados no [roadmap](../roadmap.pt-BR.md), especialmente os LABs 03, 18 e 19–22. Suas recomendações e
exemplos descrevem práticas de design pretendidas, não funcionalidades implementadas ou validadas.

## 2. Público-alvo e decisões

Projete o dashboard em torno das decisões de seu público-alvo, não da quantidade de métricas disponíveis.

| Público-alvo | Decisão principal | Contexto útil |
|---|---|---|
| Gestor operacional | Qual problema exige intervenção ou escalonamento? | Serviço afetado, exceções atuais, responsável, impacto operacional |
| Gestor técnico | Onde melhorar capacidade, confiabilidade ou esforço de engenharia? | Tendências, gargalos, dependências, margem de capacidade dos recursos |
| CIO ou diretor de tecnologia | Onde priorizar investimentos e mitigação de riscos? | Serviços críticos, objetivos de confiabilidade, custos, riscos de capacidade |
| Conselho de administração | Quais riscos estratégicos ou trade-offs exigem decisão? | Impacto no negócio, exceções relevantes, tendências, recomendações |
| Cliente | O nível de serviço acordado está sendo entregue? | Escopo contratual, período de análise, desempenho do serviço, incidentes significativos |

Utilize diferentes níveis de detalhamento para diferentes públicos. Sempre que possível, reutilize definições e fontes
de dados verificadas, em vez de criar versões concorrentes do mesmo indicador. Visões voltadas a clientes devem
respeitar o escopo contratual, a confidencialidade e a autorização.

## 3. Hierarquia da informação e narrativa executiva

Uma visão executiva deve responder a quatro perguntas em sequência:

1. Qual é a situação atual?
2. Como ela se compara à meta, ao período anterior ou à linha de base aprovada?
3. Qual risco, exceção ou impacto relevante exige atenção?
4. Qual ação ou decisão é recomendada e quem é responsável?

Posicione o contexto do relatório e os KPIs mais importantes próximos ao topo, seguidos de tendências, exceções e ações.
Forneça links para dashboards técnicos mais detalhados e relatórios de apoio, quando apropriado.

O LAB 21 propõe cinco a oito indicadores como exercício deliberado de simplificação. Trate isso como uma escolha de
design daquele laboratório, não como limite universal. Remova indicadores que não apoiem decisões; não oculte exceções
críticas para atender a uma meta de quantidade de painéis.

Utilize linguagem clara, unidades consistentes, comparações significativas e períodos de análise explícitos. Selecione
painéis conforme o [guia de seleção de visualizações](visualization-selection-guide.pt-BR.md).

## 4. Seleção e definição de KPIs

Um indicador-chave de desempenho (Key Performance Indicator — KPI) é uma medida selecionada porque informa o progresso
em relação a um objetivo definido. Nem toda métrica disponível é um KPI.

Documente cada KPI antes de apresentá-lo aos responsáveis pela tomada de decisões:

| Campo de definição | Contexto necessário |
|---|---|
| Nome e finalidade | O que é medido e qual decisão apoia |
| Escopo | Serviço, população, ambiente e exclusões aplicáveis |
| Cálculo | Fórmula, numerador, denominador, agregação e unidade, conforme aplicável |
| Fonte e atualidade | Fonte de dados de referência, frequência de coleta, última atualização válida |
| Período de análise | Janela temporal, fuso horário e linha de base de comparação |
| Meta e direção | Objetivo aprovado, critérios de atenção e se valores maiores ou menores são preferíveis |
| Responsabilidade | Responsável, fluxo de escalonamento e resposta esperada |
| Limitações | Dados ausentes, premissas, lacunas de cobertura e incerteza |

Utilize a mesma definição de KPI nas visões técnica, executiva e de clientes, a menos que uma diferença documentada de
escopo ou cálculo exija um indicador distinto. Não redefina silenciosamente um KPI entre períodos de análise.

## 5. Confiabilidade e indicadores de nível de serviço

Mantenha os conceitos a seguir distintos:

- SLI (Service Level Indicator): indicador quantitativo de um aspecto especificado do comportamento do serviço.
- SLO (Service Level Objective): objetivo para um SLI em uma janela de medição definida.
- SLA (Service Level Agreement): acordo que especifica compromissos de serviço e termos ou consequências aplicáveis.

Um sinal de infraestrutura, como uma coleta bem-sucedida do Prometheus, indica a acessibilidade do alvo de
monitoramento, não necessariamente a disponibilidade do serviço para o usuário final.

Para um SLI de disponibilidade baseado em requisições, uma definição ilustrativa é apresentada abaixo. As fórmulas
permanecem em inglês para facilitar a correspondência entre idiomas: disponibilidade, quantidade permitida de
requisições inadequadas e porcentagem consumida do orçamento de erros.

```text
Availability (%) = 100 × good eligible requests / eligible requests
Allowed bad requests = eligible requests × (1 − SLO fraction)
Error budget consumed (%) = 100 × bad eligible requests / allowed bad requests
```

Esse modelo pressupõe que cada requisição elegível seja classificada como adequada ou inadequada, que a mesma população
e janela sejam utilizadas em todos os cálculos e que a meta seja expressa como fração entre zero e um. Se um denominador
for zero ou a cobertura necessária estiver ausente, apresente o resultado como indefinido ou indisponível, em vez de
zero ou sucesso. A disponibilidade baseada em tempo utiliza um denominador diferente e não deve ser combinada com a
disponibilidade baseada em requisições sem uma definição explícita.

Apresente o SLI observado, a meta, o orçamento restante quando aplicável, a janela de medição e as exceções relevantes.
Diferencie uma meta ilustrativa de laboratório de um SLO interno aprovado ou SLA contratual. Relatórios contratuais
devem seguir o acordo real, incluindo regras de medição e exclusões.

## 6. Capacidade, custo, risco e impacto no negócio

| Dimensão | Indicador executivo útil | Limite de interpretação |
|---|---|---|
| Confiabilidade | Disponibilidade em relação ao objetivo, tendência de incidentes, consumo do orçamento de erros | Utilize a população de serviços e a janela de medição definidas. |
| Capacidade | Margem de capacidade disponível, tendência de utilização, projeção de esgotamento | Diferencie utilização observada de previsões; informe premissas e incertezas. |
| Custo | Custo realizado, desvio em relação ao orçamento, custo por unidade definida | Utilize moeda, período, escopo de alocação e base contábil comparáveis. |
| Energia | Consumo de energia, demanda, custo estimado de eletricidade | Diferencie kWh de kW; custos estimados exigem tarifas e premissas documentadas. |
| Risco | Exceções relevantes, serviços críticos expostos, situação da mitigação | Utilize critérios documentados de probabilidade e impacto; evite precisão sem fundamento. |
| Impacto no negócio | Clientes afetados, transações malsucedidas, tempo de serviço perdido | Utilize dados de negócio corroborados; diferencie impacto medido de estimativas. |

Não infira perda de receita exclusivamente a partir de latência, utilização de CPU ou contagens de erros. Qualquer
modelo de impacto financeiro exige uma relação documentada, premissas e dados de origem pertinentes. Da mesma forma, uma
tendência de capacidade de infraestrutura não garante uma data futura de esgotamento.

Um índice composto de saúde, como proposto no LAB 03, exige definições documentadas dos componentes, normalização,
pesos, comportamento na ausência de dados e interpretação. Apresente exceções críticas separadamente para que uma média
não oculte uma falha grave. Não atribua pesos sem documentação nem apresente um índice ilustrativo como padrão de
negócio estabelecido.

## 7. Comparação e agregação

Compare ambientes ou períodos somente quando suas definições de medição, escopo, unidades e cargas de trabalho forem
suficientemente comparáveis. Explique diferenças relevantes, como composição dos serviços, tráfego, capacidade, moeda e
cobertura de coleta.

- Diferencie variação em pontos percentuais de variação percentual relativa.
- Agregue a disponibilidade baseada em requisições a partir das contagens de requisições adequadas e elegíveis; não
  calcule uma média não ponderada das porcentagens dos serviços, a menos que a ponderação igual seja um requisito
  explícito.
- Não calcule a média dos valores de latência P95 ou P99 para obter um percentil global; calcule o percentil a partir de
  uma distribuição combinada apropriada.
- Diferencie totais de taxas, custos realizados de estimativas e valores observados de previsões.
- Informe explicitamente dados ausentes ou desatualizados e não exclua silenciosamente os serviços afetados de um
  resultado geral.

Para dashboards de benchmarking, como o LAB 22, informe os ambientes comparados, as condições de teste, o período de
medição e as limitações. Uma recomendação deve decorrer de evidências comparáveis, não de um gráfico visualmente
atraente.

## 8. Painel executivo ilustrativo de indicadores

O exemplo sintético a seguir demonstra apresentação e interpretação. Todos os valores e metas são fictícios e nenhum
representa resultado medido de laboratório, compromisso contratual ou recomendação para uma organização real.

| KPI | Atual | Meta ilustrativa | Período anterior | Interpretação |
|---|---:|---:|---:|---|
| Disponibilidade por requisições | 99,92% | 99,90% | 99,95% | Acima da meta; redução de 0,03 ponto percentual |
| Latência P95 de requisições | 240 ms | Máximo de 300 ms | 210 ms | Dentro da meta; mais lenta que no período anterior |
| Utilização de armazenamento | 78% | Máximo de 75% | 70% | Acima do limite ilustrativo; revisar tendência de capacidade |
| Custo operacional mensal | 9.400 CU | Orçamento de 10.000 CU | 9.100 CU | Abaixo do orçamento; aumento de 300 CU |
| Incidentes significativos | 2 | No máximo 1 | 1 | Acima do limite ilustrativo; revisar causas dos incidentes |

CU designa uma unidade monetária fictícia. Considere períodos de análise completos e comparáveis, bem como definições
equivalentes, para este exemplo. O painel de indicadores não comprova significância estatística, tendências futuras ou
causas-raiz.

Um resumo executivo útil destacaria a exceção de capacidade de armazenamento e a quantidade de incidentes, reconheceria
a deterioração da latência e da disponibilidade apesar do cumprimento de suas metas e recomendaria uma revisão de
capacidade e incidentes com responsáveis designados e datas de acompanhamento. Evite afirmar uma causa-raiz ou impacto
financeiro não demonstrado pelos dados.

## 9. Governança, revisão e evidências

Atribua um responsável a cada KPI e documente sua definição, fonte, frequência de atualização e meta aprovada. Registre
alterações de fórmulas, metas e escopo no controle de versão e comunique mudanças que afetem comparações históricas.

Antes de apresentar um dashboard como validado:

- Verifique o público-alvo, a decisão e as definições dos indicadores.
- Concilie valores representativos com fontes de referência, utilizando períodos e dimensões correspondentes.
- Confirme que metas, comparações e interpretações são justificadas, inclusive nos casos de dados ausentes.
- Revise legibilidade, acessibilidade, controles de acesso e confidencialidade para o público-alvo.
- Registre a revisão Git analisada, evidências, limitações e ações pendentes.

Aplique os critérios pertinentes do [checklist de revisão de dashboards](dashboard-review-checklist.pt-BR.md),
especialmente A-01 a A-04, B-01 a B-08, C-01 a C-05, D-01 a D-05 e F-01 a F-04. Não marque verificações não executadas
como `PASS`. Um dashboard visualmente bem elaborado não comprova, por si só, a correção dos cálculos nem a validação
operacional.

## 10. Documentação relacionada

- [Template de resumo executivo](../templates/executive-summary-template.pt-BR.md)
- [Arquitetura do repositório](repository-architecture.pt-BR.md)
- [Diretrizes de engenharia de dashboards](dashboard-design-guidelines.pt-BR.md)
- [Guia de seleção de visualizações](visualization-selection-guide.pt-BR.md)
- [Convenções de nomenclatura](naming-conventions.pt-BR.md)
- [Checklist de revisão de dashboards](dashboard-review-checklist.pt-BR.md)
- [Roadmap do projeto](../roadmap.pt-BR.md)
