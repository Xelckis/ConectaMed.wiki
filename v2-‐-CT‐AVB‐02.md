# CT-AVB-02 — Limite de membros (Gustavo Pinto Braz de Lima)

## Técnica
Valor de Borda

# CT-AVB-02 — Sobreposição de horário inválida (Guilherme Martins Cezário Guimarães)

## Técnica
AVB

## Referência
Requisito: R2  
Falha: F1

## Objetivo
Validar bloqueio de consulta em horário conflitante.

## Pré-condições
- Consulta já cadastrada 14:00–15:00

## Dados de entrada
- Nova consulta: 14:30–15:30  

## Passos
1. Criar consulta existente  
2. Tentar criar consulta sobreposta  

## Resultado esperado
Sistema deve bloquear a criação

## Resultado obtido
[ ] Aprovado [ ] Reprovado [ ] Pendente