# Pull request

**Idioma:**
[English (US)](https://github.com/itamarsb/grafana-dashboard-engineering-lab/blob/main/.github/pull_request_template.md)
| **Português (Brasil)**

<!-- Substitua os campos ilustrativos pelo contexto real da alteração. Selecione os tipos de alteração aplicáveis.
Marque itens de revisão somente após a verificação; explique itens pendentes e não aplicáveis. Para uma descrição em
inglês, copie o template complementar indicado acima. Não inclua segredos ou dados sensíveis. -->

## 1. Resumo e motivação

<!-- Descreva o que mudou, por que a alteração é necessária e o resultado pretendido. Identifique o laboratório ou
componente compartilhado afetado. -->

**Escopo:** [Laboratório, dashboard ou componente afetado]

**Issue / requisitos relacionados:** [Referência da issue, IDs dos requisitos ou justificativa de não aplicabilidade]

**Fora do escopo:** [Alterações excluídas ou limitações conhecidas]

## 2. Tipo de alteração

- [ ] Documentação, tradução ou navegação
- [ ] Novo laboratório ou funcionalidade
- [ ] JSON de dashboard, painel ou visualização
- [ ] Consulta, métrica, fonte de dados ou transformação de dados
- [ ] Provisionamento, infraestrutura ou configuração
- [ ] Script, automação ou workflow de CI
- [ ] Correção de defeito, refatoração ou manutenção
- [ ] Alteração incompatível (breaking change)

## 3. Implementação e compatibilidade

<!-- Resuma a implementação, artefatos afetados e decisões técnicas. Registre alterações em identificadores, esquemas,
dependências, versões, consultas, unidades e configurações, quando aplicável. -->

| Artefato / componente | Alteração | Impacto na compatibilidade |
|---|---|---|
| [Caminho ou identificador] | [Alteração real] | [Impacto ou não avaliado] |

**Migração / reversão:** [Etapas necessárias, impacto em dados ou volumes e procedimento seguro de reversão; ou não
aplicabilidade justificada]

Preserve identificadores existentes de dashboards e fontes de dados, salvo quando uma migração deliberada for
necessária. Documente alterações dependentes e verifique a compatibilidade no ambiente-alvo.

## 4. Testes e validação

**Revisão analisada / ambiente:** [SHA do commit, sistema operacional, versões pertinentes, fontes de dados, entradas de
teste, intervalo temporal e carga de trabalho, conforme aplicável]

| ID do teste / QA | Procedimento ou comando | Resultado esperado | Resultado observado | Resultado | Evidência |
|---|---|---|---|---|---|
| [ID do teste ou verificação aplicável] | [Procedimento exato] | [Critério de aceitação] | [Não executado] | `PENDING` | [Não coletada] |

Utilize `PASS`, `FAIL`, `PENDING` e `N/A` com os significados definidos no checklist de revisão de dashboards. Registre
uma justificativa para cada `N/A`. Não declare aprovadas verificações não executadas.

Informe as verificações aplicáveis de lint Markdown e sintaxe JSON, incluindo links para execuções reais de CI quando
disponíveis. Os workflows existentes possuem filtros por caminho; um workflow que não foi executado não constitui
evidência de sucesso. A validação sintática do JSON não comprova a precisão das consultas, a compatibilidade de
importação no Grafana nem o comportamento operacional.

## 5. Evidências e registros de revisão

<!-- Vincule evidências reais, requisitos revisados, resultados de QA, apontamentos e retestes. Inclua capturas de tela
sanitizadas de antes e depois para alterações visuais, quando úteis. Identifique dados sintéticos e a revisão associada
a cada resultado. -->

**Referência de evidência / revisão:** [Caminho no repositório, link permanente do commit ou execução real de CI]

**Apontamentos em aberto / retestes:** [IDs dos apontamentos, verificações afetadas, ações corretivas ou não avaliado]

Para alterações de dashboards, utilize o checklist de QA e o registro de revisão indicados para documentar todos os
critérios aplicáveis. Preserve evidências históricas; não reclassifique resultados anteriores como comprovação da
alteração atual.

## 6. Checklist de revisão do autor

<!-- Estes itens orientam a revisão, mas não substituem os 40 critérios de QA de dashboards. Mantenha itens não
verificados desmarcados e explique-os na Seção 7. -->

- [ ] A alteração possui escopo definido, motivação e requisitos afetados documentados.
- [ ] Identificadores técnicos, dependências e impactos na compatibilidade foram revisados.
- [ ] Consultas aplicáveis, semântica das métricas, unidades e comportamento na ausência de dados foram verificados.
- [ ] JSON de dashboard, importação ou provisionamento e comportamento visual aplicáveis foram verificados.
- [ ] Controles de acesso aplicáveis, privilégio mínimo e exposição de dados sensíveis foram revisados.
- [ ] Efeitos aplicáveis sobre desempenho e custo das consultas foram avaliados em condições documentadas.
- [ ] Resultados reais dos testes e evidências estão registrados, com falhas e verificações pendentes identificadas.
- [ ] Instruções de preparação, reprodução, migração e reversão estão corretas, quando aplicáveis.
- [ ] Nenhuma credencial, token ou dado bruto confidencial está incluído nos arquivos alterados ou nas evidências.
- [ ] A documentação em inglês americano e português brasileiro está sincronizada, com navegação funcional e literais
      técnicos consistentes.
- [ ] Declarações de implementação, validação e estado do roadmap são sustentadas pelas evidências disponíveis.
- [ ] Verificações automatizadas aplicáveis e seus resultados reais estão registrados.

## 7. Limitações e decisão do revisor

**Verificações pendentes / reprovadas e exclusões justificadas:** [IDs, motivos, impacto e acompanhamento]

**Revisão solicitada:** [Somente documental / estática / operacional / combinada; especifique o escopo real]

**Decisão do revisor:** [Não revisado]

Uma decisão de merge não equivale à validação operacional integral. A validação integral do escopo declarado exige o
atendimento aos requisitos obrigatórios acordados e resultado `PASS` para todas as verificações de QA aplicáveis, com
entradas `N/A` justificadas. Informe verificações `FAIL` ou `PENDING` não resolvidas; não apresente validação parcial
como completa. Registre trabalhos adiados separadamente.

## 8. Documentos de referência

<!-- Estes links apontam para a branch main do repositório e permanecem utilizáveis na descrição de um pull request.
Utilize links permanentes de commits para evidências vinculadas a uma revisão analisada. -->

- [Checklist de revisão de dashboards](https://github.com/itamarsb/grafana-dashboard-engineering-lab/blob/main/docs/dashboard-review-checklist.pt-BR.md)
- [Template de revisão de dashboards](https://github.com/itamarsb/grafana-dashboard-engineering-lab/blob/main/templates/dashboard-review-template.pt-BR.md)
- [Template de requisitos de dashboards](https://github.com/itamarsb/grafana-dashboard-engineering-lab/blob/main/templates/dashboard-requirements-template.pt-BR.md)
- [Template de README dos laboratórios](https://github.com/itamarsb/grafana-dashboard-engineering-lab/blob/main/templates/lab-readme-template.pt-BR.md)
- [Convenções de nomenclatura](https://github.com/itamarsb/grafana-dashboard-engineering-lab/blob/main/docs/naming-conventions.pt-BR.md)
- [Roadmap do projeto](https://github.com/itamarsb/grafana-dashboard-engineering-lab/blob/main/roadmap.pt-BR.md)
