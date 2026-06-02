# Implementação do Teste no Postman (Gustavo Pinto Braz de Lima)

## Objetivo

Automatizar a validação do endpoint de login da API ConectaMed utilizando Postman.

## Requisição

Método: POST

URL:

http://localhost:8080/api/v1/users/login

## Body

```json
{
  "email": "teste@conectamed.com",
  "password": "123456"
}
```

## Script da Aba Tests

```javascript
pm.test("Status Code é 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Retorna token JWT", function () {
    const response = pm.response.json();
    pm.expect(response.token).to.exist;
});

pm.test("Tempo de resposta inferior a 2 segundos", function () {
    pm.expect(pm.response.responseTime).to.be.below(2000);
});
```

## Evidências Esperadas

* Retorno HTTP 200
* Campo token presente na resposta
* Tempo de resposta aceitável

## Ferramenta Utilizada

Postman v11+

## Resultado Esperado

Todos os testes devem ser aprovados com sucesso.
