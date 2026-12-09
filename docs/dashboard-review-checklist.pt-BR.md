# Checklist de revisão de dashboards

**Idioma:** [English (US)](dashboard-review-checklist.md) | **Português (Brasil)**

## 1. Finalidade e escopo

Utilize este checklist de garantia de qualidade (QA) para revisar dashboards do Grafana Dashboard Engineering Lab. Ele
operacionaliza as [diretrizes de engenharia de dashboards](dashboard-design-guidelines.pt-BR.md) e apoia os exercícios
de qualidade e desempenho do [roadmap do projeto](../roadmap.pt-BR.md), especialmente os LABs 34 e 35. Trata-se de um
procedimento reutilizável de revisão, não de um relatório de testes concluídos.

## 2. Como conduzir uma revisão

1. Identifique o laboratório, dashboard, commit Git, revisor, data, público-alvo e escopo.
2. Registre as versões do Grafana e das fontes de dados, ambiente, intervalo de tempo, fuso horário, variáveis e
   entradas de teste ou carga de trabalho.
3. Revise o JSON exportado e a documentação e, depois, execute as verificações operacionais aplicáveis em um ambiente de
   teste autorizado. Não gere tráfego disruptivo em produção.
4. Registre cada verificação por seu identificador estável, resultado, evidência e eventual apontamento. Mantenha o
   checklist desmarcado até que o requisito correspondente tenha sido efetivamente verificado.
5. Classifique explicitamente as verificações não aplicáveis, documente as ações corretivas e repita as verificações
   afetadas após alterações.

Utilize os mesmos identificadores de resultado nos dois idiomas:

| Resultado | Significado |
|---|---|
| `PASS` | Requisito aplicável verificado com sucesso e evidência. |
| `FAIL` | Requisito aplicável testado que não atendeu ao critério. |
| `PENDING` | Verificação aplicável não executada ou com evidência insuficiente. |
| `N/A` | Requisito não aplicável ao escopo documentado; registre a justificativa. |

## 3. Checklist de revisão

As caixas de seleção abaixo estão intencionalmente desmarcadas. Marque um item somente quando o resultado for `PASS`;
utilize o registro de revisão para distinguir os demais resultados.

### A. Público-alvo, escopo e requisitos

- [ ] **A-01** — O público-alvo, a decisão apoiada e o escopo do dashboard estão documentados.
- [ ] **A-02** — Cada painel responde a uma pergunta relevante; painéis redundantes ou decorativos são excluídos.
- [ ] **A-03** — O serviço, host, ambiente e período de análise monitorados são identificáveis, quando pertinentes.
- [ ] **A-04** — Afirmações sobre impacto no negócio, SLI, SLO e SLA possuem definições documentadas e dados de suporte;
      exemplos de laboratório estão claramente identificados.

### B. Fontes de dados, consultas e precisão das métricas

- [ ] **B-01** — As fontes de dados necessárias apontam para as instâncias pretendidas e podem ser consultadas no
      ambiente-alvo.
- [ ] **B-02** — Nomes de métricas, labels, filtros, colunas SQL ou campos de API correspondem ao esquema real da fonte.
- [ ] **B-03** — Resultados representativos das consultas são comparados com uma consulta independente à fonte ou uma
      entrada de teste conhecida, no mesmo intervalo temporal e nas mesmas dimensões.
- [ ] **B-04** — Taxas e incrementos de contadores utilizam janelas apropriadas e consideram reinicializações; gauges
      são interpretados conforme sua semântica real.
- [ ] **B-05** — Agregações, agrupamentos, denominadores e transformações são verificados, incluindo registros sem
      correspondência ou linhas duplicadas quando dados são combinados.
- [ ] **B-06** — Cálculos de percentis utilizam uma distribuição e uma janela de observação apropriadas, em vez de uma
      média injustificada de percentis.
- [ ] **B-07** — Unidades e escalas estão corretas: proporção versus porcentagem, bytes versus bits, SI versus IEC e
      segundos versus milissegundos.
- [ ] **B-08** — Legendas e cálculos dos painéis identificam as dimensões e a redução pretendidas (por exemplo, último
      valor, média ou máximo).

### C. Tempo, ausência de dados e limiares

- [ ] **C-01** — Intervalo de tempo, fuso horário, passo da consulta e janela de agregação são apropriados e
      consistentes quando necessários às comparações.
- [ ] **C-02** — Um caso normal e os casos de fronteira pertinentes são exercitados com entradas conhecidas ou dados de
      referência observados.
- [ ] **C-03** — Valores zero, séries ausentes, dados desatualizados e erros de consulta são distinguíveis; dados
      ausentes não são silenciosamente convertidos em zero.
- [ ] **C-04** — Valores, unidades, direção do risco e justificativas dos limiares estão documentados; valores
      imediatamente abaixo, no limite e acima das fronteiras aplicáveis são testados.
- [ ] **C-05** — Limiares ilustrativos não são apresentados como SLOs, SLAs ou regras de alerta de produção.

### D. Qualidade visual e acessibilidade

- [ ] **D-01** — O layout progride do contexto e da saúde para tendências e análise detalhada.
- [ ] **D-02** — Cada visualização corresponde à pergunta e à estrutura dos dados; eixos, faixas e escalas não induzem a
      interpretações equivocadas.
- [ ] **D-03** — Títulos, unidades, legendas e rótulos são legíveis e inequívocos no tamanho de tela pretendido.
- [ ] **D-04** — Painéis comparáveis possuem unidades, escalas e semântica de cores consistentes.
- [ ] **D-05** — O status é compreensível sem depender exclusivamente da cor; o contraste entre texto e fundo é
      adequado.

### E. Variáveis, navegação e interação

- [ ] **E-01** — Variáveis possuem nomes significativos, valores padrão e opções válidas para o escopo pretendido.
- [ ] **E-02** — Seleções de valor único, múltiplos valores, All (todos), variáveis encadeadas e seleções vazias são
      testadas quando aplicáveis.
- [ ] **E-03** — Valores de variáveis afetam as consultas e os painéis pretendidos sem incluir inadvertidamente recursos
      não relacionados.
- [ ] **E-04** — Links de dashboards, links de dados e destinos de runbooks funcionam e preservam o contexto pretendido
      de tempo e filtros, quando suportado.

### F. Segurança e controle de acesso

- [ ] **F-01** — Permissões de dashboards e fontes de dados são verificadas com o perfil de visualizador pretendido, não
      apenas com uma conta de administrador.
- [ ] **F-02** — A autorização é aplicada no limite do serviço ou da fonte de dados pertinente; variáveis não são
      tratadas como controles de segurança.
- [ ] **F-03** — O acesso às fontes de dados utiliza os privilégios necessários à finalidade documentada; acesso somente
      leitura é preferido para consultas de visualização, quando suportado.
- [ ] **F-04** — JSON exportado, arquivos de provisionamento, links, capturas de tela e resultados de consultas
      registrados não contêm credenciais, tokens ou dados sensíveis de clientes.

### G. Desempenho e custo das consultas

- [ ] **G-01** — Frequência de atualização e resolução das consultas são apropriadas à frequência de coleta e às
      necessidades dos usuários.
- [ ] **G-02** — Intervalos temporais, cardinalidade, séries retornadas, painéis repetidos, variáveis e transformações
      foram revisados quanto à carga desnecessária de consultas.
- [ ] **G-03** — Tempos de consulta e de carregamento do dashboard são medidos em condições representativas documentadas
      e comparados com os requisitos aplicáveis do projeto, se existentes.
- [ ] **G-04** — Afirmações de melhoria de desempenho são sustentadas por medições comparáveis antes e depois; nenhum
      limite universal arbitrário é presumido.

### H. Controle de versão, reprodutibilidade e evidências

- [ ] **H-01** — O JSON do dashboard é analisado sintaticamente com sucesso; identificadores do dashboard e dos painéis
      e referências às fontes de dados são verificados para o ambiente pretendido.
- [ ] **H-02** — O dashboard revisado pode ser importado ou provisionado no ambiente de teste documentado, utilizando as
      configurações e dependências registradas.
- [ ] **H-03** — O README descreve a preparação necessária, versões, fontes de dados e etapas para reproduzir o
      exercício aplicável.
- [ ] **H-04** — Definições relevantes de dashboards, consultas e evidências sanitizadas estão armazenadas nos
      diretórios correspondentes do laboratório, com referências válidas.
- [ ] **H-05** — Registros de revisão identificam a revisão analisada, o ambiente, as condições de teste, os
      apontamentos e as verificações ainda pendentes.
- [ ] **H-06** — A validação operacional é declarada apenas para verificações efetivamente executadas; verificações
      sintáticas de JSON e capturas de tela isoladas não comprovam a precisão das métricas nem a validação operacional
      completa.

## 4. Registro de revisão e aceitação

Utilize o [template de revisão de dashboards](../templates/dashboard-review-template.pt-BR.md) para registrar
formalmente os resultados de todos os 40 critérios, os testes, as evidências e as ações corretivas.

Para cada revisão, registre o contexto da Seção 2 e utilize uma tabela de resultados com uma linha por verificação. A
linha a seguir é um exemplo não executado; amplie a tabela conforme necessário.

| ID da verificação | Resultado | Evidência ou justificativa | Apontamento / ação corretiva |
|---|---|---|---|
| A-01 | `PENDING` | Ainda não revisado | Não avaliado |

A aceitação do escopo declarado da revisão exige que todas as verificações aplicáveis tenham resultado `PASS`, com
entradas `N/A` justificadas. Um resultado `FAIL` ou `PENDING` impede declarar esse escopo integralmente validado.
Registre o resultado geral e as limitações; revisões parciais ou estáticas não devem ser apresentadas como validação
operacional completa.

Mantenha as evidências sanitizadas vinculadas aos IDs das verificações e à revisão Git analisada. Utilize os diretórios
`dashboards/`, `queries/` e `images/` do laboratório conforme apropriado; não versione dados sensíveis brutos.

## 5. Documentação relacionada

- [Template de pull requests](../.github/pull_request_template.pt-BR.md)
- [Princípios de dashboards executivos](executive-dashboard-principles.pt-BR.md)
- [Guia de seleção de visualizações](visualization-selection-guide.pt-BR.md)
- [Convenções de nomenclatura](naming-conventions.pt-BR.md)
- [Diretrizes de engenharia de dashboards](dashboard-design-guidelines.pt-BR.md)
- [Arquitetura do repositório](repository-architecture.pt-BR.md)
- [LAB 01 — Fundamentos de design de dashboards Grafana](../labs/01-grafana-dashboard-design-fundamentals/README.pt-BR.md)
- [LAB 02 — Dashboard de infraestrutura Linux](../labs/02-linux-infrastructure-dashboard/README.pt-BR.md)
- [LAB 02 — Referência PromQL](../labs/02-linux-infrastructure-dashboard/queries/promql.pt-BR.md)
- [Roadmap do projeto](../roadmap.pt-BR.md)
