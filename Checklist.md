## Índice

[1. Testes Funcionais](#1-testes-funcionais)
>[1.1 Registro de Conta](#11-registro-de-conta)

>[1.1.1 Fluxo Principal](#111-fluxo-principal)

---------------
<br>

# 1. Testes Funcionais

## 1.1 Registro de Conta

### 1.1.1 Fluxo Principal

* [x] O sistema valida os dados de entrada do usuário
* [x] O sistema busca na base de dados pela chave de cadastro (e-mail), para verificar a existência dessa chave, a fim de evitar duplicações;
* [x] O sistema envia uma mensagem de cadastro realizado para o usuário;
* [x] O sistema envia um e-mail de confirmação de conta para o e-mail do registro da conta;
* [x] Com o usuário validando o registro por meio do e-mail, o sistema salva os dados do registro na base de dados;
* [x] Ao final desse fluxo, o sistema deve disponibilizar a conta para realizar <i>login</i>

### 1.1.2 Fluxo Alternativo - email existente

* [x] O sistema valida os dados de entrada do usuário
* [x] O sistema identifica a duplicidade da chave primária do registro;
* [x] O sistema envia uma mensagem de erro ao usuário, identificando o erro de duplicidade do e-mail;
* [x] O sistema impede a criação da conta.

### 1.1.3 Fluxo Alternativo - <i>match</i> de senhas

* [x] O sistema valida os dados de entrada do usuário;
* [x] O sistema identifica a divergência entre as senhas;
* [x] O sistema impede o registro da conta, mostrando a mensagem de erro

### 1.1.4 Fluxo Alternativo - dados em branco

* [x] O sistema valida os dados de entrada do usuário;
* [x] O sistema identifica a não existência de dados nos campos obrigatórios;
* [x] O sistema impede o registro da conta, mostrando a mensagem de erro.

### 1.1.5 Fluxo Alternativo - senhas incorretas

* [x] O sistema valida os dados de entrada do usuário;
* [x] O sistema identifica a divergência entre as senhas;
* [x] O sistema impede o registro da conta, mostrando a mensagem de erro

## 1.2 Login de usuário

### 1.2.1 Fluxo Principal

* [x] O sistema valida os dados de entrada do usuário;
* [x] O sistema identifica a existência do usuário na base de dados;
* [x] O sistema valida a senha de entrada;
* [x] O sistema permite o usuário de logar no mesmo.

### 1.2.2 Fluxo Alternativo - email inválido

* [x] O sistema valida os dados de entrada do usuário;
* [x] O sistema identifica a existência de dados incorretos;
* [x] O sistema inviabiliza o login;
* [x] O sistema mostra a mensagem de erro.

### 1.2.2 Fluxo Alternativo - senha inválida

* [x] O sistema valida os dados de entrada do usuário;
* [x] O sistema identifica a existência de dados incorretos;
* [x] O sistema inviabiliza o login;
* [x] O sistema mostra a mensagem de erro.

# 2. Testes Não-Funcionais (Login de Usuário)

## 2.1 Testes de Carga

* [ ] O sistema deve suportar o total de requisições e responder cada uma sem erro.
  * A simulação com 25 usuários simultâneos requisitando somente a página e não o login fizeram com que o processamento fosse bastante consumido.

* [ ] O sistema finalizar a atividade de forma a se manter estável e funcional.
  * A partir da hipótese do teste de 25 usuários, testar o login com 1000 usuários simultâneos seria uma carga excessiva.

## 2.2 Testes de Stress

* [ ] Número limite de usuários simultâneos utilizando a funcionalidade de login, sem que ocorra erros no login.
  * Não foi possível criar o login do usuário via post para que a execução do teste fosse efetuada de maneira automatizada. Entretanto com requisições get comuns, a partir de cinco minutos a resposta do hardware do servidor passou a ter um delay alto por conta do grande processamento.

* [ ] A falha do sistema após algumas iterações de teste.
  * O sistema não chegou a falhar no tempo de execução do teste.

## 2.3 Testes de Performance

* [x] Coleta do tempo de resposta do login.
* [x] O usuário entra com os dados válidos de email e senha.
* [x] O sistema recebe a requisição de login.
* [x] É cronometrado o momento de envio.
* [x] O sistema retorna uma resposta para o usuário.
* [x] É cronometrado o momento de resposta.
* [x] É calculada a diferença nesses momentos de tempo.
  * Dados utilizando as métricas:
    * wall_time: 111 ms 
    * memory: 0 Bytes 
    * process_time: 122 ms 
    * objects: 9,040

