# (Orivaldo Cruvinel) Modelagem de Teste de Interface - Login

## Tela

`/login`

## Objetivo

Validar comportamentos essenciais da tela de login do ConectaMed: exibicao de erro quando os campos obrigatorios nao sao preenchidos e navegacao para a tela de cadastro.

## Tecnica utilizada

Particionamento de equivalencia e modelagem por cenario de uso.

## Particoes e cenarios

| Indice | Cenario | Entrada/Acao | Resultado esperado |
|---|---|---|---|
| P1 | Login sem preenchimento | Clicar em `Entrar` com email e senha vazios | Mensagem `Por favor, preencha todos os campos` |
| P2 | Navegacao para cadastro | Clicar no link `Criar conta` | Exibicao da tela `/signup` com texto `Criar sua conta` |

## Casos de teste

### CT-UI-ORIVALDO-01 - Login com campos vazios

Pre-condicao: usuario acessa `http://localhost:5173/login`.

Passos:
1. Deixar email vazio.
2. Deixar senha vazia.
3. Clicar no botao `Entrar`.

Resultado esperado:

`Por favor, preencha todos os campos`

### CT-UI-ORIVALDO-02 - Navegar da tela de login para cadastro

Pre-condicao: usuario acessa `http://localhost:5173/login`.

Passos:
1. Clicar no link `Criar conta`.

Resultado esperado:

Tela de cadastro exibida, rota contendo `/signup` e texto `Criar sua conta` visivel.

