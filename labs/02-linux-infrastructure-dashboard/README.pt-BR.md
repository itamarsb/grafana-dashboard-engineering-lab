# LAB 02 — Dashboard de infraestrutura Linux

**Idioma:** [English (US)](README.md) | **Português (Brasil)**

## Monitoramento de infraestrutura Linux com Node Exporter, Prometheus e Grafana

Este laboratório introduz o monitoramento de infraestrutura utilizando métricas reais de sistemas Linux.

Enquanto o **LAB 01 — Fundamentos de design de dashboards Grafana** concentrou-se nos princípios de visualização,
organização de dashboards, seleção de painéis, unidades, limiares e hierarquia da informação, este laboratório avança
para uma arquitetura real de monitoramento.

O objetivo é construir progressivamente um ambiente de monitoramento de infraestrutura Linux baseado em:

- Linux;
- Node Exporter;
- Prometheus;
- PromQL;
- Grafana.

O resultado final deste laboratório será um dashboard personalizado de infraestrutura Linux capaz de fornecer
visibilidade operacional sobre:

- disponibilidade dos hosts;
- utilização da CPU;
- carga do sistema;
- utilização da memória;
- utilização de swap;
- capacidade dos sistemas de arquivos;
- atividade de disco;
- tráfego de rede;
- tempo de atividade do sistema;
- capacidade da infraestrutura.

> Este laboratório é intencionalmente construído passo a passo.  
> Em vez de importar um dashboard Grafana pronto, os painéis e as consultas serão criados manualmente para compreender
> todo o fluxo de monitoramento.

---

## Arquitetura do laboratório

A arquitetura de monitoramento desenvolvida ao longo deste laboratório segue o modelo abaixo:

```text
Linux Host
    │
    │ exposes system metrics
    ▼
Node Exporter
    │
    │ /metrics
    ▼
Prometheus
    │
    │ PromQL queries
    ▼
Grafana
    │
    ▼
Linux Infrastructure Dashboard
```

Cada componente tem uma responsabilidade específica.

| Componente | Responsabilidade |
|---|---|
| Host Linux | Fornece o sistema operacional e a infraestrutura monitorada |
| Node Exporter | Expõe métricas do sistema operacional Linux |
| Prometheus | Coleta e armazena métricas de séries temporais |
| PromQL | Consulta e processa métricas do Prometheus |
| Grafana | Visualiza e organiza as informações de monitoramento |

Essa arquitetura representa um dos padrões mais comuns utilizados em ambientes modernos de observabilidade de
infraestrutura.

---

## Fluxo de monitoramento

O fluxo completo de dados pode ser representado da seguinte forma:

```text
Linux Kernel / Operating System
              │
              ▼
        Node Exporter
              │
              │ HTTP /metrics
              ▼
          Prometheus
              │
              │ PromQL
              ▼
            Grafana
              │
              ▼
 Infrastructure Dashboard
```

O sistema operacional Linux expõe continuamente informações sobre seu estado interno.

O Node Exporter traduz muitas dessas estatísticas do sistema operacional em métricas compatíveis com o Prometheus.

O Prometheus coleta periodicamente essas métricas.

O Grafana consulta o Prometheus e transforma os dados coletados em dashboards e visualizações operacionais.

---

## Etapas do laboratório

Este laboratório está dividido em várias etapas.

```text
Stage 1
Architecture
Environment Preparation
Node Exporter
        │
        ▼
Stage 2
Prometheus
Metrics Collection
        │
        ▼
Stage 3
Grafana
Prometheus Data Source
        │
        ▼
Stage 4
PromQL
Dashboard Construction
        │
        ▼
Stage 5
Dashboard Refinement
Thresholds
Variables
Capacity Visualization
        │
        ▼
Stage 6
Dashboard Export
Documentation
Version Control
```

Essa abordagem progressiva permite compreender cada camada da arquitetura de monitoramento antes de introduzir o próximo
componente.

---

## Etapa 1 — Arquitetura, preparação do ambiente e Node Exporter

### Objetivo da etapa

A primeira etapa estabelece a base do ambiente de monitoramento.

Ao final desta etapa, o ambiente deverá conter um host Linux executando o Node Exporter e expondo métricas do sistema
por meio de um endpoint HTTP.

A arquitetura esperada neste ponto é:

```text
Linux Host
    │
    ▼
Node Exporter
    │
    ▼
http://localhost:9100/metrics
```

O Prometheus e o Grafana ainda não são introduzidos intencionalmente.

O objetivo inicial é compreender e validar a fonte das métricas.

---

## 1. Compreendendo o alvo de monitoramento Linux

Antes de construir um dashboard, é importante compreender o que está efetivamente sendo monitorado.

Um servidor Linux mantém continuamente informações sobre:

- utilização do processador;
- alocação de memória;
- capacidade dos sistemas de arquivos;
- atividade de disco;
- interfaces de rede;
- tempo de atividade do sistema;
- processos em execução;
- recursos do sistema operacional.

As plataformas de monitoramento precisam de um mecanismo para expor essas informações em um formato estruturado.

Em ambientes baseados no Prometheus, uma das ferramentas mais utilizadas para essa finalidade é o **Node Exporter**.

---

## 2. O que é o Node Exporter?

O Node Exporter é um exporter do Prometheus projetado para expor métricas de hardware e de sistemas operacionais do tipo
Unix.

Ele coleta informações do sistema operacional e as expõe por meio de um endpoint HTTP.

Por padrão, o Node Exporter escuta em:

```text
TCP port 9100
```

O endpoint de métricas normalmente está disponível em:

```text
http://<linux-host>:9100/metrics
```

Para uma instalação local:

```text
http://localhost:9100/metrics
```

Portanto, o fluxo de monitoramento nesta etapa é:

```text
Linux Operating System
          │
          ▼
    Node Exporter
          │
          ▼
      Port 9100
          │
          ▼
       /metrics
```

---

## 3. Compreendendo os exporters

O Prometheus não compreende diretamente todos os sistemas operacionais, bancos de dados, dispositivos de rede ou
aplicações.

Os exporters fornecem uma camada de tradução entre um sistema monitorado e o Prometheus.

Alguns exemplos incluem:

| Exporter | Uso típico |
|---|---|
| Node Exporter | Métricas do sistema operacional Linux |
| Windows Exporter | Métricas do Microsoft Windows |
| SNMP Exporter | Dispositivos de rede que utilizam SNMP |
| Blackbox Exporter | Sondagem de endpoints e serviços |
| MySQL Exporter | Métricas do banco de dados MySQL |
| PostgreSQL Exporter | Métricas do banco de dados PostgreSQL |

Neste laboratório, o Node Exporter fornecerá as métricas de infraestrutura utilizadas pelo Prometheus e pelo Grafana.

---

## 4. Nomenclatura das métricas

O Node Exporter expõe muitas métricas com nomes que começam com:

```text
node_
```

Alguns exemplos incluem:

```text
node_cpu_seconds_total
node_memory_MemTotal_bytes
node_memory_MemAvailable_bytes
node_filesystem_size_bytes
node_filesystem_avail_bytes
node_network_receive_bytes_total
node_network_transmit_bytes_total
node_boot_time_seconds
```

Essas métricas brutas formarão posteriormente a base das consultas PromQL utilizadas pelo dashboard do Grafana.

Por exemplo:

```text
node_cpu_seconds_total
```

contém informações sobre o tempo de CPU.

Já:

```text
node_memory_MemAvailable_bytes
```

fornece informações sobre a memória disponível do sistema.

O dashboard não exibirá simplesmente esses valores brutos.

Posteriormente, o PromQL será utilizado para transformá-los em indicadores operacionais, como:

```text
CPU Usage (%)
Memory Usage (%)
Disk Usage (%)
Network Receive (bytes/sec)
Network Transmit (bytes/sec)
System Uptime
```

---

## 5. Preparação do ambiente

Antes de instalar o Node Exporter, verifique se o ambiente Linux está disponível e operacional.

Os comandos a seguir podem ser utilizados para inspecionar o sistema.

### Verifique o sistema operacional

Execute:

```bash
cat /etc/os-release
```

Exemplo de saída:

```text
NAME="Ubuntu"
VERSION="24.04 LTS"
ID=ubuntu
```

A saída exata depende da distribuição Linux utilizada.

---

### Verifique o kernel

Execute:

```bash
uname -a
```

Esse comando exibe informações sobre o kernel Linux e a arquitetura do sistema.

---

### Verifique a arquitetura do sistema

Execute:

```bash
uname -m
```

Resultados típicos incluem:

```text
x86_64
```

ou:

```text
aarch64
```

A arquitetura é importante porque o binário correto do Node Exporter deve ser baixado para o sistema.

---

### Verifique o hostname

Execute:

```bash
hostname
```

O hostname ajudará posteriormente a identificar a máquina monitorada no Prometheus e no Grafana.

---

### Verifique o endereço IP

Execute:

```bash
hostname -I
```

Exemplo:

```text
192.168.1.100
```

O endereço IP será importante quando o Prometheus for configurado para coletar métricas desse host.

---

## 6. Atualize o índice de pacotes do Linux

Antes de instalar softwares adicionais, atualize o índice de pacotes.

```bash
sudo apt update
```

Opcionalmente, os pacotes instalados também podem ser atualizados:

```bash
sudo apt upgrade -y
```

> A atualização do índice de pacotes garante que o sistema operacional disponha de metadados de pacotes atualizados
> antes da instalação de ferramentas adicionais.

---

## 7. Instale os utilitários necessários

Instale os utilitários básicos que serão utilizados durante o laboratório:

```bash
sudo apt install -y curl wget tar
```

Esses utilitários oferecem as seguintes funcionalidades:

| Utilitário | Finalidade |
|---|---|
| `curl` | Testar endpoints HTTP |
| `wget` | Baixar arquivos |
| `tar` | Extrair arquivos compactados |

Verifique a instalação:

```bash
curl --version
```

e:

```bash
wget --version
```

---

## 8. Crie um usuário de sistema para o Node Exporter

O Node Exporter não necessita de privilégios administrativos para funcionar.

Para melhorar o isolamento do serviço, crie um usuário de sistema dedicado.

Execute:

```bash
sudo useradd --system --no-create-home --shell /usr/sbin/nologin node_exporter
```

Verifique o usuário:

```bash
id node_exporter
```

A saída deverá exibir a conta de sistema recém-criada.

Exemplo:

```text
uid=xxx(node_exporter) gid=xxx(node_exporter) groups=xxx(node_exporter)
```

Utilizar uma conta de serviço dedicada segue o princípio do privilégio mínimo e evita executar o Node Exporter como
usuário root.

---

## 9. Baixe o Node Exporter

Antes de baixar o Node Exporter, identifique a versão que será utilizada no laboratório.

A versão publicada deve ser obtida no projeto oficial Prometheus Node Exporter.

Após selecionar a versão, defina-a no shell.

Exemplo:

```bash
NODE_EXPORTER_VERSION="<VERSION>"
```

Em seguida, baixe o pacote Linux AMD64:

```bash
wget https://github.com/prometheus/node_exporter/releases/download/v${NODE_EXPORTER_VERSION}/node_exporter-${NODE_EXPORTER_VERSION}.linux-amd64.tar.gz
```

> Substitua `<VERSION>` pela versão do Node Exporter selecionada para o laboratório.

Para sistemas ARM64, deve ser utilizada a versão correspondente para ARM64.

---

## 10. Extraia o Node Exporter

Extraia o arquivo baixado:

```bash
tar xvf node_exporter-${NODE_EXPORTER_VERSION}.linux-amd64.tar.gz
```

Entre no diretório extraído:

```bash
cd node_exporter-${NODE_EXPORTER_VERSION}.linux-amd64
```

Liste seu conteúdo:

```bash
ls -la
```

O executável do Node Exporter deverá estar visível:

```text
node_exporter
```

---

## 11. Instale o binário do Node Exporter

Copie o binário para `/usr/local/bin`:

```bash
sudo cp node_exporter /usr/local/bin/
```

Atribua a propriedade do arquivo ao usuário dedicado do Node Exporter:

```bash
sudo chown node_exporter:node_exporter /usr/local/bin/node_exporter
```

Verifique se o binário está disponível:

```bash
ls -l /usr/local/bin/node_exporter
```

Verifique a versão instalada:

```bash
/usr/local/bin/node_exporter --version
```

---

## 12. Crie o serviço systemd do Node Exporter

O Node Exporter deverá ser executado automaticamente como um serviço do Linux.

Crie uma nova unidade do systemd:

```bash
sudo nano /etc/systemd/system/node_exporter.service
```

Adicione a seguinte configuração:

```ini
[Unit]
Description=Prometheus Node Exporter
Documentation=https://github.com/prometheus/node_exporter
Wants=network-online.target
After=network-online.target

[Service]
User=node_exporter
Group=node_exporter
Type=simple
ExecStart=/usr/local/bin/node_exporter
Restart=on-failure
RestartSec=5s

[Install]
WantedBy=multi-user.target
```

Salve o arquivo.

---

## 13. Recarregue o systemd

Após criar o arquivo do serviço, recarregue a configuração do systemd:

```bash
sudo systemctl daemon-reload
```

Isso permite que o systemd reconheça o novo serviço do Node Exporter.

---

## 14. Inicie o Node Exporter

Inicie o serviço:

```bash
sudo systemctl start node_exporter
```

Verifique seu estado:

```bash
sudo systemctl status node_exporter
```

O estado esperado é:

```text
Active: active (running)
```

---

## 15. Habilite o Node Exporter na inicialização

Configure o Node Exporter para iniciar automaticamente quando o Linux for inicializado:

```bash
sudo systemctl enable node_exporter
```

Agora, o serviço pode ser verificado com:

```bash
systemctl is-enabled node_exporter
```

Resultado esperado:

```text
enabled
```

---

## 16. Valide a porta de escuta

Por padrão, o Node Exporter escuta na porta TCP `9100`.

Verifique se a porta está aberta localmente:

```bash
ss -tulpn | grep 9100
```

Um resultado bem-sucedido deverá mostrar o Node Exporter escutando na porta:

```text
9100
```

Agora, a arquitetura de monitoramento é:

```text
Linux Host
    │
    ▼
Node Exporter Service
    │
    ▼
TCP 9100
```

---

## 17. Teste o endpoint HTTP do Node Exporter

O Node Exporter fornece uma interface HTTP simples.

Utilizando `curl`, execute:

```bash
curl http://localhost:9100/
```

A resposta deverá conter a página inicial do Node Exporter.

O endpoint mais importante é:

```text
/metrics
```

Teste-o com:

```bash
curl http://localhost:9100/metrics
```

Uma grande quantidade de métricas no formato Prometheus deverá ser retornada.

---

## 18. Inspecione o endpoint de métricas

Como o endpoint `/metrics` contém uma grande quantidade de informações, a saída pode ser filtrada.

Por exemplo:

```bash
curl -s http://localhost:9100/metrics | head
```

Para inspecionar as métricas de CPU:

```bash
curl -s http://localhost:9100/metrics | grep node_cpu
```

Para inspecionar as métricas de memória:

```bash
curl -s http://localhost:9100/metrics | grep node_memory
```

Para inspecionar as métricas dos sistemas de arquivos:

```bash
curl -s http://localhost:9100/metrics | grep node_filesystem
```

Para inspecionar as métricas de rede:

```bash
curl -s http://localhost:9100/metrics | grep node_network
```

Isso demonstra que o Node Exporter já está coletando informações reais do sistema operacional Linux.

---

## 19. Compreendendo o formato de métricas do Prometheus

Uma métrica exposta pelo Node Exporter pode ser semelhante a:

```text
node_memory_MemTotal_bytes 1.6650815488e+10
```

Ela é composta por:

```text
metric_name value
```

As métricas também podem conter labels.

Exemplo:

```text
node_cpu_seconds_total{cpu="0",mode="idle"} 12345.67
```

Os labels fornecem dimensões adicionais.

Neste exemplo:

```text
cpu="0"
```

identifica o núcleo da CPU, enquanto:

```text
mode="idle"
```

identifica o estado da CPU.

Posteriormente, o PromQL utilizará esses labels para calcular indicadores de infraestrutura significativos.

---

## 20. Métricas importantes para este laboratório

As métricas a seguir serão especialmente importantes durante a construção do dashboard.

### CPU

```text
node_cpu_seconds_total
```

Utilizada para calcular a utilização da CPU.

---

### Carga do sistema

```text
node_load1
node_load5
node_load15
```

Essas métricas representam a carga média do sistema em períodos de aproximadamente:

- 1 minuto;
- 5 minutos;
- 15 minutos.

---

### Memória

```text
node_memory_MemTotal_bytes
node_memory_MemAvailable_bytes
node_memory_MemFree_bytes
```

Essas métricas serão utilizadas para calcular a utilização da memória.

---

### Swap

```text
node_memory_SwapTotal_bytes
node_memory_SwapFree_bytes
```

Essas métricas fornecem informações sobre a utilização de swap.

---

### Sistemas de arquivos

```text
node_filesystem_size_bytes
node_filesystem_avail_bytes
```

Essas métricas serão utilizadas para calcular a capacidade e a utilização dos sistemas de arquivos.

---

### Disco

Alguns exemplos incluem:

```text
node_disk_read_bytes_total
node_disk_written_bytes_total
```

Essas métricas expõem a atividade de disco.

---

### Rede

```text
node_network_receive_bytes_total
node_network_transmit_bytes_total
```

Essas métricas expõem o tráfego de rede.

---

### Horário de inicialização do sistema

```text
node_boot_time_seconds
```

Essa métrica será utilizada posteriormente para calcular o tempo de atividade do sistema.

---

## 21. Valide métricas específicas

Verifique se métricas importantes estão sendo expostas.

### Validação de CPU

```bash
curl -s http://localhost:9100/metrics | grep '^node_cpu_seconds_total'
```

### Validação de memória

```bash
curl -s http://localhost:9100/metrics | grep '^node_memory_MemTotal_bytes'
```

### Validação de sistemas de arquivos

```bash
curl -s http://localhost:9100/metrics | grep '^node_filesystem_size_bytes'
```

### Validação de rede

```bash
curl -s http://localhost:9100/metrics | grep '^node_network_receive_bytes_total'
```

### Validação do horário de inicialização

```bash
curl -s http://localhost:9100/metrics | grep '^node_boot_time_seconds'
```

Se esses comandos retornarem valores, o Node Exporter estará coletando com sucesso as métricas fundamentais necessárias
para este laboratório.

---

## 22. Acesse o Node Exporter por um navegador web

O Node Exporter também pode ser acessado por um navegador.

A partir do próprio host Linux:

```text
http://localhost:9100
```

A partir de outra máquina na mesma rede:

```text
http://<LINUX_HOST_IP>:9100
```

O endpoint de métricas é:

```text
http://<LINUX_HOST_IP>:9100/metrics
```

Exemplo:

```text
http://192.168.1.100:9100/metrics
```

> O endereço IP exato depende do ambiente Linux.

Se a página puder ser acessada a partir de outra máquina, o endpoint do Node Exporter estará pronto para ser consumido
remotamente pelo Prometheus.

---

## 23. Considerações sobre o firewall

Se o Node Exporter funcionar localmente, mas não puder ser acessado a partir de outra máquina, verifique a configuração
do firewall do Linux.

Verifique o estado do firewall:

```bash
sudo ufw status
```

Se o UFW estiver habilitado e o acesso remoto ao Node Exporter for necessário, poderá ser preciso permitir o acesso à
porta `9100`.

Para uma rede de laboratório controlada, um exemplo de regra é:

```bash
sudo ufw allow 9100/tcp
```

Deve-se preferir uma regra mais restritiva quando o endereço IP do servidor Prometheus for conhecido.

Por exemplo:

```bash
sudo ufw allow from <PROMETHEUS_SERVER_IP> to any port 9100 proto tcp
```

> A exposição ampla de endpoints de monitoramento não é recomendada em ambientes de produção. Sempre que possível, as
> regras de firewall devem restringir o acesso a sistemas de monitoramento confiáveis.

---

## 24. Diagnóstico de problemas do Node Exporter

Se o Node Exporter não iniciar corretamente, inspecione o estado do serviço:

```bash
sudo systemctl status node_exporter
```

Verifique os logs recentes do serviço:

```bash
sudo journalctl -u node_exporter
```

Exiba as entradas de log mais recentes:

```bash
sudo journalctl -u node_exporter -n 50
```

Acompanhe os logs em tempo real:

```bash
sudo journalctl -u node_exporter -f
```

Verifique o executável:

```bash
ls -l /usr/local/bin/node_exporter
```

Verifique a porta:

```bash
ss -tulpn | grep 9100
```

Teste o endpoint localmente:

```bash
curl http://localhost:9100/metrics
```

Essa sequência de diagnóstico ajuda a isolar problemas entre:

```text
Binary
   ↓
systemd Service
   ↓
Process
   ↓
TCP Port
   ↓
HTTP Endpoint
   ↓
Metrics
```

---

## 25. Checklist de validação da Etapa 1

Antes de prosseguir para o Prometheus, todos os itens abaixo devem ser validados.

- [ ] O ambiente Linux está operacional
- [ ] As informações do sistema operacional foram verificadas
- [ ] A arquitetura do sistema foi identificada
- [ ] O hostname foi identificado
- [ ] O endereço IP do host foi identificado
- [ ] Os utilitários necessários foram instalados
- [ ] O usuário de sistema `node_exporter` foi criado
- [ ] O binário do Node Exporter foi instalado
- [ ] A versão do Node Exporter foi verificada
- [ ] O serviço systemd foi criado
- [ ] O serviço do Node Exporter está em execução
- [ ] O Node Exporter está habilitado na inicialização
- [ ] A porta TCP `9100` está em escuta
- [ ] O endpoint HTTP do Node Exporter está acessível
- [ ] O endpoint `/metrics` retorna métricas
- [ ] As métricas de CPU foram validadas
- [ ] As métricas de memória foram validadas
- [ ] As métricas dos sistemas de arquivos foram validadas
- [ ] As métricas de rede foram validadas
- [ ] A métrica de horário de inicialização foi validada

---

## 26. Evidências da Etapa 1

As capturas de tela a seguir devem ser coletadas durante a execução desta etapa.

Arquivos sugeridos:

```text
images/
├── 01-linux-system-information.png
├── 02-node-exporter-version.png
├── 03-node-exporter-service-running.png
├── 04-node-exporter-port-9100.png
├── 05-node-exporter-web-interface.png
└── 06-node-exporter-metrics.png
```

Essas capturas de tela são evidências planejadas de configuração e validação. Nenhuma captura foi versionada no
diretório de imagens do LAB 02; o checklist de validação permanece desmarcado.

> As capturas de tela devem documentar etapas relevantes de implementação e validação, em vez de cada comando executado.

---

## 27. Resultado da Etapa 1

Após a execução e validação bem-sucedidas da Etapa 1, o primeiro componente de monitoramento deverá estar operacional.

A arquitetura esperada é:

```text
┌─────────────────────────────┐
│         Linux Host          │
│                             │
│  CPU                        │
│  Memory                     │
│  Filesystem                 │
│  Disk                       │
│  Network                    │
│  System Information         │
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│        Node Exporter        │
│                             │
│       TCP Port 9100         │
│                             │
│         /metrics            │
└──────────────┬──────────────┘
               │
               ▼
       Prometheus Metrics
          Ready for
           Collection
```

Após a validação, o host Linux deverá expor telemetria real de infraestrutura no formato Prometheus.

---

## O que aprendemos na Etapa 1

Esta etapa apresentou os conceitos fundamentais da coleta de métricas de infraestrutura Linux.

Os principais conceitos abordados foram:

- monitoramento de infraestrutura Linux;
- exporters;
- Node Exporter;
- formato de métricas do Prometheus;
- nomes de métricas;
- labels de métricas;
- serviços systemd;
- isolamento de serviços;
- endpoints TCP de monitoramento;
- métricas de CPU do Linux;
- métricas de memória do Linux;
- métricas de sistemas de arquivos;
- métricas de disco;
- métricas de rede;
- métricas de tempo de atividade do sistema;
- diagnóstico básico de problemas;
- validação de endpoints de monitoramento.

O mais importante é que esta etapa demonstra que os dashboards não são o início de um fluxo de observabilidade.

Antes que uma visualização possa existir, a telemetria precisa primeiro ser:

```text
Generated
    ↓
Exposed
    ↓
Collected
    ↓
Queried
    ↓
Visualized
```

A Etapa 1 destina-se a implementar as duas primeiras partes desse fluxo:

```text
Linux
   ↓
Generate System Information
   ↓
Node Exporter
   ↓
Expose Metrics
```

---

## Estado atual do laboratório

```text
[✓] Architecture documented
[ ] Environment Preparation — runtime evidence pending
[ ] Node Exporter — runtime evidence pending

[ ] Prometheus — configuration exists; runtime pending
[ ] Metrics Collection
[ ] PromQL — reference exists; execution pending
[ ] Grafana Data Source
[ ] Dashboard Construction
[ ] CPU Visualization
[ ] Memory Visualization
[ ] Storage Visualization
[ ] Network Visualization
[ ] Availability
[ ] Capacity
[ ] Dashboard Variables
[ ] Thresholds
[ ] Dashboard Export
```

---

O quadro anterior registrava a preparação do ambiente e o Node Exporter como concluídos. A revisão estática não
encontrou evidências versionadas suficientes para confirmar essa execução; isso não significa que ela não ocorreu. O
arquivo `prometheus.yml` e a referência PromQL já existem. A configuração utiliza `localhost:9100` para o Node Exporter
instalado diretamente no mesmo host; revise o endereço se utilizar contêineres ou hosts distintos. O JSON vazio anterior
foi retirado; o diretório de dashboards permanece reservado para implementação e nenhum dashboard importável do LAB 02
está disponível.

## Próxima etapa

### Etapa 2 — Prometheus e coleta de métricas

A próxima etapa implantará e validará o Prometheus utilizando a configuração existente como ponto de partida.

O Prometheus coletará periodicamente as métricas atualmente expostas pelo Node Exporter.

A arquitetura evoluirá de:

```text
Linux Host
    ↓
Node Exporter
    ↓
/metrics
```

para:

```text
Linux Host
    ↓
Node Exporter
    ↓
Prometheus
    ↓
Time-Series Metrics
```

A próxima etapa abordará:

- arquitetura do Prometheus;
- instalação;
- `prometheus.yml`;
- configuração de coleta (scrape);
- alvos de monitoramento;
- integração com o Node Exporter;
- saúde dos alvos;
- navegador de expressões do Prometheus;
- consultas básicas de métricas;
- validação da telemetria de infraestrutura coletada.

Quando essa etapa estiver concluída, o laboratório terá um fluxo funcional de coleta de métricas pronto para o Grafana.

---

## Navegação no repositório

[Referência de consultas PromQL](queries/promql.pt-BR.md)

[← Voltar ao repositório](../../README.pt-BR.md)

[← LAB 01 — Fundamentos de design de dashboards Grafana](../01-grafana-dashboard-design-fundamentals/README.pt-BR.md)

[Roadmap](../../roadmap.pt-BR.md)

---

## Estado

LAB 02 — Em andamento

Etapa atual: **Etapa 1 — Arquitetura + preparação do ambiente + Node Exporter**
