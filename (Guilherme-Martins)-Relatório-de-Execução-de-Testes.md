## Relatório de Execução de Testes — API de Cadastro de Pacientes

### Endpoint testado

**POST /api/v1/patients**

### Ambiente de testes

* Ferramenta: Postman
* Ambiente: Local (localhost)
* Base URL: http://localhost:8080
* Data de execução: 12/06/2026

## Casos de Teste e Evidências

### CT01 — Cadastro sem nome do paciente

Resultado esperado: 400 — Dados inválidos

Resultado obtido: 400 — Dados inválidos

Status: Aprovado

**Evidência (Response Body - Postman)**

```json
{
  "error": "Dados inválidos",
  "details": "Key: 'CreatePatientRequest.Name' Error:Field validation for 'Name' failed on the 'required' tag"
}
```

### CT02 — Cadastro com data de nascimento inválida

Resultado esperado: 400 — Dados inválidos

Resultado obtido: 400 — Dados inválidos

Status: Aprovado

**Evidência (Response Body - Postman)**

```json
{
  "error": "Dados inválidos",
  "details": "data de nascimento inválida"
}
```

### CT03 — Cadastro válido

Resultado esperado: 201 — Paciente cadastrado com sucesso

Resultado obtido: 201 — Paciente cadastrado com sucesso

Status: Aprovado

**Evidência (Response Body - Postman)**

```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "name": "Maria da Silva",
  "birth_date": "1985-05-20",
  "created_at": "2026-06-12T10:15:30Z"
}
```

## Resumo dos resultados

| Total de testes | Aprovados | Reprovados |
| --------------- | --------- | ---------- |
| 3               | 3         | 0          |

## Conclusão

Os testes executados apresentaram conformidade com o comportamento esperado do endpoint de cadastro de pacientes, validando corretamente as regras de obrigatoriedade dos campos e o cadastro de registros válidos.

---

# Relatório de Execução de Testes — API de Atualização de Agendamentos

### Endpoint testado

**PUT /api/v1/appointments/:id**

### Ambiente de testes

* Ferramenta: Postman
* Ambiente: Local (localhost)
* Base URL: http://localhost:8080
* Data de execução: 12/06/2026

## Casos de Teste e Evidências

### CT04 — Usuário sem permissão para editar agendamento

Resultado esperado: 403 — você não tem permissão para modificar este evento

Resultado obtido: 403 — você não tem permissão para modificar este evento

Status: Aprovado

**Evidência (Response Body - Postman)**

```json
{
  "error": "você não tem permissão para modificar este evento"
}
```

### CT05 — Horário conflitante com outro agendamento

Resultado esperado: 409 — já existe um compromisso agendado para este horário no perfil do paciente

Resultado obtido: 409 — já existe um compromisso agendado para este horário no perfil do paciente

Status: Aprovado

**Evidência (Response Body - Postman)**

```json
{
  "error": "já existe um compromisso agendado para este horário no perfil do paciente"
}
```

### CT06 — Atualização válida de agendamento

Resultado esperado: 200 — Agendamento atualizado com sucesso

Resultado obtido: 200 — Agendamento atualizado com sucesso

Status: Aprovado

**Evidência (Response Body - Postman)**

```json
{
  "message": "Agendamento atualizado com sucesso"
}
```

## Resumo dos resultados

| Total de testes | Aprovados | Reprovados |
| --------------- | --------- | ---------- |
| 3               | 3         | 0          |

## Conclusão

Os testes executados apresentaram conformidade com o comportamento esperado do endpoint de atualização de agendamentos, validando corretamente o controle de permissões, a prevenção de conflitos de horário e a atualização de registros válidos.
