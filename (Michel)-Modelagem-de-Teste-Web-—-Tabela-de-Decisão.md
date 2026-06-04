# Interface 1: Agendamento de Consultas (Nova Consulta)

## Tabela de Decisão

Condição / Regra | CT01 | CT02 | CT03 | CT04
-- | -- | -- | -- | --
R1 — Campos obrigatórios preenchidos | S | N | S | S
R2 — Horário de término posterior ao início | S | S | N | S
R3 — Horário disponível na agenda | S | S | S | N
Resultado esperado | Agendamento realizado | Campos obrigatórios | Horário inválido | Conflito de horário

## Casos de Teste Derivados da Tabela de Decisão

### CT01 — Validação de Sucesso

Campo | Valor
-- | --
Título | Consulta de Rotina
Início | 15/10/2026 14:00
Término | 15/10/2026 15:00
Resultado esperado: | Agendamento criado com sucesso.

### CT02 — Validação da Regra R1

Campo | Valor
-- | --
Título | (vazio)
Início | 15/10/2026 14:00
Término | 15/10/2026 15:00
Resultado esperado: | O campo título é obrigatório.

### CT03 — Validação da Regra R2


Campo | Valor
-- | --
Título | Fisioterapia
Início | 15/10/2026 15:00
Término | 15/10/2026 14:00
Resultado esperado: | O horário de término deve ser posterior ao horário de início.

### CT04 — Validação da Regra R3

Campo | Valor
-- | --
Título | Consulta Conflitante
Início | 15/10/2026 14:30
Término | 15/10/2026 15:30
Resultado esperado: | Já existe um compromisso agendado para este horário.

# Interface 2: Adição de Membro à Rede de Apoio
## Tabela de Decisão

Condição / Regra | CT01 | CT02 | CT03 | CT04
-- | -- | -- | -- | --
R1 — E-mail preenchido e formato válido | S | N | S | S
R2 — Requerente possui cargo "ADMINISTRADOR" | S | S | N | S
R3 — E-mail informado existe no sistema | S | S | S | N
Resultado esperado | Membro adicionado | E-mail inválido | Acesso negado | Usuário não encontrado

## Casos de Teste Derivados da Tabela de Decisão

### CT01 — Validação de Sucesso

Campo | Valor
-- | --
Cargo do Requerente | ADMINISTRADOR
E-mail do Convidado | enfermeiro@email.com
Existe no Sistema? | Sim
Resultado esperado: | Membro adicionado à rede de apoio.

### CT02 — Validação da Regra R1

Campo | Valor
-- | --
Cargo do Requerente | ADMINISTRADOR
E-mail do Convidado | enfermeiroemail.com (Sem @)
Existe no Sistema? | Não aplicável
Resultado esperado: | E-mail inválido.

### CT03 — Validação da Regra R2


Campo | Valor
-- | --
Cargo do Requerente | MEMBRO (Sem privilégio)
E-mail do Convidado | cuidador@email.com
Existe no Sistema? | Sim
Resultado esperado: | Apenas administradores podem gerir a rede de apoio.

### CT04 — Validação da Regra R3


Campo | Valor
-- | --
Cargo do Requerente | ADMINISTRADOR
E-mail do Convidado | naoexiste@email.com
Existe no Sistema? | Não
Resultado esperado: | Utilizador com este e-mail não encontrado no sistema.

