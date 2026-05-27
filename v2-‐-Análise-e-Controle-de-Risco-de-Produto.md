# 📌 Análise e Controle de Risco de Produto (Gustavo Pinto Braz de Lima)

Esta página documenta a análise FMEA (Failure Mode and Effects Analysis) do aplicativo de gestão de agendamentos médicos, identificando os principais modos de falha do produto, seus efeitos, causas, índices de risco e ações de controle.

---

## 📊 Tabela FMEA

| ID  | Função do Produto | Modo de Falha | Efeito da Falha | Causa Raiz | S | O | D | RPN | Ação Recomendada |
|-----|-------------------|---------------|-----------------|------------|---|---|---|-----|------------------|
| F1  | Evitar conflitos de horários (HdU01) | Dois agendamentos cadastrados no mesmo horário sem alerta | Paciente comparece a duas consultas no mesmo dia/hora; confusão na rede de apoio | Ausência de validação de conflito de horário na criação do evento | 7 | 5 | 5 | 175 | Implementar validação de sobreposição de horários antes de salvar o agendamento (TF1) |
| F2  | Controle de permissões de edição (HdU04 / HdU05) | Membro sem permissão consegue editar ou excluir agendamento de outro usuário | Dados de consulta alterados ou removidos indevidamente; perda de confiabilidade do sistema | Falha na verificação de autorização no backend antes de executar operações de escrita | 8 | 4 | 6 | 192 | Implementar teste de acesso não autorizado para operações de edição e exclusão (TF2) |
| F3  | Centralizar e persistir registros de consultas (Objetivo 1) | Perda de agendamentos cadastrados após falha ou reinicialização | Histórico médico incompleto; comprometimento do acompanhamento de saúde | Falta de persistência garantida (transação não atômica ou ausência de confirmação de escrita) | 9 | 3 | 7 | 189 | Executar teste de persistência de dados após reinicialização da aplicação (TF3) |
| F4  | Notificar membros da rede sobre consultas (HdU02) | Notificação de nova consulta não é entregue a um ou mais membros da rede de apoio | Membro não sabe da consulta; ausência de acompanhante ou transporte | Falha silenciosa no serviço de envio de notificação (sem retry ou alerta de falha) | 5 | 5 | 4 | 100 | Verificar recebimento de notificação por todos os membros cadastrados após criação de evento (TF4) |
| F5  | Aceitar/recusar solicitações de comparecimento (Objetivo 5) | Sistema permite registrar resposta duplicada (aceitar e recusar) para o mesmo convite | Estado inconsistente do convite; sistema exibe informação contraditória para o cuidador | Ausência de controle de estado da resposta no modelo de dados (sem enum ou bloqueio de transição) | 6 | 3 | 5 | 90 | Testar que uma resposta já registrada não pode ser substituída por estado conflitante (TF5) |

> **S** = Severidade | **O** = Ocorrência | **D** = Detecção | **RPN** = S × O × D

---

## 📈 Matriz FMEA — Severidade × Ocorrência

| Zona | Critério | Modos de Falha |
|------|----------|---------------|
| 🔴 Alto risco | S ≥ 7 ou O ≥ 7 | F1, F2, F3 |
| 🟡 Médio risco | S entre 4–6 e O entre 4–6 | F4, F5 |
| 🟢 Baixo risco | S ≤ 3 e O ≤ 3 | — |

---

## 🎯 Prioridade de tratamento

F2 > F3 > F1 > F4 > F5 (ordenado por RPN)


# 📌 Análise e Controle de Risco de Produto (Guilherme Martins Cezário Guimarães)

## Tabela FMEA

| ID | Função do Sistema | Modo de Falha | Efeito da Falha | Causa Potencial | S | O | D | RPN | Ação Recomendada |
|---|---|---|---|---|---|---|---|---|---|
| FMEA-06 | Controle ADM | ADM sem acesso total | Impossibilidade de gerenciamento global da agenda | Regra de privilégio incorreta | 7 | 3 | 5 | 105 | Testes de role administrativa |
| FMEA-07 | Interface do usuário | Formulário aceitar campos inválidos | Dados inconsistentes na agenda médica | Falta de validação frontend | 6 | 6 | 3 | 108 | Validação client-side e server-side |
| FMEA-08 | Sistema de autenticação | Sessão expirada sem aviso | Perda de dados digitados pelo usuário | Tratamento incorreto de token JWT | 5 | 5 | 5 | 125 | Testes de expiração JWT |
| FMEA-09 | Compartilhamento de agenda | Permissões não serem persistidas | Usuários errados acessam eventos médicos | Erro relacional no banco de dados | 9 | 3 | 5 | 135 | Testes de integridade relacional |
| FMEA-10 | Consulta de eventos futuros | Ordenação incorreta da agenda | Confusão na rotina médica do paciente | Erro de ordenação temporal | 5 | 4 | 4 | 80 | Testes unitários de ordenação |