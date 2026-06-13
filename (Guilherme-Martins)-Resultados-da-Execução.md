# 🧪 Ambiente de Testes

| Item | Valor |
|------|------|
| Ferramenta | Robot Framework |
| Biblioteca | SeleniumLibrary |
| Navegador | Google Chrome |
| Ambiente | Localhost |
| URL | http://localhost:5173/login e http://localhost:5173/dashboard |
| Data de execução | 12/06/2026 |

---

# 📊 Evidências dos Casos de Teste — Login

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|------|---------------------|------------------|--------|
| CT01 — Login válido | Acesso liberado ao sistema | Acesso liberado ao sistema | Aprovado |
| CT02 — Campos obrigatórios | Mensagem de erro de campos obrigatórios | Mensagem de erro de campos obrigatórios | Aprovado |
| CT03 — Email inválido | Email inválido | Email inválido | Aprovado |
| CT04 — Senha inválida | Senha inválida | Senha inválida | Aprovado |

---

# 📊 Evidências dos Casos de Teste — Dashboard

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|------|---------------------|------------------|--------|
| CT01 — Listar pacientes | Lista de pacientes exibida | Lista de pacientes exibida | Aprovado |
| CT02 — Lista vazia | Mensagem de lista vazia | Mensagem de lista vazia | Aprovado |
| CT03 — Usuário não autenticado | Redirecionamento para login | Redirecionamento para login | Aprovado |

---

# 📁 Arquivos de Evidência da Execução

Os arquivos abaixo foram gerados automaticamente pelo Robot Framework após a execução dos testes:

| Arquivo | Descrição | Link |
|----------|----------|------|
| report.html | Resumo executivo da execução dos testes | Abrir report.html |
| log.html | Log detalhado da execução dos testes | Abrir log.html |
| output.xml | Resultado bruto da execução dos testes | Abrir output.xml |

---

# ▶️ Comando de Execução Utilizado

```bash
robot login.robot
robot dashboard.robot
