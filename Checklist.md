## Índice

[1. Testes Funcionais](#1-testes-funcionais)
>[1.1 Registro de Conta](#11-registro-de-conta)

>[1.1.1 Fluxo Principal](#111-fluxo-principal)

---------------
<br>

# 1. Testes Funcionais

## 1.1 Registro de Conta

### 1.1.1 Fluxo Principal

* [ ] O sistema valida os dados de entrada do usuário
* [ ] O sistema busca na base de dados pela chave de cadastro (e-mail), para verificar a existência dessa chave, a fim de evitar duplicações;
* [ ] O sistema envia uma mensagem de cadastro realizado para o usuário;
* [ ] O sistema envia um e-mail de confirmação de conta para o e-mail do registro da conta;
* [ ] Com o usuário validando o registro por meio do e-mail, o sistema salva os dados do registro na base de dados;
* [ ] Ao final desse fluxo, o sistema deve disponibilizar a conta para realizar <i>login</i>

### 1.1.2 Fluxo Alternativo - email existente

* [ ] O sistema valida os dados de entrada do usuário
* [ ] O sistema identifica a duplicidade da chave primária do registro;
* [ ] O sistema envia uma mensagem de erro ao usuário, identificando o erro de duplicidade do e-mail;
* [ ] O sistema impede a criação da conta.

### 1.1.3 Fluxo Alternativo - <i>match</i> de senhas

* [ ] O sistema valida os dados de entrada do usuário;
* [ ] O sistema identifica a divergência entre as senhas;
* [ ] O sistema impede o registro da conta, mostrando a mensagem de erro

### 1.1.4 Fluxo Alternativo - dados em branco

* [ ] O sistema valida os dados de entrada do usuário;
* [ ] O sistema identifica a não existência de dados nos campos obrigatórios;
* [ ] O sistema impede o registro da conta, mostrando a mensagem de erro.

### 1.1.5 Fluxo Alternativo - senhas incorretas

* [ ] O sistema valida os dados de entrada do usuário;
* [ ] O sistema identifica a divergência entre as senhas;
* [ ] O sistema impede o registro da conta, mostrando a mensagem de erro

## 1.2 Login de usuário

### 1.2.1 Fluxo Principal

* [ ] O sistema valida os dados de entrada do usuário;
* [ ] O sistema identifica a existência do usuário na base de dados;
* [ ] O sistema valida a senha de entrada;
* [ ] O sistema permite o usuário de logar no mesmo.

### 1.2.2 Fluxo Alternativo - email inválido

* [ ] O sistema valida os dados de entrada do usuário;
* [ ] O sistema identifica a existência de dados incorretos;
* [ ] O sistema inviabiliza o login;
* [ ] O sistema mostra a mensagem de erro.

### 1.2.2 Fluxo Alternativo - senha inválida

* [ ] O sistema valida os dados de entrada do usuário;
* [ ] O sistema identifica a existência de dados incorretos;
* [ ] O sistema inviabiliza o login;
* [ ] O sistema mostra a mensagem de erro.

# 2. Testes Não-Funcionais (Login de Usuário)

## 2.1 Testes de Carga

* [ ] O sistema deve suportar o total de requisições e responder cada uma sem erro.
* [ ] O sistema finalizar a atividade de forma a se manter estável e funcional.

## 2.2 Testes de Stress

* [ ] Número limite de usuários simultâneos utilizando a funcionalidade de login, sem que ocorra erros no login.
* [ ] A falha do sistema após algumas iterações de teste.

## 2.3 Testes de Performance

* [ ] Coleta do tempo de resposta do login.
* [ ] O usuário entra com os dados válidos de email e senha.
* [ ] O sistema recebe a requisição de login.
* [ ] É cronometrado o momento de envio.
* [ ] O sistema retorna uma resposta para o usuário.
* [ ] É cronometrado o momento de resposta.
* [ ] É calculada a diferença nesses momentos de tempo.

