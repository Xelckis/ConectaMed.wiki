# 📌 Monitoramento: Rastreabilidade (v2)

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