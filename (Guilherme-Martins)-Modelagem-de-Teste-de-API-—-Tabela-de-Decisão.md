## Atualização de Agendamento

### Endpoint

`PUT /api/v1/appointments/:id`

### Descrição

Responsável por atualizar um agendamento médico existente, validando permissões de acesso, horários válidos e conflitos de agenda.

---

## Tabela de Decisão — Atualização de Agendamento

| Condição / Regra                         | CT01                              | CT02          | CT03             | CT04                |
| ---------------------------------------- | --------------------------------- | ------------- | ---------------- | ------------------- |
| Usuário possui permissão para editar?    | Sim                               | Não           | Sim              | Sim                 |
| Horário final maior que horário inicial? | Sim                               | Sim           | Não              | Sim                 |
| Existe conflito com outro agendamento?   | Não                               | Não           | Não              | Sim                 |
| Resultado esperado                       | Atualização realizada com sucesso | Acesso negado | Horário inválido | Conflito de horário |

---

## Casos de Teste

### CT01 — Atualização válida

**Pré-condição:** O usuário é o autor do agendamento, possui permissão de edição ou é Administrador da Rede (ADM).

**Body da requisição**

```json
{
  "title": "Consulta Cardiologista",
  "specialty": "Cardiologia",
  "location": "Hospital Santa Marta",
  "start_time": "2026-06-20T14:00:00Z",
  "end_time": "2026-06-20T15:00:00Z"
}
```

**Resultado esperado**

Status HTTP:

```http
200 OK
```

Resposta:

```json
{
  "message": "Agendamento atualizado com sucesso"
}
```

---

### CT02 — Usuário sem permissão

**Pré-condição:** O usuário não é autor do agendamento, não está na lista de permissões e não possui perfil ADM.

**Body da requisição**

```json
{
  "title": "Consulta Cardiologista",
  "specialty": "Cardiologia",
  "location": "Hospital Santa Marta",
  "start_time": "2026-06-20T14:00:00Z",
  "end_time": "2026-06-20T15:00:00Z"
}
```

**Resultado esperado**

Status HTTP:

```http
403 Forbidden
```

Resposta:

```json
{
  "error": "você não tem permissão para modificar este evento"
}
```

---

### CT03 — Horário inválido

**Pré-condição:** O usuário possui permissão para editar o agendamento.

**Body da requisição**

```json
{
  "title": "Consulta Cardiologista",
  "specialty": "Cardiologia",
  "location": "Hospital Santa Marta",
  "start_time": "2026-06-20T15:00:00Z",
  "end_time": "2026-06-20T14:00:00Z"
}
```

**Resultado esperado**

Resposta:

```json
{
  "error": "o horário de término deve ser posterior ao horário de início"
}
```

---

### CT04 — Conflito de horário

**Pré-condição:** Já existe uma consulta cadastrada para o paciente entre 14:00 e 15:00.

**Body da requisição**

```json
{
  "title": "Consulta Neurologista",
  "specialty": "Neurologia",
  "location": "Hospital Brasília",
  "start_time": "2026-06-20T14:30:00Z",
  "end_time": "2026-06-20T15:30:00Z"
}
```

**Resultado esperado**

Status HTTP:

```http
409 Conflict
```

Resposta:

```json
{
  "error": "já existe um compromisso agendado para este horário no perfil do paciente"
}
```

---

## Requisitos Relacionados

* RF03 — Configuração de permissões do agendamento
* RF04 — Validação de privilégios de Administrador e Autorização
* RdN02 — Prevenção de Conflitos de Rotina
* RdN04 — Controle de Permissão por Agendamento
* RdN05 — Privilégio de Escrita do Administrador

---

## Técnica Utilizada

**Tabela de Decisão (TD)**

A técnica foi escolhida por envolver múltiplas condições que influenciam diretamente o resultado da atualização do agendamento, permitindo validar diferentes combinações de permissões, horários e conflitos de agenda.
