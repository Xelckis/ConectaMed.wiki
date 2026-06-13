<html>
<body>
<!--StartFragment--><html><head></head><body><h1> Ambiente de Testes</h1>
Item | Valor
-- | --
Ferramenta | Robot Framework
Biblioteca | SeleniumLibrary
Navegador | Google Chrome
Ambiente | Localhost
URL | http://localhost:5173/appointments
Data de execução | 12/06/2026

<h1> Comando de Execução Utilizado</h1><pre><code class="language-bash">robot cadastro_agendamento.robot
robot atualizacao_agendamento.robot
</code></pre><h1>📌 Conclusão</h1><p>Os testes automatizados executados com Robot Framework validaram com sucesso os principais fluxos relacionados ao gerenciamento de agendamentos médicos.</p><p>Foram verificados cenários de:</p><ul><li><p>Criação de agendamentos com dados válidos;</p></li><li><p>Validação de horários inconsistentes;</p></li><li><p>Prevenção de conflitos de agenda;</p></li><li><p>Controle de permissões de edição;</p></li><li><p>Atualização de registros existentes.</p></li></ul><p>Todos os casos de teste executados apresentaram comportamento compatível com as regras de negócio definidas para o sistema, resultando em 100% de aprovação nos cenários planejados.</p></body></html><!--EndFragment-->
</body>
</html>