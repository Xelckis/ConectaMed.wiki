# 📌 Controle de Risco (Gustavo Pinto Braz de Lima)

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



# 📌 Controle de Risco (Guilherme Martins Cezário Guimarães)

### TF6 — Teste de permissão administrativa  
Modo de falha: F6

Validar que usuários com perfil ADM consigam editar ou excluir qualquer agendamento, independentemente das restrições definidas pelo autor do evento.

---

### TF7 — Teste de validação de campos obrigatórios  
Modo de falha: F7

Submeter formulários com campos vazios, datas inválidas e horários inconsistentes, verificando se o sistema bloqueia o cadastro e exibe mensagens de erro apropriadas.

---

### TF8 — Teste de expiração de sessão  
Modo de falha: F8

Simular expiração do token JWT durante o preenchimento de um formulário e verificar se o sistema solicita nova autenticação sem corromper dados persistidos.

---

### TF9 — Teste de persistência de permissões  
Modo de falha: F9

Criar agendamento com permissões específicas de edição/exclusão e verificar se apenas usuários autorizados conseguem modificar o evento após persistência no banco de dados.

---

### TF10 — Teste de ordenação cronológica  
Modo de falha: F10

Cadastrar múltiplos agendamentos futuros em datas diferentes e validar se o sistema exibe os eventos em ordem cronológica correta.

---

**Controle de Risco (João Aparecido Ferreira neto)**

## TF1 — Teste de validação de e-mail duplicado

**Modo de falha:** F1

Realizar o cadastro de um usuário utilizando um endereço de e-mail já existente no sistema. O sistema deve impedir a criação da conta e informar que o e-mail já está em uso.

---

## TF2 — Teste de exibição da agenda

**Modo de falha:** F2

Cadastrar diversas consultas futuras e verificar se todas são apresentadas corretamente na agenda do usuário após o carregamento da página.

---

## TF3 — Teste de gravação de alterações

**Modo de falha:** F3

Modificar a data, horário ou descrição de uma consulta existente e confirmar que as alterações permanecem salvas após atualizar a aplicação.

---

## TF4 — Teste de direcionamento de convites

**Modo de falha:** F4

Enviar convites para membros específicos da rede de apoio e validar que apenas os usuários selecionados recebam o compartilhamento.

---

## TF5 — Teste de integridade do histórico

**Modo de falha:** F5

Executar operações de cadastro, edição e exclusão de consultas e verificar se o histórico permanece sem registros repetidos ou inconsistentes.

---

#  Controle de Risco (João Aparecido Ferreira Neto)

TF1 — Teste de limite de participantes
Modo de falha: F1

Cadastrar uma consulta e adicionar participantes até o limite permitido pelo sistema. Em seguida, tentar adicionar um participante adicional. O sistema deve bloquear a inclusão e exibir mensagem informando que o limite foi atingido.

TF2 — Teste de cancelamento de consulta
Modo de falha: F2

Cancelar uma consulta já cadastrada e verificar se ela deixa de ser exibida na agenda de todos os participantes vinculados ao evento.

TF3 — Teste de atualização simultânea de dados
Modo de falha: F3

Realizar alterações na mesma consulta em dois dispositivos diferentes e verificar se o sistema trata corretamente os conflitos de atualização sem perda de informações.

TF4 — Teste de remoção de participante
Modo de falha: F4

Remover um participante de uma consulta compartilhada e validar que ele perde imediatamente o acesso às informações e atualizações do evento.

TF5 — Teste de recuperação após falha de conexão
Modo de falha: F5

Simular a perda de conexão com a internet durante o cadastro de uma consulta e verificar se o sistema informa o erro adequadamente e permite que o usuário tente novamente sem gerar registros duplicados.
