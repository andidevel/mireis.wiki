# Objetivo 1

## Alterar o modelo de dados

Criar uma tabela nova, chamada **Users**:

Coluna   | Descrição
-------- | --------------------
username | String(50), chave primária (não deixar o Django criar a coluna **id**)
password | Texto, not null, vai conter o *hash* da senha cadastrada

Alterar as outras tabelas do modelo, adicionando uma *ForeignKey* para **Users**.

## Criar um *template* básico, de onde todas as outras páginas irão *herdar* o layout.

- **index**: Tela em "branco" e um formulário para entrar com usuário/senha e link para cadastrar um usuário/senha.
- **autenticado**: Vair para a dashboard.
- **registro**: Nova tela para inserir o usuário, e a senha duas vezes para confirmar. Salva no banco de dados e vai para a dashboard.
- **dashboard**: layout atual (index.html.j2).

