# Customer Management API

<img width="1920" height="2008" alt="image" src="https://github.com/user-attachments/assets/48b35f3a-0403-4054-8260-29051bacabfc" />

Desenvolvi esta API REST para praticar um fluxo completo de backend: cadastrar um usuário, fazer login e gerenciar clientes em um banco PostgreSQL. Usei FastAPI para criar as rotas e o Swagger para mostrar como testar cada operação.

## O que a API faz

- Cadastra usuários e autentica o login com JWT.
- Usa Argon2 para gerar o hash das senhas.
- Permite cadastrar, listar, consultar, atualizar e excluir clientes após o login.
- Valida os dados com Pydantic e retorna conflito quando encontra um e-mail já cadastrado na mesma tabela.
- Salva os dados no PostgreSQL com SQLAlchemy.

Nesta versão, os clientes ficam em uma base compartilhada entre os usuários autenticados. Estou planejando vincular cada cliente à conta que o cadastrou. Para demonstrar o projeto, use dados fictícios.

## Como rodar no Windows

Você precisa de Git, Python e um banco PostgreSQL para desenvolvimento. Prepare um banco vazio ao qual seu usuário tenha permissão de criação de tabelas.

### 1. Baixe o projeto e instale as dependências

```powershell
git clone https://github.com/raquelgoncalo/customer-management-api.git
cd customer-management-api
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

Usei o caminho do Python da própria `.venv` nos comandos para poder rodar pelo PowerShell sem precisar ativar o ambiente virtual.

### 2. Configure o ambiente

```powershell
Copy-Item .env.example .env
.\.venv\Scripts\python.exe -c "import secrets; print(secrets.token_urlsafe(32))"
```

Abra o `.env`, preencha a conexão do seu banco em `DATABASE_URL` e cole a chave gerada em `JWT_SECRET_KEY`. O modelo da configuração está no [arquivo de exemplo](.env.example). Deixe o `.env` apenas no seu ambiente.

### 3. Crie as tabelas e inicie a API

Para um banco vazio, crie as tabelas com os modelos do projeto antes de iniciar a API.

```powershell
.\.venv\Scripts\python.exe -c "import main; from app.database import Base, engine; Base.metadata.create_all(engine)"
.\.venv\Scripts\python.exe -m uvicorn main:app --reload
```

Abra o [Swagger local](http://127.0.0.1:8000/docs). Se quiser consultar a demonstração publicada no projeto, use o [Swagger no Render](https://customer-management-api-9yft.onrender.com/docs).

## Como testar no Swagger

1. Abra `POST /auth/register` e cadastre um usuário fictício com `name`, `email` e `password`.
2. No `POST /auth/login`, envie o e-mail e a senha e copie o `access_token` da resposta.
3. Clique em **Authorize** e cole somente o token. O Swagger monta o cabeçalho Bearer.
4. Use `POST /customers` para cadastrar um cliente fictício. Depois, use `GET /customers` para ver a lista.
5. Use o `id` retornado para consultar, editar ou excluir o cliente de teste.

## Rotas

| Método | Caminho | Bearer | Sucesso |
| --- | --- | --- | --- |
| GET | `/` | — | `200` |
| POST | `/auth/register` | — | `201` |
| POST | `/auth/login` | — | `200` |
| POST | `/customers` | Sim | `201` |
| GET | `/customers` | Sim | `200` |
| GET | `/customers/{customer_id}` | Sim | `200` |
| PUT | `/customers/{customer_id}` | Sim | `200` |
| DELETE | `/customers/{customer_id}` | Sim | `204` |

## Documentação do projeto

- [Documentação técnica](docs/DOCUMENTACAO_TECNICA.md) — organização do código, tabelas, exemplos e roteiro de testes.
- [Checklist de melhorias](docs/CHECKLIST_MELHORIAS.md) — o que identifiquei para corrigir e em que ordem pretendo fazer.

Desenvolvido por [Raquel Gonçalo](https://github.com/raquelgoncalo).

[Acessar a demonstração no Swagger](https://customer-management-api-9yft.onrender.com/docs)
