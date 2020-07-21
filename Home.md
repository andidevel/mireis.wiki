# Semana 1 (13/07/2020 - 19/07/2020)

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

***

# Semana 2 (20/07/2020 - 26/07/2020)

## Utilizar **TDD** (**T**est **D**riven **D**evelopment), ou *Desenvolvimento Dirigido por Testes*

Antes de escrever qualquer função/ação para o sistema, vamos escrever um teste, para o qual a função/ação deve passar. Vamos estudar as ferramentas do Django para fazer testes unitários. Mais informações sobre testes no Django podem ser obtidas [aqui](https://docs.djangoproject.com/en/3.0/intro/tutorial05/) e [aqui](https://developer.mozilla.org/en-US/docs/Learn/Server-side/Django/Testing).

Isso implica em criar, antecipadamente, um esboço das ações e fluxos do sistema. Algo parecido com:

[[https://github.com/andidevel/mireis/blob/master/docs/dataflow.png|alt=Data flow]]

### Ação **Register**

- Criar um teste para uma função de validação de e-mail:
   - dentro de **utils.py**, função chamada **email_validate(email)** -> retorna True ou False.
- Desenvolver ação de pegar os dados do usuário via formulário e gravar no banco de dados.

### Ação **Login**

- Criar um teste para a ação *login* (ver testes com requisições no Django)
