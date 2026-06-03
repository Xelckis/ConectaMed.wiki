📌 Análise e Controle de Risco de Produto (Arthur Welter de Souza Moraes)

***

📊 Tabela FMEA
<html>
<body>
<!--StartFragment--><html><head></head><body>
ID | Função do Produto | Modo de Falha | Efeito da Falha | Causa Raiz | S | O | D | RPN | Ação Recomendada
-- | -- | -- | -- | -- | -- | -- | -- | -- | --
F11 | Autenticação e Segurança de Dados. | Backend aceita caracteres especiais inesperados em campos de texto (Vulnerabilidade a SQL/NoSQL Injection). | Vazamento de dados confidenciais de pacientes ou corrupção total das tabelas do banco. | Ausência de sanitização de inputs e falta de queries parametrizadas na API em Go. | 9 | 2 | 5 | 90 | Implementar testes de segurança e invasão de API (Penetration Tests) focados em injeção de scripts (TF11).
F12 | Gerenciamento de Pacientes e Redes de Apoio. | Exclusão de um paciente deixa registros de agendamentos órfãos e inconsistentes no banco. | Falha de integridade referencial; quebra de relatórios e erros inesperados (500 Internal Error) ao listar agendas vazias. | Falha na configuração de restrições de chaves estrangeiras (FOREIGN KEY) ou falta de deleção em cascata/soft delete. | 7 | 3 | 4 | 84 | Executar testes de integração simulando a remoção de entidades vinculadas e checando a integridade do BD (TF12).
F13 | Atualização Simultânea de Agendamentos. | Dois cuidadores editam a mesma consulta ao mesmo tempo e o sistema salva informações sobrepostas (Race Condition). | Perda de dados de uma das alterações sem que o usuário saiba que sua alteração foi sobrescrita. | Falha de concorrência no backend; ausência de travas otimistas ou pessimistas (locks) no banco de dados. | 6 | 4 | 6 | 144 | Implementar testes de estresse concorrentes simulando requisições paralelas idênticas no mesmo milissegundo (TF13).
F14 | Validação de Entrada no Backend. | API aceita payloads nulos ou tipos de dados incompatíveis no corpo da requisição (ex: string no lugar de int). | Quebra de execução do servidor (panic ou crash do backend em Go), derrubando a API para os demais usuários. | Ausência de um middleware de validação robusto de esquemas JSON no servidor. | 8 | 3 | 5 | 120 | Desenvolver testes de mutação de payload e fuzzing de API enviando payloads corrompidos para os endpoints (TF14).
F15 | Consistência da Interface do Usuário (UI). | Frontend não intercepta ou falha ao tratar erros 5xx retornados pela API. | Tela do aplicativo congela, exibe uma página em branco (crash) ou entra em loop infinito, forçando o fechamento do app. | Ausência de um componente de tratamento global de exceções (Error Boundary) no React. | 6 | 4 | 5 | 120 | Aplicar testes de componente simulando respostas de erro de servidor via Mock Service Worker no frontend (TF15).

</body></html><!--EndFragment-->
</body>
</html>

***

📈 Matriz FMEA — Severidade × Ocorrência Atualizada
<html>
<body>
<!--StartFragment--><html><head></head><body>
Zona | Critério | Modos de Falha
-- | -- | --
🔴 Alto risco | $S \ge 7$ ou $O \ge 7$ | F1, F2, F3, F6, F9, F11, F12, F14
🟡 Médio risco | S entre 4–6 e O entre 4–6 | F4, F5, F7, F8, F10, F13, F15
🟢 Baixo risco | $S \le 3$ e $O \le 3$ | —

</body></html><!--EndFragment-->
</body>
</html>

***

🎯 Prioridade de tratamento atualizada do grupo (Ordenado por RPN):
F2 (192) > F3 (189) > F1 (175) > F13 (144) > F9 (135) > F8 (125) > F14 (120) = F15 (120) > F7 (108) > F6 (105) > F4 (100) > F5 (90) = F11 (90) > F12 (84) > F10 (80).

***
