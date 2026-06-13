<html>
<body>
<!--StartFragment--><html><head></head><body><h1>1. Cadastro de Agendamento</h1><h2>Endpoint</h2><p>POST /api/v1/appointments</p><h2>Técnica Utilizada</h2><p>Particionamento de Equivalência</p><h2>Partições de Equivalência — Criação de Agendamento</h2>
Índice | Partição | Descrição | Resultado Esperado
-- | -- | -- | --
P1 | Horário inconsistente | Horário final igual ao horário inicial | O horário de término deve ser posterior ao horário de início
P2 | Sobreposição de agenda | Existe outro compromisso no mesmo período | Já existe um compromisso agendado para este horário no perfil do paciente
P3 | Dados válidos | Horário válido e sem conflitos | Status 201 Created

<h2>Casos de Teste</h2><h3>CT01 — Atualização Realizada com Sucesso</h3><p><strong>Pré-condição:</strong> usuário possui permissão para editar o agendamento.</p><pre><code class="language-json">{
  "title": "Consulta Endocrinológica Atualizada",
  "specialty": "Endocrinologia",
  "location": "Hospital Santa Luzia",
  "start_time": "2026-07-15T15:00:00Z",
  "end_time": "2026-07-15T16:00:00Z"
}
</code></pre><h4>Resultado Esperado</h4><pre><code class="language-text">Agendamento atualizado com sucesso
</code></pre><hr><h3>CT02 — Tentativa de Atualização Sem Permissão</h3><p><strong>Pré-condição:</strong> usuário não é criador do agendamento, não possui autorização explícita e não é administrador.</p><pre><code class="language-json">{
  "title": "Consulta Alterada",
  "specialty": "Cardiologia",
  "location": "Hospital Anchieta",
  "start_time": "2026-07-15T15:00:00Z",
  "end_time": "2026-07-15T16:00:00Z"
}
</code></pre><h4>Resultado Esperado</h4><pre><code class="language-text">você não tem permissão para modificar este evento
</code></pre><hr><h3>CT03 — Atualização com Horário Inválido</h3><p><strong>Pré-condição:</strong> usuário possui permissão de edição.</p><pre><code class="language-json">{
  "title": "Consulta Neurológica",
  "specialty": "Neurologia",
  "location": "Hospital Santa Marta",
  "start_time": "2026-07-15T17:00:00Z",
  "end_time": "2026-07-15T16:00:00Z"
}
</code></pre><h4>Resultado Esperado</h4><pre><code class="language-text">o horário de término deve ser posterior ao horário de início
</code></pre><hr><h3>CT04 — Atualização com Conflito de Agenda</h3><p><strong>Pré-condição:</strong> existe um compromisso registrado entre 18:00 e 19:00 para o mesmo paciente.</p><pre><code class="language-json">{
  "title": "Consulta Ortopédica",
  "specialty": "Ortopedia",
  "location": "Hospital de Base",
  "start_time": "2026-07-15T18:30:00Z",
  "end_time": "2026-07-15T19:30:00Z"
}
</code></pre><h4>Resultado Esperado</h4><pre><code class="language-text">já existe um compromisso agendado para este horário no perfil do paciente
</code></pre><h1>Requisitos Relacionados</h1><ul><li><p>RF01 — Cadastro de Agendamento Médico</p></li><li><p>RF02 — Validação de Conflito de Agenda</p></li><li><p>RF03 — Configuração de Permissões do Agendamento</p></li><li><p>RF04 — Validação de Privilégios e Autorização</p></li><li><p>RdN02 — Prevenção de Conflitos de Rotina</p></li><li><p>RdN04 — Controle de Permissão por Agendamento</p></li><li><p>RdN05 — Privilégio de Escrita do Administrador</p></li></ul></body></html><!--EndFragment-->
</body>
</html>