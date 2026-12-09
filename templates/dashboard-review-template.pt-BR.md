# Registro de revisão de dashboard — LAB NN

**Idioma:** [English (US)](dashboard-review-template.md) | **Português (Brasil)**

<!-- Instruções do template: Copie para labs/NN-laboratory-name/dashboard-review.pt-BR.md e a versão em inglês para
dashboard-review.md. Substitua os campos entre colchetes, remova estas instruções e atualize os links de idioma para os
nomes reais dos arquivos. Ajuste os links do repositório iniciados por ../docs/ ou ../roadmap.pt-BR.md para ../../docs/
ou ../../roadmap.pt-BR.md. Aponte os links para outros templates para ../../templates/ seguido do nome original do
template correspondente. Mantenha IDs, valores observados, referências às evidências e resultados equivalentes nos dois
idiomas. Preserve registros de revisões anteriores. -->

## 1. Identificação da revisão

| Campo | Valor |
|---|---|
| ID da revisão | [Identificador único da revisão] |
| Laboratório / dashboard | [LAB NN / título e identificador] |
| Revisão Git analisada | [SHA do commit] |
| Linha de base de requisitos | [Revisão aprovada ou ainda não aprovada] |
| Revisor / responsável | [Funções responsáveis] |
| Data de execução / fuso horário | [YYYY-MM-DD / fuso horário] |
| Tipo de revisão | [Estática / operacional / combinada] |
| Decisão geral | [Não avaliada] |

Este é um registro de revisão não preenchido, não um relatório de testes executados. Ele complementa o
[checklist de revisão de dashboards](../docs/dashboard-review-checklist.pt-BR.md). Utilize o checklist como referência
oficial dos critérios e este registro para os resultados efetivos.

## 2. Escopo e linha de base de aceitação

**Público-alvo e decisão:** [Público, pergunta e decisão apoiada.]

**Escopo revisado:** [Dashboard, painéis, consultas, fontes de dados, funcionalidades e requisitos incluídos.]

**Escopo excluído e justificativa:** [Exclusões acordadas antes dos testes.]

**Linha de base de aceitação:** [Revisão aprovada dos requisitos, metas, tolerâncias e critérios de QA pertinentes.]

**Limitações:** [Dependências não resolvidas, entradas ausentes e ambientes não testados.]

Utilize o [template de requisitos de dashboards](dashboard-requirements-template.pt-BR.md) quando for necessário um
registro de requisitos. Não redefina silenciosamente os critérios de aceitação após observar os resultados dos testes.
Registre alterações de escopo e obtenha a concordância aplicável.

## 3. Ambiente e condições de teste

| Contexto | Valor registrado |
|---|---|
| SO / arquitetura de CPU / recursos | [Versões e recursos] |
| Grafana / plugins / modelo JSON do dashboard | [Versões e formato reais] |
| Fontes de dados / exporters | [Versões, nomes, identificadores, referências de configuração] |
| Conjunto de dados e procedência | [Medido ou sintético, cobertura, entradas de referência conhecidas] |
| Intervalo temporal / fuso horário / passo da consulta | [Configurações reais] |
| Variáveis / filtros / perfil de visualizador | [Configurações reais e escopo autorizado] |
| Carga de trabalho / intervalo de atualização | [Carga representativa e condições] |
| Procedimento de implantação / reprodução | [Referência de configuração ou README do laboratório] |

Registre as condições exatas de cada teste quando diferirem desta linha de base. Execute testes operacionais e de falha
somente em ambiente autorizado. Não inclua credenciais, tokens ou dados sensíveis brutos.

## 4. Definições de resultados e procedimento de revisão

| Resultado | Significado |
|---|---|
| `PASS` | Requisito aplicável verificado com sucesso e evidência. |
| `FAIL` | Requisito aplicável testado que não atendeu ao critério. |
| `PENDING` | Verificação aplicável não executada ou com evidência insuficiente. |
| `N/A` | Requisito não aplicável ao escopo documentado; registre a justificativa. |

1. Revise o escopo declarado, a revisão dos requisitos e os artefatos do dashboard.
2. Defina procedimentos de teste, resultados esperados e evidências antes da execução.
3. Execute verificações estáticas e operacionais aplicáveis, registrando resultados observados separadamente dos
   esperados.
4. Associe cada verificação aos testes, evidências ou justificativa documentada e apontamentos, quando necessário.
5. Revise ações corretivas, reteste as verificações afetadas e registre a decisão de aceitação.

Esses identificadores de resultado têm o mesmo significado do checklist de QA. Uma verificação estática pode ser
aprovada com evidência estática quando apropriado; ela não comprova comportamento operacional que não foi testado.

## 5. Rastreabilidade de requisitos e resultados dos testes

Utilize os identificadores reais dos requisitos aprovados e dos registros do laboratório. As linhas abaixo são exemplos
não executados, alinhados aos templates de requisitos e README; substitua-as pelas associações reais. Inclua todos os
requisitos pertinentes, não apenas estes dois exemplos.

| ID do requisito | ID do teste | ID de QA | Entrada / procedimento | Resultado esperado | Resultado observado | Resultado | ID da evidência |
|---|---|---|---|---|---|---|---|
| FR-01 | T-01 | B-03 | [Dados de referência conhecidos e intervalo temporal] | [Valor ou tolerância acordados] | [Não executado] | `PENDING` | EV-01 |
| NFR-03 | T-02 | F-01 | [Visualizador autorizado e escopo de acesso] | [Somente dados permitidos acessíveis] | [Não executado] | `PENDING` | EV-02 |

Registre comandos reais, ações na interface, entradas, timestamps e valores medidos no registro de teste ou nos
artefatos vinculados. Inclua casos normais, de fronteira, ausência de dados e acesso negado quando aplicáveis. Um ID de
evidência atribuído é uma referência planejada até que o artefato seja coletado e verificado. Um teste pode apoiar
vários requisitos ou verificações; preserve cada associação sem contar a mesma verificação de QA mais de uma vez no
resumo.

## 6. Matriz de revisão de QA

A matriz a seguir inclui todos os 40 IDs do
[checklist de revisão de dashboards](../docs/dashboard-review-checklist.pt-BR.md). Consulte esse documento para o texto
completo de cada critério. Registre um resultado consolidado por verificação. Se vários subtestes aplicáveis sustentarem
uma verificação, marque-a como `PASS` somente quando todos os subtestes necessários forem aprovados com evidências.
Registre `FAIL` para um critério comprovadamente não atendido e, nos demais casos, `PENDING` quando a verificação
permanecer incompleta. Utilize `N/A` somente com justificativa de escopo documentada, não para ocultar um teste não
executado.

### A. Público-alvo, escopo e requisitos

| ID de QA | Resultado | IDs dos testes | Evidência ou justificativa | ID do apontamento |
|---|---|---|---|---|
| A-01 | `PENDING` | — | Não avaliado | — |
| A-02 | `PENDING` | — | Não avaliado | — |
| A-03 | `PENDING` | — | Não avaliado | — |
| A-04 | `PENDING` | — | Não avaliado | — |

### B. Fontes de dados, consultas e precisão das métricas

| ID de QA | Resultado | IDs dos testes | Evidência ou justificativa | ID do apontamento |
|---|---|---|---|---|
| B-01 | `PENDING` | — | Não avaliado | — |
| B-02 | `PENDING` | — | Não avaliado | — |
| B-03 | `PENDING` | — | Não avaliado | — |
| B-04 | `PENDING` | — | Não avaliado | — |
| B-05 | `PENDING` | — | Não avaliado | — |
| B-06 | `PENDING` | — | Não avaliado | — |
| B-07 | `PENDING` | — | Não avaliado | — |
| B-08 | `PENDING` | — | Não avaliado | — |

### C. Tempo, ausência de dados e limiares

| ID de QA | Resultado | IDs dos testes | Evidência ou justificativa | ID do apontamento |
|---|---|---|---|---|
| C-01 | `PENDING` | — | Não avaliado | — |
| C-02 | `PENDING` | — | Não avaliado | — |
| C-03 | `PENDING` | — | Não avaliado | — |
| C-04 | `PENDING` | — | Não avaliado | — |
| C-05 | `PENDING` | — | Não avaliado | — |

### D. Qualidade visual e acessibilidade

| ID de QA | Resultado | IDs dos testes | Evidência ou justificativa | ID do apontamento |
|---|---|---|---|---|
| D-01 | `PENDING` | — | Não avaliado | — |
| D-02 | `PENDING` | — | Não avaliado | — |
| D-03 | `PENDING` | — | Não avaliado | — |
| D-04 | `PENDING` | — | Não avaliado | — |
| D-05 | `PENDING` | — | Não avaliado | — |

### E. Variáveis, navegação e interação

| ID de QA | Resultado | IDs dos testes | Evidência ou justificativa | ID do apontamento |
|---|---|---|---|---|
| E-01 | `PENDING` | — | Não avaliado | — |
| E-02 | `PENDING` | — | Não avaliado | — |
| E-03 | `PENDING` | — | Não avaliado | — |
| E-04 | `PENDING` | — | Não avaliado | — |

### F. Segurança e controle de acesso

| ID de QA | Resultado | IDs dos testes | Evidência ou justificativa | ID do apontamento |
|---|---|---|---|---|
| F-01 | `PENDING` | — | Não avaliado | — |
| F-02 | `PENDING` | — | Não avaliado | — |
| F-03 | `PENDING` | — | Não avaliado | — |
| F-04 | `PENDING` | — | Não avaliado | — |

### G. Desempenho e custo das consultas

| ID de QA | Resultado | IDs dos testes | Evidência ou justificativa | ID do apontamento |
|---|---|---|---|---|
| G-01 | `PENDING` | — | Não avaliado | — |
| G-02 | `PENDING` | — | Não avaliado | — |
| G-03 | `PENDING` | — | Não avaliado | — |
| G-04 | `PENDING` | — | Não avaliado | — |

### H. Controle de versão, reprodutibilidade e evidências

| ID de QA | Resultado | IDs dos testes | Evidência ou justificativa | ID do apontamento |
|---|---|---|---|---|
| H-01 | `PENDING` | — | Não avaliado | — |
| H-02 | `PENDING` | — | Não avaliado | — |
| H-03 | `PENDING` | — | Não avaliado | — |
| H-04 | `PENDING` | — | Não avaliado | — |
| H-05 | `PENDING` | — | Não avaliado | — |
| H-06 | `PENDING` | — | Não avaliado | — |

## 7. Registro de evidências

| ID da evidência | IDs de teste / QA | Artefato ou caminho | O que demonstra | Contexto da coleta |
|---|---|---|---|---|
| EV-01 | T-01 / B-03 | [Não coletada] | [Não avaliado] | [Data, ambiente, revisão Git] |
| EV-02 | T-02 / F-01 | [Não coletada] | [Não avaliado] | [Data, ambiente, revisão Git] |

Adicione links para evidências reais somente após a coleta. Utilize os diretórios `dashboards/`, `queries/` e `images/`
do laboratório quando aplicáveis. Diferencie saídas de consultas à fonte, inspeções de configuração, capturas de tela,
logs e registros de medição conforme o que cada um pode comprovar. Não trate uma captura de tela como prova de um
cálculo não observado, teste planejado ou execução posterior. Remova conteúdo sensível antes da publicação.

## 8. Apontamentos e ações corretivas

Atribua um identificador estável com prefixo `FIND-` a cada apontamento, distinto dos IDs de QA, como F-01. Registre o
problema observado, escopo afetado, evidência de suporte, impacto, responsável, ação corretiva e prazo, quando
aplicável. Diferencie defeitos confirmados de preocupações não verificadas; não declare causa-raiz sem evidências de
suporte.

| ID do apontamento | IDs de requisito / QA | Observação e evidência | Impacto / justificativa da severidade | Ação / responsável / prazo | Estado |
|---|---|---|---|---|---|
| FIND-01 | [IDs afetados] | [Campo ilustrativo; nenhum apontamento registrado] | [Não avaliado] | [Não atribuído] | [Não avaliado] |

Vocabulário de severidade sugerido para apontamentos reais:

| Severidade | Interpretação |
|---|---|
| `CRITICAL` | Exposição relevante, comportamento inseguro ou falha que torna inaceitável o uso declarado. |
| `MAJOR` | Falha significativa de uma funcionalidade exigida ou atributo de qualidade. |
| `MINOR` | Defeito limitado com impacto documentado que, isoladamente, não invalida o resultado principal. |

Utilize a severidade para priorizar correções, não para substituir critérios de aceitação. Registre a justificativa no
contexto; mesmo um defeito menor impede a validação integral se deixar uma verificação obrigatória aplicável reprovada.

## 9. Reteste e histórico de alterações

| ID do reteste | IDs de apontamento / testes afetados | Revisão corretiva | Resultado observado / nova evidência | Resultado |
|---|---|---|---|---|
| RT-01 | [IDs aplicáveis do apontamento e testes] | [SHA do commit] | [Não executado / não coletada] | `PENDING` |

Após uma correção, reexecute as verificações afetadas e testes de regressão pertinentes em condições documentadas.
Registre nova revisão e identificadores de evidências quando apropriado. Preserve o resultado reprovado original e suas
evidências; não reescreva o registro histórico como se a primeira execução tivesse sido aprovada. Atualize a matriz
consolidada de QA somente com o resultado atual justificado para a revisão analisada.

## 10. Resumo e decisão de aceitação

Conte cada um dos 40 IDs de QA uma única vez a partir da Seção 6. As contagens iniciais abaixo descrevem o template em
branco, não um resultado medido.

| Resultado | Quantidade |
|---|---:|
| `PASS` | 0 |
| `FAIL` | 0 |
| `PENDING` | 40 |
| `N/A` | 0 |
| Total | 40 |

Concilie o total antes de publicar a revisão. Não utilize uma porcentagem de aprovação ou ausência de apontamentos
registrados como prova de aceitação. Um escopo sem verificações aplicáveis não comprova validação operacional.

**Decisão:** [Não avaliada / integralmente validado para o escopo declarado / não integralmente validado.]

**Fundamento:** [Requisitos obrigatórios, resultados de QA aplicáveis, evidências e exclusões justificadas.]

**Ações pendentes:** [Apontamentos, verificações não resolvidas, responsáveis e acompanhamento.]

**Revisor / referência de aprovação:** [Função, decisão, data, revisão Git analisada.]

A validação integral exige que todos os requisitos obrigatórios acordados sejam satisfeitos e todas as verificações de
QA aplicáveis tenham resultado `PASS`, com entradas `N/A` justificadas. Qualquer `FAIL` ou `PENDING` não resolvido
dentro do escopo declarado impede a validação integral. Uma revisão parcial ou estática deve ser identificada como tal.
Registre explicitamente qualquer alteração de escopo ou requisitos; a severidade ou a dispensa de uma ação,
isoladamente, não transforma uma verificação reprovada em `PASS`.

## 11. Documentação relacionada

- [Template de pull requests](../.github/pull_request_template.pt-BR.md)
- [Template de resumo executivo](executive-summary-template.pt-BR.md)
- [Checklist de revisão de dashboards](../docs/dashboard-review-checklist.pt-BR.md)
- [Template de requisitos de dashboards](dashboard-requirements-template.pt-BR.md)
- [Template de README dos laboratórios](lab-readme-template.pt-BR.md)
- [Diretrizes de engenharia de dashboards](../docs/dashboard-design-guidelines.pt-BR.md)
- [Guia de seleção de visualizações](../docs/visualization-selection-guide.pt-BR.md)
- [Convenções de nomenclatura](../docs/naming-conventions.pt-BR.md)
- [Princípios de dashboards executivos](../docs/executive-dashboard-principles.pt-BR.md)
- [Roadmap do projeto](../roadmap.pt-BR.md)
