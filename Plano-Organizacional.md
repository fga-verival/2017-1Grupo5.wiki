[1. Introdução](#1-introdução)

>[1.1 Objetivo](#11-objetivo)

>[1.2 Visão Geral](#12-visão-geral)

[2. Tema](#2-tema)
>[2.1 Descrição](#21-descrição)

>[2.2 Problemas](#22-problemas)

>[2.3 Proposta de Solução](#23-proposta-de-solução)
>>[2.3.1 Objetivo Geral](#231-objetivo-geral)

>>[2.3.2 Objetivo Específico](#232-objetivo-específico)

>>[2.3.3 Ferramentas](#233-ferramentas)
>>>[2.3.3.1 Revisão Sistemática](#2331-revisão-sistemática)

>>>[2.3.3.2 Ferramenta de Análise](#2332-ferramenta-de-análise)

[3. Projeto](#3-projeto)

[4. Processo](#4-processo)
>[4.1 Modelagem de Verificação](#41-modelagem-de-verificação)
>>[4.1.1 Descrição](#411-descrição)

>[4.2 Modelagem dos Testes](#42-modelagem-dos-testes)
>>[4.2.1 Descrição](#421-descrição)

[5. Planejamento de Recursos](#5-planejamento-de-recursos)
>[5.1 EAP](#41-eap)

>[5.2 Descrição de Habilidades](#52-descrição-de-habilidades)

[6. Referência Bibliográfica](#6-referência-bibliográfica)

# 1. Introdução
<p align="justify">&emsp;&emsp;Em um <i>software</i>, tanto os requisitos funcionais, quanto os não funcionais, devem estar em acordo com o esperado no planejamento. A área de requisitos não funcionais é a mais abstrata ao entendimento de partes interessadas, principalmente, à profissionais que não tiveram um bom poder de abstração sobre soluções tecnológicas. O principal objetivo em realizar testes em cima de requisitos dos dois tipos, é que eles abrangem a verificação do <i>software</i> em questões de que se ele está de acordo com o esperado em nível de funcionalidades independentes e dependentes. Logo abaixo são listadas as faixas de qualidade para os requisitos não funcionais.</p>

* Funcionalidade;
* Usabilidade;
* Confiabilidade;
* Performance;
* Suportabilidade.

<p align="justify">&emsp;&emsp;Este projeto tem o intuito de descrever como será o trabalho realizado em cima da faixa de Perfomance e Confiabilidade medindo o <b>desempenho</b> de um sistema.</p>

## 1.1 Objetivo
<p align="justify">&emsp;&emsp;Sendo feita a escolha do objetivo com base nas faixas de qualidade de requisitos não funcionais, o desempenho, área escolhida, possue métricas difíceis de coletar e analisar. Para realizar a medição, deve-se considerar várias variáveis que se relacionam em um fator de desempenho como, hardware e rede, além da margem de bugs e erros das ferramentas utilizadas para a análise e sem um conhecimento base sobre a área de verificação e validação e medição e análise, muitas vezes é difícil de saber o que se deve mensurar.</p>

<p align="justify">&emsp;&emsp;A fim de seguir a proposta citada no paragrafo anterior, este documento tem como objetivo criar um roteiro de métricas de desempenho a serem medidas em uma aplicação desenvolvida em Ruby on Rails.</p>

## 1.2 Visão Geral
<p align="justify">&emsp;&emsp;Primeiramente, será detalhado o tema, no caso, desempenho de software e como como propor soluções para problemas referentes utilizando ferramentas estudadas. Logo em seguida será detalhado o projeto que será usado para estudo, depois a modelagem do processo de trabalho da equipe e em sequência é disponibilizado o cronograma e seus artefatos derivados. Finalizando este documento, será apresentado os resultados esperados pelo time.</p>

# 2. Tema
<p align="justify">&emsp;&emsp;Este tópico tem o intuito de descrever o tema escolhido para elaboração do trabalho e seus problemas. Será detalhada a proposta de solução e as técnicas e ferramentas que serão usadas para seguir o projeto com sucesso.</p>

## 2.1 Descrição
<p align="justify">&emsp;&emsp;Segundo o site da funpar [3], o teste de desempenho é uma classe de testes implementada e executada para caracterizar e avaliar o desempenho relacionado a características do objetivo do teste, como perfis de andamento, fluxo de execução, tempos de resposta, confiabilidade e limites operacionais. Com base nessa definição e ainda no material fornecido no site, o tipos de testes escolhidos para serem realizados neste projeto são:</p>

* **Teste de carga:** Verifica a aceitabilidade do comportamento de desempenho do objetivo do teste em condições operacionais variáveis (como número de usuários, número de transações, etc.), enquanto a configuração permanece constante.
* **Teste de stress:** Verifica a aceitabilidade do comportamento de desempenho do objetivo do teste quando condições anormais ou extremas forem encontradas, como a redução dos recursos ou um número extremamente alto de usuários.

<p align="justify">&emsp;&emsp;Para criar um software de qualidade é necessário que se realizem testes e análises do mesmo, durante todo o processo de desenvolvimento e não só no final, como é realizado na maioria dos casos. Quando realizado previamente, os testes resultam na diminuição de custos para corrigir falhas, aumentando assim a qualidade do produto e o valor agregado do mesmo.</p>

## 2.2 Problemas
<p align="justify">&emsp;&emsp;Como é evidenciado no estudo realizado por Vinicius Sabadoti [2], a área de teste começou a ter força no Brasil apenas por volta de 2006, mesmo novo assim, hoje ja existem vários pessoas muito bem capacitadas e a área continua em constante crescimento e evolução no país por conta do aumento no nível de complexidade dos softwares. Essa complexidade acarreta na grande responsabilidade de incrementar também a gerência de qualidade, confiabilidade e desempenho, então como é evidenciado, mais uma vez o desempenho de um software se mostra como um ponto chave na garantia de sua qualidade.</p>
<p align="justify">&emsp;&emsp;O grande problema é que mesmo com toda essa demanda na área, realizar testes em um software é uma forma muito cara e demorada para elaboração de um produto no grande mercado consumidor brasileiro, então as empresas optam apenas por desenvolver o mais rápido possível sem preocuções mais técnicas.</p>
<p align="justify">&emsp;&emsp;Então, este trabalho além de ser baseado no contexto descrito, também vem com a proposta de criar um roteiro de testes que possa ser aplicado em aplicações <i>Ruby on Rails</i> para que possa ser mostrado os grandes benefícios que um processo de teste e verificação pode fazer no desenvolvimento de um <i>software</i>, onde para isso foi escolhida a aplicação <i>Socify</i> explicada melhor no <a href="https://github.com/fga-verival/2017-1Grupo5/wiki/Plano-de-Teste">plano de teste</a>.</p>

## 2.3 Proposta de Solução
<p align="justify">&emsp;&emsp;Buscando seguir o escopo do trabalho em cima do problema descrito, serão seguidos os seguintes parâmetros:</p>

| Sigla PICO  | Contexto |
|----------|:-------------:|
| P - Problema |  Quais métricas para verificação de performance |
| I - Intervenção |    Aplicar métricas por benchmarking testing em uma aplicação Ruby on Rails   |
| C - Comparação | Nenhuma. |
| O - Outcome (resultado) | Métricas para medir performance em Ruby on Rails |

<p align="justify">&emsp;&emsp;A partir do processo de revisão sistemática que se encontra em detalhes na próxima subseção, chegou-se à seguinte pergunta de pesquisa a fim de atender as necessidades do problema: <b>"Quais métricas métricas de performance para aplicações Ruby on Rails?"</b></p>

### 2.3.1 Objetivo Geral
<p align="justify">&emsp;&emsp;Encontrar quais métricas para se medir por benchmarking testing, sendo o requisito não funcional a referência.</p>

### 2.3.2 Objetivo Específico
<p align="justify">&emsp;&emsp;Aplicar as métricas em uma aplicação Ruby on Rails por meio de benchmarking testing.</p>

### 2.3.3 Ferramentas

#### 2.3.3.1 Revisão Sistemática

**String de Busca**

<p align="justify">&emsp;&emsp;A partir da pergunta de pesquisa selecionada pelo PICO, chegou-se às seguintes strings de busca:</p>
   
* "software metrics" OR "software verification" AND "performance"
* "benchmarking software testing performance"
* "software metrics performance"

**Critérios de Seleção**
* Artigos que relacionam software e medida de desempenho;
* Artigos que relacionam framework com performance.
* Exclusos qualquer artigo que não seja de ciência da computação e engenharia.

**Base**
* Scopus

#### 2.3.3.2 Ferramenta de Análise
<b>Benchmarking Testing</b>

* O próprio Framework possui uma ferramenta interna de benchmarking test que será utilizado no projeto. Para detalhes, acessar: http://guides.rubyonrails.org/v3.2.13/performance_testing.html

# 3. Projeto
## Product Backlog
 Para a idealização da escolha de projeto modelo, criou-se duas histórias de usuário base para iniciar a busca de um <i>software</i>.

| US |      Descrição     |  Pontuação |
|----|:-----------------------------------------------------------------------------------------------------:|--:|
| 01 |  Eu, como usuário, desejo logar e deslogar no sistema.       | - |
| 02 |  Eu, como usuário, quero manter serviços básicos em cima de um aspecto do sistema. Ex: criar, editar e deletar algum objeto.| - |

## Critérios de Aceitação
* US01
   * Validação de acesso via email e senha;
   * Acesso gratuito;
* US02
   * Poder manipular a forma de criar, editar e deletar um objeto do sistema;

## Benchmarking Testing
O teste de benchmarking funciona por meio de referências dadas para medir a performance, no caso do projeto, as referências serão a partir dos requisitos não funcionais. 

# 4. Processo

## 4.1 Modelagem de Verificação
<p align="justify">&emsp;&emsp;O processo de Verificação está modelado respeitando as requisições e restrições impostas na documentação do nível D do MPS br na parte de resultados esperados da área de verificação.</p>

![processo de ver val](https://cloud.githubusercontent.com/assets/18271197/26408950/8b577fa4-4075-11e7-90d2-cdbc48e95e7a.png)

<p align="justify">&emsp;&emsp;Dentro de todo processo de verificação e validação de algumas empresa ou projeto existem bem definidos os papéis do setor de testes. Os que serão usados nestes projeto e seus respectivos responsáveis estão listados logo abaixo.</p>

* <b>Papéis</b>
>* Gerente de Testes - Elmar
>* Líder de Testes - Wesley
>* Arquiteto de Testes - Danilo
>* Analista de Testes - Thiago
>* Analistas de Automação de Testes - Vitor e Cecília
>* Testadores - Lucas, Maria e Emanuel

### 4.1.1 Descrição

|Atividade|Descrição|Papéis|Pontos atendidos|
|:-:|:-:|:-:|:-:|
|**Escolher objetivos de controle**|Escolha dos pontos do projeto que devem ser realizadas as análises|Equipe|VER 1|
|**Definir estratégia e critérios de análise**|Modelagem dos processos, estratégias de análise e definição das métricas e seus indicadores|Gerente de Testes, Analista de Testes e Líder de Testes|VER 2 e VER 3|
|**Definir Cronograma de Ver&Val**|Elaboração da EAP|Equipe|VER 2|
|**Escolher e preparar ambiente de Testes**|Definir responsáveis por executarem os testes e as configurações do ambiente da máquina|Arquiteto de Testes e Testadores|VER 3|
|**Definir ferramentas, técnicas e papéis**|Escolher ferramentas para testes, técnicas de verificação e definir papéis para a equipe|Arquiteto de Testes, Analista de Testes e Gerente de Testes|VER 3|
|**Execução dos Testes**|Executar testes|Analista de automação de Testes, Testadores e Líder de Testes|VER 4 e VER 5|
|**Análise dos Resultados**|Analisar resultados vindos dos testes|Gerente de Testes|VER 6

## 4.2 Modelagem dos Testes
<p align="justify">&emsp;&emsp;A modelagem do processo de testes se encaixa paralelamente dentro das atividades do processo de verificação.</p>

* **1º Versão:**

![processo de testes](https://cloud.githubusercontent.com/assets/18271197/26409049/d9507526-4075-11e7-825c-b06f11261df9.png)

<p align="justify">&emsp;&emsp;Ao decorrer do andamento do projeto, foram notadas alguns pontos no processo que deveriam ser modificados ou melhorados. No caso de processo de testes, foi percebido que para poder gerar casos de testes consistentes e que tivessem base para poder expressar seus limites de qualidade, seria necessário primeiro a geração de casos de uso abstratos. Outra mudança feita em questão de ver a necessidadade de aplicar a inspeção em cima dessas descrições citadas em busca de fortalecer a consistência do processo.

* **2º Versão:**

![processo de testes](https://user-images.githubusercontent.com/18271197/27618316-e17b4398-5b91-11e7-8109-fd4db213af78.png)

### 4.2.1 Descrição

* **Descrição do losango**
>* **Cinza:** inspeção realizada pelo Gerente e Líder de Testes.

|Atividade|Descrição|Papéis|Referência ao processo de verificação|
|:-:|:-:|:-:|:-:|
|**Adicionar dados de testes de desempenho**|Procurar e anotar dados de outros projetos parecidos para futuras comparações|Equipe|Escolher objetivos de controle|
|**Gerar os Casos de Uso abstratos**|Descrever casos de uso para que os casos de testes tenham algum ponto de partida|Analista de Testes e Gerente de Testes|Definir estratégia e critérios de análise|
|**Gerar os Casos de testes abstratos**|Descrever casos de testes de base para a execução|Analista de Testes e Gerente de Testes|Definir estratégia e critérios de análise|
|**Gerar Script de Desempenho**|Elaboração da EAP e do Cronograma|Analista de Testes e Líder de Testes|Definir estratégia e critérios de análise|
|**Plano de Testes**|Definir responsáveis por executarem os testes e as configurações do ambiente da máquina|Gerente de Testes|Definir técnicas, ferramentas e papéis|
|**Execução dos Testes**|Executar plano de testes|Analista de automação de Testes e Testadores|Execução dos Testes|
|**Reportar resultados**|Anotar resultados dos testes|Líder de Testes|Execução dos Testes
|**Analisar resultados**|Analisar resultados vindos dos testes|Gerente de Testes|Análise dos Resultados

# 5. Planejamento de Recursos
<p align="justify">&emsp;&emsp;Este tópico tem a finalidade de descrever a estratégia de trabalho que a equipe definiu para alocar e controlar os recursos do projeto.</p>

## 5.1 EAP
<p align="justify">&emsp;&emsp;A EAP é uma ferramenta que se escolhido seu uso dentro de um trabalho, deve ser construída logo no início. Ela fornece uma visão ampla das principais etapas do projeto, para assim, ser utilizada no intuito de alinhar o entendimento geral do escopo entre as partes interessadas e serve também para integrar todas as áreas [1], além de que deve ser usada para validar a primeira definição de entregas com o cliente, patrocinador ou interessado em avaliar e acompanhar o projeto.</p>

<p align="justify">&emsp;&emsp;A escolha de uso desta ferramenta veio pelo fato de ser um processo de trabalho ainda desconhecido e pela equipe ser muito grande, contendo nove pessoas, assim sendo, difícil o controle. A EAP ajudará no alinhamento total de toda a equipe para dar sequência ao projeto dando suporte a verificação de atividades do processo ja realizadas.</p>

![eap](https://cloud.githubusercontent.com/assets/18271197/25465187/28c9d00c-2ad7-11e7-9131-2384e739faef.png)


## 5.2 Descrição de Habilidades
<p align="justify">&emsp;&emsp;Para poder alocar os recursos na elaboração do cronograma e controlar o nível de conhecimento das pessoas envolvidas, é importante evidenciar os conhecimentos gerais e específicos individuais dos membros da equipe, sendo assim, logo abaixo se encontra um quadro com o nível de conhecimento de cada um, onde a faixa é definida como Ruim, Médio e Bom</p>

| Membro/Conteúdo | V&V | Revisão Sistemática | Ferramenta de Análise | Ruby on Rails |
|-----------------|:---:|:-------------------:|:---------------------:|:-------------:|
| Elmar           |  Bom  |          Médio          |           Bom           |       Ruim       |
| Cecília         |  Ruim   |        Ruim             |         Médio              |       Médio        |
| Emanuel         |  Médio   |         Bom            |        Ruim               |       Médio        |
| Lucas           |  Médio   |         Médio            |        Ruim               |       Bom        |
| Vitor           |  Ruim   |         Ruim            |        Médio               |       Bom        |
| Thiago          |  Ruim   |         Bom            |        Ruim               |       Bom        |
| Maria           |  Ruim   |         Bom            |        Ruim               |       Ruim        |
| Wesley          |  Bom  |          Médio           |        Bom               |        Bom       |
| Danilo          |  Médio  |          Médio           |        Bom               |        Bom       |

# 6. Referência Bibliográfica

[1] PMI (PROJECT MANAGEMENT INSTITUTE). Um Guia do Conhecimento em Gerenciamento de Projetos (Guia PMBOK®) – Quinta Edição. Newtown Square: Project Management Institute, 2009.

[2] Vinicius Sabadoti, Historico sobre testes de software. Disponível em <<https://viniciussabadoti.wordpress.com/2010/08/03/historico-sobre-testes-de-software/>>. Acessado em 26 de Abril de 2017.

[3] Funpar, Teste de Desempenho. Disponível em <<http://www.funpar.ufpr.br:8080/rup/process/workflow/test/co_perfo.htm>>. Acessado em 26 de Abril de 2017.

[4] Qualidade Br, Cargos Fábrica de Testes. Disponível em <<https://qualidadebr.wordpress.com/tag/cargos/>>. Acessado em 22 de Maio de 2017.