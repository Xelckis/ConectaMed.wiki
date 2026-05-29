# Modelagem de Teste de API — ConectaMed

## Objetivo

Validar o funcionamento da API do projeto ConectaMed, garantindo que os endpoints estejam respondendo corretamente, validando autenticação, cadastro, login e acesso às rotas protegidas.

---

# Tecnologias Identificadas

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
* Dados persistidos no banco PostgreSQL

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
