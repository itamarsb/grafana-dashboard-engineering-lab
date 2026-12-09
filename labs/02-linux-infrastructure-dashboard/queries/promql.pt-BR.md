# Consultas PromQL — Dashboard de infraestrutura Linux

**Idioma:** [English (US)](promql.md) | **Português (Brasil)**

Este documento contém as consultas PromQL utilizadas ao longo do  
**LAB 02 — Dashboard de infraestrutura Linux**.

O fluxo pretendido coleta métricas Linux utilizando o **Prometheus Node Exporter**, armazena-as no **Prometheus**,
consulta-as utilizando **PromQL** e visualiza-as no **Grafana**. Esta referência contém consultas propostas, não um
registro de sua execução. Expressões percentuais com denominadores potencialmente nulos excluem denominadores não
positivos; resultados ausentes não equivalem a zero.

---

## Fluxo de monitoramento

```text
Linux Host
    │
    │ Operating System Metrics
    ▼
Node Exporter
    │
    │ HTTP :9100/metrics
    ▼
Prometheus
    │
    │ PromQL
    ▼
Grafana
    │
    ▼
Linux Infrastructure Dashboard
```

---

## 1. Disponibilidade do Node Exporter

Verifica se o Prometheus está coletando com sucesso as métricas do alvo Node Exporter.

```promql
up{job="node-exporter"}
```

Valores esperados:

| Valor | Significado |
|------:|---------|
| `1` | O Node Exporter está acessível |
| `0` | O Prometheus não conseguiu coletar o alvo configurado |

Visualização recomendada no Grafana:

```text
Stat
```

Essa consulta indica sucesso da coleta, não disponibilidade do serviço para o usuário final. Uma série ausente é
diferente do valor zero.

---

## 2. Disponibilidade do Node Exporter por ambiente

Se a configuração do Prometheus incluir um label personalizado, como:

```yaml
environment: "lab"
```

o alvo poderá ser filtrado utilizando:

```promql
up{
  job="node-exporter",
  environment="lab"
}
```

Isso se torna útil quando vários ambientes são monitorados.

Exemplos:

```text
lab
development
staging
production
```

---

## 3. Disponibilidade do Node Exporter por hostname

Se a configuração do Prometheus incluir:

```yaml
hostname: "linux-lab-01"
```

um host específico poderá ser consultado utilizando:

```promql
up{
  job="node-exporter",
  hostname="linux-lab-01"
}
```

Essa abordagem torna-se particularmente útil quando vários hosts Linux são adicionados ao ambiente.

---

## 4. Tempo de atividade do sistema (uptime)

Retorna o tempo durante o qual o host Linux está em execução desde a última inicialização.

```promql
time() - node_boot_time_seconds{job="node-exporter"}
```

O resultado é retornado em segundos.

Visualização recomendada no Grafana:

```text
Stat
```

Unidade recomendada:

```text
seconds (s)
```

O Grafana pode converter automaticamente o valor em dias, horas, minutos e segundos.

---

## 5. Horário de inicialização do sistema

Retorna o timestamp Unix correspondente à última inicialização do sistema.

```promql
node_boot_time_seconds{job="node-exporter"}
```

Essa métrica geralmente é mais útil quando combinada com:

```promql
time()
```

para calcular o tempo de atividade do sistema.

---

## 6. Número de processadores lógicos da CPU

Retorna o número de processadores lógicos detectados em cada host Linux.

```promql
count by (instance) (
  node_cpu_seconds_total{
    job="node-exporter",
    mode="idle"
  }
)
```

Visualização recomendada no Grafana:

```text
Stat
```

Esse valor é particularmente útil na interpretação das médias de carga do Linux.

Exemplo:

```text
CPU cores: 4
Load average: 1.5
```

Isso indica que provavelmente ainda há capacidade de CPU disponível.

Outro exemplo:

```text
CPU cores: 4
Load average: 6.0
```

Isso pode indicar processos aguardando CPU ou outros recursos do sistema.

---

## 7. Porcentagem de utilização da CPU

Calcula a porcentagem de utilização geral da CPU.

```promql
100 - (
  avg by (instance) (
    rate(
      node_cpu_seconds_total{
        job="node-exporter",
        mode="idle"
      }[5m]
    )
  ) * 100
)
```

O cálculo funciona medindo o tempo ocioso da CPU e subtraindo sua porcentagem de 100%.

Exemplo:

```text
CPU Idle = 72%
CPU Usage = 28%
```

Visualização recomendada:

```text
Gauge
```

ou:

```text
Time series
```

Unidade recomendada:

```text
Percent (0-100)
```

Exemplos de limiares de visualização:

```text
Normal   < 70%
Warning  70% - 85%
Critical > 85%
```

Esses limiares são exemplos para fins de visualização em laboratório e não devem ser interpretados automaticamente como
limiares de alerta em produção.

---

## 8. Utilização da CPU por hostname

Se o label personalizado `hostname` estiver configurado:

```promql
100 - (
  avg by (hostname) (
    rate(
      node_cpu_seconds_total{
        job="node-exporter",
        mode="idle"
      }[5m]
    )
  ) * 100
)
```

Isso produz um agrupamento mais legível para pessoas do que utilizar o label `instance` original do Prometheus.

---

## 9. Utilização da CPU por modo

Exibe a atividade da CPU por modo não ocioso do Linux, calculando a média entre processadores lógicos de cada instância
e expressando-a em porcentagem. Não some porcentagens individuais de CPU se o painel utilizar uma escala de 0–100%.

```promql
avg by (instance, mode) (
  rate(
    node_cpu_seconds_total{
      job="node-exporter",
      mode!="idle"
    }[5m]
  )
) * 100
```

Modos típicos de CPU incluem:

```text
user
system
nice
iowait
irq
softirq
steal
```

Visualização recomendada:

```text
Time series
```

Essa consulta ajuda a distinguir se a utilização da CPU é gerada principalmente por:

- aplicações em espaço de usuário;
- atividade do kernel;
- espera por I/O;
- interrupções de hardware;
- interrupções de software;
- sobrecarga de virtualização.

---

## 10. Tempo de CPU em modo usuário

Mede a porcentagem média de tempo de CPU em modo usuário entre processadores lógicos.

```promql
avg by (instance) (
  rate(
    node_cpu_seconds_total{
      job="node-exporter",
      mode="user"
    }[5m]
  )
) * 100
```

Visualização recomendada:

```text
Time series
```

Unidade recomendada:

```text
Percent (0-100)
```

---

## 11. Tempo de CPU em modo sistema

Mede a porcentagem média de tempo de CPU em modo sistema entre processadores lógicos.

```promql
avg by (instance) (
  rate(
    node_cpu_seconds_total{
      job="node-exporter",
      mode="system"
    }[5m]
  )
) * 100
```

Visualização recomendada:

```text
Time series
```

---

## 12. Tempo de espera de I/O da CPU (I/O wait)

Mede a porcentagem de tempo de CPU gasto aguardando operações de I/O.

```promql
avg by (instance) (
  rate(
    node_cpu_seconds_total{
      job="node-exporter",
      mode="iowait"
    }[5m]
  )
) * 100
```

Visualização recomendada:

```text
Time series
```

Unidade recomendada:

```text
Percent (0-100)
```

Um aumento sustentado no tempo de espera de I/O pode indicar:

- armazenamento lento;
- discos sobrecarregados;
- contenção de armazenamento;
- cargas elevadas de leitura e gravação.

---

## 13. Tempo de CPU cedido ao hypervisor (steal time)

Mede a porcentagem média de tempo de CPU gasto involuntariamente na espera por uma CPU virtual enquanto o hypervisor
atende outras tarefas.

```promql
avg by (instance) (
  rate(
    node_cpu_seconds_total{
      job="node-exporter",
      mode="steal"
    }[5m]
  )
) * 100
```

Essa métrica é mais relevante em ambientes virtualizados.

Visualização recomendada:

```text
Time series
```

---

## 14. Carga média — 1 minuto

Retorna a carga média do Linux calculada ao longo de aproximadamente um minuto.

```promql
node_load1{job="node-exporter"}
```

Visualização recomendada:

```text
Time series
```

---

## 15. Carga média — 5 minutos

```promql
node_load5{job="node-exporter"}
```

Visualização recomendada:

```text
Time series
```

---

## 16. Carga média — 15 minutos

```promql
node_load15{job="node-exporter"}
```

Visualização recomendada:

```text
Time series
```

As três métricas de carga média podem ser exibidas em conjunto para compreender se a carga do sistema está:

- aumentando;
- diminuindo;
- apresentando picos temporários;
- permanecendo persistentemente elevada.

---

## 17. Memória total

Retorna a quantidade total de RAM física detectada pelo Linux.

```promql
node_memory_MemTotal_bytes{job="node-exporter"}
```

Visualização recomendada:

```text
Stat
```

Unidade recomendada no Grafana:

```text
bytes (IEC)
```

---

## 18. Memória disponível

Retorna a quantidade de memória disponível para as aplicações.

```promql
node_memory_MemAvailable_bytes{job="node-exporter"}
```

Visualização recomendada:

```text
Stat
```

Unidade recomendada:

```text
bytes (IEC)
```

---

## 19. Memória utilizada

Calcula a quantidade aproximada de memória atualmente em uso.

```promql
node_memory_MemTotal_bytes{job="node-exporter"}
-
node_memory_MemAvailable_bytes{job="node-exporter"}
```

Visualização recomendada:

```text
Stat
```

ou:

```text
Time series
```

---

## 20. Porcentagem de utilização da memória

Calcula a utilização da RAM em porcentagem.

```promql
(
  1 -
  (
    node_memory_MemAvailable_bytes{job="node-exporter"}
    /
    node_memory_MemTotal_bytes{job="node-exporter"}
  )
) * 100
and
(node_memory_MemTotal_bytes{job="node-exporter"} > 0)
```

Visualização recomendada:

```text
Gauge
```

Unidade recomendada:

```text
Percent (0-100)
```

Exemplos de limiares de visualização:

```text
Normal   < 70%
Warning  70% - 85%
Critical > 85%
```

---

## 21. Cache de memória

Retorna a memória utilizada como cache dos sistemas de arquivos.

```promql
node_memory_Cached_bytes{job="node-exporter"}
```

Visualização recomendada:

```text
Time series
```

---

## 22. Buffers de memória

Retorna a memória alocada aos buffers do kernel.

```promql
node_memory_Buffers_bytes{job="node-exporter"}
```

Visualização recomendada:

```text
Time series
```

---

## 23. Swap total

Retorna a capacidade total de swap configurada.

```promql
node_memory_SwapTotal_bytes{job="node-exporter"}
```

Visualização recomendada:

```text
Stat
```

---

## 24. Swap livre

```promql
node_memory_SwapFree_bytes{job="node-exporter"}
```

Visualização recomendada:

```text
Stat
```

---

## 25. Swap utilizado

```promql
node_memory_SwapTotal_bytes{job="node-exporter"}
-
node_memory_SwapFree_bytes{job="node-exporter"}
```

Visualização recomendada:

```text
Stat
```

ou:

```text
Time series
```

---

## 26. Porcentagem de utilização de swap

```promql
(
  (
    node_memory_SwapTotal_bytes{job="node-exporter"}
    -
    node_memory_SwapFree_bytes{job="node-exporter"}
  )
  /
  node_memory_SwapTotal_bytes{job="node-exporter"}
) * 100
and
(node_memory_SwapTotal_bytes{job="node-exporter"} > 0)
```

Visualização recomendada:

```text
Gauge
```

> Nota:
>
> Se o host Linux monitorado não tiver swap configurado,
> `node_memory_SwapTotal_bytes` poderá ser zero.
>
> O filtro do denominador exclui séries com capacidade de swap igual a zero. Trate a ausência de resultado como não
> aplicável ou indisponível, não como utilização de 0%.

---

## 27. Capacidade total dos sistemas de arquivos

Retorna a capacidade total dos sistemas de arquivos montados, excluindo sistemas de arquivos temporários ou de
contêineres comuns.

```promql
node_filesystem_size_bytes{
  job="node-exporter",
  fstype!~"tmpfs|overlay|squashfs"
}
```

Visualização recomendada:

```text
Table
```

Unidade recomendada:

```text
bytes (IEC)
```

---

## 28. Espaço disponível nos sistemas de arquivos

```promql
node_filesystem_avail_bytes{
  job="node-exporter",
  fstype!~"tmpfs|overlay|squashfs"
}
```

Visualização recomendada:

```text
Table
```

---

## 29. Espaço utilizado nos sistemas de arquivos

```promql
node_filesystem_size_bytes{
  job="node-exporter",
  fstype!~"tmpfs|overlay|squashfs"
}
-
node_filesystem_avail_bytes{
  job="node-exporter",
  fstype!~"tmpfs|overlay|squashfs"
}
```

Visualização recomendada:

```text
Table
```

---

## 30. Porcentagem de utilização dos sistemas de arquivos

Calcula a utilização dos sistemas de arquivos.

```promql
(
  1 -
  (
    node_filesystem_avail_bytes{
      job="node-exporter",
      fstype!~"tmpfs|overlay|squashfs"
    }
    /
    node_filesystem_size_bytes{
      job="node-exporter",
      fstype!~"tmpfs|overlay|squashfs"
    }
  )
) * 100
and
(node_filesystem_size_bytes{job="node-exporter",fstype!~"tmpfs|overlay|squashfs"} > 0)
```

Visualização recomendada:

```text
Bar gauge
```

ou:

```text
Gauge
```

Unidade recomendada:

```text
Percent (0-100)
```

Exemplos de limiares de visualização:

```text
Normal   < 70%
Warning  70% - 85%
Critical > 85%
```

---

## 31. Utilização do sistema de arquivos raiz

Exibe especificamente a utilização do sistema de arquivos raiz do Linux.

```promql
(
  1 -
  (
    node_filesystem_avail_bytes{
      job="node-exporter",
      mountpoint="/",
      fstype!~"tmpfs|overlay|squashfs"
    }
    /
    node_filesystem_size_bytes{
      job="node-exporter",
      mountpoint="/",
      fstype!~"tmpfs|overlay|squashfs"
    }
  )
) * 100
and
(node_filesystem_size_bytes{job="node-exporter",mountpoint="/",fstype!~"tmpfs|overlay|squashfs"} > 0)
```

Visualização recomendada:

```text
Gauge
```

Isso pode fornecer um indicador útil de armazenamento em alto nível.

---

## 32. Porcentagem de utilização de inodes dos sistemas de arquivos

O esgotamento do armazenamento pode ocorrer devido à capacidade do disco ou porque todos os inodes disponíveis foram
consumidos.

```promql
(
  1 -
  (
    node_filesystem_files_free{
      job="node-exporter",
      fstype!~"tmpfs|overlay|squashfs"
    }
    /
    node_filesystem_files{
      job="node-exporter",
      fstype!~"tmpfs|overlay|squashfs"
    }
  )
) * 100
and
(node_filesystem_files{job="node-exporter",fstype!~"tmpfs|overlay|squashfs"} > 0)
```

Visualização recomendada:

```text
Bar gauge
```

---

## 33. Taxa de leitura de disco

Mede os bytes lidos dos dispositivos de armazenamento por segundo.

```promql
rate(
  node_disk_read_bytes_total{
    job="node-exporter",
    device!~"loop.*|ram.*"
  }[5m]
)
```

Visualização recomendada:

```text
Time series
```

Unidade recomendada:

```text
bytes/sec
```

---

## 34. Taxa de gravação em disco

Mede os bytes gravados nos dispositivos de armazenamento por segundo.

```promql
rate(
  node_disk_written_bytes_total{
    job="node-exporter",
    device!~"loop.*|ram.*"
  }[5m]
)
```

Visualização recomendada:

```text
Time series
```

Unidade recomendada:

```text
bytes/sec
```

---

## 35. Operações de leitura de disco por segundo

```promql
rate(
  node_disk_reads_completed_total{
    job="node-exporter",
    device!~"loop.*|ram.*"
  }[5m]
)
```

Visualização recomendada:

```text
Time series
```

Unidade recomendada:

```text
operations/sec
```

---

## 36. Operações de gravação em disco por segundo

```promql
rate(
  node_disk_writes_completed_total{
    job="node-exporter",
    device!~"loop.*|ram.*"
  }[5m]
)
```

Visualização recomendada:

```text
Time series
```

Unidade recomendada:

```text
operations/sec
```

---

## 37. Utilização de I/O de disco

Mede a porcentagem do tempo durante o qual um dispositivo de bloco executa operações de I/O.

```promql
rate(
  node_disk_io_time_seconds_total{
    job="node-exporter",
    device!~"loop.*|ram.*"
  }[5m]
) * 100
```

Visualização recomendada:

```text
Time series
```

Unidade recomendada:

```text
Percent (0-100)
```

Um valor sustentado próximo a 100% pode indicar saturação do armazenamento.

A interpretação depende de:

- tecnologia de armazenamento;
- carga de trabalho;
- topologia dos dispositivos;
- configuração RAID;
- camada de virtualização.

---

## 38. Tempo de leitura de disco

Mede a taxa por segundo do tempo acumulado de leitura (segundos de leitura por segundo). Operações concorrentes podem
fazer esse valor exceder um; ele não representa latência de leitura nem porcentagem de tempo ocupado do dispositivo.

```promql
rate(
  node_disk_read_time_seconds_total{
    job="node-exporter",
    device!~"loop.*|ram.*"
  }[5m]
)
```

Visualização recomendada:

```text
Time series
```

---

## 39. Tempo de gravação em disco

Mede a taxa por segundo do tempo acumulado de gravação (segundos de gravação por segundo). Operações concorrentes podem
fazer esse valor exceder um; ele não representa latência de gravação nem porcentagem de tempo ocupado do dispositivo.

```promql
rate(
  node_disk_write_time_seconds_total{
    job="node-exporter",
    device!~"loop.*|ram.*"
  }[5m]
)
```

Visualização recomendada:

```text
Time series
```

---

## 40. Taxa de recepção de rede

Mede o tráfego de rede recebido em bytes por segundo.

```promql
rate(
  node_network_receive_bytes_total{
    job="node-exporter",
    device!="lo"
  }[5m]
)
```

Visualização recomendada:

```text
Time series
```

Unidade recomendada:

```text
bytes/sec
```

---

## 41. Taxa de transmissão de rede

Mede o tráfego de rede transmitido em bytes por segundo.

```promql
rate(
  node_network_transmit_bytes_total{
    job="node-exporter",
    device!="lo"
  }[5m]
)
```

Visualização recomendada:

```text
Time series
```

Unidade recomendada:

```text
bytes/sec
```

---

## 42. Tráfego de recepção de rede — bits por segundo

A largura de banda de rede é comumente representada em bits por segundo.

```promql
rate(
  node_network_receive_bytes_total{
    job="node-exporter",
    device!="lo"
  }[5m]
) * 8
```

Visualização recomendada:

```text
Time series
```

Unidade recomendada:

```text
bits/sec
```

---

## 43. Tráfego de transmissão de rede — bits por segundo

```promql
rate(
  node_network_transmit_bytes_total{
    job="node-exporter",
    device!="lo"
  }[5m]
) * 8
```

Visualização recomendada:

```text
Time series
```

Unidade recomendada:

```text
bits/sec
```

---

## 44. Tráfego total de recepção de rede

Agrega bytes recebidos por segundo nas interfaces que não sejam de loopback de cada instância. Interfaces virtuais e
físicas podem representar o mesmo tráfego em camadas diferentes; selecione as interfaces relevantes antes de interpretar
um total do host.

```promql
sum by (instance) (
  rate(
    node_network_receive_bytes_total{
      job="node-exporter",
      device!="lo"
    }[5m]
  )
)
```

Visualização recomendada:

```text
Time series
```

---

## 45. Tráfego total de transmissão de rede

Agrega bytes transmitidos por segundo nas interfaces que não sejam de loopback de cada instância; aplicam-se as mesmas
limitações de seleção de interfaces.

```promql
sum by (instance) (
  rate(
    node_network_transmit_bytes_total{
      job="node-exporter",
      device!="lo"
    }[5m]
  )
)
```

Visualização recomendada:

```text
Time series
```

---

## 46. Erros de recepção de rede

Mede os erros de recepção de rede por segundo.

```promql
rate(
  node_network_receive_errs_total{
    job="node-exporter",
    device!="lo"
  }[5m]
)
```

Visualização recomendada:

```text
Time series
```

Em condições normais, esse valor geralmente deverá permanecer próximo de:

```text
0
```

Erros persistentes podem justificar uma investigação mais aprofundada.

---

## 47. Erros de transmissão de rede

```promql
rate(
  node_network_transmit_errs_total{
    job="node-exporter",
    device!="lo"
  }[5m]
)
```

Visualização recomendada:

```text
Time series
```

---

## 48. Pacotes descartados na recepção de rede

```promql
rate(
  node_network_receive_drop_total{
    job="node-exporter",
    device!="lo"
  }[5m]
)
```

Visualização recomendada:

```text
Time series
```

---

## 49. Pacotes descartados na transmissão de rede

```promql
rate(
  node_network_transmit_drop_total{
    job="node-exporter",
    device!="lo"
  }[5m]
)
```

Visualização recomendada:

```text
Time series
```

---

## 50. Pacotes recebidos pela rede por segundo

```promql
rate(
  node_network_receive_packets_total{
    job="node-exporter",
    device!="lo"
  }[5m]
)
```

Visualização recomendada:

```text
Time series
```

Unidade recomendada:

```text
packets/sec
```

---

## 51. Pacotes transmitidos pela rede por segundo

```promql
rate(
  node_network_transmit_packets_total{
    job="node-exporter",
    device!="lo"
  }[5m]
)
```

Visualização recomendada:

```text
Time series
```

Unidade recomendada:

```text
packets/sec
```

---

## 52. Processos em execução

Retorna o número de processos atualmente em execução ou aptos a executar.

```promql
node_procs_running{job="node-exporter"}
```

Visualização recomendada:

```text
Stat
```

ou:

```text
Time series
```

---

## 53. Processos bloqueados

Retorna o número de processos bloqueados enquanto aguardam operações de I/O.

```promql
node_procs_blocked{job="node-exporter"}
```

Visualização recomendada:

```text
Time series
```

Um aumento sustentado pode indicar:

- contenção de armazenamento;
- discos lentos;
- sistemas de arquivos sobrecarregados;
- gargalos de I/O.

---

## 54. Trocas de contexto da CPU

Mede a taxa de trocas de contexto do Linux.

```promql
rate(
  node_context_switches_total{
    job="node-exporter"
  }[5m]
)
```

Visualização recomendada:

```text
Time series
```

Trocas de contexto são normais, mas grandes variações podem ajudar a identificar:

- alta concorrência;
- pressão sobre o escalonamento;
- atividade excessiva de threads;
- cargas elevadas de processamento.

---

## 55. Interrupções do sistema

Mede a taxa de interrupções informadas pelo contador intr do Linux; as estatísticas de interrupções de software
(softirq) são separadas.

```promql
rate(
  node_intr_total{
    job="node-exporter"
  }[5m]
)
```

Visualização recomendada:

```text
Time series
```

---

## 56. Descritores de arquivos alocados

Retorna o número de descritores de arquivos atualmente alocados.

```promql
node_filefd_allocated{job="node-exporter"}
```

Visualização recomendada:

```text
Stat
```

---

## 57. Número máximo de descritores de arquivos

Retorna o número máximo configurado de descritores de arquivos.

```promql
node_filefd_maximum{job="node-exporter"}
```

Visualização recomendada:

```text
Stat
```

---

## 58. Porcentagem de utilização de descritores de arquivos

```promql
(
  node_filefd_allocated{job="node-exporter"}
  /
  node_filefd_maximum{job="node-exporter"}
) * 100
and
(node_filefd_maximum{job="node-exporter"} > 0)
```

Visualização recomendada:

```text
Gauge
```

Unidade recomendada:

```text
Percent (0-100)
```

---

## 59. Entropia do sistema

Retorna o número de bits de entropia atualmente disponíveis para o kernel Linux.

```promql
node_entropy_available_bits{job="node-exporter"}
```

A entropia é utilizada pelo sistema operacional para a geração de números aleatórios criptográficos.

Uma entropia muito baixa pode afetar cargas de trabalho que dependem intensamente da geração segura de números
aleatórios.

---

## 60. Informações do sistema operacional

O Node Exporter expõe informações sobre o sistema operacional Linux e o kernel utilizando:

```promql
node_uname_info{job="node-exporter"}
```

Labels típicos incluem:

```text
domainname
machine
nodename
release
sysname
version
```

Exemplo de legenda no Grafana:

```text
{{nodename}} - {{sysname}} {{release}}
```

Visualização recomendada:

```text
Table
```

---

## 61. Versão do kernel

As informações do kernel estão disponíveis por meio do label `release` de:

```promql
node_uname_info{job="node-exporter"}
```

Exemplo:

```text
release="6.x.x-linux"
```

Visualização recomendada:

```text
Table
```

ou:

```text
Stat
```

---

## 62. Versão do Node Exporter

Retorna informações sobre o build instalado do Node Exporter.

```promql
node_exporter_build_info{job="node-exporter"}
```

Labels típicos podem incluir:

```text
branch
goversion
revision
version
```

Visualização recomendada:

```text
Table
```

---

## 63. Duração da coleta do Prometheus

Mede quanto tempo o Prometheus leva para coletar as métricas do endpoint do Node Exporter.

```promql
scrape_duration_seconds{job="node-exporter"}
```

Visualização recomendada:

```text
Time series
```

Um valor crescente pode indicar:

- problemas de desempenho do host;
- latência de rede;
- problemas de desempenho do exporter.

---

## 64. Amostras coletadas pelo Prometheus

Retorna o número de amostras de métricas coletadas durante cada coleta (scrape).

```promql
scrape_samples_scraped{job="node-exporter"}
```

Visualização recomendada:

```text
Time series
```

Essa métrica pode ajudar a validar que o Node Exporter está expondo um conjunto realista de métricas de infraestrutura.

---

## 65. Sucesso da coleta do Prometheus

A verificação de saúde mais simples continua sendo:

```promql
up{job="node-exporter"}
```

O Prometheus gera automaticamente a métrica `up` para cada alvo configurado.

---

## Funções PromQL utilizadas neste laboratório

As consultas anteriores introduzem vários conceitos fundamentais do PromQL.

---

### `rate()`

Exemplo:

```promql
rate(
  node_network_receive_bytes_total[5m]
)
```

`rate()` calcula a taxa média de incremento por segundo de um contador ao longo de um intervalo de tempo selecionado.

É comumente utilizada com métricas monotonicamente crescentes, como:

```text
node_network_receive_bytes_total
node_disk_read_bytes_total
node_context_switches_total
```

A expressão:

```promql
[5m]
```

significa que o Prometheus deve utilizar amostras coletadas durante os cinco minutos anteriores.

---

### `avg`

Exemplo:

```promql
avg(
  rate(
    node_cpu_seconds_total{
      mode="idle"
    }[5m]
  )
)
```

`avg` calcula o valor médio das séries temporais correspondentes.

---

### `sum`

Exemplo:

```promql
sum(
  rate(
    node_network_receive_bytes_total[5m]
  )
)
```

`sum` combina os valores de várias séries temporais correspondentes.

---

### `count`

Exemplo:

```promql
count(
  node_cpu_seconds_total{
    mode="idle"
  }
)
```

`count` retorna o número de séries temporais correspondentes.

Pode ser útil para determinar o número de processadores lógicos da CPU.

---

### `by()`

Exemplo:

```promql
avg by (instance) (
  rate(
    node_cpu_seconds_total{
      mode="idle"
    }[5m]
  )
)
```

`by()` preserva os labels selecionados durante a agregação.

Labels comuns neste laboratório incluem:

```text
instance
hostname
device
mode
mountpoint
```

---

## Tipos de métricas do Prometheus

Compreender os tipos de métricas é importante ao escrever consultas PromQL.

---

### Counter (contador)

Um contador normalmente aumenta continuamente até que um processo ou uma máquina seja reiniciado.

Exemplos:

```text
node_network_receive_bytes_total
node_disk_reads_completed_total
node_context_switches_total
```

Contadores são frequentemente consultados utilizando:

```promql
rate()
```

ou:

```promql
increase()
```

---

### Gauge

Um gauge pode aumentar ou diminuir.

Exemplos:

```text
node_memory_MemAvailable_bytes
node_load1
node_procs_running
node_filesystem_avail_bytes
```

Gauges geralmente são consultados diretamente ou utilizados em expressões matemáticas.

---

## Por que utilizar uma janela de cinco minutos?

A maioria das consultas baseadas em contadores neste laboratório utiliza inicialmente:

```promql
[5m]
```

Por exemplo:

```promql
rate(
  node_network_receive_bytes_total[5m]
)
```

Uma janela de cálculo de taxa de cinco minutos oferece um compromisso útil entre:

- rapidez de resposta;
- estabilidade;
- legibilidade;
- redução do ruído das métricas.

Um intervalo mais curto, como:

```promql
[1m]
```

reage mais rapidamente, mas pode produzir gráficos com mais ruído.

Um intervalo mais longo, como:

```promql
[15m]
```

produz gráficos mais suaves, mas reage mais lentamente a mudanças na infraestrutura.

---

## `$__rate_interval` do Grafana

Quando o dashboard estiver mais profundamente integrado ao Grafana, os intervalos fixos de cálculo de taxa poderão ser
substituídos pela variável dinâmica do Grafana:

```text
$__rate_interval
```

Por exemplo:

```promql
100 - (
  avg by (instance) (
    rate(
      node_cpu_seconds_total{
        job="node-exporter",
        mode="idle"
      }[$__rate_interval]
    )
  ) * 100
)
```

O Grafana ajusta dinamicamente esse intervalo de acordo com:

- intervalo de tempo do dashboard;
- resolução do painel;
- intervalo de coleta do Prometheus.

Isso é particularmente útil ao alternar entre intervalos como:

```text
Last 15 minutes
Last 1 hour
Last 6 hours
Last 24 hours
Last 7 days
```

---

## Futura variável `$instance` do Grafana

Uma versão posterior do dashboard poderá introduzir uma variável do Grafana denominada:

```text
$instance
```

Uma consulta poderia então se tornar:

```promql
100 - (
  avg by (instance) (
    rate(
      node_cpu_seconds_total{
        job="node-exporter",
        mode="idle",
        instance=~"$instance"
      }[$__rate_interval]
    )
  ) * 100
)
```

Isso permite aos usuários selecionar qual host Linux deverá ser exibido.

---

## Futura variável `$hostname` do Grafana

Como este laboratório utiliza um label personalizado do Prometheus denominado:

```text
hostname
```

também poderemos criar uma variável do Grafana denominada:

```text
$hostname
```

Exemplo:

```promql
100 - (
  avg by (hostname) (
    rate(
      node_cpu_seconds_total{
        job="node-exporter",
        mode="idle",
        hostname=~"$hostname"
      }[$__rate_interval]
    )
  ) * 100
)
```

Isso cria um seletor de hosts mais legível para pessoas do que valores brutos no formato `IP-address:port`.

---

## Consultas iniciais recomendadas para o dashboard

Nem todas as consultas documentadas neste arquivo precisam ser utilizadas imediatamente.

A primeira versão operacional do dashboard de infraestrutura Linux pode se concentrar nos indicadores de infraestrutura
mais importantes. A tabela lista métricas de origem ou famílias de métricas, nem sempre consultas executáveis de
painéis. Utilize a consulta numerada correspondente para taxas, porcentagens e agregações; nomes com curingas são
descritivos, não seletores PromQL literais.

| Painel do dashboard | Consulta / métrica |
|---|---|
| Node Status | `up{job="node-exporter"}` |
| Uptime | `time() - node_boot_time_seconds` |
| CPU Usage | `node_cpu_seconds_total` |
| CPU I/O Wait | `node_cpu_seconds_total{mode="iowait"}` |
| CPU Cores | `node_cpu_seconds_total` |
| Load Average | `node_load1`, `node_load5`, `node_load15` |
| Memory Usage | `node_memory_MemAvailable_bytes` |
| Swap Usage | `node_memory_Swap*` |
| Root Filesystem | `node_filesystem_*` |
| Disk Read | `node_disk_read_bytes_total` |
| Disk Write | `node_disk_written_bytes_total` |
| Disk I/O | `node_disk_io_time_seconds_total` |
| Network RX | `node_network_receive_bytes_total` |
| Network TX | `node_network_transmit_bytes_total` |
| Network Errors | `node_network_*_errs_total` |
| Running Processes | `node_procs_running` |
| Blocked Processes | `node_procs_blocked` |

---

## Seções sugeridas para o dashboard

As consultas documentadas aqui poderão ser organizadas posteriormente em seções de dashboards do Grafana.

---

### Visão geral do sistema

Possíveis painéis:

```text
Node Status
Hostname
Kernel Version
Uptime
CPU Cores
```

---

### CPU

Possíveis painéis:

```text
CPU Usage
CPU User
CPU System
CPU I/O Wait
Load Average
```

---

### Memória

Possíveis painéis:

```text
Memory Usage
Memory Available
Memory Cache
Swap Usage
```

---

### Armazenamento

Possíveis painéis:

```text
Filesystem Usage
Root Filesystem Usage
Inode Usage
Disk Read Throughput
Disk Write Throughput
Disk I/O Utilization
```

---

### Rede

Possíveis painéis:

```text
Network RX
Network TX
Packets RX
Packets TX
Receive Errors
Transmit Errors
Dropped Packets
```

---

### Processos e sistema

Possíveis painéis:

```text
Running Processes
Blocked Processes
Context Switches
System Interrupts
File Descriptor Usage
```

---

## Validação das consultas

Antes de utilizar uma consulta no Grafana, ela pode ser testada diretamente na interface web do Prometheus.

O Prometheus normalmente escuta em:

```text
http://localhost:9090
```

O fluxo básico de validação é:

```text
Node Exporter
     │
     ▼
Prometheus Target = UP
     │
     ▼
Prometheus Query
     │
     ▼
Valid Time Series
     │
     ▼
Grafana Panel
```

Um primeiro teste útil é:

```promql
up{job="node-exporter"}
```

Resultado esperado:

```text
1
```

Em seguida, teste:

```promql
node_uname_info{job="node-exporter"}
```

e:

```promql
node_memory_MemTotal_bytes{job="node-exporter"}
```

Se essas métricas retornarem valores válidos, o Node Exporter e o Prometheus estarão se comunicando corretamente.

---

## Diagnóstico de problemas nas consultas

Se:

```promql
up{job="node-exporter"}
```

retornar:

```text
0
```

o Prometheus conhece o alvo, mas não consegue coletar suas métricas com sucesso.

Possíveis causas incluem:

- Node Exporter interrompido;
- porta TCP incorreta;
- endereço do alvo incorreto;
- regras de firewall;
- rede de contêineres;
- configuração incorreta de `prometheus.yml`.

Se a consulta não retornar nenhum dado, verifique se o nome do job definido em:

```text
prometheus.yml
```

corresponde a:

```text
node-exporter
```

---

## Descoberta de métricas

O Node Exporter expõe métricas brutas por meio de:

```text
http://localhost:9100/metrics
```

Esse endpoint pode ser utilizado para inspecionar os nomes das métricas disponíveis.

Alguns exemplos incluem:

```text
node_cpu_seconds_total
node_memory_MemTotal_bytes
node_filesystem_size_bytes
node_disk_read_bytes_total
node_network_receive_bytes_total
node_load1
node_boot_time_seconds
```

O Prometheus armazena essas métricas como séries temporais e permite consultá-las utilizando PromQL.

---

## Filosofia das consultas do LAB 02

A finalidade deste arquivo não é apenas armazenar consultas prontas para copiar e colar.

Ele também documenta a relação entre:

```text
Linux Resource
      │
      ▼
Node Exporter Metric
      │
      ▼
PromQL Expression
      │
      ▼
Operational Indicator
      │
      ▼
Grafana Visualization
```

Por exemplo:

```text
Linux CPU
    │
    ▼
node_cpu_seconds_total
    │
    ▼
rate(...)
    │
    ▼
CPU Usage %
    │
    ▼
Grafana Gauge / Time Series
```

E:

```text
Linux RAM
    │
    ▼
node_memory_MemAvailable_bytes
    │
    ▼
PromQL Calculation
    │
    ▼
Memory Usage %
    │
    ▼
Grafana Gauge
```

Essa abordagem torna o dashboard mais fácil de:

- compreender;
- reproduzir;
- diagnosticar;
- manter;
- ampliar.

---

## Melhorias futuras

Etapas posteriores do LAB 02 poderão introduzir:

- vários hosts Linux;
- variáveis de dashboards do Grafana;
- filtragem dinâmica por `$instance`;
- filtragem dinâmica por `$hostname`;
- `$__rate_interval`;
- regras de gravação (recording rules);
- regras de alerta;
- indicadores de saturação da CPU;
- monitoramento de inodes dos sistemas de arquivos;
- análise de latência de armazenamento;
- análise de pacotes de rede;
- planejamento de capacidade;
- monitoramento preditivo;
- alertas do Grafana;
- regras de alerta do Prometheus;
- integração com o Alertmanager.

---

## Exemplo futuro de regra de gravação (recording rule)

Uma configuração posterior do Prometheus poderia pré-calcular a utilização da CPU.

Exemplo:

```yaml
groups:
  - name: linux-infrastructure
    rules:
      - record: instance:node_cpu_utilization:ratio
        expr: |
          1 - avg by (instance) (
            rate(
              node_cpu_seconds_total{
                job="node-exporter",
                mode="idle"
              }[5m]
            )
          )
```

Em vez de repetir uma expressão PromQL extensa, o Grafana poderia então consultar:

```promql
instance:node_cpu_utilization:ratio
```

As regras de gravação devem ser introduzidas somente após a compreensão dos conceitos fundamentais do PromQL.

---

## Exemplo futuro de alerta

A disponibilidade do Node Exporter poderia futuramente ser monitorada utilizando:

```promql
up{job="node-exporter"} == 0
```

Uma futura regra de alerta poderia detectar falhas de coleta dos alvos configurados do Node Exporter. Isso isoladamente
não identifica a causa nem comprova indisponibilidade do host; alvos ausentes exigem detecção separada.

Outras possíveis condições de alerta incluem:

```text
High CPU usage
High memory usage
Filesystem capacity exhaustion
High I/O wait
Node Exporter unavailable
High file descriptor utilization
```

Essas condições devem ser tratadas separadamente da construção inicial do dashboard.

---

## Referências

A documentação oficial deve ser tratada como a fonte de referência para o comportamento do Prometheus, PromQL, Node
Exporter e Grafana.

Referências recomendadas:

- [Documentação do Prometheus](https://prometheus.io/docs/)
- [Funções do PromQL](https://prometheus.io/docs/prometheus/latest/querying/functions/)
- [Prometheus Node Exporter](https://prometheus.io/docs/guides/node-exporter/)
- [Documentação do Grafana](https://grafana.com/docs/grafana/latest/)
- [Estatísticas de I/O do Linux](https://docs.kernel.org/admin-guide/iostats.html)
- [Sistema de arquivos proc do Linux](https://docs.kernel.org/filesystems/proc.html)

---

## LAB 02 — Dashboard de infraestrutura Linux

Stack de monitoramento:

```text
Linux
  +
Node Exporter
  +
Prometheus
  +
PromQL
  +
Grafana
```

Objetivo do repositório:

> Construir um dashboard reproduzível de monitoramento de infraestrutura Linux, documentando não apenas as
> visualizações, mas também as métricas, consultas, arquitetura de monitoramento e a fundamentação de cada painel.
