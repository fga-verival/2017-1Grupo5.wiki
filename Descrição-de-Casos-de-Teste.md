##  Índice

[1. Fluxo Principal - Registro de Conta](#1-fluxo-principal---registro-de-conta)

[2. Fluxo de Exceção - E-mail Existente - Registro de Conta](#2-fluxo-de-exceção---e-mail-existente---registro-de-conta)

[3. Fluxo de Exceção - Match de Senhas - Registro de Conta](#3-fluxo-de-exceção---match-de-senhas---registro-de-conta)

[4. Fluxo de Exceção - Dados em Branco - Registro de Conta](#4-fluxo-de-exceção---dados-em-branco---registro-de-conta)

[5. Fluxo de Exceção - Senhas Incorretas - Registro de Conta](#5-fluxo-de-exceção---senhas-incorretas---registro-de-conta)

[6. Fluxo Principal - Login de Usuário - Login Correto](#6-fluxo-principal---login-de-usuário---login-correto)

[7. Fluxo de Exceção - Login de Usuário - E-mail Inválido](#7-fluxo-de-exceção---login-de-usuário---e-mail-inválido)

[8. Fluxo de Exceção - Login de Usuário - Senha Inválida](#8-fluxo-de-exceção---login-de-usuário---senha-inválida)

[9. Fluxo de Exceção - Login de Usuário - Dados em Branco](#9-fluxo-de-exceção---login-de-usuário---dados-em-branco)

[10. Fluxo Principal - Login de Usuário - Carga](#10-fluxo-principal---login-de-usuário---carga)

[11. Fluxo Principal - Login de Usuário - Stress](#11-fluxo-principal---login-de-usuário---stress)

[12. Fluxo Principal - Login de Usuário - Performance](#12-fluxo-principal---login-de-usuário---performance)


----
<br>


## 1. Fluxo Principal - Registro de Conta

<table class="tg">
  <tr>
    <td class="tg-e3zv"><b>Descrição</b></td>
    <td class="tg-031e">Teste de criação de conta.</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Objetivo</b></td>
    <td class="tg-031e">Esse caso de teste tem a finalidade de testar a criação de contas dentro do sistema.</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Requisito</b></td>
    <td class="tg-031e">Caso de Uso - Registro de Conta</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Foco de Qualidade</b></td>
    <td class="tg-031e">Funcionalidade</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Nível</b></td>
    <td class="tg-031e">Funcional</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Tipo</b></td>
    <td class="tg-031e">Teste de Sistema</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Técnica</b></td>
    <td class="tg-031e">Caixa Preta</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Ambiente</b></td>
    <td class="tg-031e">Computador do Testador em acordo com o ambiente de teste definido, com acesso à internet</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Responsáveis</b></td>
    <td class="tg-031e">Lucas</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Pré-condições</b></td>
    <td class="tg-031e">O ator deve estar na tela de registro</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Pós-condições</b></td>
    <td class="tg-031e">O sistema deve mostrar a mensagem de confirmação de cadastro</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Procedimento básico</b></td>
    <td class="tg-031e">O ator cria uma conta, preenchendo os campos com dados válidos</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Resultados esperados</b></td>
    <td class="tg-031e">1. O sistema valida os dados de entrada do usuário; <br>2. O sistema busca na base de dados pela chave de cadastro (e-mail), para verificar a existência dessa chave, a fim de evitar duplicações; <br>3. O sistema envia uma mensagem de cadastro realizado para o usuário; <br>4. O sistema envia um e-mail de confirmação de conta para o e-mail do registro da conta; <br>5. Com o usuário validando o registro por meio do e-mail, o sistema salva os dados do registro na base de dados; <br>6. Ao final desse fluxo, o sistema deve disponibilizar a conta para realizar login</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Ponto no Ciclo de Vida</b></td>
    <td class="tg-031e">Execução do plano de testes</td>
  </tr>
</table>

## 2. Fluxo de Exceção - E-mail Existente - Registro de Conta

<table class="tg">
  <tr>
    <td class="tg-e3zv"><b>Descrição</b></td>
    <td class="tg-031e">Teste de criação de conta inválida - e-mail.</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Objetivo</b></td>
    <td class="tg-031e">Esse caso de teste tem a finalidade de testar a criação de contas inválidas por meio da duplicidade do e-mail.</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Requisito</b></td>
    <td class="tg-031e">Caso de Uso - Registro de Conta</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Foco de Qualidade</b></td>
    <td class="tg-031e">Funcionalidade/Confiabilidade</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Nível</b></td>
    <td class="tg-031e">Funcional</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Tipo</b></td>
    <td class="tg-031e">Teste de Sistema</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Técnica</b></td>
    <td class="tg-031e">Caixa Preta</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Ambiente</b></td>
    <td class="tg-031e">Computador do Testador em acordo com o ambiente de teste definido, com acesso à internet</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Responsáveis</b></td>
    <td class="tg-031e">Lucas</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Pré-condições</b></td>
    <td class="tg-031e">O ator deve estar na tela de registro</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Pós-condições</b></td>
    <td class="tg-031e">O sistema deve mostrar a mensagem de erro de e-mail já utilizado</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Procedimento básico</b></td>
    <td class="tg-031e">O ator cria uma conta, preenchendo os campos com dados válidos, mas com um e-mail já existente na base de dados.</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Resultados esperados</b></td>
    <td class="tg-031e">1. O sistema valida os dados de entrada do usuário;<br>2. O sistema identifica a duplicidade da chave primária do registro;<br>3. O sistema envia uma mensagem de erro ao usuário, identificando o erro de duplicidade do e-mail;<br>4. O sistema impede a criação da conta.</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Ponto no Ciclo de Vida</b></td>
    <td class="tg-031e">Execução do plano de testes</td>
  </tr>
</table>

## 3. Fluxo de Exceção - Match de Senhas - Registro de Conta

<table class="tg">
  <tr>
    <td class="tg-e3zv">Descrição</td>
    <td class="tg-031e">Teste de criação de conta (senhas incorretas).</td>
  </tr>
  <tr>
    <td class="tg-e3zv">Objetivo</td>
    <td class="tg-031e">Esse caso de teste tem a finalidade de testar a criação de contas provendo a senha e confirmação de senha divergentes.</td>
  </tr>
  <tr>
    <td class="tg-e3zv">Requisito</td>
    <td class="tg-031e">Caso de Uso - Registro de Conta</td>
  </tr>
  <tr>
    <td class="tg-e3zv">Foco de Qualidade</td>
    <td class="tg-031e">Funcionalidade/Confiabilidade</td>
  </tr>
  <tr>
    <td class="tg-e3zv">Nível</td>
    <td class="tg-031e">Funcional</td>
  </tr>
  <tr>
    <td class="tg-e3zv">Tipo</td>
    <td class="tg-031e">Teste de Sistema</td>
  </tr>
  <tr>
    <td class="tg-e3zv">Técnica</td>
    <td class="tg-031e">Caixa Preta</td>
  </tr>
  <tr>
    <td class="tg-e3zv">Ambiente</td>
    <td class="tg-031e">Computador do Testador em acordo com o ambiente de teste definido, com acesso à internet</td>
  </tr>
  <tr>
    <td class="tg-e3zv">Responsáveis</td>
    <td class="tg-031e">Lucas</td>
  </tr>
  <tr>
    <td class="tg-e3zv">Pré-condições</td>
    <td class="tg-031e">O ator deve estar na tela de registro</td>
  </tr>
  <tr>
    <td class="tg-e3zv">Pós-condições</td>
    <td class="tg-031e">O sistema deve mostrar a mensagem de erro de senha e confirmação de senha incorretos.</td>
  </tr>
  <tr>
    <td class="tg-e3zv">Procedimento básico</td>
    <td class="tg-031e">O ator cria uma conta, preenchendo os campos com dados válidos, mas a senha e sua confirmação divergentes.</td>
  </tr>
  <tr>
    <td class="tg-e3zv">Resultados esperados</td>
    <td class="tg-031e">1. O sistema valida os dados de entrada do usuário;<br>2. O sistema identifica a divergência entre as senhas;<br>3. O sistema impede o registro da conta, mostrando a mensagem de erro.</td>
  </tr>
  <tr>
    <td class="tg-e3zv">Ponto no Ciclo de Vida</td>
    <td class="tg-031e">Execução do plano de testes</td>
  </tr>
</table>

## 4. Fluxo de Exceção - Dados em Branco - Registro de Conta

<table class="tg">
  <tr>
    <td class="tg-e3zv"><b>Descrição</b></td>
    <td class="tg-031e">Teste de criação de conta (campos em branco).</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Objetivo</b></td>
    <td class="tg-031e">Esse caso de teste tem a finalidade de testar a criação de contas com o não preenchimento de campos obrigatórios.</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Requisito</b></td>
    <td class="tg-031e">Caso de Uso - Registro de Conta</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Foco de Qualidade</b></td>
    <td class="tg-031e">Funcionalidade/Confiabilidade</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Nível</b></td>
    <td class="tg-031e">Funcional</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Tipo</b></td>
    <td class="tg-031e">Teste de Sistema</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Técnica</b></td>
    <td class="tg-031e">Caixa Preta</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Ambiente</b></td>
    <td class="tg-031e">Computador do Testador em acordo com o ambiente de teste definido, com acesso à internet</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Responsáveis</b></td>
    <td class="tg-031e">Lucas</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Pré-condições</b></td>
    <td class="tg-031e">O ator deve estar na tela de registro</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Pós-condições</b></td>
    <td class="tg-031e">O sistema deve mostrar a mensagem de erro, mostrando que o campo que está em branco deve ser preenchido.</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Procedimento básico</b></td>
    <td class="tg-031e">O ator cria uma conta, não preenchendo campos obrigatórios</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Resultados esperados</b></td>
    <td class="tg-031e">1. O sistema valida os dados de entrada do usuário;<br>2. O sistema identifica a não existência de dados nos campos obrigatórios;<br>3. O sistema impede o registro da conta, mostrando a mensagem de erro.</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Ponto no Ciclo de Vida</b></td>
    <td class="tg-031e">Execução do plano de testes</td>
  </tr>
</table>

## 5. Fluxo de Exceção - Senhas Incorretas - Registro de Conta

<table class="tg">
  <tr>
    <td class="tg-e3zv"><b>Descrição</b></td>
    <td class="tg-031e">Teste de criação de conta (senhas incorretas).</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Objetivo</b></td>
    <td class="tg-031e">Esse caso de teste tem a finalidade de testar a criação de contas provendo a senha e confirmação de senha divergentes.</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Requisito</b></td>
    <td class="tg-031e">Caso de Uso - Registro de Conta</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Foco de Qualidade</b></td>
    <td class="tg-031e">Funcionalidade/Confiabilidade</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Nível</b></td>
    <td class="tg-031e">Funcional</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Tipo</b></td>
    <td class="tg-031e">Teste de Sistema</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Técnica</b></td>
    <td class="tg-031e">Caixa Preta</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Ambiente</b></td>
    <td class="tg-031e">Computador do Testador em acordo com o ambiente de teste definido, com acesso à internet</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Responsáveis</b></td>
    <td class="tg-031e">Lucas</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Pré-condições</b></td>
    <td class="tg-031e">O ator deve estar na tela de registro</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Pós-condições</b></td>
    <td class="tg-031e">O sistema deve mostrar a mensagem de erro de senha e confirmação de senha incorretos.</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Procedimento básico</b></td>
    <td class="tg-031e">O ator cria uma conta, preenchendo os campos com dados válidos, mas a senha e sua confirmação divergentes.</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Resultados esperados</b></td>
    <td class="tg-031e">1. O sistema valida os dados de entrada do usuário;<br>2. O sistema identifica a divergência entre as senhas;<br>3. O sistema impede o registro da conta, mostrando a mensagem de erro.</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Ponto no Ciclo de Vida</b></td>
    <td class="tg-031e">Execução do plano de testes</td>
  </tr>
</table>

## 6. Fluxo Principal - Login de Usuário - Login Correto

<table class="tg">
  <tr>
    <td class="tg-e3zv"><b>Descrição</b></td>
    <td class="tg-031e">Teste de login de usuário.</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Objetivo</b></td>
    <td class="tg-031e">Esse caso de teste tem a finalidade de testar o correto funcionamento do login</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Requisito</b></td>
    <td class="tg-031e">Caso de Uso - Login de Usuário</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Foco de Qualidade</b></td>
    <td class="tg-031e">Funcionalidade/Confiabilidade</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Nível</b></td>
    <td class="tg-031e">Funcional</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Tipo</b></td>
    <td class="tg-031e">Teste de Sistema</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Técnica</b></td>
    <td class="tg-031e">Caixa Preta</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Ambiente</b></td>
    <td class="tg-031e">Computador do Testador em acordo com o ambiente de teste definido, com acesso à internet</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Responsáveis</b></td>
    <td class="tg-031e">Lucas</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Pré-condições</b></td>
    <td class="tg-031e">O ator deve estar na tela de login</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Pós-condições</b></td>
    <td class="tg-031e">O sistema deve mostrar logar o usuário no sistema</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Procedimento básico</b></td>
    <td class="tg-031e">O ator preenche os campos corretamente e realiza o login no sistema</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Resultados esperados</b></td>
    <td class="tg-031e">1. O sistema valida os dados de entrada do usuário;<br>2. O sistema identifica a existência do usuário na base de dados;<br>3. O sistema valida a senha de entrada;<br>4. O sistema permite o usuário de logar no mesmo.</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Ponto no Ciclo de Vida</b></td>
    <td class="tg-031e">Execução do plano de testes</td>
  </tr>
</table>

## 7. Fluxo de Exceção - Login de Usuário - E-mail Inválido

<table class="tg">
  <tr>
    <td class="tg-e3zv"><b>Descrição</td>
    <td class="tg-031e">Teste de login de usuário (e-mail inválido).</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Objetivo</td>
    <td class="tg-031e">Esse caso de teste tem a finalidade de testar se o usuário consegue entrar no sistema sem dados válidos</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Requisito</td>
    <td class="tg-031e">Caso de Uso - Login de Usuário</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Foco de Qualidade</td>
    <td class="tg-031e">Funcionalidade/Confiabilidade</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Nível</b></td>
    <td class="tg-031e">Funcional</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Tipo</b></td>
    <td class="tg-031e">Teste de Sistema</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Técnica</b></td>
    <td class="tg-031e">Caixa Preta</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Ambiente</b></td>
    <td class="tg-031e">Computador do Testador em acordo com o ambiente de teste definido, com acesso à internet</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Responsáveis</b></td>
    <td class="tg-031e">Lucas</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Pré-condições</b></td>
    <td class="tg-031e">O ator deve estar na tela de login</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Pós-condições</b></td>
    <td class="tg-031e">O sistema deve impedir o login do usuário, mostrando a mensagem de erro</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Procedimento básico</b></td>
    <td class="tg-031e">O ator preenche os campos incorretamente e tenta realizar o login no sistema</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Resultados esperados</b></td>
    <td class="tg-031e">1. O sistema valida os dados de entrada do usuário;<br>2. O sistema identifica a existência de dados incorretos;<br>3. O sistema inviabiliza o login;<br>4. O sistema mostra a mensagem de erro.</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Ponto no Ciclo de Vida</b></td>
    <td class="tg-031e">Execução do plano de testes</td>
  </tr>
</table>

## 8. Fluxo de Exceção - Login de Usuário - Senha Inválida

<table class="tg">
  <tr>
    <td class="tg-031e"><b>Descrição</b></td>
    <td class="tg-031e">Teste de login de usuário (senha inválida).</td>
  </tr>
  <tr>
    <td class="tg-031e"><b>Objetivo</b></td>
    <td class="tg-031e">Esse caso de teste tem a finalidade de testar se o usuário consegue entrar no sistema sem dados válidos</td>
  </tr>
  <tr>
    <td class="tg-031e"><b>Requisito</b></td>
    <td class="tg-031e">Caso de Uso - Login de Usuário</td>
  </tr>
  <tr>
    <td class="tg-031e"><b>Foco de Qualidade</b></td>
    <td class="tg-031e">Funcionalidade/Confiabilidade</td>
  </tr>
  <tr>
    <td class="tg-031e"><b>Nível</b></td>
    <td class="tg-031e">Funcional</td>
  </tr>
  <tr>
    <td class="tg-031e"><b>Tipo</b></td>
    <td class="tg-031e">Teste de Sistema</td>
  </tr>
  <tr>
    <td class="tg-031e"><b>Técnica</b></td>
    <td class="tg-031e">Caixa Preta</td>
  </tr>
  <tr>
    <td class="tg-031e"><b>Ambiente</b></td>
    <td class="tg-031e">Computador do Testador em acordo com o ambiente de teste definido, com acesso à internet</td>
  </tr>
  <tr>
    <td class="tg-031e"><b>Responsáveis</b></td>
    <td class="tg-031e">Lucas</td>
  </tr>
  <tr>
    <td class="tg-031e"><b>Pré-condições</b></td>
    <td class="tg-031e">O ator deve estar na tela de login</td>
  </tr>
  <tr>
    <td class="tg-031e"><b>Pós-condições</b></td>
    <td class="tg-031e">O sistema deve impedir o login do usuário, mostrando a mensagem de erro</td>
  </tr>
  <tr>
    <td class="tg-031e"><b>Procedimento básico</b></td>
    <td class="tg-031e">O ator preenche os campos incorretamente e tenta realizar o login no sistema</td>
  </tr>
  <tr>
    <td class="tg-031e"><b>Resultados esperados</b></td>
    <td class="tg-031e">1. O sistema valida os dados de entrada do usuário;<br>2. O sistema identifica a existência de dados incorretos;<br>3. O sistema inviabiliza o login;<br>4. O sistema mostra a mensagem de erro.</td>
  </tr>
  <tr>
    <td class="tg-031e"><b>Ponto no Ciclo de Vida</b></td>
    <td class="tg-031e">Execução do plano de testes</td>
  </tr>
</table>

## 9. Fluxo de Exceção - Login de Usuário - Dados em Branco

<table class="tg">
  <tr>
    <td class="tg-e3zv"><b>Descrição</b></td>
    <td class="tg-031e">Teste de login (campos em branco).</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Objetivo</b></td>
    <td class="tg-031e">Esse caso de teste tem a finalidade de testar o login de contas com o não preenchimento de campos obrigatórios.</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Requisito</b></td>
    <td class="tg-031e">Caso de Uso - Login de Usuário</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Foco de Qualidade</b></td>
    <td class="tg-031e">Funcionalidade/Confiabilidade</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Nível</b></td>
    <td class="tg-031e">Funcional</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Tipo</b></td>
    <td class="tg-031e">Teste de Sistema</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Técnica</b></td>
    <td class="tg-031e">Caixa Preta</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Ambiente</b></td>
    <td class="tg-031e">Computador do Testador em acordo com o ambiente de teste definido, com acesso à internet</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Responsáveis</b></td>
    <td class="tg-031e">Lucas</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Pré-condições</b></td>
    <td class="tg-031e">O ator deve estar na tela de login</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Pós-condições</b></td>
    <td class="tg-031e">O sistema deve mostrar a mensagem de erro, mostrando que o campo que está em branco deve ser preenchido.</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Procedimento básico</b></td>
    <td class="tg-031e">O ator cria uma conta, não preenchendo campos obrigatórios</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Resultados esperados</b></td>
    <td class="tg-031e">1. O sistema valida os dados de entrada do usuário;<br>2. O sistema identifica a não existência de dados nos campos obrigatórios;<br>3. O sistema impede o login da conta, mostrando a mensagem de erro.</td>
  </tr>
  <tr>
    <td class="tg-e3zv"><b>Ponto no Ciclo de Vida</b></td>
    <td class="tg-031e">Execução do plano de testes</td>
  </tr>
</table>

## 10. Fluxo Principal - Login de Usuário - Carga

<table class="tg">
  <tr>
    <td class="tg-031e"><b>Descrição</b></td>
    <td class="tg-031e">Teste de login de usuário.</td>
  </tr>
  <tr>
    <td class="tg-031e"><b>Objetivo</b></td>
    <td class="tg-031e">Esse caso de teste tem a finalidade de testar a funcionalidade de login do sistema, para o caso de 1000 usuários simultâneos.</td>
  </tr>
  <tr>
    <td class="tg-031e"><b>Requisito</b></td>
    <td class="tg-031e">Caso de Uso - Login de Usuário</td>
  </tr>
  <tr>
    <td class="tg-031e"><b>Foco de Qualidade</b></td>
    <td class="tg-031e">Funcionalidade</td>
  </tr>
  <tr>
    <td class="tg-031e"><b>Nível</b></td>
    <td class="tg-031e">Não Funcional</td>
  </tr>
  <tr>
    <td class="tg-031e"><b>Tipo</b></td>
    <td class="tg-031e">Teste de Sistema</td>
  </tr>
  <tr>
    <td class="tg-031e"><b>Técnica</b></td>
    <td class="tg-031e">Caixa Preta</td>
  </tr>
  <tr>
    <td class="tg-031e"><b>Ambiente</b></td>
    <td class="tg-031e">Computador do Testador em acordo com o ambiente de teste definido, com acesso à internet</td>
  </tr>
  <tr>
    <td class="tg-031e"><b>Responsáveis</b></td>
    <td class="tg-031e">Wesley</td>
  </tr>
  <tr>
    <td class="tg-031e"><b>Pré-condições</b></td>
    <td class="tg-031e">Os atores devem estar na tela principal do sistema, sem terem realizado login.</td>
  </tr>
  <tr>
    <td class="tg-031e"><b>Pós-condições</b></td>
    <td class="tg-031e">O sistema finalizar a atividade e se manter estável</td>
  </tr>
  <tr>
    <td class="tg-031e"><b>Procedimento básico</b></td>
    <td class="tg-031e">Os atores entram com os dados válidos nos campos de e-mail e senha para realizarem o login.</td>
  </tr>
  <tr>
    <td class="tg-031e"><b>Resultados esperados</b></td>
    <td class="tg-031e">O sistema deve suportar o total de requisições e responder cada uma sem erro.</td>
  </tr>
  <tr>
    <td class="tg-yw4l"><b>Ponto no Ciclo de Vida</b></td>
    <td class="tg-yw4l">Execução do plano de testes</td>
  </tr>
</table>

## 11. Fluxo Principal - Login de Usuário - Stress

<table class="tg">
  <tr>
    <td class="tg-031e"><b>Descrição</b></td>
    <td class="tg-031e">Teste de login de usuário.</td>
  </tr>
  <tr>
    <td class="tg-031e"><b>Objetivo</b></td>
    <td class="tg-031e">Esse caso de teste tem a finalidade de testar o ponto de falha da funcionalidade de login do sistema, onde será acrescentado de forma constante o número de requisições simultâneas até o ponto de falha.</td>
  </tr>
  <tr>
    <td class="tg-031e"><b>Requisito</b></td>
    <td class="tg-031e">Caso de Uso - Login de Usuário</td>
  </tr>
  <tr>
    <td class="tg-031e"><b>Foco de Qualidade</b></td>
    <td class="tg-031e">Não funcional</td>
  </tr>
  <tr>
    <td class="tg-031e"><b>Nível</b></td>
    <td class="tg-031e">Não Funcional</td>
  </tr>
  <tr>
    <td class="tg-031e"><b>Tipo</b></td>
    <td class="tg-031e">Teste de Sistema</td>
  </tr>
  <tr>
    <td class="tg-031e"><b>Técnica</td>
    <td class="tg-031e">Caixa Preta</b></td>
  </tr>
  <tr>
    <td class="tg-031e"><b>Ambiente</b></td>
    <td class="tg-031e">Computador do Testador em acordo com o ambiente de teste definido, com acesso à internet</td>
  </tr>
  <tr>
    <td class="tg-031e"><b>Responsáveis</b></td>
    <td class="tg-031e">Wesley</td>
  </tr>
  <tr>
    <td class="tg-031e"><b>Pré-condições</b></td>
    <td class="tg-031e">Os atores devem estar na tela principal do sistema, sem terem realizado login.</td>
  </tr>
  <tr>
    <td class="tg-031e"><b>Pós-condições</b></td>
    <td class="tg-031e">A falha do sistema após algumas iterações de teste.</td>
  </tr>
  <tr>
    <td class="tg-031e"><b>Procedimento básico</b></td>
    <td class="tg-031e">Os atores entram com os dados válidos nos campos de e-mail e senha para realizarem o login.</td>
  </tr>
  <tr>
    <td class="tg-031e"><b>Resultados esperados</b></td>
    <td class="tg-031e">Número limite de usuários simultâneos utilizando a funcionalidade de login, sem que ocorra erros no login.</td>
  </tr>
  <tr>
    <td class="tg-031e"><b>Ponto no Ciclo de Vida</b></td>
    <td class="tg-031e">Execução do plano de testes</td>
  </tr>
</table>

## 12. Fluxo Principal - Login de Usuário - Performance

<table class="tg">
  <tr>
    <td class="tg-031e"><b>Descrição</b></td>
    <td class="tg-031e">Teste de login de usuário.</td>
  </tr>
  <tr>
    <td class="tg-031e"><b>Objetivo</b></td>
    <td class="tg-031e">Esse caso de teste tem a finalidade de analisar o tempo de resposta da funcionalidade de login do sistema, onde será cronometrado a partir do momento de envio da requisição do pedido de login até a resposta de autenticação do usuário.</td>
  </tr>
  <tr>
    <td class="tg-031e"><b>Requisito</b></td>
    <td class="tg-031e">Caso de Uso - Login de Usuário</td>
  </tr>
  <tr>
    <td class="tg-031e"><b>Foco de Qualidade</b></td>
    <td class="tg-031e">Não funcional</td>
  </tr>
  <tr>
    <td class="tg-031e"><b>Nível</b></td>
    <td class="tg-031e">Não Funcional</td>
  </tr>
  <tr>
    <td class="tg-031e"><b>Tipo</b></td>
    <td class="tg-031e">Teste de Sistema</td>
  </tr>
  <tr>
    <td class="tg-031e"><b>Técnica</b></td>
    <td class="tg-031e">Caixa Preta</td>
  </tr>
  <tr>
    <td class="tg-031e"><b>Ambiente</b></td>
    <td class="tg-031e">Computador do Testador em acordo com o ambiente de teste definido, com acesso à internet</td>
  </tr>
  <tr>
    <td class="tg-031e"><b>Responsáveis</b></td>
    <td class="tg-031e">Wesley</td>
  </tr>
  <tr>
    <td class="tg-031e"><b>Pré-condições</b></td>
    <td class="tg-031e">Os atores devem estar na tela principal do sistema, sem terem realizado login.</td>
  </tr>
  <tr>
    <td class="tg-031e"><b>Pós-condições</b></td>
    <td class="tg-031e">O usuário realizar login no sistema.</td>
  </tr>
  <tr>
    <td class="tg-031e"><b>Procedimento básico</b></td>
    <td class="tg-031e">Os atores entram com os dados válidos nos campos de e-mail e senha para realizarem o login.</td>
  </tr>
  <tr>
    <td class="tg-031e"><b>Resultados esperados</b></td>
    <td class="tg-031e">Coleta do tempo de resposta do login.<br>1. O usuário entra com os dados válidos de email e senha.<br>2. O sistema recebe a requisição de login.<br>3. É cronometrado o momento de envio.<br>4. O sistema retorna uma resposta para o usuário.<br>5. É cronometrado o momento de resposta.<br>6. É calculada a diferença nesses momentos de tempo.</td>
  </tr>
  <tr>
    <td class="tg-031e"><b>Ponto no Ciclo de Vida</b></td>
    <td class="tg-031e">Execução do plano de testes</td>
  </tr>
</table>