## Índice

[1. Sistema escolhido](#1-sistema-escolhido)
> [1.1. Área de negócios](#11-área-de-negócios)

> [1.2. Módulos do Software](#12-módulos-do-software)

> [1.3. Conteúdo Funcional do Software](#13-conteúdo-funcional-do-software)

>> [1.3.1. Conteúdo Funcional](#131-conteúdo-funcional)

>> [1.3.2. Conteúdo Não Funcional](#132-conteúdo-não-funcional)

> [1.4. Funcionalidades Escolhidas](#14-funcionalidades-escolhidas)

[2. Estratégia de Testes](#2-estratégia-de-testes)

> [2.1. Níveis de Teste](#21-níveis-de-teste)

> [2.2. Tipos de Testes](#22-tipos-de-testes)

> [2.3. Técnicas](#23-técnicas)

>> [2.3.1. Caixa Preta](#231-caixa-preta)

> [2.4. Ferramentas](#24-ferramentas)

>> [2.4.1. Ruby Prof e Rails Perftest](#241-ruby-prof-e-rails-perftest)

>> [2.4.2. Checklist](#242-checklist)

>> [2.4.2. Siege](#242-siege)

>> [2.4.4. Casos de Testes](#244-casos-de-testes)

[3. Ambiente de Testes](#3-ambiente-de-testes)

[4. Artefatos](#4-artefatos)

--------------
<br>

# 1. Sistema escolhido
<p align="justify"> &emsp;&emsp;<i>Open Source</i> e com funcionalidades bem simples, <i>Socify</i> é uma plataforma ou rede social pouco conhecida que começou a ser desenvolvida e mantida em 2015. A ideia principal é semelhante a qualquer outra plataforma de comunicação entre utilizadores, onde o usuário cria uma conta e se cadastra em uma rede social.</p>

## 1.1. Área de negócios
<p align="justify"> &emsp;&emsp;Atua no mercado de <i>softwares</i> de comunicação/redes sociais e a principal ideia do projeto é mostrar o quão simples pode ser construir uma Rede Social utilizando a linguagem Ruby por meio do <i>framework</i> Rails.</p>

## 1.2. Módulos do Software
<p align="justify"> &emsp;&emsp;<i>Socify</i> tem um repositório único na plataforma <i>Github</i> onde nele se encontra em conjuntos os módulos de <i>front-end</i> e <i>back-end</i>, em que isso é permitido pela tecnologia usada na elaboração no sistema, <i>Ruby on Rails</i>. O foco do processo de testes em questão será no <i>back-end</i>, pois por ele que é possível realizar os testes de carga e <i>stress</i> propostos no plano [organizacional]().</p>

## 1.3. Conteúdo Funcional do Software

### 1.3.1. Conteúdo Funcional
<p align="justify"> &emsp;&emsp;Basicamente, a aplicação permite realizar registro de conta, <i>login</i> de usuário e algumas funcionalidades básicas como: seguir outros usuários, comentar em publicações de outros usuários (inclui deleção de comentário também) e visualizar o  <i>feed</i> de notícias de todos os usuários - similar ao <i>Facebook</i>.</p>

### 1.3.2. Conteúdo Não Funcional
<p align="justify"> &emsp;&emsp;Como o software analisado é <i>Open-Source</i> e a documentação é feita em <i>issues</i> e superficialmente no arquivo de leia-me, podemos tirar algumas necessidades não funcionais do sistema baseados nessa documentação. Podemos notar que muitos pedidos de correção ou adição de funcionalidades está ligada a performance do <i>software</i>, como ações em tempo real, tempo de demora na conexão, recurso computacional insuficiente, quando em uso demasiado. Além dessas necessidades notou-se também pedidos sobre usabilidade, para ser agnóstica à plataforma seu conteúdo e pequenas mudanças relacionadas a páginas visuais.</p>

## 1.4. Funcionalidades Escolhidas
<p align="justify"> &emsp;&emsp;Tomando como base alguns testes em sistemas simplórios criados pelos integrantes do grupo para configurar o uso das ferramentas de testes de desempenho, a equipe tomou como base realizar o teste dentro das funcionalidades de registrar uma conta, realizar <i>login</i>, criar comentário e deletar comentário, teste estes voltados tanto para analisar os requisitos funcionais, no caso se as funcionalidades estão atendendo o esperado em acordo com a descrição dos casos de uso (link), quanto não funcionais, no caso verificações de stress, carga, tempo de resposta e confiabilidade.</p>

# 2. Estratégia de Testes
<p align="justify"> &emsp;&emsp;Segundo a funpar, a etapa de definição de estratégia para testes em um projeto descreve a abordagem ou metodologia geral e os objetivos das atividades de teste vinculadas à esse processo. Como também é passado no material de apoio da disciplina de Ver&Val, aqui são incluídos os níveis de teste que devem ser abordados, os tipos de teste que devem ser executados e os métodos ou técnicas escolhidos.</p>

## 2.1. Níveis de teste
<p align="justify"> &emsp;&emsp;Níveis de teste servem basicamente para identificar áreas faltantes e prevenir sobreposição entre as fases do ciclo de vida do desenvolvimento. Para cada fase do ciclo é realizado teste, sendo assim existem vários níveis de teste. Tendo escolhido o software <i>Socify</i>, foi definido que o foco maior dos testes realizados sobre ele, seria no nicho de testes não funcionais, mais especificamente em testes de sistema.</p>

### Teste de Sistema
<p align="justify"> &emsp;&emsp;Testes de sistema são realizados basicamente para testar a compatibilidade da aplicação com o sistema, dessa forma o sistema é testado como um todo (assim como foi definido pelo escopo do projeto), portanto são normalmente os últimos testes a serem realizados. Esses testes podem incluir  testes que investigam tanto a área de requisitos não funcionais e funcionais, que podem incluir testes baseados em riscos e/ou especificação de requisitos, caso de usos ou outros níveis de descrição do comportamento do sistema.</p>
<p align="justify"> &emsp;&emsp;Sendo assim, podemos dizer que performance de um software se enquadra nessa descrição, e para testar tal comportamento foram escolhidos diferentes tipos de teste para esse software.</p>


## 2.2. Tipos de Testes
<p align="justify"> &emsp;&emsp;<b>Teste de Carga:</b> Esta técnica é utilizada a fim de conhecer o funcionamento da aplicação em termos de como o sistema responderá quando houver grande quantidade de usuários simultâneos.</p>
<p align="justify"> &emsp;&emsp;<b>Teste de <i>Stress</i>:</b> Teste de <i>stress</i> envolve testar a capacidade de uma operação, muitas vezes até um ponto de falha, a fim de observar os resultados. Isso pode determinar a estabilidade de um determinado <i>software</i>, tendo o intuito de se certificar que um <i>software</i> não quebre em condições de recursos computacionais insuficientes.</p>
<p align="justify"> &emsp;&emsp;<b>Teste de Perfomance:</b> Esse tipo de teste tem a finalidade  de verificar o tempo de resposta de uso de determinadas funcionalidades dentro da aplicação, onde as funcionalidades a serem testados são justamente selecionadas em um plano de teste.</p>
<p align="justify"> &emsp;&emsp;<b>Teste Funcional:</b> O teste funcional é basicamente a testagem de funções de um componente ou sistema pronto. Esse teste funcional normalmente é baseado em especificação de <i>software</i>, que leva a duas possibilidades.</p>
<p align="justify"> &emsp;&emsp;<b>Testes baseados em requisitos:</b> Aqui os requisitos são priorizados dependendo do critério de risco, de acordo com os testes priorizados. Isso assegura que os testes mais importantes e críticos tenham esforços alocados.</p>
<p align="justify"> &emsp;&emsp;<b>Teste baseado em processo de negócio:</b> Nesse tipo, os cenários de uso do dia-a-dia são descritos e utiliza disso para gerar conhecimento do processo de negócio. Então esses cenários são testados baseados no conhecimento do negócio.</p>

## 2.3. Técnicas

### 2.3.1. Caixa Preta
<p align="justify"> &emsp;&emsp;Teste caixa preta, também chamado de técnica de teste de comportamento ou técnica de teste baseado em especificação, é chamado assim por tratar o sistema como uma caixa onde não se vê o interior, apenas a entrada e saída, dessa forma não se tem conhecimento do que está acontecendo dentro da caixa (sistema). Sendo assim o teste se concentra em o que o <i>software</i> faz, não em como.</p>
<p align="justify"> &emsp;&emsp;A definição de teste em caixa-preta é para tanto teste funcional e não funcional, onde o segundo está preocupado em examinar o quão bem o sistema faz o que deve fazer. Portanto, para testes de performance utilizaremos as funcionalidades de login, adicionar postagem e comentários no <i>software</i> <i>Socify</i>.</p>

## 2.4. Ferramentas
<p align="justify"> &emsp;&emsp;A fim de englobar todos os tipos de teste e objetivos de trabalhos definidos, foram escolhidas 3 ferramentas, <i>Checklist</i>, <i>Siege</i> e o <i>Ruby Prof com Rails Perftest</i> para auxílio e execução dos testes, sendo que o <i>Checklist</i> também terá participação no apoio para verificar as imposições dos casos testes descritos.</p>

### 2.4.1. Ruby Prof e Rails Perftest
<p align="justify"> &emsp;&emsp;Houve a associação de duas gems (empacotamento de frameworks para a linguagem ruby). Rails Perftest é a responsável por conseguir executar os testes de performance, era uma gem que fazia parte do core do Ruby on Rails, mas que se separou a partir da versão 4.</p>

<p align="justify"> &emsp;&emsp;Para que o Perftest consiga ser executado, é necessário conhecer o interpretador. Sendo o interpretador MRI, a associação com o Ruby Prof é obrigatória para que os testes sejam executados sem problemas.</p>

### 2.4.2. Siege
<p align="justify"> &emsp;&emsp;O Siege é um <i>command line tool</i> open source utilizado para simular requisições feitas por vários usuários em determinadas URLs. Além de simular, ele gera várias estatísticas sobre os dados gerados pelas requisições. Pode ser acessado em: <a href="https://github.com/JoeDog/siege">Siege Github</a> </p>

### 2.4.3. Checklist
<p align="justify"> &emsp;&emsp;É uma técnica bem simples que tem o intuito de criar um lista do pontos que devem ser atendidos sobre determinado assunto. Durante a realização do processo de trabalho em que está sendo usado essa técnica, deve-se definir um indivíduo para verificar se tais pontos foram passados durante a verificação dos testes. Segue link da página do <a href="https://github.com/fga-verival/2017-1Grupo5/wiki/Checklist">Checklist</a>.</p>

### 2.4.4. Casos de Testes
<p align="justify"> &emsp;&emsp;A fim de relacionar os níveis e tipos de testes com técnicas e faixas de resultados esperados, foi realizada a descrição dos casos de testes dentro dos 4 tipos definidos neste documento, carga, stress, performance e funcionalidade. Cada caso será analisado usando do Checklist. Segue o link para os casos descritos <a href="https://github.com/fga-verival/2017-1Grupo5/wiki/Descri%C3%A7%C3%A3o-de-Caso-de-Teste">Casos de Testes</a>.</p>

# 3. Ambiente de Testes

<p align="justify"> &emsp;&emsp;As descrições abaixo fornecem dados para a preparação do ambiente de execução dos testes estabelecendo toda a infraestrutura do processo. Todo o ambiente é virtual e baseado nas máquinas dos integrantes da equipe, onde para os testes funcionais qualquer máquina poderá ser utilizada sem restrições de recursos, mas para os testes não funcionais o seguinte ambiente abaixo foi escolhido:</p>

|Sistema|Versão|RAM|
|:-:|:-:|:-:|
|MacOs|Sierra|8G

# 4. Artefatos

* <a href="https://github.com/fga-verival/2017-1Grupo5/wiki/Descri%C3%A7%C3%A3o-de-Casos-de-Uso">Casos de Uso.</a>
* <a href="https://github.com/fga-verival/2017-1Grupo5/wiki/Descri%C3%A7%C3%A3o-de-Caso-de-Teste">Casos de Testes</a>.
