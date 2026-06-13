# (Orivaldo Cruvinel) Modelagem de Teste de API - Cadastro de Usuario

## Endpoint

`POST /api/v1/users/register`

## Tecnica utilizada

Particionamento de Equivalencia.

O endpoint de cadastro possui tres campos principais (`name`, `email` e `password`). As entradas foram divididas em classes validas e invalidas para verificar as regras de obrigatoriedade, formato de email e tamanho minimo da senha.

## Particoes de equivalencia

| Indice | Particao | Descricao | Resultado esperado |
|---|---|---|---|
| P1 | Nome invalido | Campo `name` vazio ou ausente | `400 Bad Request` com mensagem de dados invalidos |
| P2 | Email invalido | Campo `email` fora do formato de email | `400 Bad Request` com mensagem de dados invalidos |
| P3 | Senha invalida | Campo `password` com menos de 6 caracteres | `400 Bad Request` com mensagem de dados invalidos |
| P4 | Dados validos | Nome preenchido, email valido e senha com 6 ou mais caracteres | `201 Created` com usuario criado |

## Casos de teste

### CT-API-ORIVALDO-01 - Particao P1: cadastro sem nome

```json
{
  "name": "",
  "email": "orivaldo.sem.nome@teste.com",
  "password": "Senha123"
}
```

Resultado esperado: `400 Bad Request`.

### CT-API-ORIVALDO-02 - Particao P2: cadastro com email invalido

```json
{
  "name": "Orivaldo Cruvinel",
  "email": "orivaldo.email.invalido",
  "password": "Senha123"
}
```

Resultado esperado: `400 Bad Request`.

### CT-API-ORIVALDO-03 - Particao P3: cadastro com senha curta

```json
{
  "name": "Orivaldo Cruvinel",
  "email": "orivaldo.senha.curta@teste.com",
  "password": "123"
}
```

Resultado esperado: `400 Bad Request`.

### CT-API-ORIVALDO-04 - Particao P4: cadastro com dados validos

```json
{
  "name": "Orivaldo Cruvinel",
  "email": "orivaldo_{{timestamp}}@teste.com",
  "password": "Senha123"
}
```

Resultado esperado: `201 Created` e corpo da resposta contendo `message` e `user`.

