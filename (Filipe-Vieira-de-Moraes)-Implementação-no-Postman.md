
## 1. Autenticação de Usuário (Login)
Implementação no Postman

POST http://localhost:8080/api/v1/users/login
Configuração padrão da requisição

Headers
Key | Value
-- | --
Content-Type | application/json

Autenticação
Não aplicável.
###Caso de Teste 01 — Usuário não encontrado

Body (Request)
```JSON

{
  "email": "email_nao_cadastrado@email.com",
  "password": "senhaQualquer123"
}
```
### Testes (Postman - Tests)
```JavaScript

pm.test("Status code deve ser 401", function () {
    pm.response.to.have.status(401);
});

pm.test("Mensagem de erro de credenciais", function () {
    var json = pm.response.json();
    pm.expect(json.error).to.eql("e-mail ou senha incorretos");
});
```
### Caso de Teste 02 — Senha inválida

Body (Request)
```JSON

{
  "email": "joao@email.com",
  "password": "senha_errada_aqui"
}
```
### Testes (Postman - Tests)
```JavaScript

pm.test("Status code deve ser 401", function () {
    pm.response.to.have.status(401);
});

pm.test("Mensagem de erro de credenciais (sem especificar o campo errado)", function () {
    var json = pm.response.json();
    pm.expect(json.error).to.eql("e-mail ou senha incorretos");
});
```
### Caso de Teste 03 — Sucesso

Body (Request)
```JSON

{
  "email": "maria@email.com",
  "password": "SenhaSegura123"
}
```
### Testes (Postman - Tests)
```JavaScript

pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Deve retornar um Token JWT", function () {
    var json = pm.response.json();
    pm.expect(json).to.have.property('token');
    pm.expect(json.token).to.be.a('string');
});
```

## 2. Edição de Agendamento
Implementação no Postman

PUT http://localhost:8080/api/v1/appointments/app-123
Configuração padrão da requisição

Headers
Key | Value
-- | --
Content-Type | application/json

Autenticação
Bearer Token (Requer token JWT válido do utilizador logado).
## Caso de Teste 01 — Acesso negado (Falta de privilégio)

Body (Request)
```JSON

{
  "title": "Tentativa de Edição Clandestina",
  "specialty": "Geral",
  "location": "Clínica B",
  "start_time": "2026-11-20T10:00:00Z",
  "end_time": "2026-11-20T11:00:00Z"
}
```
### Testes (Postman - Tests)
```JavaScript

pm.test("Status code deve ser 403", function () {
    pm.response.to.have.status(403);
});

pm.test("Mensagem de permissão negada", function () {
    var json = pm.response.json();
    pm.expect(json.error).to.eql("você não tem permissão para modificar este evento");
});
```
## Caso de Teste 02 — Novo horário em conflito (RdN02)

Body (Request)
```JSON

{
  "title": "Reagendamento de Fisioterapia",
  "specialty": "Fisioterapia",
  "location": "Clínica A",
  "start_time": "2026-11-20T10:30:00Z",
  "end_time": "2026-11-20T11:30:00Z"
}
```
### Testes (Postman - Tests)
```JavaScript

pm.test("Status code deve ser 409", function () {
    pm.response.to.have.status(409);
});

pm.test("Mensagem de conflito ao atualizar", function () {
    var json = pm.response.json();
    pm.expect(json.error).to.eql("já existe um compromisso agendado para este horário no perfil do paciente");
});
```
### Caso de Teste 03 — Sucesso

Body (Request)
```JSON

{
  "title": "Consulta de Retorno Modificada",
  "specialty": "Ortopedia",
  "location": "Consultório 5",
  "start_time": "2026-11-20T14:00:00Z",
  "end_time": "2026-11-20T15:00:00Z"
}
```
```markdown
### Testes (Postman - Tests)
```JavaScript

pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Mensagem de sucesso na atualização", function () {
    var json = pm.response.json();
    // Dependendo do que o endpoint devolve em caso de sucesso, validamos a mensagem ou objeto
    pm.expect(json.message).to.eql("Agendamento atualizado com sucesso");
});
```
