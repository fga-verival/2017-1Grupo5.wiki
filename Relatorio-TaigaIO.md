[1. Software](#1-software)
>[1.1 Área de negócios](#11-área-de-negócios)

>[1.2 Módulos do software](#12-módulos-do-software)

>[1.3 Conteúdo funcional do software](#13-conteúdo-funcional-do-software)

>[1.4 Funcionalidade escolhida](#14-funcionalidade-escolhida)

[2. Estratégia de Testes]()
>[2.1 Níveis de Testes]()

>[2.2 Tipos de testes]()

>[2.3 Técnicas]()

>[2.4 Ferramentas Usadas]()

_______________________________

# 1. Software

![22675_423375](https://user-images.githubusercontent.com/15203823/27137447-5bb5b0e2-50f4-11e7-96a5-aaee9694a34a.jpg)

<p align="justify">&emsp;&emsp;Livre. Código aberto. <b>Taiga</b> (<a href=https://taiga.io/>https://taiga.io/</a>) é uma plataforma de gerenciamento de projetos para iniciantes e desenvolvedores e <i>designers</i> ágeis que querem uma ferramenta simples que torne o trabalho realmente agradável.</p>

## 1.1 Área de negócios

<p align="justify">&emsp;&emsp;Este <i>software</i> é uma aplicação de gerenciamento de projetos que lida desde projetos simples a complexos, de iniciantes a desenvolvedores. Conta com um <i>design</i> simples, faz uso do modelo <i>Kanban</i> ou <i>Scrum</i>, ou ambos. <i>Backlogs</i> são exibidos como uma lista de execução de todos os recursos e Histórias de usuário adicionadas ao projeto. Além de ainda integrar funções de videoconferência com o uso de serviços de terceiros.</p>

## 1.2 Módulos do software

<p align="justify"><i>Taiga</i> é composta por dois componentes: <i>taiga-front</i> e <i>taiga-back</i>.</p>

* <b>Taiga-front</b> tem o código relacionado à frente criado com <i>angularjs</i> e <i>coffeescript</i>. Ele pode ser executado em qualquer servidor de arquivos estático como <i>nginx</i>.

* <b>Taiga-back</b> tem o código relacionado ao <i>backend</i> composto por uma API, criada usando o <i>django</i> e o <i>python3</i>.

<p align="justify"><i>Taiga</i> tem alguns outros módulos, mas eles são opcionais.</p>


## 1.3 Conteúdo funcional do software

* <b>Issues:</b> Manter uma lista dos problemas e aprimoramentos que compõem seu projeto. Classificá-los e atribui-os a pessoa certa para corrigir ou monitorar cada questão.

* <b>Wiki:</b> Espaço para a documentação do seu projeto. Adicionar páginas da <i>wiki</i>, editá-las diretamente no seu navegador e fazer <i>upload</i> de conteúdo para que todos da equipe tenham a documentação necessária.

* <b>Tasks:</b> Uma tarefa (<i>task</i>) comunica a necessidade de fazer algum trabalho. Os membros da equipe podem criar e definir tarefas para representar o trabalho necessário para realizar uma história de usuário.

* <b>Team:</b> Sua equipe (team) e uma pequena página de gamificação para aprender quem e como a equipe está compartilhando as tarefas do projeto.

* <b>Integrations:</b> Taiga é só uma parte usada para gerenciar o projeto e ela foi desenvolvida para tornar fácil a conexão com outras ferramentas.

* <b>Social Management:</b> Com a gestão social do Taiga é possível ajudar outras equipes a criar o melhor roteiro para seu projeto, seguir seu trabalho e ter acesso ao caminho completo do projeto em seus cronogramas públicos.

* <b>API:</b> Taiga possui uma API REST completa (a usada pelo aplicativo da Web).

* <b>Plugins:</b> A Taiga suporta a inclusão de <i>plugins</i>, cada um possui sua própria documentação e repositório. Os <i>plugins</i> atualmente suportados são:
  * taiga-github-auth : <i>GitHub Auth plugin</i>
  * taiga-contrib-hipchat : <i>HipChat integration plugin</i>
  * taiga-contrib-letschat : <i>Lets Chat integration plugin</i>
  * taiga-contrib-slack : <i>Slack integration plugin</i>


## 1.4 Funcionalidade escolhida

<p align="justify">&emsp;&emsp;A funcionalidade escolhida foi a de criar/manter projeto, ela inclui:</p>

* Criar projeto (<i>Scrum</i> ou <i>Kanban</i>), 
* Criar, editar e deletar <i>issue</i> (<i>Scrum</i>), 
* Criar, editar e deletar US (<i>Scrum</i>), 
* Criar, editar e deletar US (<i>Kanban</i>).

# 2. Estratégia de Testes
<p align="justify">&emsp;&emsp;Segundo a funpar, a etapa de definição de estratégia para testes em um projeto descreve a abordagem ou metodologia geral e os objetivos das atividades de teste vinculadas à esse processo. Como também é passado no material de apoio da disciplina de Ver&Val, aqui são incluídos os níveis de teste que devem ser abordados, os tipos de teste que devem ser executados e os métodos ou técnicas escolhidos.</p>

## 2.1 Níveis de Testes
<p align="justify">&emsp;&emsp;Escolhida como a primeira etapa do planejamento, os níveis de testes envolvem diferentes metodologias que, de acordo o site w3ii, os principais níveis de teste de <i>software</i> são:</p>

* Teste funcional
* Testes não-funcionais

<p align="justify">&emsp;&emsp;Para o desenvolvimento deste trabalho foram escolhidos os seguintes níveis.</p>

  * <p align="justify"><b>Teste de Sistema:</b> Teste realizado em cima do sistema finalizado, completo e integrado com banco de dados, <i>hardware</i>, processos etc. Serve para avaliar a confiabilidade do <i>software</i> com seus requisitos levantados. Está envolvido em um nível mais alto de abstração.</p>

  * <p align="justify"><b>Teste de Unidade:</b> É o processo de testar individualmente as menores partes testáveis de um determinado código [], ou seja, é um teste de mais baixo nível de abstração. Sua escolha vem pela típica técnica usada (<i>white box</i>), esses testes facilitam também a depuração de código, permite paralelismo e como já é um código finalizado, e esse tipo geralmente é feito ao término da elaboração, é interessante realizar esse nível afim de simular o término do projeto.</p>

## 2.2 Tipos de Testes
<p align="justify">&emsp;&emsp;A fim de deixar os objetivos de testes mais centralizados e focados, foram escolhidos os seguintes tipos:</p>

  * <p align="justify"><b>Testes Funcionais:</b> Esta técnica vem para ajudar a validar as funcionalidade do produto em relação aos requisitos funcionais, onde o principal objetivo é encontrar discrepâncias entre a aplicação do <i>software</i> e seu requisito mais descrito.</p>

  * <p align="justify"><b>Testes de Segurança:</b> Tem a finalidade de testar a segurança do sistema buscando validar os mais diferentes fluxos e requisições de atividades. Utiliza-se os mais diversos papéis, perfis, permissões, para navegar no sistema.</p>

## 2.3 Técnicas

<p align="justify">&emsp;&emsp;Cada nível escolhido atende sua própria técnica de teste que são as seguintes:</p>

  * <p align="justify"><b>Testes de Caixa-Preta:</b> Seu objetivo é testar todas as entradas e saídas desejadas. Não se está preocupado com o código, cada saída indesejada é visto como um erro.</p>

  * <p align="justify"><b>Testes de Caixa-Branca:</b> O objetivo é testar o código. Às vezes, existem partes do código que nunca foram testadas.</p>

## 2.4 Ferramentas

<p align="justify">&emsp;&emsp; Foram escolhidas duas ferramentas para execução e auxílio nos testes propostos:</p>

### 2.4.1 PyTest

<p align="justify">&emsp;&emsp;O PyTest é um <i>framework</i> que de testes focado em aplicações desenvolvidas em Python, mas com suporte a diversas plataformas. Ele facilita a criação de testes mais simples, ou até mesmo testes funcionais mais complexos, abrangendo em seu suporte uma alta variedade de testes diferentes. Abaixo estão algumas funcionalidades que o PyTest suporta:</p>

* Executar testes criados nativamente no <i>Django</i>
* Testes Unitários
  * Assertivas sobre resultados esperados
  * Assertivas sobre erros esperados
  * Assertivas comparativas
* Testes de Interface
  * Cenários e recursos
  * Simulação de Cliente
* <i>Mock</i>
* Criação de Arquivos Temporários
* Suporte para Teste de API
* Suporte ao <i>JUnit</i>

<p align="justify">&emsp;&emsp;O <i>Django</i>, que é a base do <i>backend</i> do Taiga, também oferece suporte para testes, mas sua arquitetura está muito restrita ao ambiente de desenvolvedor. A escolha do PyTest foi devido a facilidade de uso,
 onde esta restrição não se aplica e é possível simular o uso de um usuário comum na aplicação.</p>

### 2.4.2 Model Mommy

<p align="justify">&emsp;&emsp;O <i>Model Mommy</i> é um <i>framework</i> para <i>Django</i> que tem o intuito de otimizar os testes, facilitando-os em alguns aspectos.</p>
<p align="justify">&emsp;&emsp;A funcionalidade usada foi a criação de <i>Mock</i>, que proporciona os desenvolvedor a criação de objetos com apenas uma linha de código.</p>
<p align="justify">&emsp;&emsp;O PyTest tem suporte ao <i>Mock</i>, mas não é tão trivial de ser desenvolvido, por isso o <i>Model Mommy</i> foi escolhido.</p>

# 3. Ambiente de Testes

<p align="justify">&emsp;&emsp;As descrições abaixo fornecem dados para a preparação do ambiente de execução dos testes estabelecendo toda a infraestrutura do processo. Todo o ambiente é virtual e baseado nas máquinas dos integrantes da equipe.</p>

| Sistemas |  Versões  |
|:--------:|:---------:|
|  Ubuntu  | 16.04 LTS |
|   MACOS  |     Sierra     |

## 3.1 PyTest

Para uso do PyTest, necessita-se de alguns pré-requisitos que serão listados abaixo:

* Pythons: Python 2.6,2.7,3.3,3.4,3.5, Jython, PyPy-2.3
* Platforms: Unix/Posix and Windows
* PyPI package name: pytest
* Dependencies: py, colorama (Windows), argparse (py26).

Com os pré-requisitos estabelecidos, deve-se instalar da seguinte maneira:

```bash
  pip install -U pytest
```

Para verificar se obteve êxito no instalação, digite o seguinte seguinte comando:

```bash
$ pytest --version
This is pytest version 3.x.y, imported from $PYTHON_PREFIX/lib/python3.5/site-packages/pytest.py
```

Criando o primeiro teste de exemplo com o PyTest:

```python
# conteudo do teste_exemplo.py
def func(x):
    return x + 1

def test_answer():
    assert func(3) == 5
```

Quando executado o comando "pytest", no nosso exemplo, deve-se assinalar que houve um erro no teste

```bash
$ pytest
======= test session starts ========
platform linux -- Python 3.x.y, pytest-3.x.y, py-1.x.y, pluggy-0.x.y
rootdir: $REGENDOC_TMPDIR, inifile:
collected 1 items

test_sample.py F

======= FAILURES ========
_______ test_answer ________

    def test_answer():
>       assert func(3) == 5
E       assert 4 == 5
E        +  where 4 = func(3)

test_sample.py:5: AssertionError
======= 1 failed in 0.12 seconds ========
```

## 3.2 Model Mommy

Após instalar a dependência no projeto, deve-se importar o <i>Model Mommy</i> na sua classe a ser testada

```python
from model_mommy import mommy
```

Para fazer o <i>Mock</i> no seu teste, deve-se utilizar o seguinte passo, de acordo com o seu contexto:

```python
mommy.make(Protocolo, numero='76', ano='2016', anulado=False)
```

# 4. Casos de Uso e Plano de Testes

Os Casos de Uso criados encontram-se no <i>link</i> abaixo:

https://drive.google.com/drive/folders/0B3ZTtbwuGOFrRl9odmFTbzlLejg?usp=sharing

O Roteiro de Testes encontra-se no <i>link</i> abaixo:

https://docs.google.com/document/d/1WIXhff8yfjamik6yYNvb2SdyZqcxMgpumcZyegXG4OI/edit?usp=sharing

