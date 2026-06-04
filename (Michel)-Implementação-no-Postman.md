## 1. Agendamento de Consultas
Implementação no Postman

POST http://localhost:8080/api/v1/appointments
Configuração padrão da requisição

Headers
Key | Value
-- | --
Content-Type | application/json

Autenticação
Bearer Token (Requer token JWT válido do utilizador logado).


### Caso de Teste 01 — Horário cronologicamente inválido

Body (Request)
```JSON

{
  "patient_id": "550e8400-e29b-41d4-a716-446655440000",
  "title": "Fisioterapia",
  "start_time": "2026-10-15T15:00:00Z",
  "end_time": "2026-10-15T14:00:00Z"
}
```
### Testes (Postman - Tests)
```JavaScript

pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de erro de horário", function () {
    var json = pm.response.json();
    pm.expect(json.error).to.eql("o horário de término deve ser posterior ao horário de início");
});
```
### Caso de Teste 02 — Horário conflitante (RdN02)

Body (Request)
```JSON

{
  "patient_id": "550e8400-e29b-41d4-a716-446655440000",
  "title": "Consulta de Rotina",
  "start_time": "2026-10-15T14:30:00Z",
  "end_time": "2026-10-15T15:30:00Z"
}
```
### Testes (Postman - Tests)
```JavaScript

pm.test("Status code deve ser 409", function () {
    pm.response.to.have.status(409);
});

pm.test("Mensagem de erro de conflito", function () {
    var json = pm.response.json();
    pm.expect(json.error).to.eql("já existe um compromisso agendado para este horário no perfil do paciente");
});
```
### Caso de Teste 03 — Sucesso

Body (Request)
```JSON

{
  "patient_id": "550e8400-e29b-41d4-a716-446655440000",
  "title": "Consulta Cardiologista",
  "start_time": "2026-10-15T16:00:00Z",
  "end_time": "2026-10-15T17:00:00Z"
}
```
### Testes (Postman - Tests)
```JavaScript

pm.test("Status code deve ser 201", function () {
    pm.response.to.have.status(201);
});

pm.test("Deve retornar os dados do agendamento criado", function () {
    var json = pm.response.json();
    pm.expect(json).to.have.property('id');
    pm.expect(json).to.have.property('title');
});
```

## 2. Adição de Membro à Rede de Apoio
Implementação no Postman

POST http://localhost:8080/api/v1/patients/123/network
Configuração padrão da requisição

Headers

Key | Value
-- | --
Content-Type | application/json

Autenticação
Bearer Token (Requer token JWT válido do utilizador logado).
Caso de Teste 01 — Privilégio insuficiente

Body (Request)
```JSON

{
  "email": "novo.cuidador@email.com",
  "role": "MEMBRO"
}
```
### Testes (Postman - Tests)
```JavaScript

pm.test("Status code deve ser 403", function () {
    pm.response.to.have.status(403);
});

pm.test("Mensagem de acesso negado", function () {
    var json = pm.response.json();
    pm.expect(json.error).to.eql("apenas administradores podem gerir a rede de apoio");
});
```
### Caso de Teste 02 — Utilizador não encontrado

Body (Request)
```JSON

{
  "email": "email_fantasma_inexistente@email.com",
  "role": "ADMINISTRADOR"
}
```
### Testes (Postman - Tests)
```JavaScript

pm.test("Status code deve ser 404", function () {
    pm.response.to.have.status(404);
});

pm.test("Mensagem de usuário não encontrado", function () {
    var json = pm.response.json();
    pm.expect(json.error).to.eql("utilizador com este e-mail não encontrado no sistema");
});
```
### Caso de Teste 03 — Sucesso

Body (Request)
```JSON

{
  "email": "enfermeiro.joao@email.com",
  "role": "MEMBRO"
}
```
### Testes (Postman - Tests)
```JavaScript

pm.test("Status code deve ser 201", function () {
    pm.response.to.have.status(201);
});

pm.test("Mensagem de sucesso na rede", function () {
    var json = pm.response.json();
    pm.expect(json.message).to.eql("Membro adicionado à rede de apoio");
});
```

