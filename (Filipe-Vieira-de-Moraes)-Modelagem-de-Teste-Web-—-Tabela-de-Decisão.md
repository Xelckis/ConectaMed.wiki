
# Interface 1: Autenticação de Usuário (Login)
## Tabela de Decisão


Condição / Regra | CT01 | CT02 | CT03 | CT04
-- | -- | -- | -- | --
R1 — E-mail preenchido e válido | S | N | S | S
R2 — Senha preenchida | S | S | N | S
R3 — Credenciais existem e batem | S | S | S | N
Resultado esperado | Login efetuado | E-mail obrigatório | Senha obrigatória | Credenciais inválidas

## Casos de Teste Derivados da Tabela de Decisão

### CT01 — Validação de Sucesso

Campo | Valor
-- | --
E-mail | maria@email.com
Senha | SenhaSegura123
Resultado esperado: | Login efetuado com sucesso (Redirecionamento para o Dashboard).

### CT02 — Validação da Regra R1

Campo | Valor
-- | --
E-mail | (vazio)
Senha | SenhaSegura123
Resultado esperado: | E-mail obrigatório.

### CT03 — Validação da Regra R2

Campo | Valor
-- | --
E-mail | maria@email.com
Senha | (vazio)
Resultado esperado: | Senha obrigatória.

### CT04 — Validação da Regra R3

Campo | Valor
-- | --
E-mail | maria@email.com
Senha | SenhaErrada
Resultado esperado: | E-mail ou senha incorretos.

# Interface 2: Edição de Agendamento
## Tabela de Decisão

Condição / Regra | CT01 | CT02 | CT03 | CT04
-- | -- | -- | -- | --
R1 — Usuário possui permissão de edição | S | N | S | S
R2 — Novo horário de término posterior ao início | S | S | N | S
R3 — Novo horário livre de conflitos na agenda | S | S | S | N
Resultado esperado | Edição realizada | Acesso negado | Horário inválido | Conflito de horário

## Casos de Teste Derivados da Tabela de Decisão

### CT01 — Validação de Sucesso

Campo | Valor
-- | --
Permissão do Requerente | Criador do evento (Sim)
Novo Início | 20/11/2026 14:00
Novo Término | 20/11/2026 15:00
Resultado esperado: | Agendamento atualizado com sucesso.

### CT02 — Validação da Regra R1

Campo | Valor
-- | --
Permissão do Requerente | Terceiro sem acesso (Não)
Novo Início | 20/11/2026 14:00
Novo Término | 20/11/2026 15:00
Resultado esperado: | Você não tem permissão para modificar este evento.

### CT03 — Validação da Regra R2

Campo | Valor
-- | --
Permissão do Requerente | Criador do evento (Sim)
Novo Início | 20/11/2026 10:00
Novo Término | 20/11/2026 09:00
Resultado esperado: | O horário de término deve ser posterior ao horário de início.

### CT04 — Validação da Regra R3

Campo | Valor
-- | --
Permissão do Requerente | Criador do evento (Sim)
Novo Início | 20/11/2026 16:00
Novo Término | 20/11/2026 17:00 (Ocupado)
Resultado esperado: | Já existe um compromisso agendado para este horário.
