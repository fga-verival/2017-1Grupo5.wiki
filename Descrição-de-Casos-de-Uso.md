##  Índice

[US01 - Registro de Conta](#us01---registro-de-conta)

> [1. Descrição](#1-descrição)

> [2. Ator Principal](#2-ator-principal)

> [3. Condições](#3-condições)

> [4. Fluxos](#4-fluxos)

[US02 - Login de Usuário](#us02---login-de-usuário)

> [1. Descrição](#1-descrição)

> [2. Ator Principal](#2-ator-principal)

> [3. Condições](#3-condições)

> [4. Fluxos](#4-fluxos)

--------------

# US01 - Registro de Conta

## 1. Descrição

<p align="justify"> &emsp;&emsp; Este caso de uso permite que o ator se registre no sistema.
</p>

## 2. Ator Principal

<p align="justify"> &emsp;&emsp; Usuário: Este ator é o usuário principal do sistema.</p>

## 3. Condições

### Pré-condições:

<p align="justify"> &emsp;&emsp; 1. Ator deve estar na tela de registro.</p>

### Pós-condições:

<p align="justify"> &emsp;&emsp; 1. Usuário cadastrado com o sistema mostrando mensagem de confirmação.
</p>

## 4. Fluxos

### Fluxo básico de eventos

<p align="justify"> &emsp;&emsp; O caso de uso é iniciado quando o ator seleciona a opção de registro no sistema. Todos os passos possuem a confirmação de informação do usuário e a validação do sistema ao final.
</p>

<p align="justify"> &emsp;&emsp; 1. O sistema faz a requisição dos dados de registro;</p>

<p align="justify"> &emsp;&emsp; 2. O sistema valida as entradas do usuário;</p>

<p align="justify"> &emsp;&emsp; 3. O sistema busca duplicação de chave no banco de dados verificando se o usuário já existe;</p>

<p align="justify"> &emsp;&emsp; 4. O sistema envia e-mail de confirmação.</p>

### Fluxos Alternativos

<p align="justify"> &emsp;&emsp; Não se aplica.</p>

### Fluxos de Exceção

<p align="justify"> &emsp;&emsp; Caso alguma entrada feita pelo usuário no fluxo básico não seja válida ou atendida, os seguintes passos serão executados e o sistema impede a criação de conta em todos os fluxos de erro:</p>

<p align="justify"> &emsp;&emsp; <b>1. E-mail existente</b></p>

<p align="justify"> &emsp;&emsp;&emsp;&emsp; 1.1. O sistema valida as entradas do usuário;</p>

<p align="justify"> &emsp;&emsp;&emsp;&emsp; 1.2. O sistema identifica duplicidade de registro.</p>

<p align="justify"> &emsp;&emsp;<b>2. Match de Senhas</b>

<p align="justify"> &emsp;&emsp;&emsp;&emsp; 2.1. O sistema valida as entradas do usuário;</p>

<p align="justify"> &emsp;&emsp;&emsp;&emsp; 2.2. O sistema identifica a divergência entre as senhas;</p>

<p align="justify"> &emsp;&emsp;&emsp;&emsp; 2.3. O sistema mostra uma mensagem de erro.</p>

<p align="justify"> &emsp;&emsp;<b>3. Dados em branco</b></p>

<p align="justify"> &emsp;&emsp;&emsp;&emsp; 3.1. O sistema valida as entradas do usuário;</p>

<p align="justify"> &emsp;&emsp;&emsp;&emsp; 3.2. O sistema identifica a não existência de dados nos campos obrigatórios;</p>

<p align="justify"> &emsp;&emsp;&emsp;&emsp; 3.3. O sistema mostra uma mensagem de erro.</p>

<p align="justify"> &emsp;&emsp;<b>4. Senhas Incorretas</b></p>

<p align="justify"> &emsp;&emsp;&emsp;&emsp; 4.1. O sistema valida as entradas do usuário;</p>

<p align="justify"> &emsp;&emsp;&emsp;&emsp; 4.2. O sistema identifica a divergência entre senhas;</p>

<p align="justify"> &emsp;&emsp;&emsp;&emsp; 4.3. O sistema mostra uma mensagem de erro.</p>

--------------

# US02 - Login de Usuário

## 1. Descrição

<p align="justify"> &emsp;&emsp; Este caso de uso permite que o ator realize login no sistema.
</p>

## 2. Ator Principal

<p align="justify"> &emsp;&emsp; Usuário: Este ator é o usuário principal do sistema.</p>

## 3. Condições

### Pré-condições:

<p align="justify"> &emsp;&emsp; 1. Ator deve ter criado conta no sistema</p>

### Pós-condições:

<p align="justify"> &emsp;&emsp; 1. Usuário logado no sistema.
</p>

## 4. Fluxos

### Fluxo básico de eventos

<p align="justify"> &emsp;&emsp; O caso de uso é iniciado quando o ator seleciona a opção de registro no sistema. Todos os passos possuem a confirmação de informação do usuário e a validação do sistema ao final.
</p>

<p align="justify"> &emsp;&emsp; 1. O sistema faz a requisição dos dados de registro;</p>

<p align="justify"> &emsp;&emsp; 2. O sistema valida as entradas do usuário;</p>

<p align="justify"> &emsp;&emsp; 3. O sistema identifica a existência do usuário na base de dados;</p>

<p align="justify"> &emsp;&emsp; 4. O sistema valida a senha de entrada;</p>

<p align="justify"> &emsp;&emsp; 5. Usuário loga no sistema.</p>

### Fluxos Alternativos

<p align="justify"> &emsp;&emsp; Não se aplica.</p>

### Fluxos de Exceção

<p align="justify"> &emsp;&emsp; Caso alguma entrada feita pelo usuário no fluxo básico não seja válida ou atendida, os seguintes passos serão executados e o sistema impede a criação da conta em todos os fluxos de erro:</p>

<p align="justify"> &emsp;&emsp; <b>1. E-mail inválido</b></p>

<p align="justify"> &emsp;&emsp;&emsp;&emsp; 1.1. O sistema valida as entradas do usuário;</p>

<p align="justify"> &emsp;&emsp;&emsp;&emsp; 1.2. O sistema identifica a existência de dados incorretos;</p>

<p align="justify"> &emsp;&emsp;&emsp;&emsp; 1.3. O sistema mostra uma mensagem de erro.</p>

<p align="justify"> &emsp;&emsp;<b>2. Senha inválida</b>

<p align="justify"> &emsp;&emsp;&emsp;&emsp; 2.1. O sistema valida as entradas do usuário;</p>

<p align="justify"> &emsp;&emsp;&emsp;&emsp; 2.2. O sistema identifica a existência de dados incorretos;</p>

<p align="justify"> &emsp;&emsp;&emsp;&emsp; 2.3. O sistema mostra uma mensagem de erro.</p>

