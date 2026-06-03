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

***
# 📌 Análise e Controle de Risco de Produto (Arthur Welter de Souza Moraes)

Esta página documenta a análise FMEA (Failure Mode and Effects Analysis) do aplicativo de gestão de agendamentos médicos, identificando os principais modos de falha do produto, seus efeitos, causas, índices de risco e ações de controle.

---

## 📊 Tabela FMEA

| ID  | Função do Produto | Modo de Falha | Efeito da Falha | Causa Raiz | S | O | D | RPN | Ação Recomendada |
|-----|-------------------|---------------|-----------------|------------|---|---|---|-----|------------------|
| F11 | Autenticação e Segurança de Dados (Requisitos) | Backend aceita caracteres especiais inesperados em campos de texto | Vazamento de dados confidenciais de pacientes ou corrupção total das tabelas do banco | Ausência de sanitização de inputs e falta de queries parametrizadas na API em Go (Vulnerabilidade a SQL Injection) | 9 | 2 | 5 | 90 | Implementar testes de segurança e invasão de API focados em injeção de scripts (TF11) |
| F12 | Gerenciamento de Pacientes e Redes (Objetivo 1) | Exclusão de um paciente deixa registros de agendamentos órfãos e inconsistentes | Falha de integridade referencial; quebra de relatórios e erros inesperados ao listar agendas | Falha na configuração de restrições de chaves estrangeiras (FOREIGN KEY) ou ausência de soft delete no banco | 7 | 3 | 4 | 84 | Executar testes de integração simulando a remoção de entidades vinculadas e checando integridade do BD (TF12) |
| F13 | Atualização Simultânea de Agendamentos (HdU01) | Dois cuidadores editam a mesma consulta ao mesmo tempo e o sistema sobrepõe os dados | Perda de dados de uma das alterações sem que o usuário saiba que sua modificação foi sobrescrita | Falha de concorrência no backend; ausência de travas otimistas ou pessimistas (locks) no banco de dados | 6 | 4 | 6 | 144 | Implementar testes de estresse concorrentes simulando requisições paralelas idênticas no mesmo milissegundo (TF13) |
| F14 | Validação de Entrada no Backend (RF01) | API aceita payloads nulos ou tipos de dados incompatíveis no corpo da requisição | Quebra de execução do servidor (panic ou crash do backend), derrubando a API para os demais usuários | Ausência de um middleware de validação robusto de esquemas JSON no servidor em Go | 8 | 3 | 5 | 120 | Desenvolver testes de mutação de payload e fuzzing de API enviando payloads corrompidos para os endpoints (TF14) |
| F15 | Consistência da Interface do Usuário (Plano de Qualidade) | Frontend não intercepta ou falha ao tratar erros 5xx retornados pela API | Tela do aplicativo congela, exibe uma página em branco (crash) ou entra em loop infinito de carregamento | Ausência de um componente de tratamento global de exceções (Error Boundary) na interface em React | 6 | 4 | 5 | 120 | Aplicar testes de componente simulando respostas de erro de servidor via Mock Service Worker no frontend (TF15) |

> **S** = Severidade | **O** = Ocorrência | **D** = Detecção | **RPN** = S × O × D

---

### 📊 Matriz Gráfica FMEA (Severidade vs Ocorrência)

| Severidade (S) \ Ocorrência (O) | 1 (Remota) | 2 (Baixa) | 3 (Moderada) | 4 (Alta) | 5 (Muito Alta) |
|:---|:---:|:---:|:---:|:---:|:---:|
| **9-10 (Catastrófica)** | | **F11** | | | |
| **7-8 (Alta)** | | | **F12**, **F14** | | |
| **5-6 (Média)** | | | | **F13**, **F15** | |
| **3-4 (Baixa)** | | | | | |
| **1-2 (Insignificante)** | | | | | |

> **Legenda de Riscos:** > * Crítico/Alto Risco (Quadrantes Superiores Direitos)
> * Médio Risco (Quadrantes Centrais)
> * Baixo Risco (Quadrantes Inferiores Esquerdos)

---

## 🎯 Prioridade de tratamento

F13 > F14 = F15 > F11 > F12 (ordenado por RPN)

---

## 📚 Referências Metodológicas
* CARPINETTI, Luiz Cesar Ribeiro. **Gestão da qualidade**. São Paulo: Atlas, 2016.
* LOZADA, Gisele; AFFONSO, Ligia M. F; PEZZATTO, Alan T. **Sistema de controle da qualidade**. Porto Alegre: SAGAH, 2018.
---

# **Análise e Controle de Risco de Produto (João Aparecido Ferreira Neto )**

Esta página documenta a análise FMEA (Failure Mode and Effects Analysis) do aplicativo de gestão de agendamentos médicos, identificando os principais modos de falha do produto, seus efeitos, causas, índices de risco e ações de controle.
## 📊 Tabela FMEA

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