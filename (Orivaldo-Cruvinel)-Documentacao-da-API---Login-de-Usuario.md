# (Orivaldo Cruvinel) Documentacao da API - Login de Usuario

## Endpoint

`POST /api/v1/users/login`

## Descricao

Responsavel por autenticar um usuario cadastrado no ConectaMed. O endpoint valida email e senha e retorna um token JWT quando as credenciais sao validas.

## Autenticacao

Nao exige token JWT, pois e uma rota publica.

## Requisicao

### Headers

| Chave | Valor |
|---|---|
| Content-Type | application/json |

### Body

```json
{
  "email": "string",
  "password": "string"
}
```

### Regras de validacao

| Campo | Regra |
|---|---|
| `email` | obrigatorio e formato de email valido |
| `password` | obrigatorio |

## Respostas

### 200 - Login realizado com sucesso

```json
{
  "message": "Login realizado com sucesso",
  "token": "jwt-token"
}
```

### 400 - Dados invalidos

```json
{
  "error": "Dados invalidos",
  "details": "detalhes da validacao"
}
```

### 401 - Credenciais invalidas

```json
{
  "error": "credenciais invalidas"
}
```

