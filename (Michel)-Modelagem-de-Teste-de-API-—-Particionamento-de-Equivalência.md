# Modelagem de Teste de API — Particionamento de Equivalência

Aplicando a estrutura de testes ao núcleo do ConectaMed, foram modelados os dois endpoints principais do sistema: a criação de Agendamentos (com validação de conflitos) e o Adição de Membro à Rede de Apoio.

## 1. Agendamento de Consultas

**Endpoint**
`POST /api/v1/appointments`

**Partições de Equivalência — Horários de Início e Término (Regra RdN02)**

| Índice | Partição | Descrição | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| P1 | Horário inválido | O horário de término (`end_time`) é igual ou anterior ao horário de início (`start_time`). | o horário de término deve ser posterior ao horário de início |
| P2 | Horário conflitante | O período solicitado sobrepõe-se a um agendamento já existente para o paciente. | já existe um compromisso agendado para este horário no perfil do paciente |
| P3 | Horário válido | O horário está cronologicamente correto e livre de conflitos na agenda do paciente. | Status 201 Created |

### Casos de teste

**CT01 — Partição P1: Horário cronologicamente inválido**
```json
{
  "patient_id": "550e8400-e29b-41d4-a716-446655440000",
  "title": "Fisioterapia",
  "start_time": "2026-10-15T15:00:00Z",
  "end_time": "2026-10-15T14:00:00Z"
}
```

### Resultado esperado
o horário de término deve ser posterior ao horário de início

CT02 — Partição P2: Horário conflitante (RdN02)
(Considerando que o sistema já possui uma consulta salva no banco de dados entre 14:00 e 15:00 para este paciente)
```json
{
  "patient_id": "550e8400-e29b-41d4-a716-446655440000",
  "title": "Consulta de Rotina",
  "start_time": "2026-10-15T14:30:00Z",
  "end_time": "2026-10-15T15:30:00Z"
}
```

### Resultado esperado
já existe um compromisso agendado para este horário no perfil do paciente

CT03 — Partição P3: Horário válido e disponível

```json
{
  "patient_id": "550e8400-e29b-41d4-a716-446655440000",
  "title": "Consulta Cardiologista",
  "start_time": "2026-10-15T16:00:00Z",
  "end_time": "2026-10-15T17:00:00Z"
}
```
### Resultado esperado
Status 201 Created

## 2. Adição de Membro à Rede de Apoio

**Endpoint**
`POST /api/v1/patients/:patient_id/network`

**Partições de Equivalência — Nível de Privilégio e Existência de Utilizador**

| Índice | Partição | Descrição | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| P1 | Privilégio insuficiente | O utilizador logado que faz o pedido tem apenas a função de "MEMBRO" ou não pertence à rede de apoio do paciente. | apenas administradores podem gerir a rede de apoio |
| P2 | Utilizador não encontrado | O requerente é Administrador, mas o e-mail fornecido não corresponde a nenhuma conta registada no sistema. | utilizador com este e-mail não encontrado no sistema |
| P3 | Adição válida | O requerente é "ADMINISTRADOR" da rede e o e-mail do convidado é válido e existe no sistema. | Status 201 Created (Membro adicionado à rede de apoio) |

### Casos de teste

**CT01 — Partição P1: Privilégio insuficiente**
*(Pré-condição: O Token de Autenticação no cabeçalho pertence a um utilizador que é apenas "MEMBRO" na rede do paciente 123)*

**URL:** `/api/v1/patients/123/network`
```json
{
  "email": "novo.cuidador@email.com",
  "role": "MEMBRO"
}
```
### Resultado esperado
apenas administradores podem gerir a rede de apoio

CT02 — Partição P2: Utilizador não encontrado
(Pré-condição: O Token de Autenticação pertence a um "ADMINISTRADOR", mas o e-mail não existe na base de dados)

URL: /api/v1/patients/123/network

```json
{
  "email": "email_fantasma_inexistente@email.com",
  "role": "ADMINISTRADOR"
}
```

### Resultado esperado
utilizador com este e-mail não encontrado no sistema

CT03 — Partição P3: Adição válida
(Pré-condição: O Token de Autenticação pertence ao "ADMINISTRADOR" da rede e o e-mail do cuidador já está registado no ConectaMed)

URL: /api/v1/patients/123/network

```json
{
  "email": "enfermeiro.joao@email.com",
  "role": "MEMBRO"
}
```
### Resultado esperado
Status 201 Created (Membro adicionado à rede de apoio)

