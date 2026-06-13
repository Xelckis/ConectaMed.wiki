Esta página apresenta a modelagem dos dois testes de API desenvolvidos para o sistema ConectaMed, utilizando técnicas de teste de caixa preta abordadas na disciplina.

---

# 1. Cadastro de Agendamento

## Endpoint

POST /api/v1/appointments

## Técnica Utilizada

Particionamento de Equivalência

## Partições de Equivalência — Horários do Agendamento

| Índice | Partição            | Descrição                                                           | Resultado Esperado                                                        |
| ------ | ------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| P1     | Horário inválido    | O horário de término é igual ou anterior ao horário de início       | O horário de término deve ser posterior ao horário de início              |
| P2     | Horário conflitante | Existe outro agendamento para o mesmo paciente no período informado | Já existe um compromisso agendado para este horário no perfil do paciente |
| P3     | Horário válido      | O horário é válido e não possui conflitos                           | Status 201 Created                                                        |

---

## Casos de Teste

### CT01 — Partição P1: Horário Inválido

```json
{
  "patient_id": "550e8400-e29b-41d4-a716-446655440000",
  "title": "Consulta de Rotina",
  "specialty": "Clínico Geral",
  "location": "Hospital Brasília",
  "start_time": "2026-06-20T15:00:00Z",
  "end_time": "2026-06-20T14:00:00Z"
}
```

### Resultado Esperado

```text
o horário de término deve ser posterior ao horário de início
```

---

### CT02 — Partição P2: Conflito de Horário

Pré-condição: já existe uma consulta cadastrada entre 14:00 e 15:00 para o paciente.

```json
{
  "patient_id": "550e8400-e29b-41d4-a716-446655440000",
  "title": "Consulta Cardiologista",
  "specialty": "Cardiologia",
  "location": "Hospital Santa Marta",
  "start_time": "2026-06-20T14:30:00Z",
  "end_time": "2026-06-20T15:30:00Z"
}
```

### Resultado Esperado

```text
já existe um compromisso agendado para este horário no perfil do paciente
```

---

### CT03 — Partição P3: Cadastro Válido

```json
{
  "patient_id": "550e8400-e29b-41d4-a716-446655440000",
  "title": "Consulta Neurologista",
  "specialty": "Neurologia",
  "location": "Hospital Brasília",
  "start_time": "2026-06-20T16:00:00Z",
  "end_time": "2026-06-20T17:00:00Z"
}
```

### Resultado Esperado

```text
Status 201 Created
```

---

# 2. Atualização de Agendamento

## Endpoint

PUT /api/v1/appointments/:id

## Técnica Utilizada

Tabela de Decisão

## Tabela de Decisão — Atualização de Agendamento

| Condição / Regra                         | CT01                  | CT02          | CT03             | CT04                |
| ---------------------------------------- | --------------------- | ------------- | ---------------- | ------------------- |
| Usuário possui permissão para editar?    | Sim                   | Não           | Sim              | Sim                 |
| Horário final maior que horário inicial? | Sim                   | Sim           | Não              | Sim                 |
| Existe conflito com outro agendamento?   | Não                   | Não           | Não              | Sim                 |
| Resultado esperado                       | Atualização realizada | Acesso negado | Horário inválido | Conflito de horário |

---

## Casos de Teste

### CT01 — Atualização Válida

Pré-condição: usuário é autor do agendamento ou possui permissão de edição.

```json
{
  "title": "Consulta Cardiologista",
  "specialty": "Cardiologia",
  "location": "Hospital Santa Marta",
  "start_time": "2026-06-20T14:00:00Z",
  "end_time": "2026-06-20T15:00:00Z"
}
```

### Resultado Esperado

```text
Agendamento atualizado com sucesso
```

---

### CT02 — Usuário Sem Permissão

Pré-condição: usuário não é autor do agendamento, não está na lista de permissões e não possui perfil ADM.

```json
{
  "title": "Consulta Cardiologista",
  "specialty": "Cardiologia",
  "location": "Hospital Santa Marta",
  "start_time": "2026-06-20T14:00:00Z",
  "end_time": "2026-06-20T15:00:00Z"
}
```

### Resultado Esperado

```text
você não tem permissão para modificar este evento
```

---

### CT03 — Horário Inválido

Pré-condição: usuário possui permissão para editar.

```json
{
  "title": "Consulta Cardiologista",
  "specialty": "Cardiologia",
  "location": "Hospital Santa Marta",
  "start_time": "2026-06-20T15:00:00Z",
  "end_time": "2026-06-20T14:00:00Z"
}
```

### Resultado Esperado

```text
o horário de término deve ser posterior ao horário de início
```

---

### CT04 — Conflito de Horário

Pré-condição: já existe uma consulta cadastrada para o paciente entre 14:00 e 15:00.

```json
{
  "title": "Consulta Neurologista",
  "specialty": "Neurologia",
  "location": "Hospital Brasília",
  "start_time": "2026-06-20T14:30:00Z",
  "end_time": "2026-06-20T15:30:00Z"
}
```

### Resultado Esperado

```text
já existe um compromisso agendado para este horário no perfil do paciente
```

---

# Requisitos Relacionados

* RF01 — Cadastro de Agendamento Médico
* RF02 — Validação de Conflito de Agenda
* RF03 — Configuração de Permissões do Agendamento
* RF04 — Validação de Privilégios e Autorização
* RdN02 — Prevenção de Conflitos de Rotina
* RdN04 — Controle de Permissão por Agendamento
* RdN05 — Privilégio de Escrita do Administrador
