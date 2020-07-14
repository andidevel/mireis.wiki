# Semana 1 (13/07/2020 - 19/07/2020)

## Alterar o modelo de dados

Criar uma tabela nova, chamada **Users**:

Coluna   | Descrição
-------- | --------------------
username | String(50), chave primária (não deixar o Django criar a coluna **id**)
password | Texto, not null, vai conter o *hash* da senha cadastrada

Alterar as outras tabelas do modelo, adicionando uma *ForeignKey* para **Users**.

## Criar um *template* básico, de onde todas as outras páginas irão *herdar* o layout.

***
# Semana 2 (20/07/2020 - 26/07/2020)

## Utilizar **TDD** (**T**est **D**riven **D**evelopment), ou *Desenvolvimento Dirigido por Testes*

Antes de escrever qualquer função/ação para o sistema, vamos escrever um teste, para o qual a função/ação deve passar. Vamos estudar as ferramentas do Django para fazer testes unitários. Mais informações sobre testes no Django podem ser obtidas [aqui](https://docs.djangoproject.com/en/3.0/intro/tutorial05/) e [aqui](https://developer.mozilla.org/en-US/docs/Learn/Server-side/Django/Testing).

Isso implica em criar, antecipadamente, um esboço das ações e fluxos do sistema.