# CT-TD-01 — Permissões (Gustavo Pinto Braz de Lima)

## Técnica
Tabela de Decisão

# CT-TD-01 — Permissão ADM (Guilherme Martins Cezário Guimarães)

## Técnica
TD

## Referência
Requisito: R4  
Falha: F6

## Objetivo
Validar que usuário ADM pode editar qualquer consulta.

## Pré-condições
- Usuário com perfil ADM  
- Consulta existente

## Dados de entrada
- Usuário: ADM  
- Ação: editar consulta

## Passos
1. Acessar consulta  
2. Editar dados  
3. Salvar alterações  

## Resultado esperado
Sistema deve permitir edição

## Resultado obtido
[ ] Aprovado [ ] Reprovado [ ] Pendente

---

# CT-TD-01 — Atualização simultânea de consulta com locks concorrentes (Arthur Welter de Souza Moraes)

## Técnica
TD

## Referência
Requisito: R13  
Falha: F13

## Objetivo
Mapear e testar o controle transacional e isolamento de concorrência do backend quando duas edições síncronas batem na mesma consulta médica no mesmo instante.

## Pré-condições
- Registro de consulta de ID 99 previamente existente no banco de dados

## Dados de entrada
- Regra Lógica 1: Requisição A chega primeiro com a versão de registro idêntica à do banco -> Ação: HTTP 200 OK
- Regra Lógica 2: Requisição B chega com milissegundos de atraso e versão já desatualizada -> Ação: HTTP 409 Conflict

## Passos
1. Configurar uma ferramenta de testes de carga para enviar duas requisições PUT idênticas direcionadas ao endpoint `/api/v1/appointments/99`
2. Disparar ambas as requisições simultaneamente no mesmo milissegundo

## Resultado esperado
A transação correspondente à Regra 1 deve ser efetuada no banco de dados com sucesso (HTTP 200). A requisição concorrente atrasada (Regra 2) deve falhar de forma limpa retornando HTTP 409 indicando conflito de concorrência.

## Resultado obtido
[ ] Aprovado [ ] Reprovado [X] Pendente
---
# CT-TD-01 — Permissão de edição para usuário comum (João Aparecido Ferreira Neto)

Técnica
TD

Referência
Requisito: R4
Falha: F9

Objetivo
Validar que usuários comuns não podem editar consultas de outros usuários.

Pré-condições
Usuário autenticado com perfil COMUM
Consulta cadastrada por outro usuário

Dados de entrada
Usuário: COMUM
Ação: editar consulta de terceiro

Passos
Acessar uma consulta cadastrada por outro usuário
Tentar alterar os dados da consulta
Salvar alterações

Resultado
O sistema deve bloquear a edição e exibir mensagem de acesso negado.

Resultado ·
[X] Aprovado [ ] Reprovado [ ] Pendente