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
<p align="justify"> &emsp;&emsp; Ao longo do trabalho a equipe observou alguns fatos e chegou a algumas conclusões que serão explicitadas nos paragrafos a seguir.
</p>
<p align="justify"> &emsp;&emsp; A primeira coisa a ser feita pela equipe foi um Plano Organizacional para ter conhecimento das habilidades dos integrantes para que assim fossem alocados em determinadas tarefas no trabalho. O objetivo seria medir o desempenho de uma aplicação desenvolvida em Ruby on Rails de acordo com um processo que passou por todo o processo de Verificação e Validação, como mostra no <a href="https://github.com/fga-verival/2017-1Grupo5/wiki/Plano-Organizacional#4-processo">Item 4 - Processo</a> do Plano Organizacional.
</p>
<p align="justify"> &emsp;&emsp;Com a organização definida foram feitos mais dois artefatos, o Plano de Qualidade e o <i>Checklist</i>, este último com o objetivo de ter um controle do que a equipe de fato conseguiu testar e medir. Para nos guiar também fizemos uso das descrições dos casos de uso a serem medidos e descrição dos casos de testes a serem feitos.</p>
<p align="justify"> &emsp;&emsp;Usamos de um projeto base para fazer todos os testes definidos, o que era possível logar e criar uma conta. Ao migrarmos para um software de complexidade maior e já disponível para uso no mercado, nos deparamos com sistuações adversas as encontradas ao executarmos nosso processo no Projeto Base.</p>
<p align="justify"> &emsp;&emsp;Ao executarmos os testes em softwares existentes o nível de requisições inseridas pelos testes deixaram o equipamento muito lento não conseguindo chegar até o final desse procedimento, impedindo assim que a equipe colhesse tais informações.</p>
<p align="justify"> &emsp;&emsp; Após executar todo o processo foi observado que  de fato é muito dificil medir requisitos não-funcionais e definir indicadores para tais métricas, para isso é necessário uma pesquisa bibliográfica bem aprofundada. A equipe se equivicou a princípio com os indicadores mas após mais algumas pesquisas foi possível ter isso bem definido. Como mostra o <a href= "https://github.com/fga-verival/2017-1Grupo5/wiki/Plano-de-Qualidade#4-m%C3%A9tricas">Item 4 - Métricas</a> do Plano de Qualidade.</p>
