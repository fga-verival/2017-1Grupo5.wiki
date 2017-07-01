
# Índice

[1. Introdução](#1-introdução)

[2. PSM](#2-psm)

[3. Ferramentas](#3-ferramentas)
>[3.1 Ferramentas de testes não funcionais](#31-ferramentas-de-testes-não-funcionais)

>[3.2 Google Drive](#32-google-drive)

>[3.3 Checklist](#33-checklist)

[4. Métricas](#4-métricas)

[5. Processo de Qualidade](#5-processo-de-qualidade)
>[5.1 Qualidade do Produto](#51-qualidade-do-produto)

>[5.2 Desempenho do Processo](#52-desempenho-do-processo)

[6. Referências](#6-referências)


# 1. Introdução

<p align="justify">&emsp;&emsp; É necessário para a realização do controle de qualidade de um processo de teste a definição de um planejamento consistente e base para o levantamento sábio das métricas e seus índices, possibilitando que os gerentes tracem estratégias e tomem ações para manter o projeto dentro de seu objetivo principal. </p>
<p align="justify">&emsp;&emsp; Segundo Mills, um melhor uso de <i>métricas de software</i> contribui diretamente para uma gerência de processos mais eficaz, que por sua vez, auxilia na melhoria das estimativas de características extremamentes relevantes na qualidade do software e produtividade. </p>
<p align="justify">&emsp;&emsp; As métricas de software proporcionam uma maneira quantitativa de avaliar a qualidade dos atributos internos do produto, possibilitando avaliar a qualidade antes que ele seja criado, mas no caso deste projeto a avaliação será feita para ter base do nível de qualidade já produzido. As métricas aqui, proporcionam as informações necessárias para verificar os requisitos de forma geral. (Pressman, 2011) </p>
<p align="justify">&emsp;&emsp;  Para ser útil na prática, uma métrica de software deve ser simples e computável, persuasiva, consistente e objetiva. Ela deve ser independente da linguagem de programação e fornecer um retorno eficaz. (Pressman, 2011) </p>

# 2. PSM

<p align="justify">&emsp;&emsp; Practical Software and Systems Measurement (PSM) é uma abordagem que surgiu a partir de uma iniciativa do Departamento da Defesa norte-americano, é destinada aos gerentes de projetos de software e utilizada para o gerenciamento a partir de fatos. Tem como alvo especificar uma série de práticas, ferramentas e serviços. </p>
<p align="justify">&emsp;&emsp; Segundo Barry Boehm, o PSM é baseado em décadas de experiência de dezenas de organizações, no aprendizado da melhor forma de implementação de um programa de medição de software. Seus princípios e práticas tem sido usados, com sucesso, em uma ampla variedade de projetos com ênfase em software. </p>
<p align="justify">&emsp;&emsp; O PSM é um guia de implementação para ISO/IEC 15939 e Medição e Análise nos níveis 2/3 da CMMI. Ele é suportado por dois fortes alicerces: </p>

* Definição estrutural das medidas que serão utilizadas;
* Política de medição e análise.

<p align="justify">&emsp;&emsp; As atividades principais do PSM são: planejar, executar, avaliar e, por fim, institucionalizar e manter comprometimento. </p>

<p align="justify">&emsp;&emsp; O PSM pode ser dividido em três níveis: Categorias de Informação, Conceitos Mensuráveis e Medidas de Software. Sendo assim, ele organiza as necessidades de informação através dos atributos do produto ou do processo a serem medidos (BURGOS, 2009). Portanto, a utilização desta abordagem é mais adequada para projetos ainda em nível de desenvolvimento.</p>

# 3. Ferramentas

## 3.1 Ferramentas de testes não funcionais
<p align="justify">&emsp;&emsp;Ferramentas de teste automatizados podem ser encontradas em: [Plano de teste](https://github.com/fga-verival/2017-1Grupo5/wiki/Plano-de-Teste).</p>

## 3.2 _Google Drive_
<p align="justify">&emsp;&emsp; Ferramenta utilizada para gerar os artefatos propostos de forma que os membros da equipe possam trabalhar em conjunto.</p>

## 3.2 _Checklist_
<p align="justify">&emsp;&emsp; Ferramenta utilizada para verificar o atendimento dos pontos de qualidade levantados.</p>

# 4. Métricas

<p align="justify">&emsp;&emsp;Muitos dos fatores que compõem um bom <i>software</i> podem ser percebidos no código-fonte e alguns são exclusivos dele (Moraes et al., 2013) e o código-fonte ganha ainda mais importância com o sucesso dos Métodos Ágeis (Marchesi et al., 2003) já que suas características são mais voltadas à características de cógido. Então, seguindo as definições apresentadas e a certeza das abordagens usadas, é perceptível que o código é um dos objetivos mais importantes de avaliação de qualidade do produto, pois ele age diretamente na verificação dos requisitos do projeto. Partindo da afirmação sobre as métricas que se encontram na página [Trabalho Final T2](https://github.com/fga-verival/2017-1Grupo5/wiki/Trabalho-Final-T2)</p>

<p align="justify">&emsp;&emsp;Para complementar o controle de qualidade, utilizando das características e subcaracterísticas das normas da ISO/IEC 25000, mais especificamente dentro da Qualidade do Produto, a Performance e Confiabilidade foram os pontos principais escolhido para controle interno e externo de qualidade. Logo abaixo será descrito como cada tópico será abordado, atendido e a justificativa de sua escolha.</p>

<p align="justify">&emsp;&emsp;Com base nas medidas sugeridas pelo PSM e nas características e subcaracterísticas definidas pelas normas SQuaRE, a tabela de métricas fica da seguinte forma.</p>

<table class="tg">
  <tr>
    <th class="tg-wsnc">Características</th>
    <th class="tg-wsnc">Subcaracterísticas</th>
    <th class="tg-wsnc">Testes</th>
    <th class="tg-wsnc">Métricas</th>
  </tr>
  <tr>
    <td class="tg-e3zv" rowspan="5">Performance<br>&<br>Confiabilidade</td>
    <td class="tg-031e">Desempenho</td>
    <td class="tg-yw4l">Carga, Stress e Performance</td>
    <td class="tg-yw4l">-</td>
  </tr>
  <tr>
    <td class="tg-031e">Confiabilidade</td>
    <td class="tg-yw4l">Funcionais</td>
    <td class="tg-yw4l">Não se aplica</td>
  </tr>
</table>

<br><br>

<table class="tg">
  <tr>
    <th class="tg-wsnc">Métricas</th>
    <th class="tg-wsnc">Descrição</th>
    <th class="tg-wsnc">Indicador Bom</th>
    <th class="tg-wsnc">Respostas</th>
  </tr>
  <tr>
    <td class="tg-e3zv">Wall Time</td>
    <td class="tg-yw4l">medição real do tempo decorrido durante o teste de performance. Wall Time é afetado por qualquer outro processo que esteja rodando simultaneamente.</td>
    <td class="tg-yw4l">0,5 segundo </td>
    <td class="tg-yw4l">Verificar processos concorrentes.</td>
  </tr>
 <tr>
    <td class="tg-e3zv">Process Time</td>
    <td class="tg-yw4l">o tempo usado pelo processo. Diferentemente do Wall Time, essa métrica não é afetada por processos concorrentes.</td>
    <td class="tg-yw4l">0,5 segundo </td>
    <td class="tg-yw4l">Verificar processos concorrentes.</td>
  </tr>
  <tr>
    <td class="tg-e3zv">Memory</td>
    <td class="tg-yw4l">Mede a quantidade de memória usada para o teste de performance.</td>
    <td class="tg-yw4l">1 segundo</td>
    <td class="tg-yw4l">Verificar quantidade de objetos.</td>
  </tr>
  <tr>
    <td class="tg-e3zv">Objects</td>
    <td class="tg-yw4l">medição do número de objetos criados no tempo de execução do teste de performance.</td>
    <td class="tg-yw4l">1 segundo</td>
    <td class="tg-yw4l">Verificar acoplamentos.</td>
  </tr>
</table>

<p align="justify">&emsp;&emsp;Em um sitema, o tempo de resposta visível ao usuário é o tempo da métrica <i>wall</i> +  <i>process time</i> (Wannacot, 2000).Esperas de até um segundo dão a impressão de continuidade nas atividades entre usuário e sistema e tempo de dois segundos começam a incomoda-lo. (F. Nah, 2004 and Shneiderman 1984), com base nisso, na busca de definir um faixa aceitável dos indicadores, usou-se dessas referências citadas para definir o tempo de resposta, onde 0,5 seg para o <i>wall</i> e 0,5 seg para o <i>process time</i> garantindo ao menos o tempo máximo de aceitação ao usuário.</p>  

# 5. Processo de qualidade

## 5.1 Qualidade do produto
<p align="justify">&emsp;&emsp; O processo a seguir foi definido como forma de avaliar a qualidade das métricas: </p>

![processo de metricas](https://user-images.githubusercontent.com/18271197/27650470-7431137e-5c0b-11e7-8cf3-a803c790e0a7.png)

* **Levantar requisitos:** Escolher requisitos que serviram como base para a escolha de um <i>software</i> a ser testado.
* **Escolher áreas de qualidade:** Escolher áreas de qualidade que serão a base dos objetivos de teste do projeto. 
* **Escolher ferramentas de testes:** Escolher e analisar ferramentas que irão automatizar testes não funcionais e ferramentas de verificação de objetivos.
* **Levantar métricas:** Pesquisar e avaliar viabilidade das melhores métricas em acordo com as áreas de qualidade.

## 5.2 Desempenho do processo
<p align="justify">&emsp;&emsp; O processo a seguir foi definido como forma de avaliar os artefatos produzidos: </p>

![processo artefatos](https://user-images.githubusercontent.com/18271197/27748158-aa8c31ac-5da4-11e7-9e41-59558f2067f9.png)

* **Produzir Artefatos:** Tem por finalidade a elaboração dos Planos de Gerenciamento, feitos pela equipe de gestão do projeto, bem como demais artefatos do RUP. Os artefatos do RUP devem ser baseados em modelos definidos pela IBM e os Planos de Gerenciamento devem estar alinhados às sugestões de tópicos do PMBOK.

* **Verificar Qualidade dos artefatos:** Revisão dos artefatos produzidos, tendo como responsáveis a equipe de gerenciamento e coaches.

* **Propor Melhorias:** Serão feitas propostas de melhorias, caso seja necessário, após a verificação da qualidade dos artefatos.

# 6. Referências

><p align="justify">[1] BURGOS, OCTAVIO. Modelo de Processo para medição e análise em desenvolvimento de software baseado no CMMI. Dissertação de Mestrado. Curitiba, 2009. </p>
><p align="justify">[2] PMI. Um guia do conhecimento em gerenciamento de projetos. Guia PMBOK 5a. ed. - EUA: Project Management Institute, 2013. </p>
><p align="justify">[3] PRESSMAN, Roger S. Engenharia de Software: uma abordagem profissional. 7. ed. São Paulo: Pearson Makron Books, 2011. </p>
><p align="justify">[4] MEIRELLES, P. R. M. Monitoramento de métricas de código-fonte em projetos de software livre. São Paulo, 2013.</p>
><p align="justify">[5] UFMG - Professor Eduardo Figueiredo, Métricas CK. Disponível em: http://homepages.dcc.ufmg.br/~figueiredo/disciplinas/aulas/metricas-ck_v01.pdf. Acessado em 27 de Abril de 2017.</p>
><p align="justify">[6] R.  Basili,  Lionel  Briand and  Walcélio  L.  Melo Victor A VALIDATION OF OBJECT-ORIENTED DESIGN METRICS AS QUALITY INDICATORS. Maryland, 1995.</p>