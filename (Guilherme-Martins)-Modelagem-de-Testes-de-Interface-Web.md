Este documento apresenta a modelagem dos testes de interface web do sistema ConectaMed utilizando a técnica de Tabela de Decisão, com foco na validação de fluxos principais do sistema.

---

# 🧪 Interface 1: Autenticação de Usuário (Login)

## Tabela de Decisão

| Condição / Regra | CT01 |
|------------------|------|
| R1 — Email preenchido | S |
| R2 — Senha preenchida | S |
| R3 — Credenciais válidas | S |
| Resultado esperado | Acesso liberado ao sistema |

---

## Casos de Teste Derivados da Tabela de Decisão

### CT01 — Validação de Sucesso

| Campo | Valor |
|------|------|
| Email | teste@teste.com |
| Senha | 123456 |

**Resultado esperado:**  
Usuário autenticado com sucesso e redirecionado para o Dashboard.

---

### CT02 — Validação de Campos Obrigatórios

| Campo | Valor |
|------|------|
| Email | (vazio) |
| Senha | (vazio) |

**Resultado esperado:**  
Mensagem de erro solicitando o preenchimento dos campos obrigatórios.

---

### CT03 — Validação de Email Inválido

| Campo | Valor |
|------|------|
| Email | testeemail.com |
| Senha | 123456 |

**Resultado esperado:**  
Mensagem de erro informando que o email é inválido.

---

### CT04 — Validação de Senha Inválida

| Campo | Valor |
|------|------|
| Email | teste@teste.com |
| Senha | 123 |

**Resultado esperado:**  
Mensagem de erro informando senha inválida.

---

# 🧪 Interface 2: Dashboard (Listagem de Pacientes)

## Tabela de Decisão

| Condição / Regra | CT01 |
|------------------|------|
| R1 — Usuário autenticado | S |
| R2 — Pacientes cadastrados no sistema | S |
| R3 — Dados disponíveis para exibição | S |
| Resultado esperado | Lista de pacientes exibida |

---

## Casos de Teste Derivados da Tabela de Decisão

### CT01 — Visualização de Pacientes

| Campo | Valor |
|------|------|
| Estado do sistema | Usuário autenticado |

**Resultado esperado:**  
Exibição da lista de pacientes cadastrados no sistema.

---

### CT02 — Sistema sem pacientes cadastrados

| Campo | Valor |
|------|------|
| Estado do sistema | Usuário autenticado |
| Lista de pacientes | Vazia |

**Resultado esperado:**  
Mensagem informando que não há pacientes cadastrados.

---

### CT03 — Usuário não autenticado

| Campo | Valor |
|------|------|
| Estado do sistema | Não autenticado |

**Resultado esperado:**  
Redirecionamento para a tela de login.

---

# 📌 Conclusão

A modelagem apresentada valida dois fluxos principais do sistema ConectaMed:

- Autenticação de usuários (Login)
- Visualização de dados no Dashboard

A técnica de Tabela de Decisão foi aplicada para garantir cobertura de cenários positivos e negativos, assegurando maior confiabilidade nos testes de interface.