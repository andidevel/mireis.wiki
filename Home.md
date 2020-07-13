# ToDo

- Alterar o modelo de dados

Criar uma tabela nova, chamada **Users**:

Coluna   | Descrição
-------- | --------------------
username | String(50), chave primária (não deixar o Django criar a coluna **id**)
password | Texto, not null, vai conter o *hash* da senha cadastrada

Alterar as outras tabelas do modelo, adicionando uma *ForeignKey* para **Users**.

- Criar um *template* básico, de onde todas as outras páginas irão *herdar* o layout.