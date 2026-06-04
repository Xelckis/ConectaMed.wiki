
## Documentação da API — Autenticação de Usuário (Login)

### Endpoint POST /api/v1/users/login

**Descrição** Responsável por autenticar um usuário existente no sistema e retornar o token JWT para acesso às rotas protegidas.

**Requisição** **Headers**

```text
Content-Type: application/json
```

Body
```json
{
  "email": "string",
  "password": "string"
}
```
### Respostas 200 — Autenticado com sucesso
```json
{
  "status": "sucesso",
  "mensagem": "Login efetuado com sucesso",
  "dados": {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
  }
}
```
### 400 — Credenciais inválidas
```json
{
  "status": "erro",
  "mensagem": "e-mail ou senha incorretos",
  "codigoErro": "CREDENCIAIS_INVALIDAS",
  "timestamp": "2026-10-10T10:15:30Z"
}
```

## Documentação da API — Edição de Agendamento

### Endpoint PUT /api/v1/appointments/:id

**Descrição** Atualiza os dados de um agendamento existente. O sistema valida se o usuário tem permissão para editar o evento (RdN04/RdN05) e se o novo horário não gera conflitos (RdN02).

**Requisição** **Headers**
```text
Content-Type: application/json
Authorization: Bearer <token_jwt>
```

Body
```json

{
  "title": "string",
  "specialty": "string",
  "location": "string",
  "start_time": "YYYY-MM-DDTHH:mm:ssZ",
  "end_time": "YYYY-MM-DDTHH:mm:ssZ"
}
```
### Respostas 200 — Atualizado com sucesso
```json
{
  "status": "sucesso",
  "mensagem": "Agendamento atualizado com sucesso",
  "dados": null
}
```
### 403 — Sem permissão
```json
{
  "status": "erro",
  "mensagem": "você não tem permissão para modificar este evento",
  "codigoErro": "ACESSO_NEGADO",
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
