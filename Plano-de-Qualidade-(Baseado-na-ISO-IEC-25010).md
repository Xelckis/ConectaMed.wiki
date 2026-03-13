# 1. Identificação dos Atributos Relevantes e Justificativas

Para o contexto de um aplicativo de agendamentos médicos compartilhado, nem todos os atributos da ISO 25010 têm o mesmo peso. Focaremos nos quatro atributos mais críticos para o sucesso da aplicação:

- Segurança (Security): O sistema lida com dados pessoais e rotinas de saúde. É fundamental garantir que apenas usuários autorizados (Rede de Apoio ou ADM) acessem, alterem ou excluam os agendamentos.

- Usabilidade (Usability): Como o público-alvo inclui familiares e cuidadores de diversas faixas etárias, a interface deve ser intuitiva, minimizando erros de operação e facilitando o aprendizado.

- Confiabilidade (Reliability): A rede de apoio confia no aplicativo para não perder consultas. O sistema deve estar disponível e não apresentar falhas ao recuperar o histórico ou validar conflitos de horários.

- Eficiência de Desempenho (Performance Efficiency): O tempo de resposta para carregar a agenda e salvar novos compromissos deve ser rápido o suficiente para não frustrar o usuário durante o uso cotidiano.

# 2. Metas Quantitativas e Critérios Mensuráveis

Atributo ISO 25010 | Métrica Utilizada | Meta Quantitativa (Índice Pretendido)
-- | -- | --
Segurança | Taxa de vulnerabilidades críticas no código | 0 vulnerabilidades críticas ou altas.
Segurança | Cobertura de testes em rotas de autenticação/autorização | Mínimo de 90% de cobertura.
Usabilidade | Índice de Acessibilidade Web | Pontuação mínima de 90/100.
Confiabilidade | Taxa de sucesso nas requisições da API (Backend) | 99% de respostas sem erro (Status 2xx).
Eficiência | Tempo de resposta da API para listagem de agendamentos | Menor que 300 milissegundos (em 95% das requests).
Eficiência | Tempo de carregamento da interface (First Contentful Paint) | Menor que 2.5 segundos.

# 3. Metodologia de Validação e Ferramentas de Medição (Escopo do Projeto)

Para validar o índice obtido no contexto da disciplina, utilizaremos validações automatizadas e ferramentas de análise estática de código.

- Validação de Segurança e Confiabilidade (Backend): O código escrito em linguagens focadas em performance e concorrência, como Go, será avaliado utilizando ferramentas nativas. Usaremos o go test -cover para aferir a cobertura de testes unitários nas regras de negócio (validação de conflitos e permissões de edição). Para análise estática de segurança, será utilizado o gosec para escanear o código em busca de vulnerabilidades comuns.

- Validação de Usabilidade e Eficiência (Frontend): A interface será avaliada utilizando o Lighthouse (ferramenta integrada ao Google Chrome). Ele gerará relatórios automatizados auditando o tempo de carregamento da página e as diretrizes de acessibilidade (contraste, tamanho de fontes, tags semânticas).

- Procedimento de Medição: As medições serão executadas localmente pelos desenvolvedores antes de cada commit principal e documentadas em relatórios quinzenais para acompanhamento da evolução dos índices.

# 4. Validação da Qualidade em um Cenário Profissional (Fora do Escopo Acadêmico)

Embora o plano acima seja viável para o laboratório da disciplina, um ambiente profissional exigiria métodos de medição e validação mais robustos e custosos. Em um cenário real de mercado, aplicaríamos as seguintes práticas:

- Testes de Invasão (Penetration Testing): Contratação de uma equipe externa de Red Team para realizar ataques simulados contra a infraestrutura e o aplicativo, validando a segurança contra vazamento de dados médicos na prática.

- Testes de Carga e Estresse Distribuídos: Utilização de ferramentas para simular milhares de cuidadores acessando e modificando agendas simultaneamente, medindo o ponto de quebra do servidor sob alto tráfego.

- Monitoramento de Usuários Reais (RUM - Real User Monitoring): Implementação de ferramentas para medir a eficiência de desempenho e a confiabilidade diretamente nos dispositivos reais dos usuários finais, coletando logs de travamentos (crashes) invisíveis nos testes de laboratório.

- Testes de Usabilidade com Usuários Finais: Condução de sessões gravadas e medição de mapa de calor com cuidadores reais tentando executar tarefas específicas no aplicativo (ex: reagendar uma consulta), medindo o tempo gasto e a taxa de sucesso ou desistência sem auxílio técnico.

