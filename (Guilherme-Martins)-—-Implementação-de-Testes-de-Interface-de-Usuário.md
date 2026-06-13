# 1. Implementação — Teste de Login

## Suite de Teste — login.robot

```Robot Framework
*** Settings ***
Library    SeleniumLibrary

Suite Setup       Dado que o usuário acessa a tela de login
Suite Teardown    E fecha o navegador

*** Variables ***
${URL}                 http://localhost:5173/login
${BROWSER}             chrome

${INPUT_EMAIL}        id=email
${INPUT_PASSWORD}     id=password
${BOTAO_LOGIN}        id=btnLogin
${MENSAGEM}           id=mensagemErro

*** Test Cases ***
CT01 - Deve realizar login com sucesso
    Dado que o usuário informa o email    user@email.com
    E informa a senha    123456
    Quando solicitar o login
    Então o sistema deve redirecionar para o dashboard

CT02 - Deve validar login com campos vazios
    Dado que o usuário informa o email    
    E informa a senha    
    Quando solicitar o login
    Então o sistema deve apresentar a mensagem    Preencha todos os campos

*** Keywords ***
Dado que o usuário acessa a tela de login
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window

Dado que o usuário informa o email
    [Arguments]    ${email}=${EMPTY}
    Input Text    ${INPUT_EMAIL}    ${email}

E informa a senha
    [Arguments]    ${senha}=${EMPTY}
    Input Password    ${INPUT_PASSWORD}    ${senha}

Quando solicitar o login
    Click Button    ${BOTAO_LOGIN}

Então o sistema deve apresentar a mensagem
    [Arguments]    ${mensagem}
    Element Text Should Be    ${MENSAGEM}    ${mensagem}

Então o sistema deve redirecionar para o dashboard
    Location Should Be    http://localhost:5173/dashboard

E fecha o navegador
    Close Browser
```

# 2. Implementação — Teste de Dashboard

## Suite de Teste — dashboard.robot

```Robot Framework
*** Settings ***
Library    SeleniumLibrary

Suite Setup       Dado que o usuário acessa o dashboard
Suite Teardown    E fecha o navegador

*** Variables ***
${URL}                 http://localhost:5173/login
${BROWSER}             chrome

${INPUT_EMAIL}        id=email
${INPUT_PASSWORD}     id=password
${BOTAO_LOGIN}        id=btnLogin

${BOTAO_NOVO}         xpath=//button[contains(.,'+ Novo Paciente')]
${INPUT_NOME}         id=name
${INPUT_DATA}         id=date_of_birth
${BOTAO_SALVAR}       id=btnSalvar
${MENSAGEM}           id=mensagem

*** Test Cases ***
CT01 - Deve cadastrar paciente com sucesso
    Dado que o usuário faz login válido
    E abre o formulário de novo paciente
    E informa os dados do paciente    João Silva    2000-01-01
    Quando salvar o paciente
    Então o paciente deve aparecer na lista

CT02 - Deve validar campo obrigatório
    Dado que o usuário faz login válido
    E abre o formulário de novo paciente
    E informa os dados do paciente    ${EMPTY}    2000-01-01
    Quando salvar o paciente
    Então o sistema deve apresentar a mensagem    Nome obrigatório

*** Keywords ***
Dado que o usuário acessa a tela de login
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window

Dado que o usuário faz login válido
    Input Text    ${INPUT_EMAIL}    user@email.com
    Input Password    ${INPUT_PASSWORD}    123456
    Click Button    ${BOTAO_LOGIN}
    Sleep    2s

E abre o formulário de novo paciente
    Click Button    ${BOTAO_NOVO}

E informa os dados do paciente
    [Arguments]    ${nome}    ${data}
    Input Text    ${INPUT_NOME}    ${nome}
    Input Text    ${INPUT_DATA}    ${data}

Quando salvar o paciente
    Click Button    ${BOTAO_SALVAR}

Então o paciente deve aparecer na lista
    Page Should Contain    João Silva

Então o sistema deve apresentar a mensagem
    [Arguments]    ${mensagem}
    Element Should Contain    ${MENSAGEM}    ${mensagem}

E fecha o navegador
    Close Browser
```

