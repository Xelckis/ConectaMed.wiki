# (Orivaldo Cruvinel) Modelagem de Teste de API - Login de Usuario

## Endpoint

`POST /api/v1/users/login`

## Tecnica utilizada

Tabela de decisao.

O login depende da combinacao entre formato do email, preenchimento da senha, existencia do usuario e correspondencia da senha cadastrada.

## Tabela de decisao

| Condicao / Regra | CT01 | CT02 | CT03 | CT04 |
|---|---|---|---|---|
| R1 - Email possui formato valido | N | S | S | S |
| R2 - Senha preenchida | S | N | S | S |
| R3 - Usuario existe | - | - | N | S |
| R4 - Senha corresponde ao usuario | - | - | N | S |
| Resultado esperado | `400 Bad Request` | `400 Bad Request` | `401 Unauthorized` | `200 OK` |

## Casos de teste

### CT-API-ORIVALDO-05 - Email invalido

```json
{
  "email": "orivaldo.email.invalido",
  "password": "Senha123"
}
```

Resultado esperado: `400 Bad Request`.

### CT-API-ORIVALDO-06 - Senha vazia

```json
{
  "email": "orivaldo@teste.com",
  "password": ""
}
```

Resultado esperado: `400 Bad Request`.

### CT-API-ORIVALDO-07 - Credenciais invalidas

```json
{
  "email": "usuario.inexistente@teste.com",
  "password": "Senha123"
}
```

Resultado esperado: `401 Unauthorized`.

### CT-API-ORIVALDO-08 - Credenciais validas

Pre-condicao: usuario previamente cadastrado pelo endpoint `POST /api/v1/users/register`.

```json
{
  "email": "{{valid_email}}",
  "password": "{{valid_password}}"
}
```

Resultado esperado: `200 OK` e corpo da resposta contendo token JWT.

