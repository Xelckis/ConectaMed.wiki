# (Orivaldo Cruvinel) Relatorio de Teste de Interface - Login

## Identificacao do teste

| Item | Valor |
|---|---|
| Suite | Login - Orivaldo Cruvinel |
| Arquivo executado | `TestesOrivaldo/robot/orivaldo_login.robot` |
| Ferramenta | Robot Framework |
| Biblioteca | SeleniumLibrary |
| Navegador | Microsoft Edge |
| URL | `http://localhost:5173/login` |
| Data de execucao | 12/06/2026 |

## Comando de execucao

```bash
robot -d evidencias/login TestesOrivaldo/robot/orivaldo_login.robot
```

## Casos executados

| Caso | Resultado esperado | Resultado obtido | Status |
|---|---|---|---|
| CT-UI-ORIVALDO-01 | Mensagem `Por favor, preencha todos os campos` | Mensagem exibida corretamente | Aprovado |
| CT-UI-ORIVALDO-02 | Navegacao para `/signup` e texto `Criar sua conta` | Tela de cadastro exibida corretamente | Aprovado |

## Arquivos de evidencia

| Arquivo | Descricao | Link |
|---|---|---|
| `report.html` | Resumo da execucao | [Abrir report.html](https://github.com/Xelckis/ConectaMed/blob/codex/orivaldo-testes/TestesOrivaldo/evidencias/login/report.html) |
| `log.html` | Log detalhado | [Abrir log.html](https://github.com/Xelckis/ConectaMed/blob/codex/orivaldo-testes/TestesOrivaldo/evidencias/login/log.html) |
| `output.xml` | Resultado bruto | [Abrir output.xml](https://github.com/Xelckis/ConectaMed/blob/codex/orivaldo-testes/TestesOrivaldo/evidencias/login/output.xml) |

## Resumo

| Total | Aprovados | Reprovados |
|---|---:|---:|
| 2 | 2 | 0 |

## Conclusao

A suite foi executada com sucesso, validando comportamentos basicos e esperados da tela de login: erro de campos obrigatorios e navegacao para cadastro.
