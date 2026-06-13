# (Orivaldo Cruvinel) Relatorio de Execucao de Testes - API Login de Usuario

## Endpoint testado

`POST /api/v1/users/login`

## Ambiente de testes

| Item | Valor |
|---|---|
| Ferramenta | Postman |
| Ambiente | Localhost |
| Base URL | `http://localhost:8080` |
| Data de execucao | 12/06/2026 |

## Casos de teste e evidencias

| Caso | Resultado esperado | Resultado obtido | Status |
|---|---|---|---|
| CT-API-ORIVALDO-05 - Login com email invalido | `400 Bad Request` | Requisicao nao enviada porque a API local estava indisponivel | Falha de ambiente |
| CT-API-ORIVALDO-06 - Login sem senha | `400 Bad Request` | Requisicao nao enviada porque a API local estava indisponivel | Falha de ambiente |
| CT-API-ORIVALDO-07 - Login com credenciais invalidas | `401 Unauthorized` | Requisicao nao enviada porque a API local estava indisponivel | Falha de ambiente |
| CT-API-ORIVALDO-08 - Login com credenciais validas | `200 OK` | Requisicao nao enviada porque a API local estava indisponivel | Falha de ambiente |

## Evidencia da falha

Ao tentar acessar a API em `http://127.0.0.1:8080/ping`, o ambiente retornou falha de conexao:

```text
API_FAIL Impossivel conectar-se ao servidor remoto
```

No Postman, a falha equivalente aparece como impossibilidade de obter resposta do servidor local, por exemplo:

```text
Could not get response
connect ECONNREFUSED 127.0.0.1:8080
```

## Resumo

| Total | Aprovados | Reprovados | Pendentes |
|---|---:|---:|---:|
| 4 | 0 | 4 | 0 |

## Conclusao

Os testes foram modelados e implementados na colecao Postman, mas a execucao no ambiente local falhou porque a API nao estava ativa em `localhost:8080`. Para repetir a execucao, e necessario iniciar o backend antes de rodar a colecao.
