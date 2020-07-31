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

## Cadastro de contas financeiras

Esse vai ser um cadastro do tipo *CRUD* (**C**reate, **R**ead, **U**pdate, **D**elete), com as opções de listar as contas existentes (se tiver alguma), permitir adicionar uma conta, permitir editar uma conta e permitir excluir uma conta. segundo o diagrama abaixo:

[[https://github.com/andidevel/mireis/blob/master/docs/opt-bank-account.png|alt=Bank Account]]

**URL**: */account-list*
```python
def account_list(request):
    pass
```
Mostra todas as contas financeiras do usuário logado, se tiver alguma, senão mostrar a mensagem **No accounts found**.

Deve ter um botão **Add** na tela para adicionar uma conta nova.

Se tem alguma conta cadastrada, mostrar a tabela:

ID     | Name       | Agency       | Number         | Actions
------ | ---------- | ------------ | -------------- | ------------
**id** da conta | Nome da conta | Agência | Número  | [**Delete**]

No **ID** e no **Name** de cada registro, deve ter um link para poder *editar* a respectiva conta.

O *ícone* de **Delete**, na coluna **Actions**, exclui a conta e todas as transações associadas a ela.

**URL**: */add-account*
```python
def add_account(request):
    pass
```
Essa ação deve renderizar uma página nova com um formulário em branco, para adicionar uma conta.

Deve ser criada uma variável de contexto chamada *form*, que será um dicionário contendo os campos do formulário:
```python
context = {
    'form': {
        'account_id': '',
        'account_name': '',
        'account_agency': '',
        'account_number': ''
     },
}
```
Deve ter um botão **Save** para gravar a nova conta no banco de dados.

Ao salvar, recarregar a página em modo de edição (redirect -> 'core:edit_account/{id}').


**URL**: */edit-account/{id}*
```python
def edit_account(request, id):
    pass
```

Essa ação deve ler uma conta com o código *{id}*, desde que essa conta pertença ao usuário logado, e renderizar a mesma página usada para adicionar uma conta, mas dessa vez com o formulário preenchido com os dados recuperados do banco de dados.

Deve aparecer o botão **Save** para atualizar os campos no banco de dados e o botão **Delete** para excluir a conta.

Ao salvar, recarregar a página no modo edição (redirect -> 'core:edit_account/{id}').

Ao excluir, redirecionar para a página de lista de contas (redirect -> 'core:account_list').

Se a conta com o *{id}* não existir ou não pertencer ao usuário logado, deve retornar **Erro 404**.

**URL**: */save-account/{id}*
```python
def save_account(request, id):
    pass
```
Essa ação é para ser utilizada em conjunto com **Add** e **Edit**.

Recebe os dados via **POST** e se um **id** for passado, e pertencer ao usuário logado, fazer a atualização da conta no banco de dados. Se o **id** existir mas não pertencer ao usuário logado, deve retornar **Erro 404**.

Se nenhum **id** for passado, inclui uma nova conta (atribuindo-a ao usuário logado) no banco de dados.

**URL**: */del-account/{id}*
```python
def delete_account(request, id):
    pass
```

Essa ação deve excluir uma conta com o código *{id}*, desde que essa conta pertença ao usuário logado, e todas as transações associadas a conta.

Se o *{id}* não existir ou não pertencer ao usuário logado, retornar **Erro 404**.

**Obs.:** Todas essas ações só podem ser *"chamadas"* se o usuário estiver devidamente **logado**.

### Testes

```python
class AccountRequestTest(BaseRequestTestCase):
    
    def test_account_list_success(self):
        self.authenticated_session()
        test_account = self.create_account(
            user=self.test_user,
            name='Account Test Success',
            agency='0001',
            number='1'
        )
        response = self.client.get(reverse('core:account-list'))
        self.assertIs('account_list' in response.context, True)
        self.assertEqual(response.context['account_list'][0].name, test_account.name)

    def test_account_list_only_logged(self):
        self.authenticated_session()
        test_account = self.create_account(
            user=self.test_user,
            name='Account Test Success',
            agency='0001',
            number='1'
        )
        another_user = self.create_user(username='other_user_test@test.com', password='secret-321')
        another_user_account = self.create_account(
            user=another_user,
            name='Another Account Test - Fail',
            agency='0002',
            number='2'
        )
        response = self.client.get(reverse('core:account-list'))
        self.assertIn('account_list', response.context)
        for acc in response.context['account_list']:
            print(f'Checking account "{another_user_account.name}" against: "{acc.name}"')
            self.assertNotEqual(acc.name, another_user_account.name)

    def test_account_save_new(self):
        self.authenticated_session()
        response = self.client.post(reverse('core:save-account-add'), {
            'account_name': 'New Account',
            'account_agency': 'AG',
            'account_number': '1'
        })
        self.assertRedirects(response, reverse('core:edit-account', args=(1,)))

    def test_account_save_edit(self):
        self.authenticated_session()
        test_account = self.create_account(
            user=self.test_user,
            name='Account Test',
            agency='0001',
            number='1'
        )
        response = self.client.post(reverse('core:save-account-edit', args=(1,)), {
            'account_name': 'Account [edited]',
            'account_agency': 'AG [edited]',
            'account_number': '1'
        })
        self.assertRedirects(response, reverse('core:edit-account', args=(1,)))
        edited_account = Account.objects.get(pk=1)
        print(f'Edited? {test_account.name} != {edited_account.name}')
        self.assertNotEqual(test_account.name, edited_account.name)

    def test_account_delete(self):
        self.authenticated_session()
        test_account = self.create_account(
            user=self.test_user,
            name='Account Test to Delete',
            agency='0001',
            number='1'
        )
        response = self.client.get(reverse('core:del-account', args=(1,)))
        self.assertRedirects(response, reverse('core:account-list'))
        with self.assertRaisesMessage(Account.DoesNotExist, 'Account matching query does not exist.'):
            Account.objects.get(pk=1)
```