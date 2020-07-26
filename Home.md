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
   - em **views.py**, criar a ação **login(request)** que recebe um *username* e uma *password* via *post request* e redireciona para url 'core:journal' se o *username* e *password* estiverem corretos, senão redireciona para url 'core:index'.

- Antes de redirecionar para 'core:journal', criar um "objeto" de sessão *user*:
```python
request.session['user'] = {
    'user_id': user.id,
    'username': user.username
}
```

- Se o login falhar, ao retornar para o 'core:index', mostrar a mensagem **User and/or password invalid!**. Ver módulo **messages** (flash messages) do **Django**:
```python
messages.add_message(request, messages.ERROR, 'User and/or password invalid!')
```
- Para recuperar as mensagens nos templates, como estamos usando o **Jinja2**:
```python
context = {
    'messages': messages.get_messages(request)
}
```

Para formulários que enviam dados via *post*, é necessário colocar o **csrf_token** para evitar o **Cross Site Request Forgery**. Novamente, como estamos usando o **Jinja2** como template engine:

```html
<form method="post" action="{{ url('') }}">
    {{ csrf_input }}
    <!-- demais campos do formulário //-->
</form>
```

### Testes

```python
from django.test import TestCase
from django.urls import reverse
from core.models import (
    User,
    Account,
    Transaction
)
from core.lib import utils


class ValidateTest(TestCase):

    def test_email_validate(self):
        emails_to_test = [
            ('test_example@test.com', True),
            ('test.example@t.io', True),
            ('testexample.t@test.com.br', True),
            ('test_example', False),
            ('test_example@', False),
            ('test_example@test.com.', False),
            ('test_example@test.', False),
        ]
        for email in emails_to_test:
            print('Checking:', email)
            self.assertEqual(utils.email_validate(email[0]), email[1])


class LoginTest(TestCase):

    def setUp(self):
        self.test_username = 'usertest@test.app'
        self.test_password = 'test_password'
        passw_digest = utils.password_digest(self.test_password)
        User.objects.create(username=self.test_username, password=passw_digest)
    
    def test_login_action_success(self):
        response = self.client.post(reverse('core:login'), {'username': self.test_username, 'password': self.test_password})
        self.assertRedirects(response, reverse('core:journal'))
    
    def test_login_action_fail(self):
        response = self.client.post(reverse('core:login'), {'username': 'User does not exist', 'password': self.test_password})
        self.assertRedirects(response, reverse('core:index'))
```
Fazer as funções para passar nos testes.

***

# Semana 3 (27/07/2020 - 02/08/2020)

## Cadastro de contas financeira

Esse vai ser um cadastro do tipo *CRUD*, com as opções de listar as contas existentes (se tiver alguma), permitir adicionar uma conta, permitir editar uma conta e permitir excluir uma conta. segundo o diagrama abaixo:

**[Diagrama]**

### Testes

