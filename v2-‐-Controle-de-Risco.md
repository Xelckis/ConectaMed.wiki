# 📌 Controle de Risco (v2)

Esta página descreve as ações de controle baseadas em teste para cada modo de falha identificado na análise FMEA.

---

## 🧪 Ações de Controle por Teste

---

### TF1 — Teste de conflito de horários

**Modo de falha:** F1

Cadastrar dois agendamentos com horários sobrepostos e verificar se o sistema bloqueia ou alerta corretamente, incluindo sobreposição parcial.

---

### TF2 — Teste de acesso não autorizado

**Modo de falha:** F2

Usuário sem permissão tenta editar/excluir agendamento. Sistema deve retornar erro (ex: HTTP 403) e não persistir alterações.

---

### TF3 — Teste de persistência

**Modo de falha:** F3

Criar registros, reiniciar sistema e validar se os dados permanecem íntegros.

---

### TF4 — Teste de notificação

**Modo de falha:** F4

Criar consulta e verificar se todos os membros recebem notificação.

---

### TF5 — Teste de resposta única

**Modo de falha:** F5

Garantir que convite não possa ser aceito e recusado ao mesmo tempo.