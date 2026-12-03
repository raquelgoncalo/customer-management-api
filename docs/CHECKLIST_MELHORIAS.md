# Checklist de melhorias

[Voltar ao README](../README.md)

Revisei a versão atual para organizar os próximos passos. Quero começar pelo vínculo entre clientes e usuários, porque é o que muda quem pode consultar e alterar cada cadastro.

## 1. Clientes por usuário

- [ ] Adicionar `user_id` em `customers` e relacionar cada cliente à conta. Usar o usuário identificado pelo token ao cadastrar.
- [ ] Aplicar o filtro de proprietário na listagem, consulta por ID, edição e exclusão. Conferir com duas contas de teste que cada uma só acessa seus próprios cadastros.
- [ ] Definir como atribuir os cadastros já existentes antes de tornar `user_id` obrigatório. Usar somente atribuições que possam ser confirmadas.
- [ ] Definir a regra de e-mail do cliente. Se a unicidade passar a valer por usuário, atualizar a verificação das rotas e a restrição do banco na mesma mudança.

## 2. Migrações e execução em um banco novo

- [ ] Conferir o que já existe na branch de clientes por usuário antes de configurar o Alembic. O ZIP revisado não inclui os arquivos de migração.
- [ ] Versionar a criação e a evolução das tabelas. Testar a criação de um banco vazio e a atualização de um banco que já tem cadastros de teste.
- [ ] Atualizar o README com o comando de migração quando ele estiver disponível e verificar a instalação em um ambiente limpo.
- [ ] Salvar `requirements.txt` em UTF-8 para facilitar a revisão no GitHub. A cópia analisada está em UTF-16.

## 3. Validação e erros da API

- [ ] Alinhar os limites do schema de clientes com o banco e recusar nomes vazios.
- [ ] Na edição, recusar explicitamente `null` para `name` e `email`. Hoje o schema aceita ambos. Um nome nulo conflita com a coluna obrigatória e um e-mail nulo é convertido na string `None`.
- [ ] Tratar conflitos de unicidade no momento de gravar e fazer rollback da sessão. A checagem anterior à gravação, por si só, pode deixar passar duas requisições concorrentes.
- [ ] Manter o comportamento atual do `PUT` documentado e avaliar uma rota `PATCH` se eu decidir formalizar a edição parcial.

## 4. Testes e próximos recursos

- [ ] Adicionar testes de cadastro, login, token inválido ou expirado, e-mail duplicado e operações de clientes.
- [ ] Incluir um teste de isolamento por usuário para cada operação de leitura e alteração.
- [ ] Rodar a suíte em um workflow no GitHub Actions depois de definir o banco de teste.
- [ ] Adicionar paginação à listagem depois de fechar as regras de acesso e criar os testes principais.

Antes de receber dados reais, minha prioridade é concluir o isolamento e verificar o acesso com duas contas. Na demonstração, vou usar somente usuários e clientes fictícios.
