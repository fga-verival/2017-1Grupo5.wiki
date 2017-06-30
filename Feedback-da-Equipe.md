## Índice

[1. Processos](#1-processos)
>[1.1 Ver&Val](#11-ver&Val)

>[1.2 Testes](#12-testes)
>>[1.2.1 Desempenho](#121-desempenho)

>>[1.2.2 Carga](#122-carga)

>>[1.2.3 _Stress_](#123-stress)

>>[1.2.4 Funcionais](#124-funcionais)

[2. Ferramentas](#2-ferramentas)
>[2.1 _Ruby Prof_ e _Rails Perftest_](#21-ruby-prof-e-rails-perftest)

>[2.2 _Siege_](#22-siege)

>[2.3 _Checklis_](#23-checklist)

[3. Conclusão](#3-conclusão)

----
<br>

# 1. Processos 

## 1.1 Ver&Val

## 1.2 Testes

### 1.2.1 Desempenho

<b>[Reavaliar este texto (Daqui ate ...)]</b>

<p align="justify"> &emsp;&emsp; A partir da ferramenta interna do Ruby on Rails para teste de performance possui oito métricas[1]. As métricas escolhidas para o teste de performance foram quatro, listadas abaixo:</p>

 * <b>Wall Time</b>

<p align="justify"> &emsp;&emsp; Faz a medição real do tempo decorrido durante o teste de performance. Wall Time é afetado por qualquer outro processo que esteja rodando simultaneamente.</p> 

<p align="justify"> &emsp;&emsp; Essa métrica é sempre importante para verificar se outros processos que rodam simultaneamente interferem de maneira significativa. Por vezes um servidor comporta não apenas o deploy da aplicação, mas também outros processos que podem ou não fazer parte da aplicação e/ou podem ser separados do mesmo servidor.</p>

* <b>Process Time</b>

<p align="justify"> &emsp;&emsp; Mede o tempo usado pelo processo. Diferentemente do Wall Time, essa métrica não é afetada por processos concorrentes. Então, é provável que o tempo gasto pelo processo seja constante independente da carga da máquina.</p>

<p align="justify"> &emsp;&emsp; Aqui é importante ter uma medida para comparar com a medição em Wall Time e verificar se a diferença é muito significante.</p>

* <b>Memory</b>

<p align="justify"> &emsp;&emsp; Mede a quantidade de memória usada para o teste de performance.</p>

<p align="justify"> &emsp;&emsp; A quantidade de uso de memória é importante para a tomada de diversas decisões para uma aplicação, principalmente quando ela é escalável.</p> 

* <b>Objects</b>

<p align="justify"> &emsp;&emsp; Faz a medição do número de objetos criados no tempo de execução do teste de performance.</p>

<p align="justify"> &emsp;&emsp; A quantidade de objetos pode indicar alguma anomalia que auxilia num provável consumo excessivo de memória e, por isso, é importante sua análise.</p>

<b>[Reavaliar este texto ... Aqui]</b>

### 1.2.2 Carga

### 1.2.3 _Stress_

### 1.2.4 Funcionais

# 2. Ferramentas

## 2.1 _Ruby Prof_ e _Rails Perftest_

## 2.2 _Siege_

## 2.3 _Checklist_

# 3. Conclusão
