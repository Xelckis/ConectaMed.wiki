# (Orivaldo Cruvinel) Documentacao da API - Cadastro de Usuario

## Endpoint

`POST /api/v1/users/register`

## Descricao

Responsavel pelo cadastro de novos usuarios no ConectaMed. O endpoint recebe nome, email e senha, valida os dados de entrada e retorna o usuario criado quando a operacao e concluida com sucesso.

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
  "name": "string",
  "email": "string",
  "password": "string"
}
```

### Regras de validacao

| Campo | Regra |
|---|---|
| `name` | obrigatorio |
| `email` | obrigatorio e formato de email valido |
| `password` | obrigatoria e minimo de 6 caracteres |

## Respostas

### 201 - Usuario criado com sucesso

```json
{
  "message": "Usuario criado com sucesso",
  "user": {
    "id": "uuid-do-usuario",
    "name": "Orivaldo Cruvinel",
    "email": "orivaldo@teste.com",
    "created_at": "2026-06-13T10:00:00Z"
  }
}
```

### 400 - Dados invalidos

```json
{
  "error": "Dados invalidos",
  "details": "detalhes da validacao"
}
```

### 500 - Falha ao registrar usuario

```json
{
  "error": "Falha ao registrar usuario"
}
```

