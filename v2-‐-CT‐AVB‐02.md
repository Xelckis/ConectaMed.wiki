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

---

# CT-AVB-02 — Tamanho máximo do payload JSON da API (Arthur Welter de Souza Moraes)

## Técnica
AVB

## Referência
Requisito: -  
Falha: F14

## Objetivo
Validar as barreiras de segurança de infraestrutura do servidor web ao receber payloads HTTP que atingem ou extrapolam os limites máximos de bytes aceitos.

## Pré-condições
- Servidor web em Go configurado para rejeitar requisições maiores que 2.00 MB

## Dados de entrada
- Payload 1: Arquivo/JSON estruturado de 1.99 MB (Dentro do Limite)
- Payload 2: Arquivo/JSON estruturado de 2.01 MB (Fora do Limite)

## Passos
1. Enviar uma requisição HTTP POST para o endpoint da API com o payload válido de 1.99 MB
2. Enviar uma nova requisição HTTP POST com o payload inválido de 2.01 MB

## Resultado esperado
A requisição de 1.99 MB deve ser processada normalmente. A requisição de 2.01 MB deve ser sumariamente rejeitada pelo servidor web devolvendo o status HTTP 413 Payload Too Large.

## Resultado obtido
[ ] Aprovado [ ] Reprovado [X] Pendente