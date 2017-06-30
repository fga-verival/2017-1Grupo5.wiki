## Índice

[1. Introdução](#1-introdução)

[2. Teste de Desempenho](#2-teste-de-desempenho)

[3. Processo](#3-processo)

[4. Conclusão](#4-conclusão)

----
<br>

## 1. Introdução
 
## 2. Teste de Desempenho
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

## 3. Processo

## 4. Conclusão
