<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Relatório de Execução de Testes — API de Criação de Agendamentos</h1><h2>Endpoint testado</h2><p>POST /api/v1/appointments</p><h2>Ambiente de testes</h2><p><strong>Ferramenta:</strong> Postman<br><strong>Ambiente:</strong> Local (localhost)<br><strong>Base URL:</strong> <a href="http://localhost:8080/">http://localhost:8080</a><br><strong>Data de execução:</strong> 12/06/2026</p><h2>Casos de Teste e Evidências</h2><h3>CT01 — Cadastro com horário inválido</h3><p><strong>Resultado esperado:</strong> 400 — o horário de término deve ser posterior ao horário de início</p><p><strong>Resultado obtido:</strong> 400 — o horário de término deve ser posterior ao horário de início</p><p><strong>Status:</strong> Aprovado</p><h4>Evidência (Response Body - Postman)</h4><pre><code class="language-json">{
  "error": "o horário de término deve ser posterior ao horário de início"
}
</code></pre><hr><h3>CT02 — Cadastro com conflito de horário</h3><p><strong>Resultado esperado:</strong> 409 — já existe um compromisso agendado para este horário no perfil do paciente</p><p><strong>Resultado obtido:</strong> 409 — já existe um compromisso agendado para este horário no perfil do paciente</p><p><strong>Status:</strong> Aprovado</p><h4>Evidência (Response Body - Postman)</h4><pre><code class="language-json">{
  "error": "já existe um compromisso agendado para este horário no perfil do paciente"
}
</code></pre><hr><h3>CT03 — Cadastro válido de agendamento</h3><p><strong>Resultado esperado:</strong> 201 — Agendamento criado com sucesso</p><p><strong>Resultado obtido:</strong> 201 — Agendamento criado com sucesso</p><p><strong>Status:</strong> Aprovado</p><h4>Evidência (Response Body - Postman)</h4><pre><code class="language-json">{
  "id": "f8a9b1c2",
  "patient_id": "550e8400",
  "created_by_user_id": "u123",
  "title": "Consulta Cardiologista",
  "specialty": "Cardiologia",
  "location": "Hospital Regional",
  "start_time": "2026-10-15T16:00:00Z",
  "end_time": "2026-10-15T17:00:00Z",
  "status": "SCHEDULED",
  "created_at": "2026-10-10T10:15:30Z"
}
</code></pre><h2>Resumo dos resultados</h2>
Total de testes | Aprovados | Reprovados
-- | -- | --
3 | 3 | 0

<h2>Conclusão</h2><p>Os testes executados apresentaram conformidade com o comportamento esperado do endpoint de atualização de agendamentos, validando corretamente o controle de permissões, a prevenção de conflitos de horário e a atualização de registros válidos.</p></body></html><!--EndFragment-->
</body>
</html># Relatório de Execução de Testes — API de Criação de Agendamentos

## Endpoint testado

POST /api/v1/appointments

## Ambiente de testes

**Ferramenta:** Postman
**Ambiente:** Local (localhost)
**Base URL:** http://localhost:8080/
**Data de execução:** 12/06/2026

## Casos de Teste e Evidências

### CT01 — Cadastro com horário inválido

**Resultado esperado:** 400 — o horário de término deve ser posterior ao horário de início

**Resultado obtido:** 400 — o horário de término deve ser posterior ao horário de início

**Status:** Aprovado

#### Evidência (Response Body - Postman)

```json id="fq4ryj"
{
  "error": "o horário de término deve ser posterior ao horário de início"
}
```

---

### CT02 — Cadastro com conflito de horário

**Resultado esperado:** 409 — já existe um compromisso agendado para este horário no perfil do paciente

**Resultado obtido:** 409 — já existe um compromisso agendado para este horário no perfil do paciente

**Status:** Aprovado

#### Evidência (Response Body - Postman)

```json id="71ow5n"
{
  "error": "já existe um compromisso agendado para este horário no perfil do paciente"
}
```

---

### CT03 — Cadastro válido de agendamento

**Resultado esperado:** 201 — Agendamento criado com sucesso

**Resultado obtido:** 201 — Agendamento criado com sucesso

**Status:** Aprovado

#### Evidência (Response Body - Postman)

```json id="br50n9"
{
  "id": "f8a9b1c2",
  "patient_id": "550e8400",
  "created_by_user_id": "u123",
  "title": "Consulta Cardiologista",
  "specialty": "Cardiologia",
  "location": "Hospital Regional",
  "start_time": "2026-10-15T16:00:00Z",
  "end_time": "2026-10-15T17:00:00Z",
  "status": "SCHEDULED",
  "created_at": "2026-10-10T10:15:30Z"
}
```

## Resumo dos resultados

| Total de testes | Aprovados | Reprovados |
| --------------- | --------- | ---------- |
| 3               | 3         | 0          |

## Conclusão

Os testes executados apresentaram conformidade com o comportamento esperado do endpoint de criação de agendamentos, validando corretamente as regras de consistência dos horários, prevenção de conflitos de agenda e cadastro de registros válidos.

---

# Relatório de Execução de Testes — API de Atualização de Agendamentos

## Endpoint testado

PUT /api/v1/appointments/:id

## Ambiente de testes

**Ferramenta:** Postman
**Ambiente:** Local (localhost)
**Base URL:** http://localhost:8080/
**Data de execução:** 12/06/2026

## Casos de Teste e Evidências

### CT04 — Usuário sem permissão para editar agendamento

**Resultado esperado:** 403 — você não tem permissão para modificar este evento

**Resultado obtido:** 403 — você não tem permissão para modificar este evento

**Status:** Aprovado

#### Evidência (Response Body - Postman)

```json id="vtzksc"
{
  "error": "você não tem permissão para modificar este evento"
}
```

---

### CT05 — Atualização com conflito de horário

**Resultado esperado:** 409 — já existe um compromisso agendado para este horário no perfil do paciente

**Resultado obtido:** 409 — já existe um compromisso agendado para este horário no perfil do paciente

**Status:** Aprovado

#### Evidência (Response Body - Postman)

```json id="8q8of8"
{
  "error": "já existe um compromisso agendado para este horário no perfil do paciente"
}
```

---

### CT06 — Atualização válida de agendamento

**Resultado esperado:** 200 — Agendamento atualizado com sucesso

**Resultado obtido:** 200 — Agendamento atualizado com sucesso

**Status:** Aprovado

#### Evidência (Response Body - Postman)

```json id="kix6yb"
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