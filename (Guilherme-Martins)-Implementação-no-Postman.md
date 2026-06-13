## 1. Criação de Agendamento

### Implementação no Postman

**POST** `http://localhost:8080/api/v1/appointments`

### Configuração padrão da requisição

#### Headers

| Key          | Value            |
| ------------ | ---------------- |
| Content-Type | application/json |

#### Autenticação

Bearer Token (Requer token JWT válido do utilizador logado).

---

### Caso de Teste 01 — Horário inválido

#### Body (Request)

```json
{
  "patient_id": "550e8400-e29b-41d4-a716-446655440000",
  "title": "Consulta Fisioterapia",
  "specialty": "Fisioterapia",
  "location": "Hospital Regional",
  "start_time": "2026-10-15T15:00:00Z",
  "end_time": "2026-10-15T14:00:00Z"
}
```

#### Testes (Postman - Tests)

```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de erro de horário", function () {
    var json = pm.response.json();
    pm.expect(json.error).to.eql("o horário de término deve ser posterior ao horário de início");
});
```

---

### Caso de Teste 02 — Conflito de horário

#### Body (Request)

```json
{
  "patient_id": "550e8400-e29b-41d4-a716-446655440000",
  "title": "Consulta de Rotina",
  "specialty": "Clínico Geral",
  "location": "Hospital Regional",
  "start_time": "2026-10-15T14:30:00Z",
  "end_time": "2026-10-15T15:30:00Z"
}
```

#### Testes (Postman - Tests)

```javascript
pm.test("Status code deve ser 409", function () {
    pm.response.to.have.status(409);
});

pm.test("Mensagem de erro de conflito", function () {
    var json = pm.response.json();
    pm.expect(json.error).to.eql("já existe um compromisso agendado para este horário no perfil do paciente");
});
```

---

### Caso de Teste 03 — Agendamento criado com sucesso

#### Body (Request)

```json
{
  "patient_id": "550e8400-e29b-41d4-a716-446655440000",
  "title": "Consulta Cardiologista",
  "specialty": "Cardiologia",
  "location": "Hospital Regional",
  "start_time": "2026-10-15T16:00:00Z",
  "end_time": "2026-10-15T17:00:00Z",
  "can_edit_user_ids": ["123","456"]
}
```

#### Testes (Postman - Tests)

```javascript
pm.test("Status code deve ser 201", function () {
    pm.response.to.have.status(201);
});

pm.test("Deve retornar os dados do agendamento criado", function () {
    var json = pm.response.json();

    pm.expect(json).to.have.property("id");
    pm.expect(json).to.have.property("title");
});
```

---

# 2. Atualização de Agendamento

## Implementação no Postman

**PUT** `http://localhost:8080/api/v1/appointments/1`

### Configuração padrão da requisição

#### Headers

| Key          | Value            |
| ------------ | ---------------- |
| Content-Type | application/json |

#### Autenticação

Bearer Token (Requer token JWT válido do utilizador logado).

---

### Caso de Teste 01 — Usuário sem permissão

#### Body (Request)

```json
{
  "title": "Consulta Atualizada",
  "specialty": "Cardiologia",
  "location": "Hospital Regional",
  "start_time": "2026-10-15T16:00:00Z",
  "end_time": "2026-10-15T17:00:00Z"
}
```

#### Testes (Postman - Tests)

```javascript
pm.test("Status code deve ser 403", function () {
    pm.response.to.have.status(403);
});

pm.test("Mensagem de acesso negado", function () {
    var json = pm.response.json();

    pm.expect(json.error).to.eql("você não tem permissão para modificar este evento");
});
```

---

### Caso de Teste 02 — Conflito de horário na atualização

#### Body (Request)

```json
{
  "title": "Consulta Atualizada",
  "specialty": "Cardiologia",
  "location": "Hospital Regional",
  "start_time": "2026-10-15T14:30:00Z",
  "end_time": "2026-10-15T15:30:00Z"
}
```

#### Testes (Postman - Tests)

```javascript
pm.test("Status code deve ser 409", function () {
    pm.response.to.have.status(409);
});

pm.test("Mensagem de conflito", function () {
    var json = pm.response.json();

    pm.expect(json.error).to.eql("já existe um compromisso agendado para este horário no perfil do paciente");
});
```

---

### Caso de Teste 03 — Atualização realizada com sucesso

#### Body (Request)

```json
{
  "title": "Consulta Cardiologista Atualizada",
  "specialty": "Cardiologia",
  "location": "Hospital Regional Asa Sul",
  "start_time": "2026-10-15T18:00:00Z",
  "end_time": "2026-10-15T19:00:00Z"
}
```

#### Testes (Postman - Tests)

```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Mensagem de sucesso", function () {
    var json = pm.response.json();

    pm.expect(json.message).to.eql("Agendamento atualizado com sucesso");
});
```
