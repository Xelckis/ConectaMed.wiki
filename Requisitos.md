# Alta Prioridade

* **Identificador:** RF01
* **Classificação:** Funcional
* **Descrição:** O sistema deve fornecer uma interface de entrada de dados para a inserção de novos agendamentos médicos, persistindo no banco de dados informações como data, horário, especialidade médica e local, vinculando obrigatoriamente esse registro ao perfil do paciente correspondente.
* Referências: Baseado na RdN01 e HdU01.
* **Critérios de Aceitação:**
```gherkin
Funcionalidade: Cadastro de Agendamento Médico
Cenário: Cadastro de consulta com sucesso
  Dado que o usuário está autenticado e pertence à rede de apoio do paciente "João"
  E o sistema exibe a tela de "Novo Agendamento"
  Quando o usuário submete o formulário com dados válidos de Data, Hora e Especialidade
  Então o sistema deve armazenar o registro no banco de dados
  E o sistema deve exibir a mensagem "Consulta agendada com sucesso"
  E o novo agendamento deve ser imediatamente renderizado na visualização da agenda da rede de apoio

```


* **Identificador:** RF02
* **Classificação:** Funcional
* **Descrição:** O sistema deve executar uma validação lógica de disponibilidade de horário no backend antes de confirmar a gravação de um novo agendamento, bloqueando a transação caso identifique sobreposição temporal com outro evento já existente para o mesmo paciente.
* Referências: Baseado na RdN02 e HdU01.
* **Critérios de Aceitação:**
```gherkin
Funcionalidade: Validação de conflito de agenda
Cenário: Tentativa de inserção de consulta em horário já preenchido
  Dado que o banco de dados já possui um agendamento para o paciente "João" no dia "14/05" das "14:00 às 15:00"
  Quando o sistema recebe uma requisição para salvar uma nova consulta no dia "14/05" às "14:30"
  Então o sistema deve interromper a gravação do registro
  E o sistema deve retornar um erro na interface com a mensagem "Já existe um compromisso agendado para este horário no perfil do paciente."

```

* **Identificador:** RF03
* **Classificação:** Funcional
* **Descrição:** O sistema deve permitir que o usuário, no momento da criação de um agendamento, selecione a partir de uma lista de membros da rede de apoio quais usuários terão privilégios de escrita (edição/exclusão) sobre aquele registro. O sistema deve persistir essa relação de permissões no banco de dados, vinculando os IDs dos usuários autorizados ao ID do agendamento.
* Referências: Baseado na RdN04 e HdU04.
* **Critérios de Aceitação:**
```gherkin
Funcionalidade: Configuração de permissões do agendamento
Cenário: Atribuição de permissão de edição para usuário específico
  Dado que o usuário está na tela de "Novo Agendamento"
  E preencheu os dados básicos da consulta médica
  Quando o usuário seleciona o membro "Maria" na seção "Quem pode editar/excluir?"
  E submete o formulário
  Então o sistema deve salvar o agendamento
  E o sistema deve conceder apenas à "Maria" e ao autor do registro o privilégio de alterar ou excluir este evento

```


* **Identificador:** RF04
* **Classificação:** Funcional
* **Descrição:** O backend do sistema deve validar todas as requisições de atualização ou exclusão de agendamentos, bloqueando a ação caso o usuário solicitante não seja o autor, não esteja na lista de permissões específicas do evento e não possua a *role* (perfil) de "Administrador da Rede" (ADM).
* Referências: Baseado na RdN04, RdN05 e HdU05.
* **Critérios de Aceitação:**
```gherkin
Funcionalidade: Validação de privilégios de Administrador e Autorização
Cenário: Administrador altera um evento restrito criado por outro usuário
  Dado que um agendamento foi criado por "Carlos" com permissão de edição restrita a ele mesmo
  E a usuária "Ana" possui o perfil de "Administrador da Rede" (ADM)
  Quando "Ana" tenta editar os dados deste agendamento
  Então o sistema deve permitir a alteração com sucesso
  E o sistema deve registrar a modificação no banco de dados

Cenário: Usuário sem permissão tenta excluir um evento
  Dado que um agendamento foi criado por "Carlos" com permissões restritas
  E o usuário "João" é um membro comum e não está na lista de permissões deste evento específico
  Quando "João" tenta excluir o agendamento
  Então o sistema deve bloquear a requisição
  E exibir a mensagem de erro "Você não tem permissão para modificar ou excluir este evento."

```

# Média Prioridade

* **Identificador:** RF05
* **Classificação:** Funcional
* **Descrição:** O sistema deve consultar o banco de dados e renderizar os agendamentos futuros do paciente em formato de lista ou calendário, filtrando os resultados com base no identificador do paciente acessado.
* Referências: Baseado na HdU02.
* **Critérios de Aceitação:**
```gherkin
Funcionalidade: Listagem de consultas futuras
Cenário: Visualização de consultas agendadas
  Dado que o usuário navega para a aba "Próximos Compromissos"
  Quando o sistema processa a requisição de busca
  Então o sistema deve listar todas as consultas cuja data seja igual ou posterior à data atual
  E ordená-las cronologicamente

```