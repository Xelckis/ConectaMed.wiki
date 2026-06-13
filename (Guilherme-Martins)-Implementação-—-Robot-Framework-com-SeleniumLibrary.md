# 1. login.robot (Teste de Autenticação)

*** Settings ***
Library    SeleniumLibrary

Suite Setup       Dado que o usuário acessa a tela de login
Suite Teardown    E fecha o navegador

*** Variables ***
${URL}                 http://localhost:5173/login
${BROWSER}             chrome

${INPUT_EMAIL}         css=input[type="email"]
${INPUT_SENHA}         css=input[type="password"]
${BOTAO_LOGIN}         css=button[type="submit"]

*** Test Cases ***

CT01 - Deve realizar login com sucesso
    Dado que o usuário informa o email    teste@teste.com
    E informa a senha    123456
    Quando solicitar o login
    Então o sistema deve redirecionar para dashboard

CT02 - Deve validar campos obrigatórios
    Dado que o usuário informa o email
    E informa a senha
    Quando solicitar o login
    Então o sistema deve exibir mensagem de erro

CT03 - Deve validar email inválido
    Dado que o usuário informa o email    testeemail.com
    E informa a senha    123456
    Quando solicitar o login
    Então o sistema deve exibir mensagem de erro

CT04 - Deve validar senha inválida
    Dado que o usuário informa o email    teste@teste.com
    E informa a senha    123
    Quando solicitar o login
    Então o sistema deve exibir mensagem de erro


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

Então o sistema deve redirecionar para dashboard
    Location Should Contain    /dashboard

Então o sistema deve exibir mensagem de erro
    Page Should Contain    erro

E fecha o navegador
    Close Browser

---

# 2. dashboard.robot (Teste de Pacientes)

*** Settings ***
Library    SeleniumLibrary

Suite Setup       Dado que o usuário acessa o dashboard
Suite Teardown    E fecha o navegador

*** Variables ***
${URL}                 http://localhost:5173/dashboard
${BROWSER}             chrome

${BOTAO_NOVO}          css=button
${INPUT_NOME}          css=input[placeholder*="Nome"]
${INPUT_DATA}          css=input[type="date"]
${BOTAO_SALVAR}        css=button[type="submit"]

*** Test Cases ***

CT01 - Deve listar pacientes corretamente
    Dado que o dashboard é carregado
    Então o sistema deve exibir lista de pacientes

CT02 - Deve abrir modal de criação
    Quando clicar em novo paciente
    Então o modal deve ser exibido

CT03 - Deve criar novo paciente com sucesso
    Quando abrir formulário de paciente
    E preencher nome    João Silva
    E preencher data    2000-01-01
    E salvar paciente
    Então o sistema deve atualizar a lista

CT04 - Deve impedir envio com campos vazios
    Quando abrir formulário de paciente
    E salvar paciente
    Então o sistema deve exibir erro


*** Keywords ***

Dado que o usuário acessa o dashboard
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window

Dado que o dashboard é carregado
    Wait Until Page Contains Element    css=h1

Quando clicar em novo paciente
    Click Button    ${BOTAO_NOVO}

Quando abrir formulário de paciente
    Click Button    ${BOTAO_NOVO}

E preencher nome
    [Arguments]    ${nome}
    Input Text    ${INPUT_NOME}    ${nome}

E preencher data
    [Arguments]    ${data}
    Input Text    ${INPUT_DATA}    ${data}

E salvar paciente
    Click Button    ${BOTAO_SALVAR}

Então o sistema deve exibir lista de pacientes
    Page Should Contain    Meus Pacientes

Então o modal deve ser exibido
    Page Should Contain    Cadastrar

Então o sistema deve atualizar a lista
    Page Should Contain    João Silva

Então o sistema deve exibir erro
    Page Should Contain    erro

E fecha o navegador
    Close Browser