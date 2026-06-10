# Modelagem de Teste de Interface de Usuário

## Objetivo
Modelar o teste de interface de usuário para validar os fluxos de autenticação e cadastro do frontend do ConectaMed.

## Técnica aplicada
- Técnica principal: **modelagem de cenários de uso**
- Técnica de desenho: **particionamento de equivalência** + **análise de casos de borda**
- Motivação: cada campo de formulário pode aceitar valores válidos e inválidos, assim definimos cenários que cobrem os estados primários da interface.

## Escopo do teste
- Tela de login: (`/login`)
- Tela de cadastro: (`/signup`)

## Casos de teste modelados

### CT-GUSTAVO-01 — Login com campos vazios
- Pré-condição: o usuário acessa `/login`
- Entrada:
  - email: vazio
  - senha: vazio
- Ação:
  - clicar em `Entrar`
- Resultado esperado:
  - mensagem de erro: `Por favor, preencha todos os campos`

### CT-GUSTAVO-02 — Navegar de login para cadastro
- Pré-condição: o usuário acessa `/login`
- Ação:
  - clicar no link `Criar conta`
- Resultado esperado:
  - página de cadastro exibida
  - texto visível: `Criar sua conta`

### CT-GUSTAVO-03 — Cadastro com senha inválida
- Pré-condição: o usuário acessa `/signup`
- Entrada:
  - nome: `Gustavo Teste`
  - email: `gustavo.teste@example.com`
  - senha: `Abc123` (inferior ao requisito mínimo de 8 caracteres / não atende requisitos)
  - confirmar senha: `Abc123`
- Ação:
  - clicar em `Criar conta`
- Resultado esperado:
  - mensagem de erro: `A senha não atende aos requisitos mínimos`

### CT-GUSTAVO-04 — Navegar de cadastro para login
- Pré-condição: o usuário acessa `/signup`
- Ação:
  - clicar no link `Já tenho conta`
- Resultado esperado:
  - página de login exibida
  - texto visível: `Entrar na sua conta`

## Dados e particionamento
- Equivalência de email:
  - válido: `gustavo.teste@example.com`
  - inválido: não testado neste conjunto, mas seria outra partição
- Equivalência de senha:
  - válido: atende requisitos (8+ chars, maiúscula, minúscula, número)
  - inválido: `Abc123` (não atende requisito de tamanho ou política)
- Estados da interface:
  - formulário carregado
  - mensagem de erro exibida
  - navegação entre telas

## Observações
- O teste foi modelado para validar comportamento da UI independentemente do backend.
- A modelagem combina fluxo de usuário com verificação de mensagens exibidas na tela.