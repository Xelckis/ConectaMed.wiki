# CT-PE-01 — Cadastro com data válida e inválida (Gustavo Pinto Braz de Lima)

## Técnica
Partição de Equivalência

## Objetivo
Validar datas válidas e inválidas

## Resultado esperado
Aceita válidas e rejeita inválidas

# CT-PE-01 — Cadastro de consulta válido (Guilherme Martins Cezário Guimarães)

## Técnica
PE

## Referência
Requisito: R1  
Falha: -

## Objetivo
Validar o cadastro de uma consulta com dados válidos.

## Pré-condições
- Usuário autenticado
- Paciente existente

## Dados de entrada
- Data: futura válida  
- Horário: 14:00  
- Especialidade: Cardiologia  
- Local: Hospital X  

## Passos
1. Acessar tela de novo agendamento  
2. Preencher formulário com dados válidos  
3. Confirmar cadastro  

## Resultado esperado
Consulta deve ser cadastrada com sucesso

## Resultado obtido
[ ] Aprovado [ ] Reprovado [ ] Pendente

---

# CT-PE-01 — Cadastro de consulta com caracteres especiais (Arthur Welter de Souza Moraes)

## Técnica
PE

## Referência
Requisito: -  
Falha: F11

## Objetivo
Validar o comportamento do backend ao receber caracteres especiais inesperados em campos de texto livre para mitigar riscos de injeção de scripts/SQL.

## Pré-condições
- Usuário autenticado
- Paciente existente

## Dados de entrada
- Data: futura válida  
- Horário: 14:00  
- Especialidade: Cardiologia  
- Local: Hospital X  
- Observações (Campo Livre): `' OR '1'='1' --` (Classe inválida de teste de intrusão)

## Passos
1. Acessar tela de novo agendamento  
2. Preencher o formulário com dados válidos e inserir a string maliciosa no campo de observações  
3. Confirmar cadastro  

## Resultado esperado
O backend em Go deve sanitizar a string e persistir o dado estritamente como texto literal ou rejeitar a requisição com código HTTP 400 Bad Request, bloqueando execuções arbitrárias no banco de dados.

## Resultado obtido
[ ] Aprovado [ ] Reprovado [X] Pendente

---
# CT-PE-02 — Cadastro de consulta com data passada (joão Aparecido Ferreira Neto)

Técnica
PE

Referência
Requisito: R1
Falha: F7

Objetivo
Validar o comportamento do sistema ao tentar cadastrar uma consulta com data anterior à data atual.

Pré-condições
Usuário autenticado
Paciente existente

Dados de entrada
Data: 01/01/2025 (data passada)
Horário: 14:00
Especialidade: Cardiologia
Local: Hospital X

Passos
Acessar a tela de novo agendamento
Preencher o formulário com os dados informados
Informar uma data anterior à data atual
Confirmar o cadastro

Resultado esperado
O sistema deve impedir o cadastro da consulta e exibir uma mensagem informando que a data deve ser futura.

Resultado obtido
[X] Aprovado [ ] Reprovado [ ] Pendente