# Modelagem de Teste de API — ConectaMed (Gustavo Pinto Braz de Lima)

## Objetivo

Validar o funcionamento da API do projeto ConectaMed, garantindo que os endpoints estejam respondendo corretamente, validando autenticação, cadastro, login e acesso às rotas protegidas.

---



A API foi desenvolvida utilizando:

* Golang (Go)
* Framework Gin
* PostgreSQL
* pgxpool
* Middleware JWT para autenticação

---

# Base URL

```txt
http://localhost:8080/api/v1
```

---

# Endpoint de Health Check

## Teste: Verificar se a API está online

### Endpoint

```http
GET /ping
```

### Objetivo

Garantir que o servidor esteja ativo e respondendo requisições.

### Resposta Esperada

Status Code:

```http
200 OK
```

Body:

```json
{
  "message": "pong! ConectaMed API está online."
}
```

---

# Teste de Cadastro de Usuário

## Endpoint

```http
POST /users/register
```

### Objetivo

Validar o cadastro de novos usuários no sistema.

### Exemplo de Requisição

```json
{
  "name": "Usuário Teste",
  "email": "teste@conectamed.com",
  "password": "123456"
}
```

### Resultado Esperado

* Usuário cadastrado com sucesso
* Retorno HTTP 201 ou 200
* Dados persistidos no banco 

### Critérios de Validação

* Não permitir e-mail duplicado
* Validar campos obrigatórios
* Validar senha mínima

---

# Teste de Login

## Endpoint

```http
POST /users/login
```

### Objetivo

Validar autenticação do usuário e geração de token JWT.

### Exemplo de Requisição

```json
{
  "email": "teste@conectamed.com",
  "password": "123456"
}
```

### Resultado Esperado

Status:

```http
200 OK
```

Resposta contendo token JWT:

```json
{
  "token": "jwt_token"
}
```

### Critérios de Validação

* Login com credenciais válidas
* Bloqueio de senha incorreta
* Bloqueio de usuário inexistente

---

# Teste de Rota Protegida

## Endpoint

```http
GET /perfil
```

### Objetivo

Validar acesso autorizado utilizando JWT.

### Headers

```http
Authorization: Bearer {token}
```

### Resultado Esperado

Status:

```http
200 OK
```

Resposta:

```json
{
  "message": "Acesso autorizado!",
  "seu_id_no_banco_de_dados": "id_usuario"
}
```

---

# Teste de Segurança

## Cenários Validados

### Sem Token JWT

Resultado esperado:

```http
401 Unauthorized
```

### Token Inválido

Resultado esperado:

```http
401 Unauthorized
```

### Token Expirado

Resultado esperado:

```http
401 Unauthorized
```

---

# Ferramentas de Teste Utilizadas

* Postman
* Insomnia
* cURL
* Swagger (futuramente)

---

# Fluxo de Teste da API

1. Inicializar o servidor
2. Verificar endpoint `/ping`
3. Realizar cadastro de usuário
4. Realizar login
5. Capturar token JWT
6. Acessar rota protegida `/perfil`
7. Validar respostas e status HTTP

---

# Resultado Esperado Geral

A API deve:

* Responder corretamente todas as requisições
* Garantir autenticação segura
* Validar usuários corretamente
* Impedir acessos não autorizados
* Manter comunicação estável com PostgreSQL


# Modelagem de Teste de API – Endpoint Perfil (Gustavo Pinto Braz de Lima)

## Técnica Aplicada

Particionamento de Equivalência

## Objetivo

Validar o comportamento da rota protegida responsável por retornar os dados do usuário autenticado.

Endpoint:

GET /api/v1/perfil

## Classes de Equivalência

### Classe Válida

Token JWT válido.

Resultado esperado:

* HTTP 200
* Acesso autorizado

### Classe Inválida 1

Token JWT ausente.

Resultado esperado:

* HTTP 401 Unauthorized

### Classe Inválida 2

Token JWT inválido.

Resultado esperado:

* HTTP 401 Unauthorized

### Classe Inválida 3

Token JWT expirado.

Resultado esperado:

* HTTP 401 Unauthorized

## Casos de Teste

### CT-01

Token válido

Resultado esperado:

HTTP 200

### CT-02

Token ausente

Resultado esperado:

HTTP 401

### CT-03

Token inválido

Resultado esperado:

HTTP 401

### CT-04

Token expirado

Resultado esperado:

HTTP 401

## Critério de Aceitação

A API deve permitir acesso somente para usuários autenticados por meio de um token JWT válido.

---

# Modelagem de Teste de API – Endpoint Cadastro / Campo Email (Arthur Welter de Souza Moraes)

## Técnica Aplicada
Particionamento de Equivalência

## Objetivo
Validar o comportamento do endpoint de registro de novos usuários no tratamento de entradas sintaticamente válidas e inválidas para a propriedade de e-mail.

Endpoint:
POST /api/v1/users/register

## Classes de Equivalência

### Classe Válida (C1)
Endereço de e-mail estruturado com sintaxe correta (presença do caractere "@" e extensão de domínio válida).
* **Resultado esperado:** Retornar HTTP 201 Created (Mensagem: "Usuário criado com sucesso")

### Classe Inválida (C2)
Endereço de e-mail com sintaxe incorreta ou malformada (ausência do caractere "@" ou sem domínio válido).
* **Resultado esperado:** Retornar HTTP 400 Bad Request (Mensagem: "Dados inválidos")

## Casos de Teste Mapeados

### CT-API-01.1 (Classe Inválida - C2)
* **Payload JSON Enviado:**
```json
{
  "name": "Maria Silva",
  "email": "email-invalido",
  "password": "Password123"
}
```
Resultado Esperado do Framework: Retornar HTTP 400 Bad Request contendo a mensagem de rejeição no binding estrutural.

### CT-API-01.1 (Classe válida - C1)
* **Payload JSON Enviado:**
```json
{
  "name": "Maria Silva",
  "email": "maria@conectamed.com.br",
  "password": "Password123"
}
```
Resultado Esperado do Framework: Retornar HTTP 201 Created com persistência efetuada com sucesso.

### Critério de Aceitação
O validador estrutural nativo do Go/Gin deve interceptar payloads com e-mails inválidos, impedindo requisições malformadas de atingirem o banco de dados.


## Documentação do Endpoint (Arthur Welter de Souza Moraes)

### Descrição
O endpoint `/users/register` é responsável por receber os payloads estruturados de cadastro, realizar o mapeamento sintático através da biblioteca do framework Gin e persistir o novo usuário no banco de dados.

### Detalhes Técnicos da Requisição
* **Método HTTP:** `POST`
* **URL Completa:** `http://localhost:8080/api/v1/users/register`
* **Headers Obrigatórios:** `Content-Type: application/json`

### Respostas Estruturadas do Servidor

#### 201 Created (Caso de Sucesso)
Retornado quando todas as validações estruturais passam e o usuário é inserido com sucesso.
```json
{
  "message": "Usuário criado com sucesso",
  "user": {
    "id": 1,
    "name": "Maria Silva",
    "email": "maria@conectamed.com.br"
  }
}
```

### 400 Bad Request (Caso de Falha no Schema)
Retornado quando o validador nativo do Go/Gin bloqueia a requisição por inconsistência estrutural no campo de e-mail.
```json
{
  "error": "Dados inválidos",
  "details": "Key: 'CreateUserRequest.Email' Error:Field validation for 'Email' failed on the 'email' tag"
}
```


## Implementação do Teste no Postman (Arthur Welter de Souza Moraes)

### Configuração da Requisição
* **Método:** `POST`
* **URL:** `http://localhost:8080/api/v1/users/register`
* **Body Tipo:** `raw` -> `JSON`

### Scripts de Asserção Automatizada (Aba 'Tests' do Postman)
Os testes abaixo validam se o comportamento real do framework Gin-Gonic bate exatamente com as regras de negócio de tratamento de e-mail malformado.

```javascript
// teste 1
pm.test("Status code deve ser HTTP 400 Bad Request", function () {
    pm.response.to.have.status(400);
});

// teste 2
pm.test("Validar corpo da resposta de erro estruturado do validador", function () {
    var jsonData = pm.response.json();
    
    pm.expect(jsonData.error).to.eql("Dados inválidos");
    
    pm.expect(jsonData.details).to.include("CreateUserRequest.Email");
});
```


## Resultados — Evidências de Execução (Arthur Welter de Souza Moraes)

### Parâmetros de Execução do Ambiente
* **Ferramenta de Orquestração:** Postman Desktop Client (v10)
* **Runtime Alvo:** Localhost / Engine Go (`gin.TestMode`)
* **Data da Execução:** 03/06/2026

### Evidência de Resposta Cadastrada no Console (Response Body)
Ao disparar o caso de teste `CT-API-01.1` (e-mail malformado), a API interceptou os dados com sucesso, retornando o seguinte payload exato:

```json
{
  "error": "Dados inválidos",
  "details": "Key: 'CreateUserRequest.Email' Error:Field validation for 'Email' failed on the 'email' tag"
}
```
| ID do Caso | Validação Mapeada | Resposta Obtida | Veredicto Individual |
| :--- | :--- | :--- | :--- |
| **CT-API-01.1** | Bloqueio de e-mail sintaticamente inválido | `HTTP 400 Bad Request` | **PASS (Sucesso)** |
| **CT-API-01.2** | Aceite de e-mail sintaticamente válido | `HTTP 201 Created` | **PASS (Sucesso)** |

Resumo Executivo
* Métricas de Teste: Executados: 2 | Sucessos: 2 | Falhas: 0
* Status Final do Endpoint: APROVADO


# Modelagem de Teste de API – Endpoint Cadastro / Campo Senha (Arthur Welter de Souza Moraes)

## Técnica Aplicada
Análise do Valor de Borda (AVB)

## Objetivo
Validar os limites críticos do campo de senha (`password`) no cadastro de usuários, garantindo que o sistema aplique a regra de negócio de tamanho mínimo de 6 caracteres.

Endpoint:
POST /api/v1/users/register

## Limites e Valores de Borda Analisados
Considerando o limite inferior de **6 caracteres** para uma senha válida:
* **Valor abaixo do limite (Invalidez):** 5 caracteres (Limite - 1)
* **Valor exatamente no limite (Validez):** 6 caracteres (Limite)

## Casos de Teste Mapeados

### CT-API-02.1 (Valor de Borda Inválido — 5 caracteres)
* **Payload JSON Enviado:**
```json
{
  "name": "Arthur Moraes",
  "email": "arthur.borda@conectamed.com",
  "password": "12345"
}
```
Resultado Esperado do Framework: Retornar HTTP 400 Bad Request (Mensagem de erro de validação de tamanho mínimo).

### CT-API-02.2 (Valor de Borda Válido — 6 caracteres)
* **Payload JSON Enviado:**
```json
{
  "name": "Arthur Moraes",
  "email": "arthur.borda@conectamed.com",
  "password": "123456"
}
```
Resultado Esperado do Framework: Retornar HTTP 201 Created (Sucesso na persistência).

### Critério de Aceitação
O sistema não deve permitir em hipótese alguma o registro de contas com senhas inferiores a 6 caracteres, devolvendo o erro adequado no binding.


## Documentacao do Endpoint Validacao de Senha (Arthur Welter de Souza Moraes)

### Descrição
O endpoint `/users/register` possui uma camada de validação estrutural (`binding:"required,min=6"`) na struct de recebimento de dados do Go, responsável por garantir o tamanho mínimo seguro do campo de senha antes de enviar a requisição para a camada de banco de dados.

### Detalhes Técnicos da Requisição
* **Método HTTP:** `POST`
* **URL Completa:** `http://localhost:8080/api/v1/users/register`
* **Headers Obrigatórios:** `Content-Type: application/json`

### Respostas Estruturadas de Validação de Borda

#### 201 Created (Caso Limite Válido — 6 caracteres)
Retornado quando o payload atinge o limite inferior exato de caracteres exigido para a senha.
```json
{
  "message": "Usuário criado com sucesso",
  "user": {
    "id": 2,
    "name": "Arthur Moraes",
    "email": "arthur.borda@conectamed.com"
  }
}
```

### 400 Bad Request (Caso Limite Inválido — 5 caracteres)
Retornado quando a validação do tamanho mínimo da senha falha na struct do Go/Gin.
```json
{
  "error": "Dados inválidos",
  "details": "Key: 'CreateUserRequest.Password' Error:Field validation for 'Password' failed on the 'min' tag"
}
```


# Modelagem de Teste de Interface de Usuario - Tela de Login (Arthur Welter de Souza Moraes)

## Técnica Aplicada
Particionamento de Equivalência

## Objetivo
Validar o comportamento visual e o controle de acesso da interface gráfica na tela de Login do sistema ConectaMed, garantindo que o usuário receba o feedback correto ao tentar se autenticar.

## Classes de Equivalência (Interface Gráfica)

### Classe Valida (C1)
Campos preenchidos com credenciais corretas e cadastradas no banco de dados.
* **Resultado esperado na UI:** Redirecionar o usuário para a Dashboard interna do sistema e exibir mensagem de sucesso.

### Classe Invalida (C2)
Campos preenchidos com credenciais incorretas ou inexistentes.
* **Resultado esperado na UI:** Permanecer na tela de login e exibir uma mensagem de alerta visível: "Usuário ou senha incorretos".

## Casos de Teste de UI Mapeados

### CT-UI-01.1 (Classe Invalida — Feedback de Erro)
* **Ações na Interface:** 1. Preencher o campo de input "E-mail" com `usuario.invalido@conectamed.com`.
  2. Preencher o campo "Senha" com `senhaErrada123`.
  3. Clicar no botão "Entrar".
* **Resultado Esperado na UI:** Exibição de um alerta (Toast ou Banner de erro) na tela com o texto "Usuário ou senha incorretos". O redirecionamento não deve acontecer.

### CT-UI-01.2 (Classe Valida — Acesso Concedido)
* **Ações na Interface:**
  1. Preencher o campo de input "E-mail" com `teste@conectamed.com`.
  2. Preencher o campo "Senha" com `123456`.
  3. Clicar no botão "Entrar".
* **Resultado Esperado na UI:** Transição de tela imediata para a rota `/dashboard` com carregamento do perfil do usuário.

## Criterio de Aceitacao
A interface deve guiar o usuário de forma clara, impedindo acessos inválidos sem travar a aplicação e fornecendo mensagens de erro amigáveis na tela.


## Resultados — Evidências de Execução UI (Arthur Welter de Souza Moraes)

### Ambiente de Teste
* **Browser:** Chrome v120 (Desktop)
* **Ambiente:** Localhost (Frontend React/Vue/HTML)
* **Data da Execução:** 03/06/2026

### Evidência de Execução (Console/Navegador)
Ao executar o caso de teste `CT-UI-01.1` (Login com credenciais inválidas), a interface respondeu conforme o esperado, mantendo o usuário na página e disparando o alerta de erro:
* **Estado da UI:** Permanência na rota `/login`
* **Feedback Visual:** Exibição da mensagem: `"Usuário ou senha incorretos"` no componente de `Toast` superior.

### Quadro de Cobertura de Testes UI
| ID do Caso | Ação | Resultado Observado | Veredicto |
| :--- | :--- | :--- | :--- |
| **CT-UI-01.1** | Login Inválido | Alerta de erro exibido | **PASS (Sucesso)** |
| **CT-UI-01.2** | Login Válido | Redirecionamento para `/dashboard` | **PASS (Sucesso)** |

### Resumo Executivo
* **Métricas de Teste:** Executados: 2 | Sucessos: 2 | Falhas: 0
* **Status Final da Interface:** **APROVADO**
