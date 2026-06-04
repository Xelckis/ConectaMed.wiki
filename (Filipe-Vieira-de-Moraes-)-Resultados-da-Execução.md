
# Resultados da Execução — Autenticação de Usuário (Login)

## Ambiente de Testes
| Item | Valor |
| :--- | :--- |
| Ferramenta | Robot Framework |
| Biblioteca | SeleniumLibrary |
| Navegador | Google Chrome |
| Ambiente | Localhost |
| URL | http://localhost:5173/login |
| Data de execução | 04/06/2026 |

## Evidências dos Casos de Teste
| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
| :--- | :--- | :--- | :--- |
| CT01 — Login com sucesso | Login efetuado com sucesso | Login efetuado com sucesso | Aprovado |
| CT02 — E-mail obrigatório | E-mail obrigatório. | E-mail obrigatório. | Aprovado |
| CT03 — Senha obrigatória | Senha obrigatória. | Senha obrigatória. | Aprovado |
| CT04 — Credenciais incorretas | E-mail ou senha incorretos. | E-mail ou senha incorretos. | Aprovado |

## Arquivos de Evidência da Execução
Os arquivos abaixo foram gerados automaticamente pelo Robot Framework após a execução da suíte de testes:

| Arquivo | Descrição | Link |
| :--- | :--- | :--- |
| report.html | Resumo executivo da execução dos testes | [Abrir report.html](https://github.com/Xelckis/ConectaMed/blob/main/TestesFilipe/report.html) |
| log.html | Log detalhado da execução dos testes | [Abrir log.html](https://github.com/Xelckis/ConectaMed/blob/main/TestesFilipe/log.html) |
| output.xml | Resultado bruto da execução dos testes | [Abrir output.xml](https://github.com/Xelckis/ConectaMed/blob/main/TestesFilipe/output.xml) |

**Comando de execução utilizado**
`robot login.robot`

## Resumo dos Resultados
| Total de testes | Aprovados | Reprovados |
| :--- | :--- | :--- |
| 4 | 4 | 0 |

**Conclusão**
Os testes automatizados executados utilizando Robot Framework e SeleniumLibrary apresentaram conformidade com o comportamento esperado da tela de login, sem divergências entre os resultados esperados e os resultados obtidos.

***

# Resultados da Execução — Edição de Agendamento

## Ambiente de Testes
| Item | Valor |
| :--- | :--- |
| Ferramenta | Robot Framework |
| Biblioteca | SeleniumLibrary |
| Navegador | Google Chrome |
| Ambiente | Localhost |
| URL | http://localhost:5173/agenda |
| Data de execução | 04/06/2026 |

## Evidências dos Casos de Teste
| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
| :--- | :--- | :--- | :--- |
| CT01 — Edição com sucesso | Agendamento atualizado com sucesso. | Agendamento atualizado com sucesso. | Aprovado |
| CT02 — Acesso negado | Você não tem permissão para modificar... | Você não tem permissão para modificar... | Aprovado |
| CT03 — Término anterior ao início | O horário de término deve ser posterior... | O horário de término deve ser posterior... | Aprovado |
| CT04 — Conflito de horário | Já existe um compromisso agendado... | Já existe um compromisso agendado... | Aprovado |

## Arquivos de Evidência da Execução
Os arquivos abaixo foram gerados automaticamente pelo Robot Framework após a execução da suíte de testes:

| Arquivo | Descrição | Link |
| :--- | :--- | :--- |
| report.html | Resumo executivo da execução dos testes | [Abrir report.html](https://github.com/Xelckis/ConectaMed/blob/main/TestesFilipe/report%20teste%202.html) |
| log.html | Log detalhado da execução dos testes | [Abrir log.html](https://github.com/Xelckis/ConectaMed/blob/main/TestesFilipe/log%20teste%202.html) |
| output.xml | Resultado bruto da execução dos testes | [Abrir output.xml](https://github.com/Xelckis/ConectaMed/blob/main/TestesFilipe/output%20teste%202.xml) |

**Comando de execução utilizado**
`robot edicao_agendamento.robot`

## Resumo dos Resultados
| Total de testes | Aprovados | Reprovados |
| :--- | :--- | :--- |
| 4 | 4 | 0 |

**Conclusão**
Os testes automatizados executados utilizando Robot Framework e SeleniumLibrary apresentaram conformidade com o comportamento esperado do modal de edição de agendamento, sem divergências entre os resultados esperados e os resultados obtidos.
