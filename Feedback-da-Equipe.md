## Índice

[1. Processos](#1-processos)
>[1.1 Ver&Val](#11-ver&Val)

>[1.2 Testes](#12-testes)
>>[1.2.1 Desempenho](#121-desempenho)

>>[1.2.2 Carga e Stress](#122-carga-e-stress)

>>[1.2.3 Funcionais](#124-funcionais)

[2. Ferramentas](#2-ferramentas)
>[2.1 _Ruby Prof_ e _Rails Perftest_](#21-ruby-prof-e-rails-perftest)

>[2.2 _Siege_](#22-siege)

>[2.3 _Checklis_](#23-checklist)

[3. Conclusão](#3-conclusão)

----
<br>

# 1. Processos

## 1.1 Ver&Val
<p align="justify">&emsp;&emsp;Procuramos modelar apenas o processo de verificação, pois não poderíamos inserir a validação de requisitos no nosso contexto já que não temos contato com o cliente do projeto testado. A maior dificuldade neste ponto foi a dificuldade da equipe em aderir ao processo, principalmente na definição de papéis, onde muito deles não poderiam ser seguidos a risca, mas de alguma forma testamos simula-los para ganho de experiência nesta área de estudo. Um ponto positivo que gostamos de seguir foi no momento da modelagem, a associação que procuramos realizar das atividades do processo com o pontos a serem atendidos do MPSBr.</p>

## 1.2 Testes

### 1.2.1 Desempenho

<p align="justify"> &emsp;&emsp; A partir da ferramenta interna do <i>Ruby on Rails</i> para teste de performance, existem oito métricas[1]. As métricas escolhidas para o teste de performance foram as quatro listadas abaixo:</p>

 * <b><i>Wall Time</i></b>

<p align="justify"> &emsp;&emsp; Faz a medição real do tempo decorrido durante o teste de performance. <i>Wall Time</i> é afetado por qualquer outro processo que esteja rodando simultaneamente.</p>

<p align="justify"> &emsp;&emsp; Essa métrica é sempre importante para verificar se outros processos que rodam simultaneamente interferem de maneira significativa. Por vezes, um servidor comporta não apenas o <i>deploy</i> da aplicação, mas também outros processos que podem ou não fazer parte da aplicação e/ou podem ser separados do mesmo servidor.</p>

* <b><i>Process Time</i></b>

<p align="justify"> &emsp;&emsp; Mede o tempo usado pelo processo. Diferentemente do <i>Wall Time</i>, essa métrica não é afetada por processos concorrentes. Então, é provável que o tempo gasto pelo processo seja constante independente da carga da máquina.</p>

<p align="justify"> &emsp;&emsp; Aqui é importante ter uma medida para comparar com a medição em <i>Wall Time</i> e verificar se a diferença é muito significante.</p>

* <b><i>Memory</i></b>

<p align="justify"> &emsp;&emsp; Mede a quantidade de memória usada para o teste de performance.</p>

<p align="justify"> &emsp;&emsp; A quantidade de uso de memória é importante para a tomada de diversas decisões para uma aplicação, principalmente quando ela é escalável.</p>

* <b><i>Objects</i></b>

<p align="justify"> &emsp;&emsp; Faz a medição do número de objetos criados no tempo de execução do teste de performance.</p>

<p align="justify"> &emsp;&emsp; A quantidade de objetos pode indicar alguma anomalia que auxilia num provável consumo excessivo de memória e, por isso, é importante sua análise.</p>

### 1.2.2 Carga e _Stress_
<p align="justify"> &emsp;&emsp; Por meio de ferramentas de automação, é possível realizar os testes de Carga e de <i>Stress</i> nas aplicações Ruby on Rails, que são testes para avaliar a performance dos sistemas em relação ao uso excessivo e em massa do mesmo, para verificar o nível de acesso que o mesmo pode suportar.</p>

### 1.2.3 Funcionais
<p align="justify"> &emsp;&emsp; Realizar testes por meio de Casos de Testes bem descritos de requisitos funcionais do sistema, onde a equipe selecionou, para o trabalho, duas funcionalidades básicas de CRUD do <i>software</i>.</p>

# 2. Ferramentas

## 2.1 _Ruby Prof_ e _Rails Perftest_
Ruby Prof (para interpretador MRI) e Rails Perftest são associados para criar testes de performance profile ou benchmark, sendo o teste de profile mais profundo, podendo englobar mais tipos de teste.

É interessante utilizar essas ferramentas para a análise de tempo gasto para os casos de teste de performance utilizadas, entretanto elas apresentam alguns problemas que não foi solucionado até o fim do trabalho, entre eles:
* Em teste profile o gasto de memória sempre foi de 0 bytes, uma hipótese seria que o gasto do teste poderia ser de uma fração de bytes não contabilizados, entretanto isso não é certo e seria necessário averiguar com mais cuidado, já que tudo se consome memória para processamento e geralmente maior que 1 byte;

* Em teste benchmarking, o teste de memória não era suportada;

* Se torna complicado criar testes que envolvem concorrência com essa ferramenta.

## 2.2 _Siege_
É uma ferramenta que faz teste de carga e stress. Como não foi possível criar testes que envolvem concorrência utilizando o Rails Perftest para os casos de teste de carga para login, foi escolhido a ferramenta opensource Siege.

A ferramenta bombardeia a aplicação com requisições, porém, não foi possível criar simulações para efetuar o login, já que não foi possível acessa via post a página de login, sempre ocorrendo erro. Assim, fez-se a simulação através da referência de múltiplos acessos ao mesmo tempo com as páginas, sem necessariamente efetuar-se o login.

## 2.3 _Checklist_
<p align="justify"> &emsp;&emsp; O <i>checklist</i> foi utilizado pela equipe para verificar se os testes estavam ou não de acordo com o funcionamento esperado do sistema, onde, a cada execução de teste, é possível observar se o produto está funcionando de maneira correta ao que foi proposto.</p>


# 3. Conclusão
<p align="justify"> &emsp;&emsp; Ao longo do trabalho a equipe observou alguns fatos e chegou a algumas conclusões que serão explicitadas nos paragrafos a seguir.
</p>
<p align="justify"> &emsp;&emsp; A primeira coisa a ser feita pela equipe foi um Plano Organizacional para ter conhecimento das habilidades dos integrantes para que assim fossem alocados em determinadas tarefas no trabalho. O objetivo seria medir o desempenho de uma aplicação desenvolvida em <i>Ruby on Rails</i> de acordo com um processo que passou por todo o processo de Verificação e Validação, como mostra no <a href="https://github.com/fga-verival/2017-1Grupo5/wiki/Plano-Organizacional#4-processo">Item 4 - Processo</a> do Plano Organizacional.
</p>
<p align="justify"> &emsp;&emsp;Com a organização definida foram feitos mais dois artefatos, o Plano de Qualidade e o <i>Checklist</i>, este último com o objetivo de ter um controle do que a equipe de fato conseguiu testar e medir. Para nos guiar também fizemos uso das descrições dos casos de uso a serem medidos e descrição dos casos de testes a serem feitos.</p>
<p align="justify"> &emsp;&emsp;Usamos de um projeto base para fazer todos os testes definidos, o que era possível logar e criar uma conta. Ao migrarmos para um software de complexidade maior e já disponível para uso no mercado, nos deparamos com sistuações adversas as encontradas ao executarmos nosso processo no Projeto Base.</p>
<p align="justify"> &emsp;&emsp;Ao executarmos os testes em softwares existentes o nível de requisições inseridas pelos testes deixaram o equipamento muito lento não conseguindo chegar até o final desse procedimento, impedindo assim que a equipe colhesse tais informações.</p>
<p align="justify"> &emsp;&emsp; Após executar todo o processo foi observado que  de fato é muito dificil medir requisitos não-funcionais e definir indicadores para tais métricas, para isso é necessário uma pesquisa bibliográfica bem aprofundada. A equipe se equivicou a princípio com os indicadores mas após mais algumas pesquisas foi possível ter isso bem definido. Como mostra o <a href= "https://github.com/fga-verival/2017-1Grupo5/wiki/Plano-de-Qualidade#4-m%C3%A9tricas">Item 4 - Métricas</a> do Plano de Qualidade.</p>

## 3.1 Trabalhos Futuros
A partir do processo, ferramentas e alguns dados obtidos, sugere-se como trabalho futuro um estudo sobre correlação entre satisfação do usuário e o tempo de resposta para determinada ação ou conjunto de ações de um caso de uso.