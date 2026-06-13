# 1. Implementação — Teste de Cadastro de Agendamento

## Suite de Teste — cadastro_agendamento.robot

```robotframework
*** Settings ***
Library    SeleniumLibrary

Suite Setup       Dado que o usuário acessa a tela de agendamentos
Suite Teardown    E fecha o navegador

*** Variables ***
${URL}                 http://localhost:5173/appointments
${BROWSER}             chrome

${INPUT_TITULO}        id=title
${INPUT_ESPECIALIDADE} id=specialty
${INPUT_LOCAL}         id=location
${INPUT_INICIO}        id=start_time
${INPUT_FIM}           id=end_time
${BOTAO_SALVAR}        id=btnSalvar
${MENSAGEM}            id=mensagem

*** Test Cases ***
CT01 - Deve cadastrar agendamento com sucesso
    Dado que o usuário preenche os dados do agendamento
    E informa o horário inicial    2026-10-15 16:00
    E informa o horário final      2026-10-15 17:00
    Quando solicitar o cadastro
    Então o sistema deve apresentar a mensagem    Agendamento criado com sucesso

CT02 - Deve validar horário inválido
    Dado que o usuário preenche os dados do agendamento
    E informa o horário inicial    2026-10-15 15:00
    E informa o horário final      2026-10-15 14:00
    Quando solicitar o cadastro
    Então o sistema deve apresentar a mensagem    o horário de término deve ser posterior ao horário de início

*** Keywords ***
Dado que o usuário acessa a tela de agendamentos
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window

Dado que o usuário preenche os dados do agendamento
    Input Text    ${INPUT_TITULO}         Consulta Cardiologista
    Input Text    ${INPUT_ESPECIALIDADE}  Cardiologia
    Input Text    ${INPUT_LOCAL}          Hospital Regional

E informa o horário inicial
    [Arguments]    ${inicio}
    Input Text    ${INPUT_INICIO}    ${inicio}

E informa o horário final
    [Arguments]    ${fim}
    Input Text    ${INPUT_FIM}    ${fim}

Quando solicitar o cadastro
    Click Button    ${BOTAO_SALVAR}

Então o sistema deve apresentar a mensagem
    [Arguments]    ${mensagem}
    Element Should Contain    ${MENSAGEM}    ${mensagem}

E fecha o navegador
    Close Browser
```

# 2. Implementação — Teste de Atualização de Agendamento

## Suite de Teste — atualizacao_agendamento.robot

```robotframework
*** Settings ***
Library    SeleniumLibrary

Suite Setup       Dado que o usuário acessa a tela de edição de agendamento
Suite Teardown    E fecha o navegador

*** Variables ***
${URL}                 http://localhost:5173/appointments/edit/1
${BROWSER}             chrome

${INPUT_TITULO}        id=title
${INPUT_ESPECIALIDADE} id=specialty
${INPUT_LOCAL}         id=location
${INPUT_INICIO}        id=start_time
${INPUT_FIM}           id=end_time
${BOTAO_ATUALIZAR}     id=btnAtualizar
${MENSAGEM}            id=mensagem

*** Test Cases ***
CT01 - Deve atualizar agendamento com sucesso
    Dado que o usuário altera os dados do agendamento
    Quando solicitar a atualização
    Então o sistema deve apresentar a mensagem    Agendamento atualizado com sucesso

CT02 - Deve validar conflito de horário
    Dado que o usuário informa um horário conflitante
    Quando solicitar a atualização
    Então o sistema deve apresentar a mensagem    já existe um compromisso agendado para este horário no perfil do paciente

*** Keywords ***
Dado que o usuário acessa a tela de edição de agendamento
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window

Dado que o usuário altera os dados do agendamento
    Clear Element Text    ${INPUT_LOCAL}
    Input Text    ${INPUT_LOCAL}    Hospital Regional Asa Sul

Dado que o usuário informa um horário conflitante
    Clear Element Text    ${INPUT_INICIO}
    Clear Element Text    ${INPUT_FIM}
    Input Text    ${INPUT_INICIO}    2026-10-15 14:30
    Input Text    ${INPUT_FIM}       2026-10-15 15:30

Quando solicitar a atualização
    Click Button    ${BOTAO_ATUALIZAR}

Então o sistema deve apresentar a mensagem
    [Arguments]    ${mensagem}
    Element Should Contain    ${MENSAGEM}    ${mensagem}

E fecha o navegador
    Close Browser
```
