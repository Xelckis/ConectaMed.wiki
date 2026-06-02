# Documentação do Endpoint Testado (Gustavo Pinto Braz de Lima)
## Endpoint

POST /api/v1/users/login

## Descrição

Este endpoint é responsável por autenticar usuários cadastrados no sistema ConectaMed.

Ao receber credenciais válidas, a API gera e retorna um token JWT que será utilizado para acesso às rotas protegidas.

## URL Completa

http://localhost:8080/api/v1/users/login

## Método HTTP

POST

## Headers

Content-Type: application/json

## Corpo da Requisição

```json
{
  "email": "teste@conectamed.com",
  "password": "123456"
}
```

## Resposta de Sucesso

Status Code: 200 OK

```json
{
  "token": "jwt_token"
}
```

## Possíveis Erros

### Credenciais Inválidas

Status Code: 401 Unauthorized

```json
{
  "error": "credenciais inválidas"
}
```

### Dados Obrigatórios Não Informados

Status Code: 400 Bad Request

## Fluxo de Funcionamento

1. Usuário envia e-mail e senha.
2. A API valida os dados recebidos.
3. O serviço consulta o banco PostgreSQL.
4. As credenciais são verificadas.
5. Um token JWT é gerado.
6. O token é retornado ao cliente.

## Objetivo do Teste

Validar o processo de autenticação e emissão do token JWT.

# Documentação do Endpoint Perfil  (Gustavo Pinto Braz de Lima)

## Endpoint

GET /api/v1/perfil

## Descrição

Endpoint protegido por autenticação JWT.

Retorna informações do usuário autenticado quando o token enviado é válido.

## URL

http://localhost:8080/api/v1/perfil

## Método

GET

## Header Obrigatório

Authorization: Bearer {token}

## Exemplo

Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9

## Resposta de Sucesso

Status Code: 200

```json
{
  "message": "Acesso autorizado!",
  "seu_id_no_banco_de_dados": "123"
}
```

## Resposta de Erro

Status Code: 401 Unauthorized

```json
{
  "error": "token inválido"
}
```

## Segurança

A rota utiliza o middleware AuthMiddleware(), responsável pela validação do JWT antes da execução da requisição.

## Objetivo do Endpoint

Garantir que apenas usuários autenticados possam acessar informações protegidas do sistema.

