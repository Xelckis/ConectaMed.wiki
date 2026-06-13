# (Orivaldo Cruvinel) Implementacao no Postman - Cadastro de Usuario

## Endpoint

`POST http://localhost:8080/api/v1/users/register`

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

## Casos de teste implementados

### CT-API-ORIVALDO-01 - Cadastro sem nome

Body:

```json
{
  "name": "",
  "email": "orivaldo.sem.nome@teste.com",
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

### CT-API-ORIVALDO-02 - Cadastro com email invalido

Body:

```json
{
  "name": "Orivaldo Cruvinel",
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

### CT-API-ORIVALDO-03 - Cadastro com senha curta

Body:

```json
{
  "name": "Orivaldo Cruvinel",
  "email": "orivaldo.senha.curta@teste.com",
  "password": "123"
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

### CT-API-ORIVALDO-04 - Cadastro com dados validos

Body:

```json
{
  "name": "Orivaldo Cruvinel",
  "email": "{{valid_email}}",
  "password": "{{valid_password}}"
}
```

Tests:

```javascript
pm.test("Status code deve ser 201", function () {
  pm.response.to.have.status(201);
});

pm.test("Resposta deve conter usuario criado", function () {
  const json = pm.response.json();
  pm.expect(json).to.have.property("message");
  pm.expect(json).to.have.property("user");
  pm.expect(json.user).to.have.property("id");
  pm.expect(json.user.email).to.eql(pm.variables.get("valid_email"));
});
```

