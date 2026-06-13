<html>
<body>
<!--StartFragment--><html><head></head><body><h1>1. Criação de Agendamento</h1><h2>Implementação no Postman</h2><pre><code class="language-http">POST http://localhost:8080/api/v1/appointments
</code></pre><h3>Configuração padrão da requisição</h3><h4>Headers</h4>
Key | Value
-- | --
Content-Type | application/json

<h4>Autenticação</h4><p>Bearer Token (Requer token JWT válido do utilizador logado).</p><hr><h2>Caso de Teste 01 — Horário final anterior ao horário inicial</h2><h3>Body (Request)</h3><pre><code class="language-json">{
  "title": "Consulta Atualizada",
  "specialty": "Dermatologia",
  "location": "Hospital Regional",
  "start_time": "2026-11-10T15:00:00Z",
  "end_time": "2026-11-10T14:00:00Z"
}
</code></pre><h3>Testes (Postman - Tests)</h3><pre><code class="language-javascript">pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de horário inválido", function () {
    var json = pm.response.json();

    pm.expect(json.error).to.eql("o horário de término deve ser posterior ao horário de início");
});
</code></pre><hr><h2>Caso de Teste 02 — Atualização gerando conflito de horário</h2><h3>Body (Request)</h3><pre><code class="language-json">{
  "title": "Consulta Atualizada",
  "specialty": "Neurologia",
  "location": "Hospital Regional",
  "start_time": "2026-11-10T09:30:00Z",
  "end_time": "2026-11-10T10:30:00Z"
}
</code></pre><h3>Testes (Postman - Tests)</h3><pre><code class="language-javascript">pm.test("Status code deve ser 409", function () {
    pm.response.to.have.status(409);
});

pm.test("Mensagem de conflito", function () {
    var json = pm.response.json();

    pm.expect(json.error).to.eql("já existe um compromisso agendado para este horário no perfil do paciente");
});
</code></pre><hr><h2>Caso de Teste 03 — Alteração de local do atendimento com sucesso</h2><h3>Body (Request)</h3><pre><code class="language-json">{
  "title": "Consulta Cardiologista",
  "specialty": "Cardiologia",
  "location": "Hospital Universitário",
  "start_time": "2026-11-10T18:00:00Z",
  "end_time": "2026-11-10T19:00:00Z"
}
</code></pre><h3>Testes (Postman - Tests)</h3><pre><code class="language-javascript">pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Mensagem de atualização realizada", function () {
    var json = pm.response.json();

    pm.expect(json.message).to.eql("Agendamento atualizado com sucesso");
});
</code></pre></body></html><!--EndFragment-->
</body>
</html>