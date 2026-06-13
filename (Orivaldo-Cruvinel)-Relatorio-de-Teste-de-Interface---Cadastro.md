# (Orivaldo Cruvinel) Relatorio de Teste de Interface - Cadastro

## Identificacao do teste

| Item | Valor |
|---|---|
| Suite | Cadastro - Orivaldo Cruvinel |
| Arquivo executado | `TestesOrivaldo/robot/orivaldo_cadastro.robot` |
| Ferramenta | Robot Framework |
| Biblioteca | SeleniumLibrary |
| Navegador | Microsoft Edge |
| URL | `http://localhost:5173/signup` |
| Data de execucao | 12/06/2026 |

## Comando de execucao

```bash
robot -d evidencias/cadastro TestesOrivaldo/robot/orivaldo_cadastro.robot
```

## Casos executados

| Caso | Resultado esperado | Resultado obtido | Status |
|---|---|---|---|
| CT-UI-ORIVALDO-03 | Mensagem `Por favor, preencha todos os campos` | Mensagem exibida corretamente | Aprovado |
| CT-UI-ORIVALDO-04 | Mensagem `A senha não atende aos requisitos mínimos` | Mensagem exibida corretamente | Aprovado |
| CT-UI-ORIVALDO-05 | Mensagem `As senhas não coincidem` | Mensagem exibida corretamente | Aprovado |

## Arquivos de evidencia

| Arquivo | Descricao | Link |
|---|---|---|
| `report.html` | Resumo da execucao | [Abrir report.html](https://github.com/Xelckis/ConectaMed/blob/codex/orivaldo-testes/TestesOrivaldo/evidencias/cadastro/report.html) |
| `log.html` | Log detalhado | [Abrir log.html](https://github.com/Xelckis/ConectaMed/blob/codex/orivaldo-testes/TestesOrivaldo/evidencias/cadastro/log.html) |
| `output.xml` | Resultado bruto | [Abrir output.xml](https://github.com/Xelckis/ConectaMed/blob/codex/orivaldo-testes/TestesOrivaldo/evidencias/cadastro/output.xml) |

## Resumo

| Total | Aprovados | Reprovados |
|---|---:|---:|
| 3 | 3 | 0 |

## Conclusao

A suite foi executada com sucesso, validando as principais regras de formulario da tela de cadastro: campos obrigatorios, senha invalida e divergencia entre senha e confirmacao.
