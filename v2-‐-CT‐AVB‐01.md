# CT-AVB-01 — Limite de horário (Gustavo Pinto Braz de Lima)

## Técnica
Valor de Borda

# CT-AVB-01 — Limite de horário válido (Guilherme Martins Cezário Guimarães)

## Técnica
AVB

## Referência
Requisito: R2  
Falha: -

## Objetivo
Validar agendamento no limite permitido de horário.

## Pré-condições
- Existe agenda disponível

## Dados de entrada
- Consulta existente: 14:00–15:00  
- Nova consulta: 15:00  

## Passos
1. Criar consulta existente  
2. Criar nova consulta no limite  

## Resultado esperado
Sistema deve permitir cadastro

## Resultado obtido
[ ] Aprovado [ ] Reprovado [ ] Pendente

---

# CT-AVB-01 — Limite de caracteres no campo de notas médicas (Arthur Welter de Souza Moraes)

## Técnica
AVB

## Referência
Requisito: R11  
Falha: -

## Objetivo
Testar o comportamento do sistema nos limites de fronteira exatos (máximo permitido) configurados para o campo de notas de texto livre.

## Pré-condições
- Sistema com limite de armazenamento definido em exatamente 500 caracteres para o campo de observações

## Dados de entrada
- Entrada 1: String contendo exatamente 500 caracteres (Limite Interno Válido)
- Entrada 2: String contendo exatamente 501 caracteres (Borda Externa Inválida)

## Passos
1. Acessar a tela de edição de prontuário/agendamento
2. Inserir a string limite de 500 caracteres no campo de notas e salvar
3. Limpar o campo, preencher com a string de 501 caracteres e tentar salvar novamente

## Resultado esperado
O sistema deve salvar com sucesso a string de 500 caracteres. Ao tentar submeter a string de 501 caracteres, a interface deve bloquear a digitação ou o backend deve retornar um erro de validação de tamanho máximo.

## Resultado obtido
[ ] Aprovado [ ] Reprovado [X] Pendente