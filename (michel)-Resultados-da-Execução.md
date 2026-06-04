# Resultados da Execução — Agendamento de Consultas
## Ambiente de Testes

Item | Valor
-- | --
Ferramenta | Robot Framework
Biblioteca | SeleniumLibrary
Navegador | Google Chrome
Ambiente | Localhost
URL | http://localhost:5173/agenda
Data de execução | 04/06/2026

## Evidências dos Casos de Teste

Caso de Teste | Resultado Esperado | Resultado Obtido | Status
-- | -- | -- | --
CT01 — Agendamento com sucesso | Agendamento criado com sucesso. | Agendamento criado com sucesso. | Aprovado
CT02 — Título obrigatório | O campo título é obrigatório. | O campo título é obrigatório. | Aprovado
CT03 — Término anterior ao início | O horário de término deve ser posterior... | O horário de término deve ser posterior... | Aprovado
CT04 — Conflito de horário | Já existe um compromisso agendado... | Já existe um compromisso agendado... | Aprovado

## Arquivos de Evidência da Execução

Os arquivos abaixo foram gerados automaticamente pelo Robot Framework após a execução da suíte de testes:

Arquivo |	Descrição |	Link
-- | -- | -- 
report.html |	Resumo executivo da execução dos testes |	[Abrir report.html](https://github.com/Xelckis/ConectaMed/blob/main/testMichel/report.html)
log.html |	Log detalhado da execução dos testes |	[Abrir log.html](https://github.com/Xelckis/ConectaMed/blob/main/testMichel/output.xml)
output.xml |	Resultado bruto da execução dos testes |	[Abrir output.xml](https://github.com/Xelckis/ConectaMed/blob/main/testMichel/log.html)

### Comando de execução utilizado
robot agendamento.robot

### Resumo dos Resultados

Total de testes | Aprovados | Reprovados
-- | -- | --
4 | 4 | 0

Conclusão
Os testes automatizados executados utilizando Robot Framework e SeleniumLibrary apresentaram conformidade com o comportamento esperado da tela de agendamento de consultas, sem divergências entre os resultados esperados e os resultados obtidos.

# Resultados da Execução — Adição de Membro à Rede de Apoio

## Ambiente de Testes

Item | Valor
-- | --
Ferramenta | Robot Framework
Biblioteca | SeleniumLibrary
Navegador | Google Chrome
Ambiente | Localhost
URL | http://localhost:5173/rede-apoio
Data de execução | 04/06/2026

## Evidências dos Casos de Teste

Caso de Teste | Resultado Esperado | Resultado Obtido | Status
-- | -- | -- | --
CT01 — Adicionar membro | Membro adicionado à rede de apoio. | Membro adicionado à rede de apoio. | Aprovado
CT02 — E-mail inválido | E-mail inválido. | E-mail inválido. | Aprovado
CT03 — Falta de privilégio | Apenas administradores podem gerir... | Apenas administradores podem gerir... | Aprovado
CT04 — Utilizador não encontrado | Utilizador com este e-mail não encontrado... | Utilizador com este e-mail não encontrado... | Aprovado

## Arquivos de Evidência da Execução

Os arquivos abaixo foram gerados automaticamente pelo Robot Framework após a execução da suíte de testes:

Arquivo |	Descrição |	Link
-- | -- | -- 
report.html |	Resumo executivo da execução dos testes |	[Abrir report.html](https://github.com/Xelckis/ConectaMed/blob/main/testMichel/report%20test%202.html)
log.html |	Log detalhado da execução dos testes |	[Abrir log.html](https://github.com/Xelckis/ConectaMed/blob/main/testMichel/log%20test%202.html)
output.xml |	Resultado bruto da execução dos testes |	[Abrir output.xml](https://github.com/Xelckis/ConectaMed/blob/main/testMichel/output%20test%202.xml)

### Comando de execução utilizado
robot rede_apoio.robot

## Resumo dos Resultados

Total de testes | Aprovados | Reprovados
-- | -- | --
4 | 4 | 0

Conclusão
Os testes automatizados executados utilizando Robot Framework e SeleniumLibrary apresentaram conformidade com o comportamento esperado da tela de gestão da rede de apoio, sem divergências entre os resultados esperados e os resultados obtidos.

