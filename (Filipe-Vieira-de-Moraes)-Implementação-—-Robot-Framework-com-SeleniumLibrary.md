# 1. Implementação — Autenticação de Usuário (Login)

## Suite de Teste — login.robot

```Robot Framework
*** Settings ***
Library    SeleniumLibrary

Suite Setup       Dado que o usuário acessa a tela de login
Suite Teardown    E fecha o navegador

*** Variables ***
${URL}                 http://localhost:5173/login
${BROWSER}             chrome

${INPUT_EMAIL}         id=email
${INPUT_SENHA}         id=password
${BOTAO_LOGIN}         id=btnLogin
${MENSAGEM}            id=mensagemErro

*** Test Cases ***
CT01 - Deve realizar login com sucesso
    Dado que o usuário informa o email    maria@email.com
    E informa a senha    SenhaSegura123
    Quando solicitar o login
    Então o sistema deve apresentar a mensagem    Login efetuado com sucesso

CT02 - Deve validar email obrigatório
    Dado que o usuário informa o email    
    E informa a senha    SenhaSegura123
    Quando solicitar o login
    Então o sistema deve apresentar a mensagem    E-mail obrigatório.

CT03 - Deve validar senha obrigatória
    Dado que o usuário informa o email    maria@email.com
    E informa a senha    
    Quando solicitar o login
    Então o sistema deve apresentar a mensagem    Senha obrigatória.

CT04 - Deve validar credenciais incorretas
    Dado que o usuário informa o email    maria@email.com
    E informa a senha    SenhaErrada
    Quando solicitar o login
    Então o sistema deve apresentar a mensagem    E-mail ou senha incorretos.

*** Keywords ***
Dado que o usuário acessa a tela de login
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window

Dado que o usuário informa o email
    [Arguments]    ${email}=${EMPTY}
    Input Text    ${INPUT_EMAIL}    ${email}

E informa a senha
    [Arguments]    ${senha}=${EMPTY}
    Input Password    ${INPUT_SENHA}    ${senha}

Quando solicitar o login
    Click Button    ${BOTAO_LOGIN}

Então o sistema deve apresentar a mensagem
    [Arguments]    ${mensagem}
    Element Text Should Be    ${MENSAGEM}    ${mensagem}

E fecha o navegador
    Close Browser
```

# 2. Implementação — Edição de Agendamento

## Suite de Teste — edicao_agendamento.robot

```Robot Framework
*** Settings ***
Library    SeleniumLibrary

Suite Setup       Dado que o usuário acessa o modal de edição de agendamento
Suite Teardown    E fecha o navegador

*** Variables ***
${URL}                 http://localhost:5173/agenda
${BROWSER}             chrome

${INPUT_TITULO}        id=titleEdit
${INPUT_INICIO}        id=startTimeEdit
${INPUT_TERMINO}       id=endTimeEdit
${BOTAO_SALVAR}        id=btnSalvarEdicao
${MENSAGEM}            id=mensagemErroEdicao

*** Test Cases ***
CT01 - Deve editar agendamento com sucesso
    Dado que o usuário altera o início para    20/11/2026 14:00
    E altera o término para    20/11/2026 15:00
    Quando solicitar a gravação da edição
    Então o sistema deve apresentar a mensagem    Agendamento atualizado com sucesso.

CT02 - Deve validar acesso negado
    Dado que o usuário altera o início para    20/11/2026 14:00
    E altera o término para    20/11/2026 15:00
    Quando solicitar a gravação da edição
    Então o sistema deve apresentar a mensagem    Você não tem permissão para modificar este evento.

CT03 - Deve validar horário de término anterior ao início
    Dado que o usuário altera o início para    20/11/2026 10:00
    E altera o término para    20/11/2026 09:00
    Quando solicitar a gravação da edição
    Então o sistema deve apresentar a mensagem    O horário de término deve ser posterior ao horário de início.

CT04 - Deve validar conflito de horário na edição
    Dado que o usuário altera o início para    20/11/2026 16:00
    E altera o término para    20/11/2026 17:00
    Quando solicitar a gravação da edição
    Então o sistema deve apresentar a mensagem    Já existe um compromisso agendado para este horário.

*** Keywords ***
Dado que o usuário acessa o modal de edição de agendamento
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window
    # Assumindo que num teste real haveria um passo aqui para clicar no botão "Editar" de um evento

Dado que o usuário altera o início para
    [Arguments]    ${inicio}=${EMPTY}
    Input Text    ${INPUT_INICIO}    ${inicio}

E altera o término para
    [Arguments]    ${termino}=${EMPTY}
    Input Text    ${INPUT_TERMINO}    ${termino}

Quando solicitar a gravação da edição
    Click Button    ${BOTAO_SALVAR}

Então o sistema deve apresentar a mensagem
    [Arguments]    ${mensagem}
    Element Text Should Be    ${MENSAGEM}    ${mensagem}

E fecha o navegador
    Close Browser
```
