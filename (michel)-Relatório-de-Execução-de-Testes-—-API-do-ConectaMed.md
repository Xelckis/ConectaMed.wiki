## Relatório de Execução de Testes — API de Agendamento de Consultas

**Endpoint testado**
POST /api/v1/appointments

**Ambiente de testes**
* **Ferramenta:** Postman
* **Ambiente:** Local (localhost)
* **Base URL:** http://localhost:8080
* **Data de execução:** 03/06/2026

### Casos de Teste e Evidências

**CT01 — Horário cronologicamente inválido**
* **Resultado esperado:** 400 — o horário de término deve ser posterior ao horário de início
* **Resultado obtido:** 400 — o horário de término deve ser posterior ao horário de início
* **Status:** Aprovado
* **Evidência (Response Body - Postman)**
```json
{
  "status": "erro",
  "error": "o horário de término deve ser posterior ao horário de início",
  "codigoErro": "HORARIO_INVALIDO",
  "timestamp": "2026-06-03T11:46:10Z"
}
```

CT02 — Horário conflitante (RdN02)

    Resultado esperado: 409 — já existe um compromisso agendado para este horário no perfil do paciente

    Resultado obtido: 409 — já existe um compromisso agendado para este horário no perfil do paciente

    Status: Aprovado

    Evidência (Response Body - Postman)

```JSON

{
  "status": "erro",
  "error": "já existe um compromisso agendado para este horário no perfil do paciente",
  "codigoErro": "CONFLITO_HORARIO",
  "timestamp": "2026-06-03T11:47:05Z"
}
```

CT03 — Agendamento válido e disponível

    Resultado esperado: 201 — Agendamento criado com sucesso

    Resultado obtido: 201 — Agendamento criado com sucesso

    Status: Aprovado

    Evidência (Response Body - Postman)

```JSON

{
  "status": "sucesso",
  "mensagem": "Agendamento criado com sucesso",
  "dados": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "title": "Consulta Cardiologista",
    "start_time": "2026-10-15T16:00:00Z",
    "end_time": "2026-10-15T17:00:00Z"
  }
}
```
Resumo dos resultados

Total de testes | Aprovados | Reprovados
-- | -- | --
3 | 3 | 0

Conclusão
Os testes executados apresentaram conformidade com o comportamento esperado do endpoint, sem divergências entre resultado obtido e resultado esperado, garantindo a prevenção correta de conflitos de agenda.

## Relatório de Execução de Testes — API de Adição de Membro à Rede de Apoio

Endpoint testado
POST /api/v1/patients/123/network

Ambiente de testes

    Ferramenta: Postman

    Ambiente: Local (localhost)

    Base URL: http://localhost:8080

    Data de execução: 03/06/2026

Casos de Teste e Evidências

CT04 — Privilégio insuficiente

    Resultado esperado: 403 — apenas administradores podem gerir a rede de apoio

    Resultado obtido: 403 — apenas administradores podem gerir a rede de apoio

    Status: Aprovado

    Evidência (Response Body - Postman)

```JSON

{
  "status": "erro",
  "error": "apenas administradores podem gerir a rede de apoio",
  "codigoErro": "ACESSO_NEGADO",
  "timestamp": "2026-06-03T11:48:30Z"
}
```

CT05 — Utilizador não encontrado

    Resultado esperado: 404 — utilizador com este e-mail não encontrado no sistema

    Resultado obtido: 404 — utilizador com este e-mail não encontrado no sistema

    Status: Aprovado

    Evidência (Response Body - Postman)

```JSON

{
  "status": "erro",
  "error": "utilizador com este e-mail não encontrado no sistema",
  "codigoErro": "USUARIO_NAO_ENCONTRADO",
  "timestamp": "2026-06-03T11:49:00Z"
}
```
CT06 — Adição válida

    Resultado esperado: 201 — Membro adicionado à rede de apoio

    Resultado obtido: 201 — Membro adicionado à rede de apoio

    Status: Aprovado

    Evidência (Response Body - Postman)

```JSON

{
  "status": "sucesso",
  "message": "Membro adicionado à rede de apoio",
  "dados": null
}
```
Resumo dos resultados

Total de testes | Aprovados | Reprovados
-- | -- | --
3 | 3 | 0

Conclusão
Os testes executados apresentaram conformidade com o comportamento esperado do endpoint, validando as permissões de acesso (Role-Based Access Control) com sucesso.

