# 📌 Monitoramento: Rastreabilidade (Gustavo Pinto Braz de Lima)

Matriz de rastreabilidade entre testes, requisitos e falhas.

---

## 📊 Requisitos

| ID | Descrição |
|----|----------|
| R1 | Cadastrar consulta |
| R2 | Visualizar consultas |
| R3 | Alterar consulta |
| R4 | Permissões |
| R5 | ADM |

---

## ⚠️ Falhas

| ID | Descrição |
|----|----------|
| F1 | Conflito de horário |
| F2 | Permissão indevida |
| F3 | Perda de dados |
| F4 | Falha notificação |
| F5 | Resposta duplicada |

---

## 🔗 Matriz

| Teste | R1 | R2 | R3 | R4 | R5 | F1 | F2 | F3 | F4 | F5 |
|------|----|----|----|----|----|----|----|----|----|----|
| T1 | A | - | - | - | - | - | - | - | - | - |
| T2 | - | A | - | - | - | - | - | - | - | - |
| T3 | - | - | C | - | - | - | - | - | - | - |
| T4 | - | - | - | C | - | - | - | - | - | - |
| T5 | - | - | - | - | P | - | - | - | - | - |
| TF1 | - | - | - | - | - | P | - | - | - | - |
| TF2 | - | - | - | R4 | - | - | P | - | - | - |
| TF3 | - | - | - | - | - | - | - | P | - | - |
| TF4 | - | R2 | - | - | - | - | - | - | P | - |
| TF5 | - | - | - | - | - | - | - | - | - | P |


# 📌 Monitoramento: Rastreabilidade (Guilherme Martins Cezário Guimarães)

📊 Requisitos

| ID | Descrição |
|---|---|
| R1 | Cadastrar consulta |
| R2 | Visualizar consultas |
| R3 | Alterar consulta |
| R4 | Permissões |
| R5 | ADM |
| R6 | Validação de formulários |
| R7 | Expiração de sessão |
| R8 | Persistência de permissões |
| R9 | Listagem cronológica |
| R10 | Segurança de autenticação |

---

⚠️ Falhas

| ID | Descrição |
|---|---|
| F1 | Conflito de horário |
| F2 | Permissão indevida |
| F3 | Perda de dados |
| F4 | Falha notificação |
| F5 | Resposta duplicada |
| F6 | ADM sem acesso total |
| F7 | Campos inválidos aceitos |
| F8 | Sessão expira sem aviso |
| F9 | Permissões não persistem |
| F10 | Ordenação incorreta |

---

🔗 Matriz

| Teste | R1 | R2 | R3 | R4 | R5 | R6 | R7 | R8 | R9 | R10 | F1 | F2 | F3 | F4 | F5 | F6 | F7 | F8 | F9 | F10 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| T1 | A | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| T2 | - | A | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| T3 | - | - | C | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| T4 | - | - | - | C | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| T5 | - | - | - | - | P | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| T6 | A | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| T7 | - | - | - | - | - | A | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| T8 | - | - | - | - | - | - | A | - | - | - | - | - | - | - | - | - | - | - | - | - |
| T9 | - | - | - | - | - | - | - | A | - | - | - | - | - | - | - | - | - | - | - | - |
| T10 | - | - | - | - | - | - | - | - | A | - | - | - | - | - | - | - | - | - | - | - |
| TF1 | - | - | - | - | - | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - |
| TF2 | - | - | - | - | - | - | - | - | - | - | - | P | - | - | - | - | - | - | - | - |
| TF3 | - | - | - | - | - | - | - | - | - | - | - | - | P | - | - | - | - | - | - | - |
| TF4 | - | - | - | - | - | - | - | - | - | - | - | - | - | P | - | - | - | - | - | - |
| TF5 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | P | - | - | - | - | - |
| TF6 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | P | - | - | - | - |
| TF7 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | P | - | - | - |
| TF8 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | P | - | - |
| TF9 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | P | - |
| TF10 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | P |