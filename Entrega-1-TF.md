[1. Introdução](#1-introdução)

Em um software, não basta apenas que os requisitos funcionais estejam de acordo com o que o cliente espera, mas também alguns requisitos mais abstratos, que são os requisitos não funcionais. 

Os requisitos não funcionais são abrangentes em sua forma de medir para poder verificar se está de acordo com o que se espera do software em desenvolvimento. Estes requisitos abrangem: 
* Funcionalidade;
* Usabilidade;
* Confiabilidade;
* Performance;
* Suportabilidade.

Este projeto se concentra na categoria **desempenho**.
>[1.1 Objetivo](#11-objetivo)

Assim como as outras categorias de requisitos não funcionais, o desempenho de um software possuem métricas difíceis de estimar, várias variáveis que se relacionam em um fator de desempenho como hardware, rede, etc e muitas vezes é difícil de saber o que se deve mensurar.

O objetivo do presente trabalho tem como objetivo criar um roteiro de métricas a serem medidas em uma aplicação desenvolvida em Ruby on Rails, para que possa servir como um guia para estes projetos.
>[1.2 Visão Geral](#12-visão-geral)

>[1.3 Acrônimos e Abreviações](#13-acrônimos-e-abreviações)

[2. Tema](#2-tema)
>[2.1 Descrição](#21-descrição)
A partir do processo de revisão sistemática que se encontra em detalhes na próxima subseção, chegou-se à seguinte pergunta de pesquisa: **"Quais métricas métricas de performance para aplicações Ruby on Rails?"**
>[2.2 Problemas](#22-Estratégia PICO)
| Sigla PICO  |      Contexto      |
|----------|:-------------:|
| P - Problema |  Quais métricas para verificação de performance |
| I - Intervenção |    Aplicar métricas por benchmarking testing em uma aplicação Ruby on Rails   |
| C - Comparação | Nenhuma. |
| O - Outcome (resultado) | Métricas para medir performance em Ruby on Rails |
>[2.3 Proposta de Solução](#23-proposta-de-solução)
>>[2.3.1 Objetivo Geral](#231-objetivo-geral)
Encontrar quais métricas para se medir por benchmarking testing, sendo o requisito não funcional a referência.
>>[2.3.2 Objetivo Específico](#232-objetivo-específico)
Aplicar as métricas em uma aplicação Ruby on Rails por meio de benchmarking testing.

>>[2.3.3 Ferramentas](#233-ferramentas)
>>>[2.3.3.2 Ferramenta de Análise](#2332-ferramenta-de-análise)
* Benchmarking Testing
   * O próprio Framework possui uma ferramenta interna de benchmarking test que será utilizado no projeto. Para detalhes, acessar: http://guides.rubyonrails.org/v3.2.13/performance_testing.html

[3. Projeto](#3-projeto)

## Product Backlog
 Para a idealização do projeto modelo, criou-se três histórias de usuário base para o sistema, considerando-se como a menor pontuação representando a criação de uma controller integrada com uma view, sendo a pontuação mínima igual a 2.

| US |      Descrição     |  Pontuação |
|----|:-----------------------------------------------------------------------------------------------------:|--:|
| 01 |  Como usuário, quero manter minha própria conta, para que eu possa utilizar o serviço de lista.       | 5 |
| 02 |  Como usuário, quero manter um registro do que desejo comprar, para que eu possa gerenciar esta lista.| 5 |

## Critérios de Aceitação
* US01
   * Usuário deve estar logado para poder operar a lista;
   * A senha deve possuir de 1 até 10 caracteres;
   * A senha deve suportar qualquer tipo de caractere;
   * O username deve possuir de 3 a 10 caracteres;
   * O username deve ter apenas letras e números em sua constituição.
* US02
   * Os produtos da lista deverão ter operações de um CRUD completo;
   * Os produtos adicionados deverão ter um id, nome do produto, descrição, data de adição e de alteração.
## NFR
## Benchmarking Testing
O teste de benchmarking funciona por meio de referências dadas para medir a performance, no caso do projeto, as referências serão a partir dos requisitos não funcionais. 
## Projeto em Ruby on Rails

[4. Abordagem Proposta](#4-abordagem-proposta)
>[4.1 Justificativa](#41-justificativa)

>[4.2 Modelagem do Processo](#42-modelagem-do-processo)

[5. Planejamento de Recursos](#5-planejamento-de-recursos)
>[5.1 EAP](#51-eap)

>[5.2 Descrição de Habilidades](#52-descrição-de-habilidades)

>[5.3 Cronograma](53-cronograma)

[6. Resultados Esperados](#6-resultados-esperados)

[7. Referência Bibliográfica](#7-referência-bibliográfica)

# 1. Introdução
<p align="justify">&emsp;&emsp;</p>

## 1.1 Objetivo
<p align="justify">&emsp;&emsp;</p>

## 1.2 Visão Geral
<p align="justify">&emsp;&emsp;</p>

## 1.3 Acrônimos e Abreviações
<p align="justify">&emsp;&emsp;</p>

# 2. Tema
<p align="justify">&emsp;&emsp;</p>

## 2.1 Descrição
<p align="justify">&emsp;&emsp;</p>

## 2.2 Problemas
<p align="justify">&emsp;&emsp;</p>

## 2.3 Proposta de Solução
<p align="justify">&emsp;&emsp;</p>

### 2.3.1 Objetivo Geral
<p align="justify">&emsp;&emsp;</p>

### 2.3.2 Objetivo Específico
<p align="justify">&emsp;&emsp;</p>

### 2.3.3 Ferramentas
<p align="justify">&emsp;&emsp;</p>

#### 2.3.3.1 Revisão Sistemática
<p align="justify">&emsp;&emsp;</p>

#### 2.3.3.2 Ferramenta de Análise
<p align="justify">&emsp;&emsp;</p>

# 5. Planejamento de Recursos
<p align="justify">&emsp;&emsp;Este tópico tem a finalidade de descrever a estratégia de trabalho que a equipe definiu para alocar e controlar os recursos do projeto.</p>

## 5.1 EAP
<p align="justify">&emsp;&emsp;A EAP é uma ferramenta que se escolhido seu uso dentro de um trabalho, deve ser construída logo no início. Ela fornece uma visão ampla das principais etapas do projeto, para assim, ser utilizada no intuito de alinhar o entendimento geral do escopo entre as partes interessadas e serve também para integrar todas as áreas [1], além de que deve ser usada para validar a primeira definição de entregas com o cliente, patrocinador ou interessado em avaliar e acompanhar o projeto.</p>

<p align="justify">&emsp;&emsp;A escolha de uso desta ferramenta veio pelo fato de ser um processo de trabalho ainda desconhecido e pela equipe ser muito grande, contendo nove pessoas, assim sendo, difícil o controle. A EAP ajudará no alinhamento total de toda a equipe para dar sequência ao projeto dando suporte a construção do cronograma.</p>

![eap](https://cloud.githubusercontent.com/assets/18271197/25465187/28c9d00c-2ad7-11e7-9131-2384e739faef.png)


## 5.2 Descrição de Habilidades
<p align="justify">&emsp;&emsp;Para poder alocar os recursos na elaboração do cronograma e controlar o nível de conhecimento das pessoas envolvidas, é importante evidenciar os conhecimentos gerais e específicos individuais dos membros da equipe, sendo assim, logo abaixo se encontra um quadro com o nível de conhecimento de cada um, onde a faixa é definida como Ruim, Médio e Bom</p>

| Membro/Conteúdo | V&V | Revisão Sistemática | Ferramenta de Análise | Ruby on Rails |
|-----------------|:---:|:-------------------:|:---------------------:|:-------------:|
| Elmar           |  Médio  |          Médio          |           Bom           |       Ruim       |
| Cecília         |     |                     |                       |               |
| Emanuel         |     |                     |                       |               |
| Lucas           |     |                     |                       |               |
| Vitor           |     |                     |                       |               |
| Thiago          |     |                     |                       |               |
| Maria           |     |                     |                       |               |
| Wesley          |  Médio  |          Médio           |        Bom               |        Bom       |


## 5.3 Cronograma
<p align="justify">&emsp;&emsp;</p>