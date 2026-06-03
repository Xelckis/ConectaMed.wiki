## 📊 Tabela FMEA (João Aparecido Ferreira Neto)

| ID | Função do Produto | Modo de Falha | Efeito da Falha | Causa Raiz | S | O | D | RPN | Ação Recomendada |
|----|------------------|---------------|-----------------|------------|---|---|---|-----|------------------|
| F1 | Cadastro de usuários (HdU01) | Sistema permite cadastro com e-mail já existente | Duplicidade de contas e confusão na identificação do usuário | Ausência de validação de unicidade do e-mail | 6 | 5 | 4 | 120 | Implementar teste de cadastro utilizando e-mail já registrado (TF1) |
| F2 | Consulta de agendamentos (HdU03) | Agenda não exibe consultas futuras cadastradas | Usuário acredita que não possui compromissos agendados | Erro na consulta ao banco de dados ou filtragem incorreta | 8 | 4 | 5 | 160 | Executar teste de recuperação e exibição de consultas futuras (TF2) |
| F3 | Atualização de consultas (HdU04) | Alteração de data ou horário não é salva corretamente | Informações inconsistentes e risco de comparecimento em horário errado | Falha na persistência da atualização dos dados | 7 | 4 | 6 | 168 | Realizar teste de edição e confirmação da atualização dos dados (TF3) |
| F4 | Compartilhamento com rede de apoio (HdU02) | Convite enviado para membro incorreto | Pessoa não autorizada recebe informações médicas | Erro na associação do usuário destinatário | 9 | 3 | 5 | 135 | Testar envio de convites verificando o destinatário correto (TF4) |
| F5 | Histórico de consultas (Objetivo 2) | Histórico apresenta registros duplicados | Dificuldade de acompanhamento médico e interpretação incorreta dos dados | Falha na consulta ou sincronização de registros | 5 | 5 | 4 | 100 | Executar teste de integridade do histórico após múltiplas operações (TF5) |

## 📈 Matriz FMEA — Severidade × Ocorrência

| Zona | Critério | Modos de Falha |
|------|----------|----------------|
| 🔴 Alto risco | S ≥ 7 ou O ≥ 7 | F2, F3, F4 |
| 🟡 Médio risco | S entre 4–6 e O entre 4–6 | F1, F5 |
| 🟢 Baixo risco | S ≤ 3 e O ≤ 3 | Nenhum |

## 🎯 Prioridade de Tratamento

1. F3 (RPN = 168)
2. F2 (RPN = 160)
3. F4 (RPN = 135)
4. F1 (RPN = 120)
5. F5 (RPN = 100)