# Resumo executivo — LAB NN

**Idioma:** [English (US)](executive-summary-template.md) | **Português (Brasil)**

<!-- Instruções do template: Copie para labs/NN-laboratory-name/executive-summary.pt-BR.md e a versão em inglês para
executive-summary.md. Substitua os campos entre colchetes, remova estas instruções e atualize os links de idioma para os
nomes reais dos arquivos. Ajuste os links do repositório iniciados por ../docs/ ou ../roadmap.pt-BR.md para ../../docs/
ou ../../roadmap.pt-BR.md. Aponte os links para outros templates para ../../templates/ seguido do nome original do
template correspondente. Mantenha definições de indicadores, valores, unidades, decisões e referências de evidências
equivalentes nos dois idiomas. Remova seções irrelevantes somente quando a exclusão for justificada. -->

## 1. Contexto do relatório

| Campo | Valor |
|---|---|
| Laboratório / dashboard | [LAB NN / título e identificador] |
| Público-alvo | [Gestão, CIO, conselho ou cliente] |
| Período de análise / fuso horário | [Início, fim e fuso horário] |
| Linha de base de comparação | [Período anterior comparável ou linha de base aprovada] |
| Data de corte dos dados / última atualização válida | [Timestamp e cobertura] |
| Responsável pelo relatório / revisor | [Funções responsáveis] |
| Revisão dos requisitos / revisão Git | [Linha de base aprovada e SHA do commit] |
| Estado dos dados e da validação | [Medidos ou sintéticos; escopo revisado e limitações] |

Este template é um documento de apoio à decisão não preenchido, não um relatório operacional, demonstração financeira ou
registro de aceitação. Utilize os [princípios de dashboards executivos](../docs/executive-dashboard-principles.pt-BR.md)
como referência de design. Identifique explicitamente dados sintéticos, estimativas, afirmações não verificadas e
medições indisponíveis.

## 2. Visão geral executiva

Redija um resumo conciso em linguagem clara, respondendo às seguintes perguntas:

- **Situação atual:** [Qual é a situação geral do serviço ou negócio dentro do escopo medido?]
- **Comparação:** [Como ela difere da meta acordada ou linha de base comparável?]
- **Exceção relevante:** [Qual risco, desvio ou impacto exige atenção?]
- **Decisão solicitada:** [Qual ação ou decisão é recomendada e por quem?]

Priorize as exceções relevantes e a decisão necessária. Não classifique a situação geral como saudável quando evidências
críticas estiverem ausentes. Se utilizar um índice composto de saúde, referencie seus componentes documentados, pesos,
normalização e tratamento de dados ausentes.

## 3. Painel de KPIs estratégicos

Utilize indicadores definidos no registro de requisitos, seguindo o
[template de requisitos de dashboards](dashboard-requirements-template.pt-BR.md). Inclua somente KPIs que apoiem a
decisão pretendida; mantenha as exceções críticas visíveis.

| ID / nome do KPI | Atual | Meta / direção | Linha de base | Variação | Avaliação | Evidência / fonte |
|---|---|---|---|---|---|---|
| KPI-01 / [Indicador] | [Não medido] | [Meta aprovada ou não definida] | [Indisponível] | [Não calculada] | `NOT_ASSESSED` | [Referência à definição e evidência] |

Utilize o vocabulário de avaliação proposto a seguir para este relatório. Ele descreve o desempenho dos KPIs, não os
resultados de QA nem o estado de desenvolvimento do laboratório.

| Avaliação | Significado |
|---|---|
| `ON_TARGET` | Uma observação válida satisfaz a meta documentada. |
| `AT_RISK` | Uma condição de alerta antecipado documentada foi atingida. |
| `OFF_TARGET` | Uma observação válida não satisfaz a meta documentada. |
| `NOT_ASSESSED` | Sem observação válida, meta acordada ou contexto suficiente para avaliação. |

Ao atribuir uma única avaliação, utilize `NOT_ASSESSED` se os dados necessários ou a meta acordada estiverem
indisponíveis; caso contrário, priorize `OFF_TARGET` sobre `AT_RISK` e `AT_RISK` sobre `ON_TARGET`. Registre a direção
da tendência independentemente da avaliação da meta. Um indicador pode cumprir sua meta enquanto se deteriora.
Especifique a unidade e se a variação é absoluta, relativa ou em pontos percentuais. Aplique critérios de alerta somente
quando documentados; não invente metas ou limiares. Identifique valores indisponíveis explicitamente, em vez de
substituí-los por zero. Evite calcular médias de porcentagens de serviços ou percentis sem um método válido de
agregação.

## 4. Confiabilidade e desempenho dos níveis de serviço

| Serviço / SLI | Base de medição e período | Valor observado | SLO ou meta contratual | Orçamento de erros / exceção | Evidência |
|---|---|---|---|---|---|
| [Serviço e SLI] | [População, elegibilidade, denominador, janela] | [Não medido] | [Tipo e definição da meta] | [Não avaliado] | [Fonte ou ID da evidência] |

Resuma disponibilidade, latência, taxa de erros, incidentes significativos e consumo do orçamento de erros, quando
aplicáveis. Diferencie SLI, SLO e SLA. Uma coleta bem-sucedida de um exporter não comprova disponibilidade para o
usuário final. Utilize regras de elegibilidade e janelas de medição consistentes; um denominador indefinido ou a
ausência de cobertura necessária deve ser reportado como indisponível. Para conclusões contratuais, utilize o acordo
real e suas exclusões, não limiares ilustrativos de laboratório.

[Explique desvios relevantes, impacto medido nos usuários e limitações na interpretação dos níveis de serviço.]

## 5. Capacidade, custos e energia

| Dimensão / indicador | Valor observado e período | Limite / orçamento | Tendência ou desvio | Interpretação / limitações |
|---|---|---|---|---|
| Capacidade | [Utilização e margem disponível] | [Limite documentado] | [Variação comparável] | [Risco observado; premissas de previsão, se utilizadas] |
| Custo | [Custo realizado ou estimado e moeda] | [Orçamento aprovado, se existente] | [Desvio comparável] | [Base de alocação e contábil] |
| Energia | [Consumo em kWh ou demanda em kW] | [Objetivo aplicável] | [Variação comparável] | [Base de medição ou estimativa] |

Separe medições reais de projeções. Uma previsão deve informar seu horizonte, modelo, premissas e incerteza. Compare
custos somente com moeda, período, alocação e base contábil consistentes. Identifique custos estimados de eletricidade e
suas premissas tarifárias. Registre dimensões indisponíveis ou não aplicáveis com justificativas; não invente valores
para preencher a tabela.

## 6. Exceções relevantes, incidentes e impacto no negócio

| Referência | Exceção / incidente | Escopo e período afetados | Impacto medido ou estimativa | Evidência / incerteza |
|---|---|---|---|---|
| [Referência de incidente ou FIND-01] | [Desvio observado] | [Serviços e intervalo afetados] | [Impacto medido, estimativa ou desconhecido] | [Fonte de suporte e limitação] |

Diferencie sintomas técnicos, impacto de negócio verificado e hipóteses. Não deduza perda de receita, clientes afetados
ou causa-raiz apenas de CPU, latência ou contagens de erros. Informe estimativas separadamente, com metodologia e
premissas. Se os dados de impacto no negócio estiverem indisponíveis, declare que o impacto não foi quantificado.

[Destaque exceções que exigem atenção da gestão, incluindo deterioração dentro da meta e lacunas críticas na cobertura
do monitoramento.]

## 7. Riscos e prioridades de mitigação

| ID do risco | Risco / objetivo afetado | Justificativa de probabilidade e impacto | Mitigação / responsável | Evidência e incerteza residual |
|---|---|---|---|---|
| RISK-01 | [Evento adverso potencial e objetivo] | [Critérios documentados ou não avaliado] | [Mitigação proposta e função responsável] | [Fonte, premissas, risco remanescente] |

Utilize o namespace de identificadores `RISK-` proposto para riscos. Um risco descreve dano futuro potencial;
diferencie-o de um apontamento observado, incidente ou falha confirmada. Priorize conforme critérios documentados de
probabilidade e impacto. Não atribua probabilidades numéricas ou pontuações de severidade sem fundamento. Inclua riscos
de segurança e confidencialidade quando pertinentes, sem divulgar detalhes sensíveis a públicos não autorizados.

## 8. Recomendações e decisão solicitada

| ID da decisão | Ação recomendada e alternativas | Justificativa / KPI ou risco de suporte | Trade-offs / restrições | Responsável pela decisão / estado |
|---|---|---|---|---|
| DEC-01 | [Decisão proposta e alternativas] | [Referência ao indicador, apontamento ou risco] | [Custo, esforço, incerteza ou dependências] | [Função responsável / pendente] |

Informe a decisão recomendada, por que ela é importante agora, alternativas viáveis (incluindo adiamento quando
apropriado) e o benefício ou redução de risco esperados. Identifique as evidências e premissas de cada opção. Não
descreva benefícios esperados como resultados realizados nem uma decisão proposta como aprovada. Para dashboards
comparativos, explique diferenças de medição e limitações antes de recomendar um ambiente em relação a outro.

## 9. Plano de ação e acompanhamento

| ID da ação | Decisão / risco / apontamento relacionado | Ação e critério de sucesso | Responsável | Prazo / próxima revisão | Estado / evidência |
|---|---|---|---|---|---|
| ACT-01 | DEC-01 / RISK-01 | [Ação proposta e resultado verificável] | [Função responsável] | [Data acordada ou pendente] | `PENDING` / [Não coletada] |

Utilize identificadores estáveis `ACT-` para ações de acompanhamento executivo. O valor inicial `PENDING` denota uma
ação não confirmada neste registro, não um resultado de QA. Registre se a ação foi acordada, iniciada, concluída ou
verificada; utilize um resultado real e evidência antes de declarar sucesso. Vincule o trabalho corretivo ao registro de
revisão técnica quando aplicável, em vez de substituir seus apontamentos ou histórico de retestes.

## 10. Qualidade dos dados, revisão técnica e evidências

| Referência | Escopo revisado / fonte de dados | Evidência ou limitação | Implicação para a decisão |
|---|---|---|---|
| [ID da revisão / EV-01] | [Revisão analisada, indicador ou fonte] | [Evidência real ou não coletada] | [Interpretação sustentada ou restrição] |

Referencie a revisão técnica preenchida, preparada com o
[template de revisão de dashboards](dashboard-review-template.pt-BR.md), e o registro real do laboratório, preparado com
o [template de README dos laboratórios](lab-readme-template.pt-BR.md). Informe a revisão Git analisada, condições de
medição, atualidade dos dados e apontamentos não resolvidos. Preserve a distinção entre revisão estática e validação
operacional e entre o estado de QA do dashboard e o desempenho operacional do serviço.

Utilize o [checklist de revisão de dashboards](../docs/dashboard-review-checklist.pt-BR.md) para aceitação técnica. Um
resumo executivo favorável não transforma verificações `FAIL` ou `PENDING` em `PASS`. Justifique entradas `N/A` na
revisão técnica. Identifique qualquer indicador crítico para a decisão cuja confiabilidade permaneça não verificada.

## 11. Publicação e controle de revisão

- [ ] Escopo do relatório, período, público-alvo e base de comparação estão documentados.
- [ ] Indicadores e variações foram conciliados com suas definições e fontes de suporte.
- [ ] Observações reais, estimativas, previsões e dados sintéticos são distinguíveis.
- [ ] Exceções relevantes, limitações dos dados e riscos críticos para a decisão estão visíveis.
- [ ] Recomendações e ações possuem funções responsáveis e critérios verificáveis.
- [ ] Estado da validação técnica e evidências estão representados com precisão.
- [ ] Confidencialidade e público autorizado foram verificados.

**Decisão de revisão / publicação:** [Não revisado / decisão registrada e data.]

Mantenha as versões em inglês e português brasileiro sincronizadas. Registre a revisão do relatório e preserve
relatórios históricos quando medições, metas ou decisões mudarem. Compartilhe somente informações apropriadas ao público
autorizado. A aprovação de um relatório não comprova que suas recomendações foram executadas ou que o dashboard
subjacente foi integralmente validado.

## 12. Documentação relacionada

- [Princípios de dashboards executivos](../docs/executive-dashboard-principles.pt-BR.md)
- [Template de requisitos de dashboards](dashboard-requirements-template.pt-BR.md)
- [Template de revisão de dashboards](dashboard-review-template.pt-BR.md)
- [Template de README dos laboratórios](lab-readme-template.pt-BR.md)
- [Diretrizes de engenharia de dashboards](../docs/dashboard-design-guidelines.pt-BR.md)
- [Checklist de revisão de dashboards](../docs/dashboard-review-checklist.pt-BR.md)
- [Guia de seleção de visualizações](../docs/visualization-selection-guide.pt-BR.md)
- [Roadmap do projeto](../roadmap.pt-BR.md)
