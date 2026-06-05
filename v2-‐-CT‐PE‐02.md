# CT-PE-02 — Campos obrigatórios (Gustavo Pinto Braz de Lima)

## Técnica
Partição de Equivalência

## Objetivo
Validar obrigatoriedade dos campos


# CT-PE-02 — Cadastro de consulta inválido (Guilherme Martins Cezário Guimarães)

## Técnica
PE

## Referência
Requisito: R1  
Falha: F7

## Objetivo
Validar bloqueio de cadastro com dados inválidos.

## Pré-condições
- Usuário autenticado

## Dados de entrada
- Data: vazia  
- Horário: vazio  
- Especialidade: vazia  

## Passos
1. Acessar novo agendamento  
2. Enviar formulário vazio  

## Resultado esperado
Sistema deve bloquear o cadastro e exibir mensagem de erro

## Resultado obtido
[ ] Aprovado [ ] Reprovado [ ] Pendente

---

# CT-PE-02 — Cadastro de paciente com dados obrigatórios nulos (Arthur Welter de Souza Moraes)

## Técnica
PE

## Referência
Requisito: -  
Falha: F14

## Objetivo
Garantir que o middleware de validação do backend recuse payloads de requisições que possuam propriedades obrigatórias com valor nulo.

## Pré-condições
- API do backend operacional
- Banco de dados PostgreSQL conectado

## Dados de entrada
- JSON Payload: `{"name": null, "phone": "11999999999"}` (Classe inválida para o campo nome)

## Passos
1. Realizar uma chamada HTTP POST para o endpoint `/api/v1/patients`
2. Enviar no corpo da requisição o JSON contendo o parâmetro obrigatório de nome populado como nulo

## Resultado esperado
O middleware de validação deve interceptar a requisição na porta de entrada da API, retornando erro de contrato de dados HTTP 400 Bad Request, sem causar crash ou panic no servidor.

## Resultado obtido
[ ] Aprovado [ ] Reprovado [X] Pendente

---
# CT-PE-02 — Cadastro de consulta com campos obrigatórios vazios (João Aparecido Ferreira Neto)

Técnica
PE

Referência
Requisito: R1
Falha: F8

Objetivo
Validar o bloqueio do cadastro de consulta quando campos obrigatórios não forem preenchidos.

Pré-condições
Usuário autenticado

Dados de entrada
Data: vazio
Horário: vazio
Especialidade: vazio
Local: Hospital X

Passos
Acessar a tela de novo agendamento
Deixar os campos obrigatórios em branco
Tentar confirmar o cadastro

Resultado
O sistema deve impedir o cadastro da consulta e exibir mensagem informando que os campos obrigatórios devem ser preenchidos.

Resultado ·
[X] Aprovado [ ] Reprovado [ ] Pendente