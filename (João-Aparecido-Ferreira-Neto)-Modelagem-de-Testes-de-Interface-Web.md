<html>
<body>
<!--StartFragment--><html><head></head><body><h1> Interface 1: Cadastro de Agendamento</h1><h2>Tabela de Decisão</h2>
Condição / Regra | CT01
-- | --
R1 — Horário de início preenchido | S
R2 — Horário de término preenchido | S
R3 — Horário final posterior ao inicial | S
R4 — Não existe conflito de horário | S
Resultado esperado | Agendamento criado com sucesso

<p><strong>Resultado esperado:</strong></p><p>Mensagem informando que já existe um compromisso agendado para este horário no perfil do paciente.</p><hr><h1>📌 Conclusão</h1><p>A modelagem apresentada valida dois fluxos principais do sistema de Agendamentos Médicos:</p><ul><li><p>Cadastro de Agendamentos.</p></li><li><p>Atualização de Agendamentos.</p></li></ul><p>A técnica de Tabela de Decisão foi aplicada para garantir cobertura dos cenários de sucesso, validação de horários, conflitos de agenda e controle de permissões, assegurando maior confiabilidade nos testes funcionais da aplicação.</p></body></html><!--EndFragment-->
</body>
</html>