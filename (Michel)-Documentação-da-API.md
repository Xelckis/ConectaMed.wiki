## Documentação da API — Agendamento de Consultas

**Endpoint** `POST /api/v1/appointments`

**Descrição** Responsável por criar um novo agendamento médico para um paciente, validando regras de negócio como prevenção de conflitos de horário (RdN02).

**Requisição** **Headers**
```text
Content-Type: application/json
Authorization: Bearer <token_jwt>
```

Body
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
### Respostas 201 — Agendamento criado com sucesso


```json
{
  "status": "sucesso",
  "mensagem": "Agendamento criado com sucesso",
  "dados": {
    "id": "f8a9b1c2",
    "patient_id": "550e8400",
    "status": "SCHEDULED",
    "created_at": "2026-10-10T10:15:30Z"
  }
}

```
### 400 — Horário inválido

```json
{
  "status": "erro",
  "mensagem": "o horário de término deve ser posterior ao horário de início",
  "codigoErro": "HORARIO_INVALIDO",
  "timestamp": "2026-10-10T10:15:30Z"
}

```
### 409 — Conflito de horário

```json

{
  "status": "erro",
  "mensagem": "já existe um compromisso agendado para este horário no perfil do paciente",
  "codigoErro": "CONFLITO_HORARIO",
  "timestamp": "2026-10-10T10:15:30Z"
}

```

## Documentação da API — Adição de Membro à Rede de Apoio

### Endpoint POST /api/v1/patients/:patient_id/network

Descrição Responsável por adicionar um novo cuidador ou membro à rede de apoio de um paciente. Exige que o usuário que faz a requisição seja um "ADMINISTRADOR".

**Requisição** **Headers**
```text
Content-Type: application/json
Authorization: Bearer <token_jwt>
```

Body
```json
{
  "email": "string",
  "role": "string (ADMINISTRADOR ou MEMBRO)"
}
```
### Respostas 201 — Membro adicionado com sucesso
```json
{
  "status": "sucesso",
  "mensagem": "Membro adicionado à rede de apoio",
  "dados": null
}
```
### 403 — Privilégio insuficiente
```json

{
  "status": "erro",
  "mensagem": "apenas administradores podem gerir a rede de apoio",
  "codigoErro": "ACESSO_NEGADO",
  "timestamp": "2026-10-10T10:15:30Z"
}
```
### 404 — Usuário não encontrado
```json

{
  "status": "erro",
  "mensagem": "utilizador com este e-mail não encontrado no sistema",
  "codigoErro": "USUARIO_NAO_ENCONTRADO",
  "timestamp": "2026-10-10T10:15:30Z"
}
```