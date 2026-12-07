# LAB NN — Título do laboratório

**Idioma:** [English (US)](lab-readme-template.md) | **Português (Brasil)**

<!-- Instruções do template: Copie este arquivo para labs/NN-laboratory-name/README.pt-BR.md e a versão em inglês para README.md. Substitua os campos entre colchetes, remova estas instruções e altere a navegação entre idiomas para os nomes reais dos READMEs. Ajuste os links relativos ao repositório de ../ para ../../ para um diretório de laboratório diretamente em labs/. Ao copiar, aponte a referência ao template de revisão de dashboards para ../../templates/dashboard-review-template.pt-BR.md. Ao copiar, aponte a referência ao template de requisitos de dashboards para ../../templates/dashboard-requirements-template.pt-BR.md. Mantenha os links para artefatos técnicos compartilhados iguais nos dois idiomas. Não publique campos vazios como resultados. -->

## 1. Visão geral e escopo

[Descreva o problema, o público-alvo, a finalidade e o que o laboratório construirá. Informe o que está fora do escopo e identifique a entrada correspondente do roadmap. Diferencie funcionalidades planejadas de artefatos existentes.]

## 2. Objetivos de aprendizagem e entregáveis

Utilize o [template de requisitos de dashboards](dashboard-requirements-template.pt-BR.md) para definir o escopo acordado e os critérios de aceitação quando aplicável. Referencie o registro de requisitos preenchido e sua revisão quando disponível.

- [Objetivo de aprendizagem: habilidade ou conceito mensurável.]
- [Entregável esperado: dashboard, consulta, configuração ou outro artefato.]
- [Condição de aceitação do entregável.]

[Amplie esta lista conforme o escopo do laboratório. Entregáveis esperados não são resultados concluídos.]

## 3. Estado e etapas de implementação

| Etapa | Escopo | Estado | Evidência ou limitação |
|---|---|---|---|
| 01 | [Descrição da etapa] | `PLANNED` | [Não executada] |

Utilize o vocabulário de ciclo de vida proposto a seguir para novos registros de laboratórios. Mantenha-o separado dos resultados de QA definidos na Seção 11.

| Estado | Significado |
|---|---|
| `PLANNED` | Trabalho definido, mas implementação ainda não iniciada. |
| `IN_PROGRESS` | Implementação ou investigação em andamento. |
| `IMPLEMENTED` | O artefato ou funcionalidade declarada existe; a validação aplicável pode estar pendente. |
| `VALIDATED` | Todas as verificações de aceitação aplicáveis ao escopo declarado foram aprovadas com evidências documentadas. |

[Informe a etapa atual, o escopo concluído, o próximo passo e as dependências não resolvidas. Atualize os estados somente quando justificados por evidências.]

## 4. Arquitetura e fluxo de dados

[Descreva o alvo monitorado, a origem dos dados, os componentes de coleta e processamento, a fonte de dados do Grafana e o dashboard. Insira um diagrama da arquitetura efetiva ou proposta e identifique qual delas ele representa. Documente endpoints, protocolos, portas e limites de confiança pertinentes.]

| Componente | Responsabilidade | Versão ou referência de configuração |
|---|---|---|
| [Componente] | [Papel no fluxo de dados] | [Versão registrada ou caminho] |

## 5. Pré-requisitos e ambiente de teste

| Requisito | Valor exigido ou testado |
|---|---|
| Sistema operacional e arquitetura | [SO, versão, arquitetura de CPU] |
| Grafana e plugins | [Versões e plugins necessários] |
| Fontes de dados e exporters | [Versões, acesso e dependências] |
| Ferramentas de execução | [Docker Compose, shell, gerenciador de pacotes ou outras ferramentas, conforme aplicável] |
| Recursos e conectividade | [CPU, memória, armazenamento, portas, acesso à rede] |
| Permissões e credenciais | [Perfil necessário e método seguro de configuração; sem segredos] |

[Diferencie requisitos mínimos do ambiente efetivamente testado. Identifique os comandos por sistema operacional e shell quando houver diferenças.]

## 6. Artefatos do repositório

Liste somente artefatos existentes ou identifique-os explicitamente como planejados. Adicione links relativos válidos após a criação dos arquivos. Utilize as seguintes convenções de diretórios quando aplicáveis:

| Caminho | Responsabilidade |
|---|---|
| `dashboards/` | Definições JSON dos dashboards |
| `images/` | Capturas de tela sanitizadas e evidências visuais |
| `provisioning/` | Configuração de provisionamento do Grafana |
| `queries/` | Referências e exemplos de consultas |
| `sample-data/` | Entradas de exemplo ou sintéticas documentadas |
| `scripts/` | Scripts de apoio e automação |
| `prometheus/` | Configuração do Prometheus quando utilizado |

[Registre os nomes reais dos arquivos, formatos e estado dos artefatos. Não presuma que todos os laboratórios exijam todos os diretórios.]

## 7. Preparação e implementação

Repita a subseção a seguir para cada passo de implementação. Mantenha comandos e literais de configuração iguais nos dois idiomas.

### Passo 01 — [Ação ou marco]

**Finalidade:** [Explique por que o passo é necessário.]

**Onde executar:** [Host ou contêiner, diretório de trabalho, SO, shell e privilégio necessário.]

**Procedimento:** [Forneça os comandos exatos ou ações na interface na ordem correta. Utilize blocos de código delimitados com a linguagem apropriada para comandos executáveis. Explique parâmetros e substituições necessárias.]

**Resultado esperado:** [Descreva a saída, estado ou resposta que deverá ser observada.]

**Ponto de verificação:** [Especifique o comando de verificação ou local na interface, a condição de aceitação e a evidência a coletar. Não prossiga quando um pré-requisito ou ponto de verificação obrigatório falhar.]

**Resultado observado:** [Registre o resultado real após a execução; caso contrário, informe que ainda não foi testado.]

[Inclua a preparação do ambiente, inicialização dos componentes, configuração das fontes de dados e construção do dashboard na ordem exigida pela arquitetura real.]

## 8. Consultas e definições das métricas

| ID da consulta | Pergunta ou métrica | Fonte de dados | Unidade e agregação | Referência |
|---|---|---|---|---|
| Q-01 | [Pergunta] | [Fonte e escopo] | [Unidade, janela, dimensões] | [Consulta real ou caminho] |

Para cada consulta, documente a expressão, variáveis necessárias, resultado esperado e como verificá-lo junto à fonte. Diferencie contadores de gauges e dados ausentes de zero. Especifique o fuso horário e a janela quando relevantes. Mantenha PromQL, SQL, LogQL, TraceQL, caminhos de APIs, nomes de métricas e labels inalterados entre idiomas.

## 9. Design e configuração do dashboard

| Título do painel | Visualização | ID da consulta | Unidade / redução | Limiar ou mapeamento de estado | Finalidade |
|---|---|---|---|---|---|
| [Título real] | [Visualização do Grafana] | Q-01 | [Unidade / redução] | [Valor justificado ou N/A] | [Decisão apoiada] |

[Descreva título, identificador, pasta, tags, referências às fontes de dados, intervalo temporal, frequência de atualização, variáveis, layout e navegação do dashboard, quando pertinentes. Documente limiares significativos e diferencie-os de regras de alerta ou objetivos de serviço. Registre o modelo JSON e a versão de destino do Grafana antes de exportar ou provisionar.]

## 10. Reprodução e encerramento seguro

[Descreva como reproduzir o exercício a partir de um ambiente de teste autorizado e limpo, utilizando as versões e configurações documentadas. Inclua procedimentos exatos de inicialização, importação ou provisionamento e verificação de saúde.]

[Documente o procedimento de encerramento seguro e seu impacto em processos em execução, contêineres, redes, dados armazenados e volumes, quando aplicável. Separe encerramento reversível de limpeza destrutiva. Não apresente comandos de exclusão como encerramento rotineiro.]

## 11. Validação e critérios de aceitação

Utilize o [template de revisão de dashboards](dashboard-review-template.pt-BR.md) para consolidar os resultados e as evidências da revisão quando aplicável.

Aplique os critérios pertinentes do [checklist de revisão de dashboards](../docs/dashboard-review-checklist.pt-BR.md). Defina testes específicos do laboratório e relacione-os aos IDs de QA aplicáveis. Registre a revisão Git analisada, data de execução, ambiente, dados de teste, intervalo temporal e revisor.

| ID do teste | ID de QA | Procedimento / entrada | Resultado esperado | Resultado observado | Resultado | Evidência |
|---|---|---|---|---|---|---|
| T-01 | [ID aplicável] | [Procedimento de teste] | [Critério] | [Não executado] | `PENDING` | [Não coletada] |

Utilize `PASS`, `FAIL`, `PENDING` e `N/A` com os significados do checklist de revisão. Justifique cada `N/A`. Todas as verificações aplicáveis devem ter resultado `PASS` antes de declarar o escopo revisado integralmente validado. Verificações estáticas de JSON, capturas de tela e saídas esperadas não substituem a verificação operacional.

[Aborde conectividade das fontes, precisão das consultas, entradas normais e de fronteira, dados ausentes, qualidade visual, variáveis, controles de acesso, desempenho e reprodutibilidade, conforme aplicável.]

## 12. Evidências e resultados observados

| ID da evidência | Teste relacionado | Artefato ou caminho | O que demonstra | Contexto da coleta |
|---|---|---|---|---|
| EV-01 | T-01 | [Não coletada] | [Não avaliado] | [Data, ambiente, revisão] |

[Especifique exatamente o que coletar, onde coletar e o que demonstra. Adicione links para evidências reais somente após a coleta. Registre resultados esperados e observados separadamente, incluindo falhas e limitações. Identifique entradas sintéticas, omita credenciais e informações sensíveis e preserve evidências históricas sem reclassificá-las como uma execução posterior.]

## 13. Diagnóstico de problemas

| Sintoma | Ação de diagnóstico | Observação esperada | Ação corretiva |
|---|---|---|---|
| [Sintoma observado ou previsto] | [Comando ou verificação na interface] | [O que inspecionar] | [Ação corretiva segura] |

[Diferencie problemas observados de cenários previstos de diagnóstico. Inclua saúde dos componentes, portas, erros de fontes de dados, resultados de consultas e dados ausentes, conforme pertinente. Verifique o resultado após qualquer ação corretiva.]

## 14. Conclusões, limitações e próximos passos

[Resuma o que foi efetivamente implementado e aprendido, o escopo de validação sustentado por evidências, os problemas não resolvidos e a próxima etapa de implementação. Evite declarar concluído um trabalho não executado. Adicione um link para o próximo laboratório somente quando sua documentação existir.]

## 15. Referências e navegação no repositório

- [README do repositório](../README.pt-BR.md)
- [Roadmap do projeto](../roadmap.pt-BR.md)
- [Arquitetura do repositório](../docs/repository-architecture.pt-BR.md)
- [Diretrizes de engenharia de dashboards](../docs/dashboard-design-guidelines.pt-BR.md)
- [Convenções de nomenclatura](../docs/naming-conventions.pt-BR.md)
- [Guia de seleção de visualizações](../docs/visualization-selection-guide.pt-BR.md)
- [Princípios de dashboards executivos](../docs/executive-dashboard-principles.pt-BR.md)
- [Checklist de revisão de dashboards](../docs/dashboard-review-checklist.pt-BR.md)

[Adicione referências de autoridade para as ferramentas, versões e conceitos exatos utilizados no laboratório. Remova qualquer referência que não seja pertinente ao escopo declarado.]
