# Template de requisitos de dashboards

**Idioma:** [English (US)](dashboard-requirements-template.md) | **Português (Brasil)**

<!-- Instruções do template: Copie este arquivo para labs/NN-laboratory-name/dashboard-requirements.pt-BR.md e a versão
em inglês para dashboard-requirements.md. Substitua os campos entre colchetes, remova estas instruções e atualize a
navegação para os nomes reais dos arquivos. Ajuste os links relativos ao repositório de ../ para ../../ quando copiar
para um diretório de laboratório diretamente em labs/. Ao copiar, aponte a referência ao template de revisão de
dashboards para ../../templates/dashboard-review-template.pt-BR.md. Ao copiar, aponte a referência ao template de README
dos laboratórios para ../../templates/lab-readme-template.pt-BR.md. Mantenha identificadores de requisitos, fórmulas,
metas aprovadas e condições de aceitação equivalentes nos dois idiomas. -->

## 1. Identificação do documento

| Campo | Valor |
|---|---|
| Laboratório / dashboard | [LAB NN / título proposto do dashboard] |
| Responsável pelos requisitos | [Função ou pessoa responsável] |
| Revisão / data | [Identificador da revisão / YYYY-MM-DD] |
| Aprovação | [Não aprovado / responsável e data da aprovação] |
| Entrada correspondente do roadmap | [Número e objetivo do laboratório] |

Este template define requisitos antes da implementação. Não constitui uma especificação de requisitos concluída,
registro de aprovação ou relatório de validação. Registre decisões desconhecidas como pendentes, em vez de tratar campos
ilustrativos como requisitos acordados.

## 2. Problema, objetivos e escopo

**Problema:** [Descreva o problema operacional ou de negócio e a lacuna atual de informação.]

**Objetivo:** [Descreva o resultado mensurável que o dashboard pretende apoiar.]

**Decisão apoiada:** [Identifique a ação ou decisão, sua frequência e as informações necessárias.]

**Dentro do escopo:** [Serviços, ambientes, usuários, períodos e entregáveis.]

**Fora do escopo:** [Serviços, funções, ambientes ou interpretações excluídos.]

**Restrições e premissas:** [Fontes disponíveis, orçamento, permissões, dependências, versões e premissas que exigem
verificação.]

Não equipare a entrega do dashboard ao cumprimento do objetivo de negócio. Defina a relação entre os indicadores
apresentados e o resultado pretendido.

## 3. Stakeholders e público-alvo

| Stakeholder / função | Necessidade de informação | Decisão ou responsabilidade | Escopo de acesso |
|---|---|---|---|
| [Usuário do dashboard] | [Pergunta a responder] | [Decisão ou ação] | [Dados permitidos] |
| [Responsável pelos dados] | [Qualidade / cobertura dos dados] | [Responsabilidade pela fonte e definição] | [Escopo autorizado] |
| [Revisor / aprovador] | [Evidência de aceitação] | [Responsabilidade pela revisão / aprovação] | [Escopo autorizado] |

Identifique o público-alvo principal e diferencie necessidades operacionais, de gestão técnica, executivas e voltadas a
clientes. Adicione linhas somente para funções pertinentes ao laboratório; uma pessoa pode exercer várias funções em um
exercício pequeno.

## 4. Requisitos funcionais

Redija cada requisito como um comportamento verificável. Utilize identificadores estáveis com o prefixo `FR-`; atribua
um novo número em vez de reutilizar um identificador descontinuado. Registre a justificativa, prioridade e condição
mensurável de aceitação.

| ID do requisito | Comportamento exigido | Justificativa / stakeholder | Prioridade | Critério de aceitação |
|---|---|---|---|---|
| FR-01 | [O que o dashboard deve exibir ou fazer] | [Decisão apoiada] | [Prioridade] | [Comportamento esperado observável] |
| FR-02 | [Filtragem, navegação ou interação necessária] | [Necessidade do usuário] | [Prioridade] | [Entrada e resultado esperado] |

Considere painéis e métricas necessários, comportamento do intervalo temporal, seleções de variáveis, links, escopo dos
relatórios, mapeamentos de estado e recursos aplicáveis de exportação ou provisionamento. Inclua somente comportamentos
justificados pelo escopo definido.

## 5. Fontes de dados e qualidade dos dados

| ID da fonte | Fonte / responsável | Dados e dimensões | Acesso / ambiente | Critérios de atualidade e qualidade |
|---|---|---|---|---|
| DS-01 | [Fonte de referência e responsável] | [Métricas, labels, campos, granularidade] | [Referência e escopo autorizados] | [Intervalo de coleta, cobertura, atualidade] |

Documente o esquema, intervalo de coleta, retenção quando pertinente, cobertura esperada, fuso horário e método de
acesso permitido. Identifique transformações, junções e regras de agregação dos dados. Utilize entradas de teste
representativas e diferencie entradas sintéticas de observações medidas.

Defina o tratamento esperado para zero, séries ausentes, dados desatualizados, erros de consulta e cobertura incompleta.
Não substitua dados indisponíveis por zero sem justificativa semântica documentada. Não armazene credenciais nesta
especificação.

## 6. Definições de métricas e KPIs

Repita o registro de definição abaixo para cada indicador necessário. Utilize `KPI-01` como exemplo de identificador de
KPI; utilize `MET-01` para uma métrica comum quando a distinção for útil. Nem toda métrica é um KPI.

| Campo de definição | Especificação |
|---|---|
| ID e nome do indicador | [Identificador estável e nome descritivo] |
| Objetivo / decisão | [Finalidade e responsável] |
| Fonte e consulta | [ID da fonte e da consulta, por exemplo, DS-01 e Q-01] |
| População e dimensões | [Serviços, hosts, labels, exclusões] |
| Cálculo | [Fórmula, numerador, denominador, agregação] |
| Unidade e escala | [Unidade, proporção ou porcentagem, conversão] |
| Contexto temporal | [Janela, fuso horário, período de análise, linha de base] |
| Meta e direção do risco | [Meta aprovada ou não definida; valores maiores / menores são preferíveis] |
| Atualidade e limitações | [Cobertura, frequência de atualização, incerteza, casos indefinidos] |
| Método de verificação | [Consulta independente à fonte ou entrada de teste conhecida] |

Siga os [princípios de dashboards executivos](../docs/executive-dashboard-principles.pt-BR.md) ao definir KPIs
estratégicos, SLI, SLO, SLA e indicadores de impacto no negócio. Documente limiares e suas justificativas; diferencie
metas ilustrativas, objetivos aprovados, compromissos contratuais e regras de alerta. Nunca deduza disponibilidade para
o usuário final exclusivamente da acessibilidade do exporter.

## 7. Requisitos não funcionais

Utilize identificadores estáveis com o prefixo `NFR-`. Defina critérios verificáveis e documente as condições em que se
aplicam. As categorias abaixo são orientações para preenchimento, não metas universalmente obrigatórias.

| ID do requisito | Atributo de qualidade | Condição exigida | Método de verificação |
|---|---|---|---|
| NFR-01 | Desempenho | [Meta de tempo de resposta ou custo de consultas sob carga definida] | [Medição representativa] |
| NFR-02 | Usabilidade e acessibilidade | [Layout legível, unidades, rótulos, indicação de estado sem depender apenas de cores] | [Revisão visual no tamanho de tela pretendido] |
| NFR-03 | Segurança e confidencialidade | [Perfis autorizados, privilégio mínimo, exclusões de dados sensíveis] | [Testes de acessos permitidos e negados] |
| NFR-04 | Confiabilidade e qualidade dos dados | [Atualidade, comportamento na ausência de dados, visibilidade de erros] | [Casos normais e de falha controlados] |
| NFR-05 | Reprodutibilidade e manutenibilidade | [Versões registradas, modelo JSON, configuração, controle de versão] | [Teste documentado de importação ou provisionamento] |

Para requisitos de desempenho, especifique carga, intervalo temporal, volume de dados ou cardinalidade, frequência de
atualização, ambiente, método de medição e limite de aceitação. Não presuma uma meta universal de tempo de carregamento.
Registre uma meta como indefinida se o limite aplicável ainda não tiver sido estabelecido.

Para controle de acesso, especifique o limite real de autorização e os dados permitidos para cada perfil. Variáveis de
dashboards não são controles de segurança. Prefira privilégios somente de leitura para consultas de visualização, quando
suportados.

## 8. Design proposto do dashboard

| Painel / indicador | ID do requisito | ID da consulta | Visualização proposta | Finalidade / unidade |
|---|---|---|---|---|
| [Título do painel] | FR-01 | Q-01 | [Tipo de painel Grafana] | [Pergunta e unidade] |

[Descreva a hierarquia de informações proposta, intervalo temporal padrão, variáveis, navegação, comportamento de
atualização, público-alvo, pasta e identificador do dashboard. Identifique as escolhas de design como propostas até sua
revisão.]

Utilize as [diretrizes de engenharia de dashboards](../docs/dashboard-design-guidelines.pt-BR.md), o
[guia de seleção de visualizações](../docs/visualization-selection-guide.pt-BR.md) e as
[convenções de nomenclatura](../docs/naming-conventions.pt-BR.md). Prefira a visualização mais simples que responda à
pergunta. Documente unidades, reduções, limiares e mapeamentos de estado justificados, em vez de escolhê-los apenas pela
aparência.

## 9. Prioridades, dependências e decisões em aberto

Utilize o vocabulário de prioridades proposto a seguir de forma consistente nos dois idiomas:

| Prioridade | Significado |
|---|---|
| `MUST` | Obrigatório para aceitação do escopo acordado. |
| `SHOULD` | Importante; eventual adiamento exige justificativa e concordância explícitas. |
| `COULD` | Melhoria opcional para o escopo declarado. |

| ID da decisão / risco | Dependência, premissa ou questão em aberto | Responsável | Resolução / impacto |
|---|---|---|---|
| DEC-01 | [Decisão ou dependência não resolvida] | [Função responsável] | [Pendente / resolução acordada e impacto] |

Utilize o prefixo `DEC-` para decisões em aberto, evitando colisões com identificadores de verificações de QA. Não
descarte silenciosamente um item obrigatório; registre alterações de escopo e obtenha a concordância aplicável antes da
implementação ou aceitação.

## 10. Critérios de aceitação e rastreabilidade

Utilize o [template de revisão de dashboards](dashboard-review-template.pt-BR.md) para consolidar os resultados e as
evidências da revisão quando aplicável.

Relacione cada requisito aplicável a um ou mais testes específicos do laboratório e às verificações pertinentes do
[checklist de revisão de dashboards](../docs/dashboard-review-checklist.pt-BR.md). Um teste pode abranger vários
requisitos; registre cada associação aplicável. As linhas abaixo são exemplos não executados e não prescrevem critérios
para um dashboard específico.

| ID do requisito | ID do teste | ID de QA | Entrada / condição | Resultado esperado | ID da evidência | Resultado |
|---|---|---|---|---|---|---|
| FR-01 | T-01 | B-03 | [Dados de referência conhecidos e intervalo temporal selecionado] | [Valor ou tolerância acordados] | EV-01 | `PENDING` |
| NFR-03 | T-02 | F-01 | [Perfil de visualizador autorizado e escopo de acesso] | [Somente dados permitidos acessíveis] | EV-02 | `PENDING` |

Utilize `PASS`, `FAIL`, `PENDING` e `N/A` com os significados do checklist. Justifique cada `N/A`; não o utilize para
contornar um requisito obrigatório acordado. Defina ambiente de teste, saída esperada, método, tolerância quando
aplicável e evidência a coletar antes da execução. Registre os resultados reais e as evidências no README do laboratório
ou registro de revisão após os testes.

Todos os requisitos obrigatórios acordados e verificações de QA aplicáveis devem ser satisfeitos para que o escopo
declarado seja aceito como integralmente validado. Um resultado `FAIL` ou `PENDING` não resolvido nesse escopo impede a
validação integral. A aprovação dos requisitos não comprova implementação nem aceitação operacional.

## 11. Revisão, aprovação e controle de alterações

- [ ] Escopo, stakeholders e decisões pretendidas foram revisados.
- [ ] Fontes de dados e definições de indicadores necessárias estão documentadas.
- [ ] Requisitos funcionais e não funcionais são verificáveis e priorizados.
- [ ] Condições de aceitação e rastreabilidade estão definidas; decisões não resolvidas estão registradas.
- [ ] O responsável ou revisor aplicável concordou com o escopo e a revisão dos requisitos.

| Revisão | Data | Alteração / IDs afetados | Motivo | Referência de revisão ou aprovação |
|---|---|---|---|---|
| [Revisão] | [YYYY-MM-DD] | [Requisitos alterados] | [Justificativa] | [Pendente ou decisão registrada] |

Mantenha as versões nos dois idiomas sincronizadas. Revise alterações de requisitos, metas, definições de fontes e
condições de teste em conjunto com as consultas, painéis, testes e evidências dependentes. Registre a revisão aprovada
no Git. Preserve registros históricos de validação e reexecute as verificações afetadas quando os requisitos mudarem.

## 12. Documentação relacionada

- [Template de README dos laboratórios](lab-readme-template.pt-BR.md)
- [Arquitetura do repositório](../docs/repository-architecture.pt-BR.md)
- [Diretrizes de engenharia de dashboards](../docs/dashboard-design-guidelines.pt-BR.md)
- [Checklist de revisão de dashboards](../docs/dashboard-review-checklist.pt-BR.md)
- [Guia de seleção de visualizações](../docs/visualization-selection-guide.pt-BR.md)
- [Convenções de nomenclatura](../docs/naming-conventions.pt-BR.md)
- [Princípios de dashboards executivos](../docs/executive-dashboard-principles.pt-BR.md)
- [Roadmap do projeto](../roadmap.pt-BR.md)
