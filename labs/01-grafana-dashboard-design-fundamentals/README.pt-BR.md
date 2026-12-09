# Lab 01 — Fundamentos de design de dashboards Grafana

**Idioma:** [English (US)](README.md) | **Português (Brasil)**

## Visão geral

Este laboratório apresenta os conceitos fundamentais necessários para projetar e construir dashboards com o Grafana.

Em vez de começar com um ambiente complexo de monitoramento em produção, este laboratório concentra-se em compreender
como os dashboards do Grafana são estruturados e como dados brutos podem ser transformados em informações visuais úteis.

O laboratório segue uma abordagem prática, passo a passo, destinada a engenheiros e desenvolvedores que estão iniciando
sua jornada com o Grafana.

Ao final do laboratório, construiremos nosso primeiro dashboard completo e compreenderemos as decisões básicas de design
envolvidas.

---

## Objetivos

Ao concluir este laboratório, você aprenderá a:

- Compreender a interface do Grafana
- Compreender a estrutura básica de um dashboard do Grafana
- Configurar uma fonte de dados
- Criar um novo dashboard
- Criar e configurar painéis
- Selecionar tipos de visualização apropriados
- Configurar títulos, unidades, limiares e legendas
- Organizar painéis em um dashboard legível
- Compreender os princípios básicos de design de dashboards
- Exportar um dashboard em JSON
- Armazenar dashboards do Grafana em um repositório Git

---

## O que construiremos

O objetivo deste laboratório é criar um dashboard simples de monitoramento de infraestrutura, contendo diferentes tipos
de visualização.

O dashboard final incluirá progressivamente painéis como:

| Painel | Visualização | Finalidade |
|---|---|---|
| System Status | Stat | Exibir o estado atual do sistema monitorado |
| CPU Usage | Gauge | Exibir a utilização atual da CPU |
| Memory Usage | Gauge | Exibir a utilização atual da memória |
| Disk Usage | Bar Gauge | Comparar a utilização do armazenamento |
| Request Rate | Time Series | Observar mudanças ao longo do tempo |
| System Metrics | Table | Exibir informações detalhadas das métricas |

A finalidade ainda não é criar uma plataforma de monitoramento em produção.

O foco é aprender **como os dashboards do Grafana são projetados e construídos**.

O monitoramento de infraestrutura mais avançado será apresentado nos laboratórios posteriores.

---

## 1. Compreendendo o Grafana

O Grafana é uma plataforma de código aberto de visualização e observabilidade utilizada para explorar, analisar e
visualizar dados de múltiplas fontes.

Normalmente, o Grafana não gera por si próprio os dados de monitoramento.

Em vez disso, conecta-se a fontes de dados externas, como:

- Prometheus
- PostgreSQL
- MySQL
- Microsoft SQL Server
- Loki
- Elasticsearch
- InfluxDB
- APIs
- Plataformas de monitoramento em nuvem
- Outras fontes de dados suportadas

O Grafana permite então transformar esses dados em dashboards.

Uma arquitetura simplificada tem a seguinte forma:

```mermaid
flowchart LR

    A["Data Source"] --> B["Grafana"]
    B --> C["Query"]
    C --> D["Panel"]
    D --> E["Dashboard"]

    E --> F["Operational View"]
    E --> G["Technical View"]
    E --> H["Executive View"]
```

Essa distinção é importante:

> O Grafana é principalmente a camada de visualização.  
> Os dados geralmente vêm de outro sistema.

---

## 2. Compreendendo a estrutura de um dashboard do Grafana

Um dashboard do Grafana é composto por vários elementos.

```text
Grafana
│
└── Dashboard
    │
    ├── Row
    │   │
    │   ├── Panel
    │   ├── Panel
    │   └── Panel
    │
    ├── Row
    │   │
    │   ├── Panel
    │   └── Panel
    │
    └── Variables
```

O componente mais importante é o **painel**.

Cada painel normalmente contém:

```text
Data Source
     │
     ▼
   Query
     │
     ▼
Transformation
     │
     ▼
Visualization
     │
     ▼
   Panel
```

Compreender esse fluxo de processamento é um dos fundamentos da engenharia de dashboards com o Grafana.

---

## 3. Arquitetura do laboratório

Para este primeiro laboratório, utilizaremos um pequeno ambiente local.

O repositório já fornece a estrutura necessária para a evolução do laboratório:

```text
01-grafana-dashboard-design-fundamentals/
│
├── README.md
│
├── docker-compose.yml
│
├── dashboards/
├── images/
├── provisioning/
├── queries/
├── sample-data/
└── scripts/
```

Cada diretório tem uma finalidade específica.

| Diretório | Finalidade |
|---|---|
| `dashboards/` | Arquivos JSON exportados dos dashboards do Grafana |
| `images/` | Capturas de tela utilizadas nesta documentação |
| `provisioning/` | Configuração de provisionamento automático do Grafana |
| `queries/` | Consultas utilizadas pelos painéis dos dashboards |
| `sample-data/` | Conjuntos de dados de exemplo utilizados pelo laboratório |
| `scripts/` | Scripts de automação de apoio |

Essa estrutura permite que cada laboratório funcione como um pequeno projeto independente.

---

## 4. Pré-requisitos

Antes de iniciar este laboratório, certifique-se de que as seguintes ferramentas estejam disponíveis:

- Git
- Docker Desktop
- Docker Compose
- Um navegador web moderno
- Visual Studio Code ou outro editor de código

Verifique o Docker:

```bash
docker --version
```

Verifique o Docker Compose:

```bash
docker compose version
```

Se ambos os comandos retornarem as versões instaladas, o ambiente estará pronto para o próximo passo.

![GrafanaLAB01](images/Grafana_LAB01_Clipboard_08-08-2026_01.jpg)

---

## 5. Inicializando o ambiente do laboratório

Nesta seção, iniciaremos o ambiente do Grafana utilizando o terminal integrado do Visual Studio Code.

Os comandos abaixo pressupõem que:

- O Docker Desktop está instalado
- O Docker Desktop está em execução
- O repositório já foi clonado para seu computador
- O repositório está aberto no Visual Studio Code

---

### 5.1 Abra o repositório no Visual Studio Code

Primeiro, abra o **Visual Studio Code**.

Em seguida, abra o repositório clonado:

```text
grafana-dashboard-engineering-lab
```

Você pode fazer isso pelo menu:

```text
File → Open Folder
```

e selecionar o diretório local onde o repositório foi clonado.

Após abrir o repositório, o Explorer do VS Code deverá exibir uma estrutura semelhante a:

```text
grafana-dashboard-engineering-lab/
│
├── .github/
├── docs/
├── labs/
├── shared/
├── templates/
│
├── .gitignore
├── LICENSE
├── README.md
└── roadmap.md
```

![GrafanaLAB01](images/Grafana_LAB01_Clipboard_08-08-2026_02.jpg)

---

### 5.2 Abra o terminal do VS Code

No Visual Studio Code, abra o terminal integrado:

```text
Terminal → New Terminal
```

Você também pode utilizar o atalho de teclado:

```text
Ctrl + `
```

Ao utilizar o Windows, um terminal PowerShell deverá aparecer na parte inferior do VS Code.

---

### 5.3 Navegue até o repositório

Se o terminal não tiver sido aberto automaticamente no diretório do repositório, navegue até o local onde o repositório
foi clonado.

Por exemplo:

```powershell
cd "C:\path\to\grafana-dashboard-engineering-lab"
```

Substitua o caminho de exemplo pelo local real do repositório em seu computador.

Você pode confirmar o diretório atual com:

```powershell
Get-Location
```

O resultado deverá terminar com:

```text
grafana-dashboard-engineering-lab
```

![GrafanaLAB01](images/Grafana_LAB01_Clipboard_08-08-2026_03.jpg)

---

### 5.4 Navegue até o Lab 01

A partir do diretório raiz do repositório, entre no diretório do Lab 01:

```powershell
cd labs/01-grafana-dashboard-design-fundamentals
```

Confirme novamente o diretório atual:

```powershell
Get-Location
```

Agora, o caminho deverá terminar com:

```text
grafana-dashboard-engineering-lab\labs\01-grafana-dashboard-design-fundamentals
```

Você também pode listar os arquivos do diretório:

```powershell
Get-ChildItem
```

ou simplesmente:

```powershell
dir
```

Você deverá encontrar arquivos e diretórios como:

```text
dashboards/
images/
provisioning/
queries/
sample-data/
scripts/
README.md
docker-compose.yml
```

O arquivo importante para o próximo passo é:

```text
docker-compose.yml
```

![GrafanaLAB01](images/Grafana_LAB01_Clipboard_08-08-2026_04.jpg)

---

### 5.5 Verifique o Docker

Antes de iniciar o laboratório, verifique se o Docker está disponível.

Execute:

```powershell
docker --version
```

Um resultado bem-sucedido deverá exibir a versão instalada do Docker.

Por exemplo:

```text
Docker version XX.XX.X
```

Agora, verifique o Docker Compose:

```powershell
docker compose version
```

Um resultado bem-sucedido deverá exibir algo semelhante a:

```text
Docker Compose version vX.XX.X
```

> **Importante:** O Docker Desktop deve estar em execução antes de prosseguir.

Se algum dos comandos retornar um erro, não prossiga com o laboratório até que o Docker esteja funcionando corretamente.

![GrafanaLAB01](images/Grafana_LAB01_Clipboard_08-08-2026_05.jpg)

---

### 5.6 Compreenda o que o Docker Compose fará

O arquivo:

```text
docker-compose.yml
```

descreve os contêineres e a configuração necessários para este laboratório.

Em vez de instalar e configurar manualmente cada componente, o Docker Compose permite iniciar o ambiente do laboratório
utilizando um único comando.

O fluxo básico é:

```text
VS Code
   │
   ▼
Integrated Terminal
   │
   ▼
docker-compose.yml
   │
   ▼
Docker Desktop
   │
   ▼
Grafana Container
   │
   ▼
Grafana Web Interface
```

Isso facilita a reprodução do laboratório em outro computador.

![GrafanaLAB01](images/Grafana_LAB01_Clipboard_08-08-2026_06.jpg)

---

### 5.7 Inicie o laboratório

Certifique-se de que o terminal ainda esteja no diretório:

```text
labs/01-grafana-dashboard-design-fundamentals
```

Em seguida, execute:

```powershell
docker compose up -d
```

O comando `docker compose up` cria e inicia os serviços definidos em `docker-compose.yml`.

A opção:

```text
-d
```

significa **modo desacoplado (detached mode)**.

Isso permite que os contêineres continuem em execução em segundo plano, enquanto o terminal permanece disponível para
outros comandos.

O Docker poderá precisar baixar imagens de contêineres na primeira execução do laboratório.

Por isso, a primeira inicialização pode demorar mais do que as execuções seguintes.

![GrafanaLAB01](images/Grafana_LAB01_Clipboard_08-08-2026_07.jpg)

---

### 5.8 Verifique os contêineres em execução

Após a conclusão do Docker Compose, verifique o ambiente:

```powershell
docker compose ps
```

Esse comando exibe os contêineres associados ao laboratório.

Observe a coluna `STATUS`.

O contêiner do Grafana deverá aparecer em execução.

Você também pode verificar todos os contêineres Docker em execução com:

```powershell
docker ps
```

![GrafanaLAB01](images/Grafana_LAB01_Clipboard_08-08-2026_08.jpg)

---

### 5.9 Acesse o Grafana

Quando o contêiner do Grafana estiver em execução, abra seu navegador web.

Acesse:

```text
http://localhost:3000
```

Agora, você deverá visualizar a página de login do Grafana.

`localhost` significa que o Grafana está sendo executado em seu próprio computador.

O número:

```text
3000
```

é a porta TCP local utilizada para acessar a interface web do Grafana.

A conexão pode, portanto, ser representada da seguinte forma:

```text
Browser
   │
   │ http://localhost:3000
   ▼
Windows Host
   │
   │ Port 3000
   ▼
Docker
   │
   ▼
Grafana Container
   │
   ▼
Grafana Web Interface
```

![GrafanaLAB01](images/Grafana_LAB01_Clipboard_08-08-2026_09.jpg)

---

### 5.10 Se o Grafana não abrir

Se a página do Grafana não aparecer, primeiro verifique novamente os contêineres:

```powershell
docker compose ps
```

Em seguida, verifique os logs dos contêineres:

```powershell
docker compose logs
```

Para acompanhar os logs em tempo real:

```powershell
docker compose logs -f
```

Pressione:

```text
Ctrl + C
```

para interromper o acompanhamento dos logs.

Isso **não** interrompe o contêiner do Grafana.

![GrafanaLAB01](images/Grafana_LAB01_Clipboard_08-08-2026_10.jpg)

---

### 5.11 Encerrando o laboratório

Quando terminar de trabalhar com o laboratório, você pode interromper e remover seus contêineres com:

```powershell
docker compose down
```

Para iniciar novamente o laboratório posteriormente:

```powershell
docker compose up -d
```

Isso cria um fluxo de trabalho simples:

```text
Start Lab
   │
   ▼
docker compose up -d
   │
   ▼
Work with Grafana
   │
   ▼
docker compose down
   │
   ▼
Lab Stopped
```

![GrafanaLAB01](images/Grafana_LAB01_Clipboard_08-08-2026_11.jpg)

---

### Ponto de verificação

Antes de prosseguir para a próxima seção, confirme que:

- [X] O repositório está aberto no Visual Studio Code
- [X] O terminal integrado do VS Code está funcionando
- [X] O terminal está no diretório `01-grafana-dashboard-design-fundamentals`
- [X] `docker --version` funciona
- [X] `docker compose version` funciona
- [X] `docker compose up -d` é concluído com sucesso
- [X] `docker compose ps` exibe o contêiner do Grafana em execução
- [X] `http://localhost:3000` abre no navegador

Quando todos os itens estiverem concluídos, o ambiente local do Grafana estará pronto.

---

## 6. Acessando o Grafana

Após a inicialização bem-sucedida do contêiner, abra o Grafana em seu navegador.

Você deverá visualizar a interface de login do Grafana.

Após a autenticação, você chegará à página inicial do Grafana.

Nesse momento, dedique algum tempo à exploração da interface.

As áreas importantes incluem:

- Dashboards
- Explore
- Connections
- Data sources
- Alerting
- Administration

Utilizaremos essas seções progressivamente ao longo do repositório.

![GrafanaLAB01](images/Grafana_LAB01_Clipboard_08-08-2026_12.jpg)

---

## 7. Compreendendo as fontes de dados

Antes que o Grafana possa exibir informações úteis, ele precisa ter acesso aos dados.

Essa conexão é chamada de **fonte de dados (data source)**.

Alguns exemplos incluem:

```text
Prometheus ────────┐
PostgreSQL ────────┤
MySQL ─────────────┤
REST APIs ─────────┤
Loki ──────────────┤──> Grafana
OpenTelemetry ─────┤
CloudWatch ────────┤
InfluxDB ──────────┘
```

Diferentes laboratórios deste repositório explorarão várias dessas integrações.

Neste laboratório introdutório, manteremos a fonte de dados intencionalmente simples para que possamos nos concentrar na
construção do dashboard.

---

## 8. Criando o primeiro dashboard

No Grafana:

1. Abra **Dashboards**
2. Clique em **New**
3. Selecione **New dashboard**
4. No painel **Add**, à direita, em **Panel**, clique no botão **+** para adicionar um novo painel

> **Nota:** Nas versões mais recentes do Grafana, a opção anterior **Add visualization**
> foi substituída pelo botão **Panel (+)** no editor de dashboards.

O Grafana abrirá então o editor de painéis, no qual a fonte de dados e a visualização
podem ser configuradas.

Esse editor é uma das interfaces mais importantes do Grafana.

![GrafanaLAB01](images/Grafana_LAB01_Clipboard_08-08-2026_13.jpg)

---

## 9. Compreendendo o editor de painéis

Um painel combina três elementos fundamentais:

```text
Query
  +
Visualization
  +
Configuration
  =
Panel
```

A consulta determina **quais dados recuperamos**.

A visualização determina **como os dados são apresentados**.

A configuração determina **como as informações devem ser interpretadas**.

As opções típicas de configuração incluem:

- Title (título)
- Description (descrição)
- Unit (unidade)
- Minimum value (valor mínimo)
- Maximum value (valor máximo)
- Thresholds (limiares)
- Colors (cores)
- Legend (legenda)
- Tooltip (dica de contexto)

Uma consulta tecnicamente correta ainda pode resultar em um dashboard inadequado se a visualização não for apropriada.

A engenharia de dashboards exige, portanto, decisões técnicas e visuais.

![GrafanaLAB01](images/Grafana_LAB01_Clipboard_08-08-2026_14.jpg)

---

## 10. Criando um painel Stat

Nossa primeira visualização será um painel **Stat**.

Os painéis Stat são úteis quando o usuário precisa identificar imediatamente um único valor importante.

Alguns exemplos incluem:

- Disponibilidade atual
- Servidores ativos
- Utilização atual da CPU
- Utilização atual da memória
- Número de requisições
- Número de incidentes

Crie o painel e selecione:

```text
Visualization → Stat
```

Atribua um título significativo ao painel.

Exemplo:

```text
System Status
```

Evite nomes genéricos, como:

```text
Panel 1
Metric
Value
Test
```

Um dashboard deve comunicar informações claramente, sem exigir que o usuário compreenda a consulta subjacente.

![GrafanaLAB01](images/Grafana_LAB01_Clipboard_08-08-2026_15.jpg)

---

## 11. Criando um Gauge

Em seguida, crie outro painel e selecione:

```text
Visualization → Gauge
```

Os gauges são úteis quando um valor precisa ser interpretado em relação a uma faixa conhecida.

Por exemplo:

```text
CPU Usage

0% ---------------------------- 100%
```

Configure:

```text
Unit: Percent
Minimum: 0
Maximum: 100
```

Os laboratórios posteriores utilizarão métricas reais de infraestrutura para preencher esses painéis.

![GrafanaLAB01](images/Grafana_LAB01_Clipboard_08-08-2026_16.jpg)

---

## 12. Criando uma visualização Time Series

As visualizações de séries temporais estão entre as ferramentas mais importantes da observabilidade.

Elas permitem compreender como uma métrica muda ao longo do tempo.

Alguns exemplos incluem:

- Utilização da CPU
- Consumo de memória
- Tráfego de rede
- Requisições HTTP
- Latência de resposta
- Taxa de erros

Crie outro painel e selecione:

```text
Visualization → Time series
```

Uma série temporal permite responder a perguntas como:

> A utilização da CPU está aumentando?
>
> Quando a taxa de erros começou a aumentar?
>
> Houve um pico de tráfego antes do incidente?
>
> O comportamento do sistema é estável ao longo do tempo?

Essa é uma das razões pelas quais a visualização baseada no tempo é fundamental em ambientes de monitoramento.

![GrafanaLAB01](images/Grafana_LAB01_Clipboard_08-08-2026_17.jpg)

---

## 13. Escolhendo a visualização correta

Perguntas diferentes exigem visualizações diferentes.

| Pergunta | Visualização recomendada |
|---|---|
| Qual é o valor atual? | Stat |
| O valor está se aproximando de um limite? | Gauge |
| Como a métrica mudou ao longo do tempo? | Time Series |
| Como vários valores se comparam? | Bar Gauge |
| Quais são os valores detalhados? | Table |
| Como um total se divide entre categorias? | Pie Chart |

Um erro comum no design de dashboards é selecionar uma visualização porque ela parece atraente, em vez de escolhê-la por
comunicar os dados de forma eficaz.

A primeira pergunta deve ser sempre:

> A qual pergunta este painel deve responder?

Somente após responder a essa pergunta a visualização deverá ser selecionada.

![GrafanaLAB01](images/Grafana_LAB01_Clipboard_08-08-2026_18.jpg)

---

## 14. Layout do dashboard

Os painéis não devem ser posicionados aleatoriamente.

Um dashboard útil geralmente segue uma hierarquia da informação.

Por exemplo:

```text
┌─────────────────────────────────────────────────────┐
│                  SYSTEM OVERVIEW                    │
├───────────────┬───────────────┬─────────────────────┤
│ System Status │   CPU Usage   │    Memory Usage     │
├───────────────┴───────────────┴─────────────────────┤
│                                                     │
│                 REQUEST RATE                        │
│                                                     │
├─────────────────────────────────────────────────────┤
│                                                     │
│                 SYSTEM METRICS                      │
│                                                     │
└─────────────────────────────────────────────────────┘
```

As informações importantes normalmente devem aparecer próximas ao topo.

As informações detalhadas podem aparecer mais abaixo.

Isso permite que o dashboard apoie uma análise progressiva:

```text
Overview
   ↓
Health
   ↓
Trends
   ↓
Details
```

---

## 15. Princípios de design de dashboards

Ao longo deste repositório, seguiremos vários princípios básicos.

### 1. Cada painel deve responder a uma pergunta

Um painel sem finalidade clara cria ruído visual.

### 2. Prefira clareza à decoração

Dashboards são ferramentas para compreender sistemas.

### 3. Utilize unidades consistentes

Não misture unidades incompatíveis sem uma razão clara.

### 4. Utilize títulos significativos

Bons exemplos:

```text
CPU Usage
HTTP Request Rate
API Response Time
Database Connections
```

Exemplos inadequados:

```text
Graph 1
Metric
Panel
Test
```

### 5. Evite painéis desnecessários

Uma quantidade maior de painéis não cria necessariamente um dashboard melhor.

### 6. Projete para o público-alvo

Um engenheiro de infraestrutura e um executivo de uma empresa geralmente precisam de informações diferentes.

Este repositório explorará dashboards destinados a vários públicos.

---

## 16. Salvando o dashboard

Após criar os painéis:

1. Clique em **Save dashboard**
2. Escolha um nome descritivo para o dashboard

Exemplo:

```text
Grafana Dashboard Design Fundamentals
```

Adicione uma descrição explicando a finalidade do dashboard.

Exemplo:

```text
Introductory dashboard demonstrating fundamental Grafana
visualization and dashboard design concepts.
```

![GrafanaLAB01](images/Grafana_LAB01_Clipboard_08-08-2026_19.jpg)

---

## 17. Exportando o dashboard

Os dashboards do Grafana podem ser exportados em JSON.

Isso é importante porque, dessa forma, os dashboards podem ser:

- Submetidos a controle de versão
- Armazenados no Git
- Revisados
- Compartilhados
- Reutilizados
- Provisionados automaticamente

Exporte o dashboard e salve-o em:

```text
dashboards/
```

Nome de arquivo sugerido:

```text
grafana-dashboard-design-fundamentals.json
```

O repositório passa então a conter tanto a documentação quanto a implementação efetiva do dashboard.

![GrafanaLAB01](images/Grafana_LAB01_Clipboard_08-08-2026_20.jpg)

---

## 18. Dashboard as Code

Após a exportação, o dashboard passa a fazer parte do repositório:

```text
Grafana UI
    │
    │ Export
    ▼
Dashboard JSON
    │
    │ Git commit
    ▼
Git Repository
    │
    │ Version history
    ▼
Reproducible Dashboard
```

Isso introduz um conceito importante de engenharia:

> Os dashboards não devem existir apenas dentro de um servidor Grafana.

Armazenar as definições dos dashboards no Git proporciona histórico, reprodutibilidade, possibilidade de revisão e
portabilidade.

Os laboratórios posteriores ampliarão esse conceito utilizando o provisionamento do Grafana.

![GrafanaLAB01](images/Grafana_LAB01_Clipboard_08-08-2026_21.jpg)

---

## 19. Evidências e documentação

Durante o laboratório, as capturas de tela devem ser armazenadas em:

```text
images/
```

Capturas de tela sugeridas:

```text
images/
├── 01-grafana-home.png
├── 02-new-dashboard.png
├── 03-panel-editor.png
├── 04-stat-panel.png
├── 05-gauge-panel.png
├── 06-time-series-panel.png
└── 07-final-dashboard.png
```

As capturas de tela devem demonstrar marcos relevantes, em vez de cada clique do mouse.

As 21 capturas de tela existentes utilizam o padrão histórico `Grafana_LAB01_Clipboard_08-08-2026_NN.jpg` (01–21), não
os nomes sugeridos acima. Capturas de tela documentam marcos observados; não comprovam a aceitação integral de QA.

---

## 20. Resultado esperado

Ao final deste laboratório, deveremos ter:

- Um ambiente local do Grafana em funcionamento
- Uma fonte de dados configurada
- Um dashboard funcional
- Múltiplos tipos de visualização
- Um layout de dashboard estruturado
- Uma compreensão básica da configuração de painéis
- Capturas de tela documentando a implementação
- Um dashboard exportado em JSON
- Um laboratório reproduzível armazenado no Git

---

## 21. Artefatos do repositório

O repositório atual contém os seguintes artefatos principais (capturas de tela individuais e arquivos `.gitkeep`
omitidos):

```text
01-grafana-dashboard-design-fundamentals/
├── README.md
├── README.pt-BR.md
├── dashboards/
│   ├── grafana-dashboard-design-fundamentals.json
│   └── system_overview.json
├── docker-compose.yml
├── images/
├── provisioning/
│   ├── dashboards.yml
│   └── datasources.yml
├── queries/
├── sample-data/
└── scripts/
```

Alguns diretórios podem permanecer vazios durante as primeiras etapas do laboratório.

Eles foram incluídos intencionalmente porque darão suporte a melhorias futuras e a conceitos mais avançados de
engenharia com o Grafana.

---

Os arquivos `grafana-dashboard-design-fundamentals.json` (V2 Resource) e `system_overview.json` (Classic) possuem
sintaxe JSON válida. A compatibilidade de importação e provisionamento de ambos os modelos e a resolução da fonte
TestData ainda exigem testes operacionais. A configuração existente utiliza `grafana/grafana:latest`, a porta 3000
publicada em todas as interfaces e credenciais padrão de laboratório; utilize somente em ambiente isolado e autorizado.
Registre a versão efetiva do Grafana antes de testar novamente.

## 22. O que aprendemos

Este laboratório apresentou os fundamentos da engenharia de dashboards com o Grafana.

Aprendemos que construir um dashboard envolve mais do que posicionar gráficos em uma tela.

Um dashboard útil combina:

```text
Data
  +
Query
  +
Visualization
  +
Context
  +
Information Hierarchy
  =
Useful Dashboard
```

Também introduzimos uma prática importante de engenharia:

```text
Dashboard
    ↓
Exported JSON
    ↓
Git Repository
    ↓
Version Control
    ↓
Reproducibility
```

Esses conceitos servirão de base para os demais laboratórios deste repositório.

---

## Próximo laboratório

### Lab 02 — Dashboard de infraestrutura Linux

[Acesse o Lab 02](../02-linux-infrastructure-dashboard/README.pt-BR.md).

O próximo laboratório passará dos fundamentos de design de dashboards ao monitoramento real de infraestrutura.

Começaremos a trabalhar com métricas de sistemas Linux e construiremos um dashboard capaz de visualizar o comportamento
da infraestrutura.

Isso introduzirá a próxima etapa da arquitetura:

```text
Linux Host
    ↓
Metrics Collection
    ↓
Prometheus
    ↓
Grafana
    ↓
Infrastructure Dashboard
```

Os conceitos aprendidos no Lab 01 serão reutilizados ao longo do restante do repositório.
