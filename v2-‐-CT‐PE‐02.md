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