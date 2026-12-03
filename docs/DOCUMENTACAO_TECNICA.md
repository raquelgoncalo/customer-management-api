# Documentação técnica

[Voltar ao README](../README.md)

## Como organizei o código

| Arquivo ou pasta | O que fica ali |
| --- | --- |
| `main.py` | Criação da aplicação FastAPI, registro dos routers e rota `GET /`. |
| `app/database.py` | Configuração do SQLAlchemy e abertura da sessão do banco por requisição. |
| `app/models/` | Modelos SQLAlchemy que representam as tabelas. |
| `app/schemas/` | Modelos Pydantic usados para validar entradas e definir respostas. |
| `app/routes/auth.py` | Cadastro de usuários e login. |
| `app/routes/customers.py` | Cadastro, listagem, consulta, edição e exclusão de clientes. |
| `app/security/` | Hash e verificação de senhas, emissão do JWT e identificação do usuário autenticado. |

## Banco de dados

| Tabela | Campos | Regras desta versão |
| --- | --- | --- |
| `users` | `id`, `name`, `email`, `hashed_password`, `is_active`, `created_at` | E-mail único. A conta nasce ativa. O hash da senha fica no banco e não faz parte da resposta de cadastro. |
| `customers` | `id`, `name`, `email`, `phone`, `company`, `created_at` | E-mail único em toda a tabela. Telefone e empresa são opcionais. |

A data de criação é preenchida pelo banco. Nesta versão, as tabelas ainda não têm um relacionamento de propriedade entre usuário e cliente.

| Variável | Uso | Padrão na aplicação |
| --- | --- | --- |
| `DATABASE_URL` | Conexão com o PostgreSQL pelo driver `psycopg`. | Obrigatória |
| `JWT_SECRET_KEY` | Chave usada para assinar e validar os tokens. | Obrigatória |
| `JWT_ALGORITHM` | Algoritmo de assinatura. | `HS256` |
| `JWT_ACCESS_TOKEN_EXPIRE_MINUTES` | Duração do token, em minutos. | `30` |

## Autenticação

No cadastro, valido o nome, o e-mail e a senha. O nome precisa ter de 2 a 120 caracteres e a senha de 8 a 128. A senha é armazenada como hash Argon2. No login, a API verifica a senha e se a conta está ativa antes de gerar o token. O JWT leva o ID do usuário em `sub` e a expiração em `exp`.

A cada requisição a `/customers`, a API valida o token, busca a conta no banco e verifica se ela continua ativa. As operações de clientes usam uma base compartilhada nesta versão.

## Exemplos de requisição

Os corpos abaixo usam JSON e dados fictícios. O [README](../README.md#como-testar-no-swagger) mostra a ordem para usar o Swagger.

### Cadastro de usuário

`POST /auth/register`

```json
{
  "name": "Pessoa de Teste",
  "email": "usuario.demo@example.com",
  "password": "SenhaFicticia#2026"
}
```

Retorna `201` com `id`, `name`, `email`, `is_active` e `created_at`.

### Login

`POST /auth/login`

```json
{
  "email": "usuario.demo@example.com",
  "password": "SenhaFicticia#2026"
}
```

Retorna `200` com `access_token` e `token_type` igual a `bearer`. Em outras ferramentas, envie o token no cabeçalho `Authorization: Bearer <access_token>`.

### Cadastro de cliente

`POST /customers`

```json
{
  "name": "Cliente de Teste",
  "email": "cliente.demo@example.com",
  "phone": "00000000000",
  "company": "Empresa Exemplo"
}
```

Retorna `201` com o cliente registrado, incluindo `id` e `created_at`. A listagem em `GET /customers` retorna um array ordenado por ID.

### Edição de cliente

`PUT /customers/{customer_id}`

```json
{
  "company": "Empresa Atualizada"
}
```

Nesta versão, envio somente os campos que quero alterar. Os campos omitidos mantêm o valor atual. Para limpar `phone` ou `company`, envie `null` no campo correspondente. Use valores válidos para `name` e `email` quando quiser alterá-los.

### Exclusão

`DELETE /customers/{customer_id}` retorna `204` sem corpo quando a exclusão ocorre.

## Respostas esperadas

| HTTP | Quando esperar |
| --- | --- |
| `401` | Credenciais inválidas no login ou falha na autenticação de uma rota protegida. |
| `403` | Conta inativa. |
| `404` | Cliente inexistente nas operações por ID. |
| `409` | E-mail duplicado identificado na verificação da rota de cadastro ou de edição. |
| `422` | Dados fora do formato esperado pelo schema, como um e-mail inválido. |

## Roteiro de testes manuais

Use um banco de desenvolvimento e abra o Swagger.

1. Abra `GET /` e confira o retorno `status: online`. Essa rota verifica a resposta da aplicação.
2. Cadastre um usuário e repita o cadastro com o mesmo e-mail para conferir o `409`.
3. Tente fazer login com uma senha incorreta. Em seguida faça login com a senha correta, copie o token e autorize o Swagger.
4. Cadastre um cliente, consulte pelo ID, atualize a empresa e confira a mudança na listagem.
5. Faça um cadastro de teste com e-mail inválido e confira o `422`.
6. Exclua o cliente de teste, confira o retorno `204` e confirme que a próxima consulta pelo ID retorna `404`.

O ZIP desta versão não inclui uma suíte automatizada. Os primeiros testes que pretendo adicionar estão no [checklist](CHECKLIST_MELHORIAS.md).
