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


## Relatório de Execução — Teste Automatizado UI (Arthur Welter de Souza Moraes)

### Parâmetros de Execução
* **Ferramenta:** Robot Framework
* **Biblioteca:** SeleniumLibrary
* **Navegador:** Chrome (Headless/GUI)
* **Ambiente:** Localhost (URL: `http://localhost:3000/cadastro`)
* **Data:** 03/06/2026

### Quadro de Resultados (Cobertura)
| Caso de Teste | Descrição da Regra | Resultado | Status |
| :--- | :--- | :--- | :--- |
| **CT01** | Cadastro com dados válidos | Cadastro realizado | **PASS** |
| **CT02** | Validação Nome obrigatório | Nome obrigatório | **PASS** |
| **CT03** | Validação Email inválido | Email inválido | **PASS** |
| **CT04** | Validação Senha curta | Senha inválida | **PASS** |
| **CT05** | Validação Senhas divergentes | Senhas diferentes | **PASS** |

### Evidências de Execução
Abaixo, seguem os artefatos gerados pelo Robot Framework após a execução da suíte `cadastro.robot`:

* [Relatório Executivo (report.html)](https://github.com/Xelckis/ConectaMed/blob/main/testes_ui/report.html)
* [Log Detalhado (log.html)](https://github.com/Xelckis/ConectaMed/blob/main/testes_ui/log.html)
* [Output XML (output.xml)](https://github.com/Xelckis/ConectaMed/blob/main/testes_ui/output.xml)

*Nota: Os arquivos acima devem estar presentes na pasta `testes_ui` do repositório para consulta detalhada.*

### Conclusão
Os testes automatizados confirmaram a conformidade do fluxo de cadastro com as regras de negócio definidas. Não foram encontradas divergências entre o comportamento esperado e o observado na interface.


# Modelagem de Teste Web — Particionamento de Equivalência (Arthur Welter de Souza Moraes)

## Técnica Aplicada
Particionamento de Equivalência

## Objetivo
Validar o comportamento da interface de busca ou filtragem de usuários (ou campo específico de input) no sistema, otimizando o número de casos de teste através da definição de classes válidas e inválidas.

## Classes de Equivalência

| Classe | Descrição | Exemplo de Entrada | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| **C1 (Válida)** | Nome com 3 a 50 caracteres | "Arthur Moraes" | Busca realizada com sucesso |
| **C2 (Inválida)** | Nome com < 3 caracteres | "Jo" | Erro: Nome muito curto |
| **C3 (Inválida)** | Nome com > 50 caracteres | "A" repetido 51 vezes | Erro: Nome muito longo |

## Casos de Teste Derivados
* **CT-UI-06:** Teste com valor dentro da classe válida (C1).
* **CT-UI-07:** Teste com valor limite inferior inválido (C2).
* **CT-UI-08:** Teste com valor limite superior inválido (C3).

## Critério de Aceitação
O sistema deve validar o comprimento do campo de entrada em tempo real ou no envio, impedindo o processamento de entradas que não pertençam à classe válida (C1).


## Relatório de Execução — Teste de Validação de Nome (Arthur Welter de Souza Moraes)

### Parâmetros de Execução
* **Ferramenta:** Robot Framework
* **Suíte:** `validacao_nome.robot`
* **Data da Execução:** 03/06/2026

### Quadro de Resultados
| Caso de Teste | Objetivo | Resultado | Status |
| :--- | :--- | :--- | :--- |
| **CT-UI-06** | Nome Válido (3-50 chars) | Cadastro realizado | **PASS** |
| **CT-UI-07** | Nome Curto (<3 chars) | Erro: Nome muito curto | **PASS** |
| **CT-UI-08** | Nome Longo (>50 chars) | Erro: Nome muito longo | **PASS** |

### Evidências
* [Relatório Executivo (report.html)](https://github.com/Xelckis/ConectaMed/blob/main/testes_ui/report.html)
* [Log Detalhado (log.html)](https://github.com/Xelckis/ConectaMed/blob/main/testes_ui/log.html)

### Conclusão
Os testes validaram com sucesso os limites de contagem de caracteres do campo "Nome". O sistema exibiu as mensagens de erro esperadas para entradas fora do intervalo definido (Classe C2 e C3), confirmando a eficácia da interface na validação de dados de entrada.