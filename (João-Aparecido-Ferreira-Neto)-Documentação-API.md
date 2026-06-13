<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Documentação da API — Exclusão de Agendamento</h1><h2>Endpoint</h2><p>DELETE /api/v1/appointments/:id</p><h2>Descrição</h2><p>Responsável por excluir um agendamento médico existente, validando permissões de acesso e existência do registro informado.</p><h2>Requisição</h2><h3>Headers</h3><pre><code class="language-http">Content-Type: application/json
Authorization: Bearer &lt;token_jwt&gt;
</code></pre><h3>Parâmetros</h3>
Campo | Tipo | Obrigatório | Descrição
-- | -- | -- | --
id | string | Sim | Identificador único do agendamento

<h2>Respostas</h2><h3>200 — Consulta realizada com sucesso</h3><pre><code class="language-json">{
  "id": "f8a9b1c2",
  "patient_id": "550e8400",
  "title": "Consulta Cardiologista",
  "specialty": "Cardiologia",
  "location": "Hospital Regional",
  "start_time": "2026-10-15T16:00:00Z",
  "end_time": "2026-10-15T17:00:00Z",
  "status": "SCHEDULED"
}
</code></pre><h3>404 — Agendamento não encontrado</h3><pre><code class="language-json">{
  "error": "agendamento não encontrado"
}
</code></pre><hr><h1>Documentação da API — Listagem de Agendamentos</h1><h2>Endpoint</h2><p>GET /api/v1/appointments</p><h2>Descrição</h2><p>Responsável por listar todos os agendamentos associados ao usuário autenticado.</p><h2>Requisição</h2><h3>Headers</h3><pre><code class="language-http">Authorization: Bearer &lt;token_jwt&gt;
</code></pre><h2>Respostas</h2><h3>200 — Lista retornada com sucesso</h3><pre><code class="language-json">[
  {
    "id": "f8a9b1c2",
    "title": "Consulta Cardiologista",
    "specialty": "Cardiologia",
    "location": "Hospital Regional",
    "start_time": "2026-10-15T16:00:00Z",
    "end_time": "2026-10-15T17:00:00Z",
    "status": "SCHEDULED"
  }
]
</code></pre><h3>401 — Usuário não autenticado</h3><pre><code class="language-json">{
  "error": "token inválido ou expirado"
}
</code></pre></body></html><!--EndFragment-->
</body>
</html>