# CT-TD-02 — Convites (Gustavo Pinto Braz de Lima)

## Técnica
Tabela de Decisão

# CT-TD-02 — Usuário sem permissão (Guilherme Martins Cezário Guimarães)

## Técnica
TD

## Referência
Requisito: R4  
Falha: F2

## Objetivo
Validar bloqueio de usuário sem permissão.

## Pré-condições
- Usuário comum  
- Consulta com permissões restritas

## Dados de entrada
- Usuário: comum  
- Ação: excluir consulta  

## Passos
1. Tentar acessar consulta  
2. Tentar excluir evento  

## Resultado esperado
Sistema deve bloquear a ação com erro 403

## Resultado obtido
[ ] Aprovado [ ] Reprovado [ ] Pendente

---

# CT-TD-02 — Resiliência de interface sob erros 5xx do servidor (Arthur Welter de Souza Moraes)

## Técnica
TD

## Referência
Requisito: R15  
Falha: F15

## Objetivo
Validar a árvore de decisão lógica e visual do frontend em React ao interceptar códigos de erro críticos vindos do servidor web.

## Pré-condições
- Componente global Error Boundary ativo na árvore do React frontend
- Interceptor Mock Service Worker (MSW) ativo no ambiente de testes para simular respostas de rede

## Dados de entrada
- Condição 1: Resposta da API = HTTP 200 -> Ação: Renderiza grid de agendamentos normalmente
- Condição 2: Resposta da API = HTTP 500 -> Ação: Dispara Error Boundary e renderiza tela de contingência

## Passos
1. Acessar a tela de listagem de consultas médicas na aplicação
2. Através do MSW, forçar o mock da API a retornar um status HTTP 500 ao listar a agenda
3. Observar o comportamento de renderização visual da tela

## Resultado esperado
A aplicação não deve travar nem exibir uma tela branca. O componente React deve capturar o código 500 (Condição 2) e exibir na tela de forma elegante uma interface amigável tratando o erro para o usuário.

## Resultado obtido
[ ] Aprovado [ ] Reprovado [X] Pendente

---

# CT-TD-02 — Convite aceito por usuário autorizado (João Aparecido Ferreira Neto)

Técnica
TD

Referência
Requisito: R4
Falha: F10

Objetivo
Validar que um usuário autorizado consegue aceitar um convite e acessar a consulta compartilhada.

Pré-condições
Usuário autenticado
Convite válido enviado ao usuário
Consulta existente

Dados de entrada
Usuário: Autorizado
Convite: Válido
Ação: Aceitar convite

Passos
Acessar o convite recebido
Aceitar o convite
Tentar acessar a consulta compartilhada

Resultado
O sistema deve permitir o acesso à consulta após a aceitação do convite.

Resultado ·
[X] Aprovado [ ] Reprovado [ ] Pendente