# (Orivaldo Cruvinel) Implementacao no Postman - Login de Usuario

## Endpoint

`POST http://localhost:8080/api/v1/users/login`

## Configuracao padrao

### Headers

| Key | Value |
|---|---|
| Content-Type | application/json |

### Autenticacao

Nao aplicavel.

## Colecao Postman

Arquivo sugerido no repositorio:

`TestesOrivaldo/postman/Orivaldo_Cruvinel_ConectaMed_API.postman_collection.json`

## Pre-condicao

Executar antes o caso de cadastro com dados validos, para criar o usuario usado no login com sucesso.

## Casos de teste implementados

### CT-API-ORIVALDO-05 - Login com email invalido

Body:

```json
{
  "email": "orivaldo.email.invalido",
  "password": "Senha123"
}
```

Tests:

```javascript
pm.test("Status code deve ser 400", function () {
  pm.response.to.have.status(400);
});

pm.test("Resposta deve conter erro", function () {
  const json = pm.response.json();
  pm.expect(json).to.have.property("error");
});
```

### CT-API-ORIVALDO-06 - Login sem senha

Body:

```json
{
  "email": "{{valid_email}}",
  "password": ""
}
```

Tests:

```javascript
pm.test("Status code deve ser 400", function () {
  pm.response.to.have.status(400);
});

pm.test("Resposta deve conter erro", function () {
  const json = pm.response.json();
  pm.expect(json).to.have.property("error");
});
```

### CT-API-ORIVALDO-07 - Login com credenciais invalidas

Body:

```json
{
  "email": "usuario.inexistente@teste.com",
  "password": "Senha123"
}
```

Tests:

```javascript
pm.test("Status code deve ser 401", function () {
  pm.response.to.have.status(401);
});

pm.test("Resposta deve conter erro", function () {
  const json = pm.response.json();
  pm.expect(json).to.have.property("error");
});
```

### CT-API-ORIVALDO-08 - Login com credenciais validas

Body:

```json
{
  "email": "{{valid_email}}",
  "password": "{{valid_password}}"
}
```

Tests:

```javascript
pm.test("Status code deve ser 200", function () {
  pm.response.to.have.status(200);
});

pm.test("Resposta deve conter token", function () {
  const json = pm.response.json();
  pm.expect(json).to.have.property("message");
  pm.expect(json).to.have.property("token");
  pm.collectionVariables.set("auth_token", json.token);
});
```

