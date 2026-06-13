1. Criação de Agendamento
Endpoint

POST /api/v1/appointments

Descrição

Responsável por criar um novo agendamento médico para um paciente, validando conflitos de horário e regras de negócio definidas pelo sistema.

Requisição
Headers
Key	Value
Content-Type	application/json
Authorization	Bearer <token_jwt>
Body
{
  "patient_id": "550e8400-e29b-41d4-a716-446655440000",
  "title": "Consulta Cardiologista",
  "specialty": "Cardiologia",
  "location": "Hospital Regional",
  "start_time": "2026-06-15T14:00:00Z",
  "end_time": "2026-06-15T15:00:00Z",
  "can_edit_user_ids": [
    "123",
    "456"
  ]
}
Respostas
201 — Agendamento criado com sucesso
{
  "id": "1",
  "patient_id": "550e8400-e29b-41d4-a716-446655440000",
  "created_by_user_id": "789",
  "title": "Consulta Cardiologista",
  "specialty": "Cardiologia",
  "location": "Hospital Regional",
  "start_time": "2026-06-15T14:00:00Z",
  "end_time": "2026-06-15T15:00:00Z",
  "status": "SCHEDULED",
  "created_at": "2026-06-15T10:00:00Z"
}
400 — Horário inválido
{
  "error": "o horário de término deve ser posterior ao horário de início"
}
409 — Conflito de horário
{
  "error": "já existe um compromisso agendado para este horário no perfil do paciente"
}
2. Atualização de Agendamento
Endpoint

PUT /api/v1/appointments/:id

Descrição

Responsável por atualizar os dados de um agendamento existente, validando permissões do usuário e conflitos de horário antes de efetivar a alteração.

Requisição
Headers
Key	Value
Content-Type	application/json
Authorization	Bearer <token_jwt>
Body
{
  "title": "Consulta Cardiologista Atualizada",
  "specialty": "Cardiologia",
  "location": "Hospital Regional Asa Sul",
  "start_time": "2026-06-15T16:00:00Z",
  "end_time": "2026-06-15T17:00:00Z"
}
Respostas
200 — Atualização realizada com sucesso
{
  "message": "Agendamento atualizado com sucesso"
}
403 — Usuário sem permissão
{
  "error": "você não tem permissão para modificar este evento"
}
409 — Conflito de horário
{
  "error": "já existe um compromisso agendado para este horário no perfil do paciente"
}
400 — Horário inválido
{
  "error": "o horário de término deve ser posterior ao horário de início"
}
Resumo dos Endpoints Documentados
Endpoint	Método	Objetivo
/api/v1/appointments	POST	Criar um novo agendamento médico
/api/v1/appointments/:id	PUT	Atualizar um agendamento existente
Regras de Negócio Validadas
Não permitir horário de término igual ou anterior ao horário de início.
Não permitir sobreposição de agendamentos para o mesmo paciente.
Permitir atualização apenas para usuários autorizados.
Registrar todas as alterações realizadas em agendamentos.
Garantir integridade dos dados persistidos no banco de dados.
Referências
RF01 — Cadastro de Agendamento Médico
RF02 — Validação de Conflito de Agenda
RF03 — Configuração de Permissões do Agendamento
RF04 — Validação de Privilégios e Autorização

Essa página documenta os dois endpoints utilizados nos testes de API modelados para o projeto ConectaMed.