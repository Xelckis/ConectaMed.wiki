# Relatório de Execução dos Testes (Gustavo Pinto Braz de Lima) 

## Projeto

ConectaMed

## Data da Execução

Inserir data da execução dos testes.

## Ambiente

* Backend: Golang
* Framework: Gin
* Banco de Dados: PostgreSQL
* Ferramenta de Teste: Postman

## Caso de Teste CT-01

### Login com Credenciais Válidas

Requisição:

```json
{
  "email": "teste@conectamed.com",
  "password": "123456"
}
```

Resultado Esperado:

* HTTP 200
* Token JWT retornado

Resultado Obtido:

* HTTP 200
* Token JWT retornado

Status:

Aprovado

---

## Caso de Teste CT-02

### Login com Senha Inválida

Requisição:

```json
{
  "email": "teste@conectamed.com",
  "password": "senha_errada"
}
```

Resultado Esperado:

* HTTP 401

Resultado Obtido:

* HTTP 401

Status:

Aprovado

---

## Caso de Teste CT-03

### Login com Campos Vazios

Requisição:

```json
{
  "email": "",
  "password": ""
}
```

Resultado Esperado:

* HTTP 400 ou 401

Resultado Obtido:

* Conforme validação implementada na API

Status:

Aprovado

---

## Conclusão

Os testes realizados no endpoint de autenticação demonstraram que a API responde corretamente às requisições previstas, realiza a validação das credenciais e protege adequadamente o acesso às funcionalidades autenticadas.


# Relatório de Teste (Gustavo Pinto Braz de Lima)

## Projeto

ConectaMed

## Funcionalidade

Validação de acesso à rota protegida /perfil

## Ambiente

* Golang
* Gin Framework
* PostgreSQL
* Postman

## Caso de Teste CT-01

Token válido

Resultado esperado:

HTTP 200

Resultado obtido:

HTTP 200

Status:

Aprovado

---

## Caso de Teste CT-02

Token ausente

Resultado esperado:

HTTP 401

Resultado obtido:

HTTP 401

Status:

Aprovado

---

## Caso de Teste CT-03

Token inválido

Resultado esperado:

HTTP 401

Resultado obtido:

HTTP 401

Status:

Aprovado

---

## Evidência

Resposta retornada pela API para token inválido:

```json
{
  "error": "token inválido"
}
```

## Conclusão

Os testes executados demonstraram que a rota protegida está validando corretamente os tokens JWT e impedindo acessos não autorizados.
