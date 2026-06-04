
## Relatório de Execução de Testes — API de Autenticação (Login)

Endpoint testado
POST /api/v1/users/login

Ambiente de testes

    Ferramenta: Postman

    Ambiente: Local (localhost)

    Base URL: http://localhost:8080

    Data de execução: 03/06/2026

Casos de Teste e Evidências

CT07 — Usuário não encontrado

    Resultado esperado: 401 — e-mail ou senha incorretos

    Resultado obtido: 401 — e-mail ou senha incorretos

    Status: Aprovado

    Evidência (Response Body - Postman)

```JSON

{
  "status": "erro",
  "error": "e-mail ou senha incorretos",
  "codigoErro": "CREDENCIAIS_INVALIDAS",
  "timestamp": "2026-06-03T11:50:15Z"
}
```
CT08 — Senha inválida

    Resultado esperado: 401 — e-mail ou senha incorretos

    Resultado obtido: 401 — e-mail ou senha incorretos

    Status: Aprovado

    Evidência (Response Body - Postman)

```JSON

{
  "status": "erro",
  "error": "e-mail ou senha incorretos",
  "codigoErro": "CREDENCIAIS_INVALIDAS",
  "timestamp": "2026-06-03T11:50:45Z"
}
```
CT09 — Credenciais válidas

    Resultado esperado: 200 — Login efetuado com sucesso

    Resultado obtido: 200 — Login efetuado com sucesso

    Status: Aprovado

    Evidência (Response Body - Postman)

```JSON

{
  "status": "sucesso",
  "mensagem": "Login efetuado com sucesso",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VySUQiOiJhMWIyYz..."
}
```
Resumo dos resultados

Total de testes | Aprovados | Reprovados
-- | -- | --
3 | 3 | 0

Conclusão
Os testes confirmaram que a API restringe o acesso em caso de credenciais inválidas, mascarando se o erro foi no e-mail ou senha por questões de segurança, e devolve o token JWT corretamente.

## Relatório de Execução de Testes — API de Edição de Agendamento

Endpoint testado
PUT /api/v1/appointments/app-123

Ambiente de testes

    Ferramenta: Postman

    Ambiente: Local (localhost)

    Base URL: http://localhost:8080

    Data de execução: 03/06/2026

Casos de Teste e Evidências

CT10 — Acesso negado (Falta de privilégio)

    Resultado esperado: 403 — você não tem permissão para modificar este evento

    Resultado obtido: 403 — você não tem permissão para modificar este evento

    Status: Aprovado

    Evidência (Response Body - Postman)

```JSON

{
  "status": "erro",
  "error": "você não tem permissão para modificar este evento",
  "codigoErro": "ACESSO_NEGADO",
  "timestamp": "2026-06-03T11:51:20Z"
}
```
CT11 — Novo horário em conflito (RdN02)

    Resultado esperado: 409 — já existe um compromisso agendado para este horário no perfil do paciente

    Resultado obtido: 409 — já existe um compromisso agendado para este horário no perfil do paciente

    Status: Aprovado

    Evidência (Response Body - Postman)

```JSON

{
  "status": "erro",
  "error": "já existe um compromisso agendado para este horário no perfil do paciente",
  "codigoErro": "CONFLITO_HORARIO",
  "timestamp": "2026-06-03T11:52:10Z"
}
```
CT12 — Edição válida

    Resultado esperado: 200 — Agendamento atualizado com sucesso

    Resultado obtido: 200 — Agendamento atualizado com sucesso

    Status: Aprovado

    Evidência (Response Body - Postman)

```JSON

{
  "status": "sucesso",
  "message": "Agendamento atualizado com sucesso",
  "dados": null
}
```
Resumo dos resultados

Total de testes | Aprovados | Reprovados
-- | -- | --
3 | 3 | 0

Conclusão
Os testes executados apresentaram conformidade com o comportamento esperado do endpoint, garantindo a segurança de edição de recursos por terceiros e a revalidação de conflitos de agenda durante o processo de atualização.
