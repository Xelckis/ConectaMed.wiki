# Modelagem de Teste Web — Tabela de Decisão (Arthur Welter de Souza Moraes)

## Técnica Aplicada
Tabela de Decisão

## Objetivo
Validar as regras de negócio para o cadastro de usuários no sistema, cobrindo cenários positivos e negativos através da análise combinatória de campos.

## Tabela de Decisão

| Condição / Regra | CT01 | CT02 | CT03 | CT04 | CT05 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **R1 — Nome preenchido** | S | N | S | S | S |
| **R2 — Email válido** | S | S | N | S | S |
| **R3 — Senha >= 8 caracteres** | S | S | S | N | S |
| **R4 — Confirmação igual à senha** | S | S | S | S | N |
| **Resultado esperado** | Cadastro realizado | Nome obrigatório | Email inválido | Senha inválida | Senhas diferentes |

## Casos de Teste Derivados

* **CT01:** Dados válidos -> Resultado: Cadastro realizado com sucesso.
* **CT02:** Nome vazio -> Resultado: Nome obrigatório.
* **CT03:** Email sem formato correto -> Resultado: Email inválido.
* **CT04:** Senha com menos de 8 caracteres -> Resultado: Senha inválida.
* **CT05:** Confirmação de senha divergente -> Resultado: Senhas diferentes.

## Critério de Aceitação
O sistema deve validar todas as regras de negócio (R1 a R4) na submissão do formulário, exibindo a mensagem de erro correspondente ao campo violado.


