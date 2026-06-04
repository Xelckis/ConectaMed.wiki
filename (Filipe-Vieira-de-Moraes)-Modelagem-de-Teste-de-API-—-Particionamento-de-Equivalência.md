
# Modelagem de Teste de API — Particionamento de Equivalência

Aplicando a estrutura de testes ao núcleo do ConectaMed, foram modelados os dois endpoints principais do sistema: a Autenticação de Usuário e Edição de Agendamento (Validação de Permissões e Conflito).

## 1. Autenticação de Usuário (Login)

**Endpoint**
`POST /api/v1/users/login`

**Partições de Equivalência — Validação de Credenciais**

| Índice | Partição | Descrição | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| P1 | Usuário não encontrado | O e-mail fornecido não existe no banco de dados. | e-mail ou senha incorretos |
| P2 | Senha inválida | O e-mail existe, mas a senha não corresponde ao hash salvo no banco de dados. | e-mail ou senha incorretos |
| P3 | Credenciais válidas | O e-mail e a senha correspondem perfeitamente a um usuário cadastrado. | Status 200 OK (com o Token JWT) |

*(Nota de segurança: O sistema intencionalmente retorna a mesma mensagem para P1 e P2 para evitar expor quais e-mails estão cadastrados na base de dados).*

### Casos de teste

**CT07 — Partição P1: Usuário não encontrado**
**URL:** `/api/v1/users/login`

```json
{
  "email": "email_nao_cadastrado@email.com",
  "password": "senhaQualquer123"
}
```

### Resultado esperado
e-mail ou senha incorretos

**CT08 — Partição P2: Senha inválida**
*(Pré-condição: O usuário joao@email.com existe, mas a sua senha real é "SenhaCorreta123")*
**URL:** `/api/v1/users/login`

```json
{
  "email": "joao@email.com",
  "password": "senha_errada_aqui"
}
```
### Resultado esperado
e-mail ou senha incorretos

**CT09 — Partição P3: Credenciais válidas**
*(Pré-condição: O usuário maria@email.com existe e a senha enviada está correta)*
**URL:** `/api/v1/users/login`

```json
{
  "email": "maria@email.com",
  "password": "SenhaSegura123"
}
```
### Resultado esperado
Status 200 OK (Retornando objeto com `token` JWT)

---

## 2. Edição de Agendamento (Validação de Permissões e Conflito)

**Endpoint**
`PUT /api/v1/appointments/:id`

**Partições de Equivalência — Permissão (RdN04/RdN05) e Conflito de Horário**

| Índice | Partição | Descrição | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| P1 | Acesso negado | O usuário autenticado não é o criador da consulta, não tem permissão explícita e não é "ADMINISTRADOR". | você não tem permissão para modificar este evento |
| P2 | Novo horário em conflito | O usuário tem permissão, mas tentou reagendar para um horário que já está ocupado na agenda do paciente. | já existe um compromisso agendado para este horário no perfil do paciente |
| P3 | Edição válida | O usuário tem permissão e o novo horário está totalmente livre. | Status 200 OK (Agendamento atualizado com sucesso) |

### Casos de teste

**CT10 — Partição P1: Acesso negado (Falta de privilégio)**
*(Pré-condição: O usuário logado é apenas um "MEMBRO" da rede de apoio e não foi quem criou a consulta `app-123`)*
**URL:** `/api/v1/appointments/app-123`

```json
{
  "title": "Tentativa de Edição Clandestina",
  "specialty": "Geral",
  "location": "Clínica B",
  "start_time": "2026-11-20T10:00:00Z",
  "end_time": "2026-11-20T11:00:00Z"
}
```

### Resultado esperado
você não tem permissão para modificar este evento

**CT11 — Partição P2: Novo horário em conflito (RdN02)**
*(Pré-condição: O usuário é Administrador, mas já existe OUTRA consulta para este paciente no dia 20/11/2026 entre 10:00 e 11:00)*
**URL:** `/api/v1/appointments/app-123`

```json
{
  "title": "Reagendamento de Fisioterapia",
  "specialty": "Fisioterapia",
  "location": "Clínica A",
  "start_time": "2026-11-20T10:30:00Z",
  "end_time": "2026-11-20T11:30:00Z"
}
```
### Resultado esperado
já existe um compromisso agendado para este horário no perfil do paciente

**CT12 — Partição P3: Edição válida**
*(Pré-condição: O usuário tem permissões adequadas e o novo horário [14:00 - 15:00] está completamente livre na agenda do paciente)*
**URL:** `/api/v1/appointments/app-123`

```json
{
  "title": "Consulta de Retorno Modificada",
  "specialty": "Ortopedia",
  "location": "Consultório 5",
  "start_time": "2026-11-20T14:00:00Z",
  "end_time": "2026-11-20T15:00:00Z"
}
```

### Resultado esperado
Status 200 OK (Agendamento atualizado com sucesso)
