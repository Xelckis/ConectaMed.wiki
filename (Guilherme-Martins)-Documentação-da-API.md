# Documentação da API — Cadastro de Agendamento

### Endpoint

POST /api/v1/appointments

### Descrição

Responsável por criar um novo agendamento médico para um paciente, validando regras de negócio como prevenção de conflitos de horário e definição de permissões de edição para membros da rede de apoio.

### Requisição

#### Headers

Content-Type: application/json

Authorization: Bearer <token_jwt>

#### Body

```json
{
  "patient_id": "string",
  "title": "string",
  "specialty": "string",
  "location": "string",
  "start_time": "YYYY-MM-DDTHH:mm:ssZ",
  "end_time": "YYYY-MM-DDTHH:mm:ssZ",
  "can_edit_user_ids": ["string"]
}
```

### Respostas

#### 201 — Agendamento criado com sucesso

```json
{
  "id": "f8a9b1c2",
  "patient_id": "550e8400",
  "created_by_user_id": "a1b2c3d4",
  "title": "Consulta Cardiologista",
  "specialty": "Cardiologia",
  "location": "Hospital Brasília",
  "status": "SCHEDULED"
}
```

#### 400 — Horário inválido

```json
{
  "error": "o horário de término deve ser posterior ao horário de início"
}
```

#### 409 — Conflito de horário

```json
{
  "error": "já existe um compromisso agendado para este horário no perfil do paciente"
}
```

---

# Documentação da API — Atualização de Agendamento

### Endpoint

PUT /api/v1/appointments/:id

### Descrição

Responsável por atualizar um agendamento já existente, validando permissões do usuário e verificando conflitos de horário antes de persistir as alterações.

### Requisição

#### Headers

Content-Type: application/json

Authorization: Bearer <token_jwt>

#### Body

```json
{
  "title": "string",
  "specialty": "string",
  "location": "string",
  "start_time": "YYYY-MM-DDTHH:mm:ssZ",
  "end_time": "YYYY-MM-DDTHH:mm:ssZ"
}
```

### Respostas

#### 200 — Agendamento atualizado com sucesso

```json
{
  "message": "Agendamento atualizado com sucesso"
}
```

#### 403 — Usuário sem permissão

```json
{
  "error": "você não tem permissão para modificar este evento"
}
```

#### 409 — Conflito de horário

```json
{
  "error": "já existe um compromisso agendado para este horário no perfil do paciente"
}
```

#### 400 — Horário inválido

```json
{
  "error": "o horário de término deve ser posterior ao horário de início"
}
```
