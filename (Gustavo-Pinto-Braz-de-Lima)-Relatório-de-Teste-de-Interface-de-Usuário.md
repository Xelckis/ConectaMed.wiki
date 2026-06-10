# Relatório de Teste de Interface de Usuário

## Identificação do teste
- Suite: `TesteGustavo`
- Arquivo executado: `TesteGustavo/signup.robot`
- Ferramenta: Robot Framework 7.4.2
- Navegador: Chrome via SeleniumLibrary

## Objetivo
Verificar os comportamentos de cadastro e navegação da interface do frontend do ConectaMed.

## Ambiente de execução
- Sistema operacional: Windows
- Frontend local: `http://localhost:5173`
- Dependências:
  - Node.js instalado
  - Robot Framework instalado
  - SeleniumLibrary disponível
  - Chrome instalado
- Observação: o frontend não estava iniciado no momento do teste

## Resultados
- Total de casos executados: 2
- Passou: 0
- Falhou: 2

## Casos de teste executados
### CT-GUSTAVO-03 — Deve exibir erro quando a senha não atende aos requisitos
- Resultado: **Falha**
- Motivo: erro de ambiente antes mesmo de rodar o caso

### CT-GUSTAVO-04 — Deve navegar para a tela de login a partir do cadastro
- Resultado: **Falha**
- Motivo: erro de ambiente antes mesmo de rodar o caso

## Evidências da falha
- Erro principal: `WebDriverException: Message: unknown error: net::ERR_CONNECTION_REFUSED`
- Causa identificada:
  - o Chrome tentou abrir `http://localhost:5173/signup`
  - o servidor frontend não respondeu porque não estava em execução

## Arquivos de evidência gerados
- `output.xml`
- `log.html`
- `report.html`

## Trecho relevante do log
- `Parent suite setup failed: WebDriverException: Message: unknown error: net::ERR_CONNECTION_REFUSED`
- `Stacktrace: chromedriver ...`

## Conclusão
O teste foi corretamente modelado, mas a execução falhou por falha de ambiente:
- o frontend não estava rodando em `http://localhost:5173`
- é necessário iniciar o projeto frontend com `npm run dev` na pasta `frontend` antes de repetir o teste

## Ação recomendada
1. Abrir terminal em `c:\Projetos\ConectaMed\frontend`
2. Executar `npm run dev`
3. Aguardar o servidor iniciar em `http://localhost:5173`
4. Reexecutar `robot TesteGustavo/signup.robot`