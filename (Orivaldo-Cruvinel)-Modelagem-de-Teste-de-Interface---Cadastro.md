# (Orivaldo Cruvinel) Modelagem de Teste de Interface - Cadastro

## Tela

`/signup`

## Objetivo

Validar regras de preenchimento da tela de cadastro do ConectaMed, incluindo campos obrigatorios, requisitos minimos de senha e confirmacao de senha.

## Tecnica utilizada

Tabela de decisao.

## Tabela de decisao

| Condicao / Regra | CT03 | CT04 | CT05 |
|---|---|---|---|
| R1 - Nome preenchido | N | S | S |
| R2 - Email preenchido | N | S | S |
| R3 - Senha preenchida | N | S | S |
| R4 - Senha atende requisitos minimos | N | N | S |
| R5 - Confirmacao igual a senha | N | S | N |
| Resultado esperado | Campos obrigatorios | Senha invalida | Senhas nao coincidem |

## Casos de teste

### CT-UI-ORIVALDO-03 - Cadastro com campos vazios

Pre-condicao: usuario acessa `http://localhost:5173/signup`.

Passos:
1. Manter todos os campos vazios.
2. Clicar em `Criar conta`.

Resultado esperado:

`Por favor, preencha todos os campos`

### CT-UI-ORIVALDO-04 - Cadastro com senha invalida

Pre-condicao: usuario acessa `http://localhost:5173/signup`.

Entradas:

| Campo | Valor |
|---|---|
| Nome | Orivaldo Cruvinel |
| Email | orivaldo.teste@example.com |
| Senha | abc123 |
| Confirmar senha | abc123 |

Resultado esperado:

`A senha não atende aos requisitos mínimos`

### CT-UI-ORIVALDO-05 - Cadastro com confirmacao de senha divergente

Pre-condicao: usuario acessa `http://localhost:5173/signup`.

Entradas:

| Campo | Valor |
|---|---|
| Nome | Orivaldo Cruvinel |
| Email | orivaldo.teste@example.com |
| Senha | Senha123 |
| Confirmar senha | Senha321 |

Resultado esperado:

`As senhas não coincidem`

