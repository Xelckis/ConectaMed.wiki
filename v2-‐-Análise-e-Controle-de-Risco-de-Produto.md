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

Esta seção documenta os modos de falha identificados para o aplicativo de gestão de agendamentos médicos, considerando riscos relacionados à autenticação, integridade da agenda, persistência de permissões e consistência das informações exibidas aos usuários.

## 📊 Tabela FMEA

| ID | Função do Produto | Modo de Falha | Efeito da Falha | Causa Raiz | S | O | D | RPN | Ação Recomendada |
|---|---|---|---|---|---|---|---|---|---|
| F6 | Controle de privilégios administrativos (HdU05) | Usuário ADM não consegue editar agendamentos restritos | Impossibilidade de gerenciamento global da agenda médica | Falha na verificação da role ADM no backend | 7 | 3 | 5 | 105 | Implementar testes de permissão administrativa para operações de edição e exclusão (TF6) |
| F7 | Validação de formulários de consulta (RF01) | Sistema aceita campos inválidos ou vazios no cadastro de consulta | Dados inconsistentes armazenados na agenda médica | Ausência de validação frontend/backend | 6 | 6 | 3 | 108 | Implementar validações obrigatórias e testes de entrada inválida (TF7) |
| F8 | Sistema de autenticação e sessão | Sessão expira sem aviso durante preenchimento de formulário | Perda de informações digitadas pelo usuário | Tratamento inadequado do token JWT e ausência de renovação de sessão | 5 | 5 | 5 | 125 | Realizar testes de expiração de sessão e tratamento de autenticação (TF8) |
| F9 | Persistência de permissões por agendamento (RF03) | Permissões de edição/exclusão não são corretamente salvas | Usuários não autorizados acessam ou modificam consultas | Erro na persistência relacional entre usuários e agendamentos | 9 | 3 | 5 | 135 | Executar testes de integridade relacional e persistência de permissões (TF9) |
| F10 | Listagem cronológica de consultas futuras (RF05) | Agenda exibe consultas fora da ordem correta | Confusão na organização da rotina médica | Erro na ordenação temporal das consultas | 5 | 4 | 4 | 80 | Implementar testes unitários de ordenação cronológica da agenda (TF10) |

S = Severidade | O = Ocorrência | D = Detecção | RPN = S × O × D

## 📈 Matriz FMEA — Severidade × Ocorrência

| Zona | Critério | Modos de Falha |
|---|---|---|
| 🔴 Alto risco | S ≥ 7 ou O ≥ 7 | F6, F9 |
| 🟡 Médio risco | S entre 4–6 e O entre 4–6 | F7, F8, F10 |
| 🟢 Baixo risco | S ≤ 3 e O ≤ 3 | — |

## 🎯 Prioridade de tratamento

F9 > F8 > F7 > F6 > F10 (ordenado por RPN)